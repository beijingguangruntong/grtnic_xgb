# grtnic_xgb Linux 网卡驱动

北京光润通科技发展有限公司（Beijing Guangruntong Technology Development Co., Ltd.）`grtnic_xgb` 网卡驱动源码仓库。

## 目录说明

- 核心驱动与硬件抽象：`grtnic.h`、`grtnic_main.c`、`grtnic_netdev.c`、`grtnic_ethtool.c`、`grtnic_macphy.{c,h}`、`grtnic_nvm.{c,h}`、`grtnic_param.c`、`grtnic_proc.c`、`dma_add.h`、`auxiliary_compat.h`
- 构建脚本：`Makefile`、`common.mk`
- 内核兼容层：`kcompat.c`、`kcompat.h`、`kcompat_impl.h`、`kcompat_overflow.h`、`kcompat_gcc.h`、`kcompat-generator.sh`、`kcompat-lib.sh` 及各发行版 `kcompat_*_defs.h`
- 辅助项：`ethtool`、`kcompat_generated_defs.h`

## 编译与加载（示例）

```bash
# 编译
make

# 安装（按需，可能需要重启生效或手动加载）
sudo make install
sudo modprobe grtnic_xgb

# 临时卸载
sudo rmmod grtnic_xgb

# 卸载安装并清理编译产物
sudo make uninstall
make clean
版本与归档
当前基线：grtnic_xgb20261202

原始归档包与校验文件请见右侧 Releases。

技术支持
联系北京光润通科技发展有限公司技术支持时，请附带内核版本（uname -r）、系统发行版及 dmesg / ethtool 日志
