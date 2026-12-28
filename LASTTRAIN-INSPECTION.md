# 《末班换乘》　30 秒　12 镜

[直接观看全片 · 960 × 540](https://raw.githubusercontent.com/xuanxu1824842519-collab/sparrowquay-studies/68104b0d499a160a65636f3f3214009a9692405d/LastTrain.mp4) · [下载 720p 母版 · 27.5 MB](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-Master.mp4) · [工程与 720p 母版 · 45.2 MB](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-Project.zip) · [全部原图](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/tag/lasttrain-v1)

**先看成片。** 解压主包后，打开 `LastTrain/07_output/LastTrain.mp4`。主包自带原速 1280 × 720 成片，在线审片为同一版本的低码率副本。无声，24 帧/秒。

**再看工程。** 用 Blender 5.0.0 打开 `LastTrain/01_project/LastTrain.blend`。主包里已包含直接审片和编辑所需文件。只取主包时可执行 `python 08_preview/check_delivery.py --no-frames`，独立检查 71 项。

请先看第 13 秒。红帽旅客翻过施工护栏，值班员晚一秒从同一位置跃过，落地后才抓住外套，把她扑倒在即将合拢的卷门前。两个越障动作放在同一条侧向跟拍里。

第 324、348 帧先后过栏。从第 460 帧到第 529 帧，掌心与外套的设计抓点连续 70 帧配对，最大误差 0.016 毫米。

![各镜首中尾画面](lasttrain-sheet.jpg)

## 审片与编辑

建议先看片确认两次越栏与最后扑倒的因果，再在工程里改护栏高度或第七镜取景并试渲第 348 帧，确认可编辑。

使用 Blender 5.0.0，Cycles，32 采样，1280 × 720，24 fps。以工程中的帧号为准。先在副本里修订。下表的原生文件与工程卷中的同名内容逐字节一致。仅打开原生工程即可查看场景。核验整个文件清单时，还需完整解压工程卷与图像卷。

| 便于直接打开的副本 | 包内相对路径 | SHA-256 |
|---|---|---|
| [LastTrain.blend](LastTrain.blend) | 01_project/LastTrain.blend | f09a56b2d5c426aa100e8f5a79e05442bca46ae06796af9adda29f17ca04324e |

## 镜头表

| 镜头 | 帧段 | 核对帧 | 动作 |
|---|---|---|---|
| S01 | 1–48 | 1 / 24 / 48 | 23:59，七号站台最后一班车关上了车门。红帽旅客依然想追。 |
| S02 | 49–97 | 49 / 73 / 97 | 门灯亮起，旅客沿站台起跑。值班员伸手示警。 |
| S03 | 98–150 | 98 / 124 / 150 | 低机位跟上值班员的冲刺。 |
| S04 | 151–195 | 151 / 173 / 195 | 红帽旅客扭头看了一眼，继续向前。 |
| S05 | 196–260 | 196 / 228 / 260 | 两人沿着离站列车加速，距离渐渐缩短。 |
| S06 | 261–306 | 261 / 283 / 306 | 越肩看见施工护栏，视线先落到腿再转向前方。 |
| S07 | 307–369 | 307 / 338 / 369 | 同一连续镜头拍到两次起跳和落地。 |
| S08 | 370–418 | 370 / 394 / 418 | 前方卷帘下落，值班员抬起左手。 |
| S09 | 419–466 | 419 / 442 / 466 | 值班员从侧后方抓住红色外套。 |
| S10 | 467–529 | 467 / 498 / 529 | 扑倒、支地、两人向前滑行，在闸门前停下。 |
| S11 | 530–607 | 530 / 568 / 607 | 俯视左手落点，随后降低机位看到两人抬头。 |
| S12 | 608–720 | 608 / 664 / 720 | 列车已经离站。红帽旅客回身，两人相视，松了一口气。 |

## 还原交付目录

将 LastTrain-Project.zip 与 LastTrain-S01.zip 至 LastTrain-S12.zip 解到同一父目录，合并 LastTrain/。所有压缩包的 SHA-256 见[分卷清单](lasttrain-volumes.txt)。完整包里共 720 张 16 位 RGB PNG，成片在 07_output/LastTrain.mp4。每项文件的字节数和校验值见[原始清单](lasttrain-manifest.json)。在原生工程的同级目录中保留 01_project 至 08_preview 的完整目录结构。

[镜头 CSV](lasttrain-cuts.csv) · [使用说明与脚本全文](lasttrain-scripts.md) · [工程检查摘录](lasttrain-tests.txt) · [权属与许可文件](lasttrain-rights.md)

## 分卷与校验

按第一列分别下载。核对 [SHA256SUMS.txt](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/SHA256SUMS.txt) 后解压。GitHub 自动生成的 Source code 保存仓库快照，逐帧原图位于此表的镜头包中。

| 文件 | 字节 | SHA-256 |
|---|---:|---|
| [LastTrain-Project.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-Project.zip) | 45,212,861 | `c3777093de9e8ae5c5955bf388a626e1efbace27bb56a5b0ce650fc367f38e51` |
| [LastTrain-S01.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S01.zip) | 200,331,067 | `05e0281444cae230f812ff6bf6b9cd10cce7c22703e004b4b071876cf167adb9` |
| [LastTrain-S02.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S02.zip) | 213,588,736 | `0509ba50774233da6c3991f9172b6f8101545c51bc46d41990fac6d2c31e993a` |
| [LastTrain-S03.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S03.zip) | 230,651,184 | `94a69248fdc92b7160badeacc57be5eb58bcad35750ca6e9b2c08fce8be17626` |
| [LastTrain-S04.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S04.zip) | 183,755,831 | `e0d05d53df13621bb0e01c36d6e88c76be8b93dfecb23430ef4bacbe4d5aea57` |
| [LastTrain-S05.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S05.zip) | 282,169,646 | `f8033ba6f83dfb4a049adb724f81b31b2f61e04e611c20ef4482ebb38587e933` |
| [LastTrain-S06.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S06.zip) | 205,642,046 | `29945fdb1eab343e2ccc453104f67dd6200bf0ff2d567b8ea23eebacf879ddc1` |
| [LastTrain-S07.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S07.zip) | 271,703,553 | `df127eef15afc901d93831e26d0bd5811ba6dc01ef4723147ef3a6ed6e1aacb2` |
| [LastTrain-S08.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S08.zip) | 219,582,134 | `a766366cce4bed6d89edf2baac30b285991a34619363b1f05635911c43ed1370` |
| [LastTrain-S09.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S09.zip) | 205,760,532 | `01d51ae03f8f936b704688a4adb20c8982f9c2fc90d514fea702271c8a537f22` |
| [LastTrain-S10.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S10.zip) | 272,745,248 | `174c35c6462e14932091d7033e57d596811915175728992b18df02510efc3aec` |
| [LastTrain-S11.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S11.zip) | 342,574,632 | `115a67a8277b386e87eb5fbdba0c8847b13e48c288e5842f46d32c11d6859650` |
| [LastTrain-S12.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S12.zip) | 493,789,392 | `9d7d089aa82caff2fe97bbed2126eac0fdc908532aad489c1c4505a913ed7ecf` |

合并后，在 `LastTrain` 目录内执行以下命令。第一条按总清单核对文件，第二条从原生工程读取场景。命令中的 `blender` 可改成本机程序路径。

```sh
python 08_preview/check_delivery.py
blender -b --factory-startup --disable-autoexec 01_project/LastTrain.blend --python-exit-code 1 --python 08_preview/inspect_scene.py
```

在独立目录中只解压了主包，核过 71 项文件，打开了 1 份原生工程。完整分卷包含 720 张 16 位 RGB PNG。使用随包脚本从原图重新编码，重建文件与主包母版逐字节相同。主包母版的 SHA-256 为 `385b97d456b9c012263a04ea4adfc63b7a8642ae8d2631f4ac911efb1971745a`。

## 复验摘录

```text
SHA256 verified 791 of 791
S01 1 48 checked
S02 49 97 checked
S03 98 150 checked
S04 151 195 checked
S05 196 260 checked
S06 261 306 checked
S07 307 369 checked
S08 370 418 checked
S09 419 466 checked
S10 467 529 checked
S11 530 607 checked
S12 608 720 checked
PASS 720 RGB16 frames / 24 fps / 30 seconds / 12 shots / 36 rerender pairs

PASS 720 frames / 12 cuts / 30 bones / 70 consecutive grip samples. Measurements in metres and degrees.
```

