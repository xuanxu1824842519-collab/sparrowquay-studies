# 《越过九号闸》　30 秒　12 镜

> **2026-12-28 校验表更新**  已移除 PNG 元数据中的本地路径。像素与成片均保持不变。请弃用旧包，从原地址重新下载工程包和 12 个镜头包，用[新版 SHA256SUMS.txt](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/SHA256SUMS.txt) 核验，解压到新目录。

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
| [Sundog-Project.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-Project.zip) | 39,907,448 | `ec3c588894f5fe056eba3e8795bc6bf140ed9dec9ac0bb44e230cb2495c04823` |
| [Sundog-S01.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S01.zip) | 347,337,965 | `b6f1e4734b5adfeccce447f3fc032ca8c6c56ea6bbb26b52a6e6c93e8b88f32e` |
| [Sundog-S02.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S02.zip) | 251,209,972 | `dff5a7e01cd7713676c5a5c3987541c4abfd2e060136f210c8368b8f8e3b01fe` |
| [Sundog-S03.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S03.zip) | 245,221,167 | `ae6c9a0b89bef4f0407dbf6a73c175cd918a008d96dd304691040fc1c87e4d83` |
| [Sundog-S04.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S04.zip) | 223,667,604 | `3f1521f827e8700d49b38f702830b9feb1985acdbd3092816f0d23362c27d611` |
| [Sundog-S05.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S05.zip) | 257,611,705 | `fb2c2bf51af934753e526e1fa985cc91051f35399b2f8daf4019a083915ad9df` |
| [Sundog-S06.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S06.zip) | 170,538,110 | `77f1870be7dc3a5ab96ccc4881945e9d94ac27b7f1a37d15ce9004f95ae338d7` |
| [Sundog-S07.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S07.zip) | 270,476,174 | `5afc9bf9b76e0dc58c4b9635c6ec1a1ff0f2b301384c5fed7c0c4f43285a8ce4` |
| [Sundog-S08.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S08.zip) | 275,548,653 | `8fa2cd9376c1554aac697ba0d2098be4856ea51f5a499cbfc2ae64c03064b3cb` |
| [Sundog-S09.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S09.zip) | 280,469,368 | `07bba30dd15d99b4e556ff520543252c8e3eed495e3f9c4ece65251cfc5d8455` |
| [Sundog-S10.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S10.zip) | 243,337,091 | `841a302ecd49c331bfd6c0532abe2bf9bdfa3c77e0222913a713e11d6cc84c9f` |
| [Sundog-S11.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S11.zip) | 258,519,155 | `9055c3974b424d706870f702458c202a3a8016d8cd519b7b59a8c3ae5413ebed` |
| [Sundog-S12.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/sundog-v1/Sundog-S12.zip) | 309,865,161 | `402d7bd342ea96a680f4a7d8cf610c1b349374564afddb0e709cac94f7c3762f` |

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

