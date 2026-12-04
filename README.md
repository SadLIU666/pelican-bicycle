# 鹈鹕骑自行车

> [![在线预览](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E9%A2%84%E8%A7%88-%E7%82%B9%E5%87%BB%E6%89%93%E5%BC%80-2563eb?style=for-the-badge)](https://sadliu666.github.io/pelican-bicycle/)
>
> 也可以直接复制这个地址到浏览器：<https://sadliu666.github.io/pelican-bicycle/>
> 由 GitHub Pages 托管，代码 push 后自动更新，**不用下载任何文件**。

一个纯 SVG 绘制的 2D 动画网页：一只鹈鹕骑着自行车前进。

## 功能

- 全部图形使用内联 SVG 绘制，无外部图片或依赖
- 车轮、曲柄、踏板同步转动
- 鹈鹕双腿用简单 IK 计算踩踏姿势
- 翅膀与喙随骑行节奏摆动
- 云层和路面标线向后移动，营造前进感

## 使用

**推荐：直接打开上面的在线预览链接。**

如果想在本地打开 `index.html`，或在本目录运行：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000 。

## 交互

- 点击「暂停骑行 / 继续骑行」按钮
- 点击画面任意位置
- 按空格键
- 拖动速度滑块调节 0.2× 到 2.5×
