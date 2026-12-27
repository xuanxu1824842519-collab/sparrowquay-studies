# 《越过九号闸》　30 秒　12 镜

[播放 30 秒无声成片](https://raw.githubusercontent.com/xuanxu1824842519-collab/sparrowquay-studies/5318d090476213bae0c721516f2cc76e1549a5fc/Sundog.mp4) · [下载可编辑工程与预览](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-Project.zip) · [获取全部 720 帧](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/tag/sundog-v1)

废弃铸造厂里，巡逻机器人的红光扫到无人机。少年低头压下双摇杆，小飞机贴地钻过下落的九号闸，随即侧倾爬升，穿出圆形风道。可以直接从 12.6 秒的操控动作看到 17.5 秒过闸，再跳到 23.2 秒看穿环。

24 帧过闸、44 帧穿环均按部件逐帧检查，门沿最小竖向间距约 0.526 米，圆框最小径向余量约 0.199 米。

![各镜首中尾画面](sundog-sheet.jpg)

## 审片与编辑

请先确认压杆、过闸和穿环的动作衔接。在副本微调第八镜焦距并渲第 420 帧，再将第 557 帧与成片对照，检查两处障碍能否清楚辨认。

使用 Blender 5.0.0，Cycles，32 采样，1280 × 720，24 fps。以工程中的帧号为准。先在副本里修订。下表的原生文件与工程卷中的同名内容逐字节一致。仅打开原生工程即可查看场景。核验整个文件清单时，还需完整解压工程卷与图像卷。

| 便于直接打开的副本 | 包内相对路径 | SHA-256 |
|---|---|---|
| [Sundog.blend](Sundog.blend) | 01_project/Sundog.blend | 11ab2481c6b6cc5e1a9f27c5c1c93f0da9c7d678b3a87c9491a99fef18879078 |

时间轴的 12 个镜头起点分别绑定相机。按小键盘 0 从场景视图切到相机视图，用 RIG.Ren 查看少年的骨骼和双手动作，用 FLIGHT.Pico 检查无人机的转弯与俯冲。工程无需安装插件或允许脚本自动执行。单独打开此页链接的工程时，如需试渲，请指定新的输出目录。

## 镜头表

| 镜头 | 帧段 | 核对帧 | 动作 |
|---|---|---|---|
| S01 | 1–76 | 1 / 38 / 76 | 从残墙穿入厂房，一名少年守着遥控器。 |
| S02 | 77–134 | 77 / 105 / 134 | 手握双摇杆，琥珀色无人机上电。 |
| S03 | 135–192 | 135 / 163 / 192 | 桨叶加速，无人机离开发射台。 |
| S04 | 193–244 | 193 / 218 / 244 | 红眼巡逻机沿轨道靠近。 |
| S05 | 245–302 | 245 / 273 / 302 | 无人机转向遮蔽物，机器人逼近。 |
| S06 | 303–342 | 303 / 322 / 342 | 切回遥控器，两根拇指推动摇杆。 |
| S07 | 343–403 | 343 / 373 / 403 | 无人机俯冲到低位。 |
| S08 | 404–465 | 404 / 434 / 465 | 在下落的卷门下穿过，机身避开门沿。 |
| S09 | 466–530 | 466 / 498 / 530 | 离开闸门向左倾斜，爬升对正圆形通道。 |
| S10 | 531–587 | 531 / 559 / 587 | 擦着金属框的内缘穿过通风口。 |
| S11 | 588–647 | 588 / 617 / 647 | 遥控者确认信号，抬头循声望去。 |
| S12 | 648–720 | 648 / 684 / 720 | 无人机飞向日光，巡逻机留在厂房内。 |

## 还原交付目录

将 Sundog-Project.zip 与 Sundog-S01.zip 至 Sundog-S12.zip 解到同一父目录，合并 Sundog/。所有压缩包的 SHA-256 见[分卷清单](sundog-volumes.txt)。完整包里共 720 张 16 位 RGB PNG，成片在 07_output/Sundog.mp4。每项文件的字节数和校验值见[原始清单](sundog-manifest.json)。在 Sundog/ 根目录中保留 01_project 至 08_preview 的完整目录结构。

[镜头 CSV](sundog-cuts.csv) · [使用说明与脚本全文](sundog-scripts.md) · [工程检查摘录](sundog-tests.txt) · [权属与许可文件](sundog-rights.md)

## 下载哪些文件

先看主包中的影片、逐镜短片和 36 对同帧核对图。若只想查看某一镜的 16 位原图，也可单独解压该镜。完整交接请下载以下 13 个压缩包。GitHub 自动附加的仓库源码包不包含逐镜原图。

| 文件 | 字节 | SHA-256 |
|---|---:|---|
| [Sundog-Project.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-Project.zip) | 39,911,417 | `dbe04d3a45db5b8096d71e729816862d55315930fd2e0899054a64d5f52974d8` |
| [Sundog-S01.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S01.zip) | 347,346,629 | `d458d60b5ea7133276af72f9c38dcbb969d1350d6ae298c099676a80e7493a0d` |
| [Sundog-S02.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S02.zip) | 251,216,584 | `18c08891aff524f8effb8d2b6f5d93ae7b61c181e73693c44a94f084c20cf71b` |
| [Sundog-S03.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S03.zip) | 245,227,779 | `d9ca2b31bc5c4a6724ce9c4921ca770d320854fdd85c6e49b51e145b425f40a8` |
| [Sundog-S04.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S04.zip) | 223,673,532 | `88a2b5d7addc0b47af47e1de9d8d3441c0cd0c6c36f3bfc8e5ff0fd7898894ad` |
| [Sundog-S05.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S05.zip) | 257,618,317 | `6e18a23d2c882915cc69f3bbe182c7917090bebfca86cde2a1577f2e4405fb47` |
| [Sundog-S06.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S06.zip) | 170,542,670 | `36ecfbc718ccb9716934eea2b7d7bb1ec2c0294f7aac23c10775be0bba26ec81` |
| [Sundog-S07.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S07.zip) | 270,483,128 | `513d3f4a2b686e95b9a927db7f51d6ecc16fc3b7fb46d4cbff486d793727999c` |
| [Sundog-S08.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S08.zip) | 275,556,887 | `c1e71db16acd503ed656e311b23a6f6980ddd1359198c83c27476c2aebcae32e` |
| [Sundog-S09.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S09.zip) | 280,478,208 | `643d4908d9e4e3e4701f5691a1550b2f4e3ea2d82136caf45b525d0f1bc6574c` |
| [Sundog-S10.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S10.zip) | 243,344,843 | `9e544846d337999c4ea235f3af85c29b468b013faa384931159b2ec5a2300622` |
| [Sundog-S11.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S11.zip) | 258,527,315 | `068e7332a418bf05078272fb2a1443c974fe07770490f8e2a5b64562f8fb1a85` |
| [Sundog-S12.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S12.zip) | 309,875,089 | `6586f2e310b878091d7977de88dd9c1ffeaf2f26898f716069212100e3a4788c` |

[校验文件](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/SHA256SUMS.txt)可与本页表格逐项比对。解压后，在 Sundog 目录中用 Python 3.10 或更新版本执行以下命令。只解压主包时可在末尾添加 `--no-frames`。

```sh
python 08_preview/check_delivery.py
```

## 复验摘录

```text
SHA256 verified 789 of 789
S01 1 76 checked
S02 77 134 checked
S03 135 192 checked
S04 193 244 checked
S05 245 302 checked
S06 303 342 checked
S07 343 403 checked
S08 404 465 checked
S09 466 530 checked
S10 531 587 checked
S11 588 647 checked
S12 648 720 checked
PASS 720 RGB16 frames / 24 fps / 30 seconds / 12 shots / 36 rerender pairs

PASS full window check of transformed per-part boxes against the two apertures.
PASS camera, framing, crew and input contact
```

