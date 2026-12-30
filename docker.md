# 📦 自制 Docker

本页有 **两个互不相干的镜像项目**，按需取用：

<div class="grid g-2" style="margin-top:14px">
  <a class="row" href="#/docker?id=boxadb"><span class="ic">🌐</span><span class="body"><b>① 盒子助手网页版 boxadb</b><span>把盒子助手网页版私有化部署到自己的设备</span></span><span class="side">→</span></a>
  <a class="row" href="#/docker?id=istoreos"><span class="ic">🛰️</span><span class="body"><b>② iStoreOS 旁路由 openwrt-istoreos</b><span>x86-64 / arm64 macvlan 旁路由镜像</span></span><span class="side">→</span></a>
</div>

---

<a id="boxadb"></a>
# ① 盒子助手网页版（boxadb）

> 盒子助手已全面升级为**网页版**，免安装直接用：<a href="https://wukongdaily.github.io/boxadb" target="_blank" rel="noopener">https://wukongdaily.github.io/boxadb</a>
> 如果想在自己家里/内网私有化部署网页版，用下面的 docker 一键起：

```bash
docker run -d --name boxadb --restart unless-stopped \
  --network host \
  -v boxadb-data:/data \
  -e BRIDGE_HOST=0.0.0.0 \
  -e BRIDGE_PORT=8765 \
  -e BRIDGE_HTTPS_PORT=8766 \
  -e BRIDGE_PRIVATE_ONLY=1 \
  -e BRIDGE_STATE_DIR=/data \
  -e BRIDGE_SCAN=1 \
  -e TZ=Asia/Shanghai \
  wukongdaily/boxadb:latest
```

- 部署后访问 `http://设备IP:8765`（HTTPS 为 `8766`）
- `BRIDGE_PRIVATE_ONLY=1` 表示仅局域网可用，数据不出内网
- 旧版 `wukongdaily/box`（tvhelper 容器）已停止维护，请迁移到 boxadb 或直接用网页版



---

<a id="istoreos"></a>

# ② iStoreOS 旁路由（openwrt-istoreos）

> Docker Hub：<a href="https://hub.docker.com/r/wukongdaily/openwrt-istoreos/" target="_blank" rel="noopener">https://hub.docker.com/r/wukongdaily/openwrt-istoreos/</a>
### 支持2种架构 x86-64 和 arm64 的 iStoreOS 旁路由
- 建议在Linux内核较高（6.x）的系统上使用(比如飞牛、绿联、OMV、Armbian、Debian、Ubuntu等等) 
- 群晖内核版本（4.4）较低 对于macvlan支持和兼容性上不太好 不推荐在群晖部署哈
- ✅ 已测试 飞牛fnOS（x86-64 、arm64） 
- ✅ 已测试 openmediavault（x86-64 、arm64）
- ✅ 已测试 Armbian（x86-64 、arm64）

## 默认密码
root / password

## luci 版本 
24.10.5 iStoreOS 2025123110 
## 上网模式
默认是DHCP模式，在容器内输入quickstart ————> Show Interfaces 来查看具体ip

## docker compose 部署方式 x86-64为例

```bash
services:
  ios:
    image: wukongdaily/openwrt-istoreos:amd64-latest # 根据架构 如果是arm64 标签写arm64-latest
    container_name: istoreos
    privileged: true
    command: /sbin/init
    networks:
      - ios_macnet
        
networks:
  ios_macnet:
    name: ios_macnet
    driver: macvlan
    driver_opts:
      parent: enp2s0-ovs # 这里替换为你设备的网卡名称（比如eth0、end0、enp1s0、enp1s0-ovs等）
    ipam:
      config:
        - subnet: 192.168.66.0/24 # 这里换成你的NAS所在的网段(比如192.168.100.0/24)
          gateway: 192.168.66.1 # 这里换成你的NAS所在的网关（比如192.168.100.1）
```

## docker compose 部署方式 arm64 为例
```bash
services:
  ios:
    image: wukongdaily/openwrt-istoreos:arm64-latest # 根据架构 如果是x86-64 标签写amd64-latest
    container_name: istoreos
    privileged: true
    command: /sbin/init
    networks:
      - ios_macnet
        
networks:
  ios_macnet:
    name: ios_macnet
    driver: macvlan
    driver_opts:
      parent: end0 # 这里替换为你设备的网卡名称（比如eth0、end0、enp1s0、enp1s0-ovs等）
    ipam:
      config:
        - subnet: 192.168.66.0/24 # 这里换成你的NAS所在的网段(比如192.168.100.0/24)
          gateway: 192.168.66.1 # 这里换成你的NAS所在的网关（比如192.168.100.1）

```

## 进容器查看 
```bash
# 假设istoreos是容器名称
sudo docker exec -it istoreos /bin/bash 
```

<img width="50%" height="50%" alt="image" src="https://github.com/wukongdaily/pan/releases/download/img/111.jpg" />


## 镜像出处说明

🔗 项目地址：https://github.com/wukongdaily/istoreos-docker-builder

本镜像基于 iStoreOS（OpenWrt）使用 ImageBuilder 构建。

仅提供 Docker 镜像，构建方法与配置详见 GitHub 项目。

支持完全复现构建。
