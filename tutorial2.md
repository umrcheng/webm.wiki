# webm：一款精简高性能的本地媒体播放器

一款精简高性能的本地媒体...

> `Github` 仓库地址：[[Github/webm](https://github.com/umrcheng/webm)](https://github.com/umrcheng/webm)
> 如果觉得项目对你有帮助，别忘了给我一个⭐（start）！





## 更新日志

- 增加对更多视频格式的支持
- 提升播放器性能，带来更流畅的播放体验
- 美化播放器界面，新增状态栏控制功能
- 改善远程访问体验，支持多种设备接入



## 使用教程

1. **下载与解压**
   下载程序后，将其解压到任意目录。

2. **配置文件**
   将 `config.template.json` 文件复制一份，并重命名为 `config.json`，然后打开并编辑该文件。

   在配置文件中，找到 `path` 字段，并将其修改为本地文件夹路径或网络地址。支持多个路径配置，路径之间用逗号分隔。

   假如你要添加D盘的media文件夹路径为，F盘的download文件夹路径为 `D:\media` 和 `F:\download`，就这么写。示例：

   ```json
   "path": [
       "D:\\media",
       "F:\\download"
   ]
   ```

3. **保存并运行**
   保存修改后的 `config.json`，然后双击运行 `webm.exe` 程序。



## 测试

打开浏览器，在地址栏输入以下地址并访问：

```sh
http://127.0.0.1
```

或者在同一网络下，使用计算机的局域网 IP 地址进行访问。



## 其他设备访问

1. 在成功运行程序后，任何设备（如手机、iPad、笔记本电脑等）都可以通过浏览器输入你的电脑 IP 地址来访问播放器。
2. 确保访问设备与播放器所在电脑连接的是同一个网络。
   如果不清楚如何获取本地 IP 地址，可以参考这篇文章：[[如何查看电脑IP地址](https://zhuanlan.zhihu.com/p/373437805)](https://zhuanlan.zhihu.com/p/373437805)。
3. 手机访问示例：
   - 确保手机和电脑在同一WiFi下。
   - 打开手机浏览器，输入电脑的 IP 地址即可访问播放器。



## [下载地址](https://github.com/umrcheng/webm/releases/download/v2.0.0/webm.2.0.0.zip)

[下载地址](https://github.com/umrcheng/webm/releases/download/v2.0.0/webm.2.0.0.zip)

[[备用地址](https://wwi.lanzoup.com/iKUBe2aeya5g)](https://wwi.lanzoup.com/iKUBe2aeya5g)

[[更多版本](https://github.com/umrcheng/webm/releases)](https://github.com/umrcheng/webm/releases)



## 远程访问

webm 支持通过内网穿透或 VPN 实现远程访问。无论你身在何处，只要设备连接了网络，就能远程访问你的本地媒体文件。如果你熟悉 VPN 设置，也可以使用 VPN 实现安全的远程访问。