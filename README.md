# elevator-simulator

单文件网页电梯模拟器，纯前端实现，无需后端或构建工具。

## 访问地址

本项目目前有两个可以访问的地址：

- GitHub Pages：https://TECH-Bil.github.io/elevator-simulator/
- 自定义域名：[shturl.cc/NVeeyFbRftc4fJLdQIa](https://d.tech1145.dpdns.org/)

如果自定义域名暂时无法打开，可能是 DNS 还在生效，可以先使用 GitHub Pages 地址。

## 功能

- 8 层电梯模拟，轿厢在井道内逐层移动
- 轿厢楼层按钮、开门/关门按钮
- 长按开门保持门不关闭
- 外呼面板：选择所在楼层，呼叫上行 / 下行
- 红色点阵 LED 屏：显示楼层数字与上下行箭头
- 到站自动开门，延时自动关门，也可手动关门

## 运行方式

1. 下载本仓库
2. 直接用浏览器打开 `index.html`
3. 也可以通过上面的任意一个在线地址访问

## 技术

- 原生 HTML / CSS / JavaScript
- Canvas 点阵渲染
- 电梯请求队列与楼层调度

## 开源协议

本项目使用 **GPL-3.0-only** 许可证。

你可以自由使用、修改和分发本项目；修改后再分发的衍生作品，同样必须以 GPLv3 提供对应源码，不得改为闭源。详见仓库根目录的 `LICENSE` 文件。

## 作者

- 用户名：TECH-Bil
- 本项目代码由 AI 辅助编写，作者进行整理与测试。
