# Mattegrain True Camera: a free finishing LUT (.cube)

A free 33×33×33 `.cube` 3D LUT that takes the digital edge off footage and photos: highlights roll off softly instead of clipping, and everything else stays where you put it. No colour cast, no teal and orange.

**[Download mattegrain-true-camera.cube](https://github.com/jimuaichen-art/mattegrain-free-lut/raw/main/mattegrain-true-camera.cube)** (1 MB) · free for personal and commercial work

![Foggy forest road, original next to the True Camera LUT](samples/before-after-forest.jpg)

![AI-generated studio portrait, original next to the True Camera LUT](samples/before-after-portrait.jpg)

It is subtle on purpose. Use it as the last step on a grade you already like, or on phone footage and AI-generated images whose whites look too clean.

## What it does, measured

Values on a 0–255 scale, read straight from the file (the file itself stores full-precision values).

| Input | Output | |
|---|---|---|
| 0 (black) | 2 | blacks lifted by a hair |
| 32 – 191 | unchanged (±1) | shadows and mid-tones are left alone |
| 223 | 210 | highlight roll-off starts |
| 255 (white) | 220 | white lands at about 86% |
| pure red 255, 0, 0 | 195, 8, 8 | fully saturated colours are pulled back |

Neutral greys stay neutral, so your white balance does not move.

## What it does not do

A LUT only remaps colour. It cannot add grain, halation or blur. Add those with your editor's own tools.

## How to load it

The LUT expects normal Rec.709 / sRGB footage. If you shoot log, convert to Rec.709 first and put this LUT last.

- **DaVinci Resolve**: Project Settings → Color Management → Lookup Tables → Open LUT Folder, copy the file in, then Update Lists. On the Color page, right-click a node → LUT.
- **Premiere Pro**: Lumetri Color → Creative → Look → Browse…
- **Final Cut Pro**: Effects → Color → Custom LUT, drop it on the clip, then in the Inspector choose LUT → Choose Custom LUT…
- **CapCut (desktop)**: select the clip → Adjustment → LUT → import the file.
- **Photoshop**: Layer → New Adjustment Layer → Color Lookup → Load 3D LUT…
- **OBS Studio**: Filters → Apply LUT → browse to the file.
- **ffmpeg**: `ffmpeg -i in.mp4 -vf lut3d=mattegrain-true-camera.cube out.mp4`

Too strong? Lower the opacity or intensity of the LUT layer or node.

## Where it comes from

This repository is maintained by the makers of [Mattegrain](https://mattegrain.com/?utm_source=github), a browser darkroom for cinematic photo colour grading. True Camera is the most neutral of its ten looks, exported as a LUT.

The other nine looks are stronger: Muted Cyan & Amber, Night Amber 35mm, Overcast Matte, Editorial Warm, Tungsten Fade, Bleach Bypass, Sunfaded Print, Jade Night and Silver Mono. You can [see them all](https://mattegrain.com/looks/?utm_source=github) and try each one on your own photo for free, with grain and halation. Photos are processed in your browser and are not uploaded. Full-resolution export and LUT export of the other looks are part of a one-time paid upgrade; this LUT stays free.

## Licence

[CC BY 4.0](LICENSE). Use it in any personal or commercial project. Videos and photos graded with it need no credit. If you redistribute the LUT file itself, for example in a LUT pack or a list, credit "Mattegrain" with a link to https://mattegrain.com/.

Sample images are from Wikimedia Commons: [Dirt road by a forest](https://commons.wikimedia.org/wiki/File:Dirt_road_by_a_forest_(Unsplash).jpg) (CC0) and an AI-generated [studio portrait](https://commons.wikimedia.org/wiki/File:Realistic_photographs_of_model_wearing_dress_with_brocade_pattern,_medium_close_up_shot_,_inside_studio_,_plain_empty_background.png) (Stable Diffusion, public domain, cropped; the person shown does not exist).

## 中文说明

免费的 33×33×33 `.cube` 3D LUT：让高光柔和过渡而不是直接过曝，暗部和中间调基本不动，不偏色。适合放在调色的最后一步，或者用在手机视频和 AI 生成图上。DaVinci Resolve、Premiere Pro、Final Cut Pro、剪映专业版 / CapCut、Photoshop、OBS 都能加载。个人和商用都免费。

想要更明显的电影感，可以在 [Mattegrain 中文页](https://mattegrain.com/zh/?utm_source=github) 用自己的照片免费试另外九种风格，照片只在浏览器里处理，不会上传。
