# 《末班换乘》　30 秒　12 镜

> **2026-12-28 校验表更新**  已移除 PNG 元数据中的本地路径。像素与成片均保持不变。请弃用旧包，从原地址重新下载工程包和 12 个镜头包，用[新版 SHA256SUMS.txt](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/SHA256SUMS.txt) 核验，解压到新目录。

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
| [LastTrain-Project.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-Project.zip) | 45,208,882 | `0ba2fa322bd19a4d1b3221451feeb1489aff848843cbd61cde5ff7de32938edb` |
| [LastTrain-S01.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S01.zip) | 200,325,259 | `71711d331af118b3ac4f899e7bffed2af6090db51bfafd5ab0a54045a0783e41` |
| [LastTrain-S02.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S02.zip) | 213,582,807 | `394f03f1d831d03fdb406b7b31dc6950af0e5f31df226d5c9a9e94f2fa6fa728` |
| [LastTrain-S03.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S03.zip) | 230,644,771 | `587bdbafef15e6d39ec2352ef3ae3b7937ceeb51e049ebc0c7a7a27b788d3830` |
| [LastTrain-S04.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S04.zip) | 183,750,386 | `33ae26b046a6769a2a24b41b797a80c6b71a34b1a21ffd7d982d590f2e933a95` |
| [LastTrain-S05.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S05.zip) | 282,161,781 | `62d74d1537e51bb0244340052820983f93977e2abce4803d8446eafd6d3a0423` |
| [LastTrain-S06.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S06.zip) | 205,636,480 | `24f1298bab7f7c2417002e09264b38542a2f3751d6447933df1f06ce2e141f5f` |
| [LastTrain-S07.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S07.zip) | 271,695,930 | `bf38a8be520bb44e5d26d71d526383dcf72025da9beb9498a851043bcf352b8b` |
| [LastTrain-S08.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S08.zip) | 219,576,205 | `1093a539bcb6b7c93bcba8f82a8145fd046c422b65c05c6ddd7d3a30362b40d2` |
| [LastTrain-S09.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S09.zip) | 205,754,724 | `a12a36da8a69064ffcb5249901a00ccea7d700d1ea6740caf5f48edbce8e10a0` |
| [LastTrain-S10.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S10.zip) | 272,737,625 | `c462b6ad0f3dd7e8f279cfaa20afbe7f3ffcfb2d7f10e2ce34f134fb5fd1587e` |
| [LastTrain-S11.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S11.zip) | 342,565,194 | `8f0bc11881d460f2f4c31bd7a0e28b3c1c80ca4ca889c8538e5eff5ff5293f07` |
| [LastTrain-S12.zip](https://github.com/xuanxu1824842519-collab/sparrowquay-studies/releases/download/lasttrain-v1/LastTrain-S12.zip) | 493,775,719 | `4bd68ce066378411b7bf1c2b640d602e2cc71d35b9c24f0627516509bb1b3d24` |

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

