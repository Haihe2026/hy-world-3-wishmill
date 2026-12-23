# Wishmill

One folded boat brings the lights back to a riverside mill. Watch the wheel when the upper windows come on. Then look above the roof.

![Paper lanterns rise over a watermill as a glowing paper boat crosses a mountain river](preview.gif)

[Ten seconds with sound](demo.mp4) · [Festival still](example.png) · [中文说明](README.zh-CN.md) · [Scene prompts](prompts.md)

## Take a seat on the bank

Download the raw [index.html](index.html) and open it locally. The file contains all the artwork and music. Playback works offline.

1. Select **Arrival**, turn **Sound** on, then press **Play**. Tap the film to pause. The frame slider also works with the arrow keys.
2. Select **Festival**. Move **View** from left to right. The near wheel, side walls and far shore shift by different amounts.
3. Keep the viewpoint fixed. Move **Boat** to place the paper lantern and watch what follows it in the water. **Save PNG** exports a 1280 × 720 still.
4. **Reset view** recenters both controls at the current frame. **Replay** starts the film again after the last frame.

The included 24 fps film uses the centered controls. The silent GIF is a smaller preview. The score and bells are original Web Audio synthesis.

## Make a pair of stills

Try [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=wishmill&utm_campaign=before-after-studio&utm_content=before-after-studio) with [Arrival](before.png) and [Festival](after.png). Choose **Side by side**, open **Adjust individual images**, and use the contain option to keep both frames whole. Export a 1920 × 1080 PNG. For an object placement study, save two shots at the same frame with different boat positions.

## How it works

The [Hy World 3 team report](https://arxiv.org/abs/2612.34622) describes generating and editing 3D worlds. See the [project page](https://3d-models.hunyuan.tencent.com/world/) and [online product](https://3d.hunyuan.tencent.com/sceneTo3D). The hosted tool led to sign-in when checked. Access and generation terms may vary.

Wishmill is an independent Canvas diorama. It projects painted surfaces and spatial geometry along a short camera rail. Reflections use mirrored positions with moving horizontal slices. The boat can move independently. This local study uses no model inference, reconstructed mesh or upstream media. The linked Teruns tool makes a still comparison. The film and scene controls run here.

[MIT license](LICENSE) for this repository’s original work.
