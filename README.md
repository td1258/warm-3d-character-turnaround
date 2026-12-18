# 暖系童话 3D 角色三视图

一个用于 Codex 的 Skill。把人物照片或原创设定转成暖系童话动画 3D 角色，默认输出白底的全身正面、90° 侧面和背面。支持同一角色换装、修脸，以及调整身材比例。

![虚构图书馆员的暖系三维角色三视图](references/images/librarian-turnaround.png)

上图是用文字生成的虚构角色样例，展示成年身形、动画塑形、哑光肤质与暖柔光。

## 安装

适用于能读取本地 Skills 的 Codex。首次安装可在终端运行：

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/td1258/warm-3d-character-turnaround.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/warm-3d-character-turnaround"
```

已有同名 Skill 时，可直接调用本地版本。首次安装后，在 Codex 的新对话里输入 `$warm-3d-character-turnaround` 调用。生成图片需要可用的图像工具，也可以要求只输出提示词。

## 怎么用

**照片转角色。** 上传清晰正脸，能提供全身照更好。点出两三个希望保留的特征，譬如眼型、发际线和笑容。

> $warm-3d-character-turnaround 把这个人做成暖系童话 3D 白底全身三视图。保留原来的窄杏眼、闭唇笑和正常成人身材。

**按参考图换装。** 上传已认可的角色图和服装图，标清每张图的用途。如另有画风参考，可以作为第三张图。

> $warm-3d-character-turnaround 图一是角色底图，图二只参考服装，图三只参考动画风格。保持图一的脸、发型、身材和正侧背排版。

**想再高一点。** 点名以哪个版本为底图，说明要改的是体型。

> $warm-3d-character-turnaround 保留这张的脸、服装和童话 3D 质感，略拉长腿和躯干，三个角度的身材同步。

项目内的[完整使用指南](references/使用指南.md)含可复制的七段提示词和常见偏差的修正例句。人物只有一张正面照时，侧背和画面外的服装细节可能由图像工具补全。

## 许可证

[MIT](LICENSE)
