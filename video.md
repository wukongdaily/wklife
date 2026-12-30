<div class="note" style="margin:14px 0">
  📢 <b>盒子助手现已推出两种新形态</b>：① 在线网页版（免安装，开箱即用）：<a href="https://wukongdaily.github.io/boxadb" target="_blank" rel="noopener"><b>https://wukongdaily.github.io/boxadb</b></a>　② 网页版 Docker 私有化部署（boxadb 镜像）：<a href="#/docker?id=boxadb">部署方法见这里</a>。下方旧版 docker 教程仅作历史参考。
</div>

## 你可以根据视频id搜索
 [![Bilibili](https://img.shields.io/badge/Bilibili-123456?logo=bilibili&logoColor=fff&labelColor=fb7299)](https://www.bilibili.com/video/BV1J4J3zAEDz) [![YouTube](https://img.shields.io/badge/YouTube-123456?logo=youtube&labelColor=ff0000)](https://youtu.be/WhtPERoU7PY)
 
 举例来说 https://www.bilibili.com/video/BV1gCTYzmEnA
 <br>该视频的id=`BV1gCTYzmEnA`
 <br>再比如说 https://youtu.be/TcwQHtVOVXA
 <br>该视频的id=`TcwQHtVOVXA`


## BV1gCTYzmEnA|TcwQHtVOVXA
该视频主要是讲如何利用群晖NAS 给索尼电视安装xapk格式的流媒体软件。
<br>视频里提到的docker镜像名称:`wukongdaily/box`

## 威联通NAS使用盒子助手docker版
```
version: '3.8'

services:
  tvhelper:
    image: wukongdaily/box:latest
    container_name: tvhelper
    restart: unless-stopped
    ports:
      - "10022:22"
      - "10080:80"
    volumes:
      - /share/Public/xapks:/data:ro
    environment:
      - PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/android-sdk/platform-tools
```