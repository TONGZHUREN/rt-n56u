# 在 GitHub 上自动编译这份 Padavan 固件

三步：fork 仓库 → 应用补丁（含 E1 板级 + AP 默认）→ 加一个 workflow 文件 → 页面点按钮出固件。

## 0. 先说结论性的坑

- 仓库自带的 `.github/workflows/CI.yml` **现在跑不起来**：它写死 `runs-on: ubuntu-20.04`，GitHub 已经下线这批 runner；而且它只装了 `libtool-bin gperf python3-docutils autopoint gettext`，缺 `fakeroot/bison/flex/cpio/texinfo`，会在 `fakeroot: command not found` 和 nano 文档处挂掉。本目录的 workflow 用 `ubuntu-22.04` 并补齐全部依赖。
- 工具链 1GB 左右，必须缓存，否则每次构建白等 5 分钟。
- 8MB flash 的机型（K2 / E1 / K2P 之外的小机器）在 `CONFIG_RT2880_FLASH_AUTO=y` 下 **不会** 打印 "can't bigger than"，超容量不会报错，只会刷不进去。workflow 里加了体积复核，超限直接 fail。

## 1. Fork 并同步源码改动

```bash
git clone https://github.com/<你的账号>/rt-n56u.git
cd rt-n56u
git remote add upstream https://github.com/hanwckf/rt-n56u.git   # 可选
git apply /path/to/padavan-e1-ap-defaults.patch
git add -A && git commit -m "add E1 board, AP-mode default, dropbear harden off"
git push
```

补丁里包含 5 处关键改动：

| 文件 | 作用 |
|---|---|
| `trunk/configs/boards/E1/` | 新增 E1 板级（board.h / board.mk / kernel-3.4.x.config），`-DBOARD_E1` |
| `trunk/configs/templates/E1.config` | E1 的软件选择模板 |
| `trunk/configs/templates/PSG1218.config` | K2 改成"纯 AP + SS"取向 |
| `trunk/user/shared/defaults.c` | 让 PSG1218 / E1 出厂 `sw_mode=3`（AP 模式） |
| `trunk/user/dropbear/Makefile` | configure 加 `--disable-harden`，否则该 uClibc 工具链缺 `libssp` 报 `-lssp_nonshared` |
| `trunk/configs/templates/K2P*.config` | K2P 标准 / pro / Mini 三套软件组合 |

## 2. 放入 workflow

把本目录的 `build-padavan.yml` 拷到仓库：

```bash
mkdir -p .github/workflows
cp build-padavan.yml .github/workflows/build-padavan.yml
git add .github/workflows/build-padavan.yml && git commit -m "ci: build padavan" && git push
```

## 3. 触发构建

仓库页面 → **Actions** → 左侧 **Build Padavan Firmware** → **Run workflow**，三个输入：

- `products`：模板 ID，逗号分隔，例如 `PSG1218,E1,K2P`（对应 `trunk/configs/templates/<ID>.config`），每个 ID 是一个并行 job
- `append_config`：不改仓库就能改软件开关，多行 `CONFIG_xxx=y`，例如

  ```
  CONFIG_FIRMWARE_INCLUDE_TTYD=y
  CONFIG_FIRMWARE_INCLUDE_SMARTDNS=y
  CONFIG_FIRMWARE_INCLUDE_TROJAN=n
  ```

  已存在的键会被**覆盖**，不存在的追加到模板末尾
- `suffix`：产物文件名后缀，例如 `-pro`，输出变成 `K2P-pro.trx`

跑完在 run 页面底部下载 artifact：`padavan-<ID>` 里有 `.trx` + `.config` + `sha256.txt`；另有 `log-<ID>` 是完整编译日志（失败时先看这个）。打 `v*` tag 推送时会自动出 Release 并挂上全部 trx。

## 4. 耗时与资源

- 单机型 4 核 runner 约 35–50 分钟；工具链命中缓存后省 3–5 分钟
- 一次最多并行 4 个机型（`max-parallel: 4`），再多容易撞 GitHub 并发和磁盘限制
- 工具链缓存 key `padavan-toolchain-v1.1-mipsel-uclibc`，上游换版本时改这个 key

## 5. 想要"完全自己选软件"的正规做法

`append_config` 只适合零散调整。批量维护建议直接改模板文件，一个机型一份：

```bash
# 看看有哪些开关
grep -o '^CONFIG_[A-Z0-9_]*' trunk/configs/templates/K2P.config | sort
# 比如关掉 trojan、打开 ttyd
sed -i 's/^CONFIG_FIRMWARE_INCLUDE_TROJAN=y/CONFIG_FIRMWARE_INCLUDE_TROJAN=n/' \
       trunk/configs/templates/K2P.config
```

改完 push，Actions 里再跑一次就是新固件；每份模板都跟产物 `.config` 一起存档，出问题能对着排查。

## 6. 常见失败对照

| 现象 | 原因 / 处理 |
|---|---|
| `fakeroot: command not found` | 依赖没装全，本 workflow 已含 |
| `nano.html Error 1` / `makeinfo: command not found` | 缺 `texinfo`，已在依赖列表里 |
| `zlib missing` / `cannot find -lz` | `libs/libz` 没 install 到 stage，workflow 会自动补装并重跑一次 |
| `-lssp_nonshared` 找不到 | dropbear 加固探测，需要补丁里的 `--disable-harden` |
| `undefined reference to start_openvpn_server` | 换配置没清理，模板切换请跑 `./clear_tree` 或让 workflow 每个 job 单独构建（已经是这样） |
| 产物刷进去起不来 | 先确认机型 ID 与硬件完全对应：K2P 只有 A1/A2 能用，B1 是博通必砖 |
