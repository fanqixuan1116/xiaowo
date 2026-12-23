<div align="center">
  <img src="docs/images/house.png" width="96" alt="小窝的像素小屋">
  <h1>小窝 Xiaowo</h1>
  <p>给习惯把一句话拆成好几条发的人。</p>
  <p><a href="docs/guide.pdf">图文手册 · PDF</a> · <a href="docs/guide.md">在线阅读</a> · <a href="docs/install-and-migration.txt">安装与迁移</a> · <a href="https://github.com/AAswordman/Operit">原版 Operit</a></p>
</div>

小窝是我在 Operit 基础上，按自己的聊天习惯改出来的 Android 应用。最初做给自己用，现在也想分享给喜欢这种聊天方式的朋友。它是免费、非官方的修改版，可以和原版一起安装。

## 安装小窝

**v1.12.50（112）** 支持 Android 8.0 及以上的 64 位 ARM 设备。在 [Releases](https://github.com/fanqixuan1116/xiaowo/releases) 下载 APK、同版完整源码、第三方开源材料和安装说明。想自行构建，请按源码包内说明准备依赖。

从原版搬家？先看[迁移说明](docs/install-and-migration.txt)。这个版本已在一台手机上成功导入原版文件快照。请保留原版应用和备份，确认数据无误后再做清理。

## 等我说完，再一起回

点输入框旁的 **小箭头 ⌃**，先放下一条消息。接着发照片、表情或语音，最后点一次 **小飞机**，AI 就能一起回复。想接着某一句聊，长按气泡就能引用，自己的话也可以。

<p align="center">
  <img src="docs/images/03.jpg" width="30%" alt="分条发送与引用消息">
  <img src="docs/images/04.jpg" width="33%" alt="长按表情预览、排序和改名">
  <img src="docs/images/06.jpg" width="30%" alt="点选 AI 给出的回答选项">
</p>

## 聊天里的小变化

- **分条回复**：用「对话框」聊天风格，打开「气泡分割模式」。AI 可以分几个气泡回复，工具调用单独折叠。
- **两套表情包**：给自己和 AI 分别挑表情，长按就能改名、调整顺序。
- **语音消息**：按住说话，上滑取消。可以只转文字，也可以让模型分析语气。
- **交互式选项卡**：想让 AI 给几个选择时，点选提交或直接打字都行。
- **多图与长对话**：发图前长按拖动排序，发出后左右滑动查看。长对话里可以搜关键词，点结果跳回原文。

## 使用前请留意

聊天模型需要自行配置，服务商可能收费。**联网转写不等你点小飞机**：松手或加入音频时就可能上传录音。分步转写开启语气分析后，同一段录音会上传两次。请先核对设置页显示的接收方和次数。

小窝与原版的数据分开存放。恢复文件快照会覆盖小窝已有数据，不会合并。只使用自己的可信备份，反馈问题时请勿公开快照、聊天记录或 API Key。

## 来源与许可

感谢 [Operit 的作者和贡献者](https://github.com/AAswordman/Operit/graphs/contributors)。本项目基于 [Operit v1.12.2 的代码](https://github.com/AAswordman/Operit/tree/dbf71916fae9750cfdc9f9a774f5a0fee56633fb) 修改，主应用代码沿用 [LGPL-3.0-only](LICENSE)。第三方组件和素材按各自许可使用。像素小屋是为小窝绘制的原创图标，不是 Operit 官方标识。
