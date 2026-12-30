<img alt="Static Badge" src="https://img.shields.io/badge/GL--iNet-ALL?style=flat-square&label=%E8%87%AA%E5%8A%A8%E5%88%A4%E5%9E%8B%E5%8F%B7&labelColor=000000&color=0ea5e9">
<img alt="Static Badge" src="https://img.shields.io/badge/MT3000-0?style=flat-square&label=%E5%9E%8B%E5%8F%B7&labelColor=000000&color=2828FF">
<img alt="Static Badge" src="https://img.shields.io/badge/MT6000-0?style=flat-square&label=%E5%9E%8B%E5%8F%B7&labelColor=000000&color=336666">
<img alt="Static Badge" src="https://img.shields.io/badge/MT2500A-0?style=flat-square&label=%E5%9E%8B%E5%8F%B7&labelColor=000000&color=D94600">
<img alt="Static Badge" src="https://img.shields.io/badge/BE3600-0?style=flat-square&label=%E5%9E%8B%E5%8F%B7&labelColor=000000&color=7c3aed">
<img alt="Static Badge" src="https://img.shields.io/badge/BE6500-0?style=flat-square&label=%E5%9E%8B%E5%8F%B7&labelColor=000000&color=0891b2"> <br>

# GL-iNet 系列一键脚本 ⬇️ 直达<br>
> （GitHub 同步镜像：https://github.com/wukongdaily/gl-inet-onescript ）

脚本已内置**自动判断机型与系统版本**（MT3000 / MT2500A / MT6000 / MT3600 / BE3600 / BE6500 / MT5000 等），
不再需要按型号找对应脚本，只需要执行这一条命令：

```bash
sh -c "$(curl -fsSL https://cafe.cpolar.cn/wkdaily/gl/raw/branch/main/main.sh)"
```

> 说明：即使个别机型需要手动选择，选项也统一由 `main.sh` 内部调用分发，
> 用户永远只需要记住上面这一条入口命令。

# 一键搭建NginX 静态文件服务器（docker）
> https://github.com/wukongdaily/index

```bash
bash -c "$(curl -fsSL https://getindex.netlify.app/init.sh)"
```

# 在Linux上快速部署一些好用的docker项目。
> 起初只是为了香橙派制作。推荐使用1panel面板轻松管理docker。
> https://github.com/wukongdaily/OrangePiShell

## Armbian/Ubuntu/Debian/Synology 7.2等基于Debian的Linux
```bash
wget -qO pi.sh https://cafe.cpolar.cn/wkdaily/zero3/raw/branch/main/zero3/pi.sh && chmod +x pi.sh && ./pi.sh
```
## OpenWrt/iStoreOS 软路由系统

```bash
wget -qO op.sh https://cafe.cpolar.cn/wkdaily/zero3/raw/branch/main/zero3/op.sh && chmod +x op.sh && ./op.sh

```
