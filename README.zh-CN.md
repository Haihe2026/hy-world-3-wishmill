# 许愿水磨坊

![纸船驶近水车，灯从河面缓缓升起](preview.gif)

[十秒有声短片](demo.mp4) · [灯会单帧](example.png) · [双语场景提示词](prompts.md)

下载 [index.html](index.html) 原文件，浏览器打开就能离线玩。画面与音乐都在一个文件里。

1. 点 **Arrival** 回到开场，再点 **Sound** 和 **Play**。轻点画面暂停，时间条可逐帧定位。
2. 点 **Festival**，拖 **View** 沿河岸换机位。观察近处水车和对岸屋顶的相对位移。
3. 保持机位，拖 **Boat** 移动纸船，追踪水面的反光。点 **Save PNG** 保存 1280 × 720 图片。
4. **Reset view** 在当前帧复位两条滑杆。看完可点 **Replay** 重放。

## 做一张对照图

在 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=wishmill&utm_campaign=before-after-studio&utm_content=before-after-studio)依次放入[到岸前](before.png)与[灯会](after.png)。选 **Side by side**，展开 **Adjust individual images** 并选完整容纳的方式，导出 1920 × 1080 PNG。也可在同一帧只移动纸船，保存两张图观察遮挡变化。

## 范围和来源

[Hy World 3 团队论文](https://arxiv.org/abs/2612.34622)介绍了可探索、可编辑的三维世界。可另查[项目页](https://3d-models.hunyuan.tencent.com/world/)与[在线产品](https://3d.hunyuan.tencent.com/sceneTo3D)。本次访问在线产品时转到登录页，未实测生成或核实额度。

本片由原创 Canvas 分层场景、空间投影和 Web Audio 合成配乐制作，每秒 24 帧。视角受河岸轨道限制，纸船位置可单独调整。未调用模型、重建网格或使用第三方素材。主站工具只用于对照排版。仓库原创内容采用 [MIT 许可](LICENSE)。
