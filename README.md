# 🎬 Code2Video · 代码生成视频

网页版"代码生成视频"工具——左边写 Canvas 动画代码，右边实时预览，点一下就录制导出 `.webm` 视频。

**在线体验**：https://lawrencezcl.github.io/code2video/

## 功能

- ✍️ 内置 CodeMirror 编辑器（语法高亮、行号、括号匹配）
- ▶️ 实时预览循环播放
- 🎬 逐帧渲染 + MediaRecorder 录制，导出 webm 可直接下载
- 📦 单文件、零外部依赖（CodeMirror 已内联），离线可用
- 🎨 内置三个示例：广州塔夜景 / 粒子波浪 / 旋转超立方（4D→2D）

## 用法

1. 打开页面，编辑器里写一个函数：

```js
function draw(ctx, W, H, frame, total) {
  // 每一帧调用一次
}
```

2. 可用全局变量：

| 变量 | 含义 |
| --- | --- |
| `t` | 当前时间（秒） |
| `p` | 进度 0~1 |
| `frame` | 当前帧号 |
| `TOTAL` | 总帧数 |
| `FPS` | 帧率 |
| `W` / `H` | 画布宽高 |

3. 顶部设置 FPS / 时长 / 分辨率
4. 「▶ 预览」看效果 → 「🎬 生成视频」→ 下载 `.webm`

小技巧：URL 加 `?auto=1` 打开即自动预览。

## 本地运行

双击 `index.html` 即可，或：

```bash
python3 -m http.server 8080
```