# xzg-rs

用 Rust 编写的 CC2530 烧录工具，支持通过 TI CC Debugger 或兼容的 SmartRF04EB 操作开发板。在 [`WLWTXJS`](https://github.com/CQUT-OpenProject/WLWTXJS) 课程仓库中作为子模块挂载于 `tools/xzg-rs/`。

## 依赖

`rusb` 依赖系统 `libusb-1.0` 和 `pkg-config`：

- macOS：`brew install pkg-config libusb`
- Debian / Ubuntu：`sudo apt-get install pkg-config libusb-1.0-0-dev`

## 编译与测试

在仓库根目录执行：

```sh
cargo test --locked
cargo build --release --locked
```

产物位于 `./target/release/xzg`，也可以通过 `cargo install --path .` 安装到 Cargo bin 目录。

## 常用命令

校验 Intel HEX 文件并探测目标芯片：

```sh
./target/release/xzg check-hex path/to/firmware.hex
./target/release/xzg probe-ti
```

`probe-ti` 会输出烧录器信息、芯片 ID、调试器固件版本和芯片出厂 IEEE 地址，烧录前可以用来核对目标板。两个命令的结果以 JSON 打印到 stdout，进度和报错信息输出到 stderr。

烧录固件（默认依次执行擦除、写入、回读校验和复位）：

```sh
./target/release/xzg flash-ti path/to/firmware.hex
```

可选参数 `--no-erase`、`--no-write`、`--no-verify` 用于跳过对应步骤。工具会把 HEX 数据间隙和镜像末尾填充为 `0xFF`；如果跳过擦除，请确保目标区域原本已处于擦除状态，否则已写 `0` 的位无法改回 `1`，回读校验会失败。

## 多调试器

同时接入多个调试器时，先列出各自的总线与地址（`selector`）：

```sh
./target/release/xzg list-ti
```

再通过 `--device <bus>:<address>` 指定设备（放在子命令前后都可以）：

```sh
./target/release/xzg --device 1:13 probe-ti
./target/release/xzg --device 1:14 flash-ti path/to/firmware.hex
```

来源与许可说明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
