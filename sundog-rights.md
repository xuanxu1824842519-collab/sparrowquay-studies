## rights/CONTRACT-SCHEDULE.md

```text
# 交付附件范围

作品为《越过九号闸》单件试做，单位为一套。01_project 的 .blend 和生成脚本为模型、绑定、动作、镜头和灯光的可编辑成果。02_assets 与 03_cache 说明原生资源与依赖。04_render 包括 720 张源帧。05_edit 提供重组方案。06_audio 记录无声状态。07_output 为 30 秒影片。08_preview 及 shotlist.csv 是看片、复现和验收资料。rights 中列出权利边界及工具。附件对应关系以 manifest.json 中每个文件的散列与路径为准。本附件用于核对文件，没有代替双方签署合同。
```

## rights/ORIGIN.md

```text
# 创作与授权范围

SparrowQuay 以 AI 辅助编程原创制作本件动画。指定题材为少年遥控无人机躲避废厂中的巡逻机器人。造型、空间、机械、着色、动作、分镜、程序和测试均由本项目制作。先测试过闸与穿环的净空，再调整操纵动作、厂房材质和跟随机位，重开异目录副本复验。客户只给题材和规格，无客户生产数据、实拍、雇员、外包、合作方或外购资产。没有第三方人物、影视片段、音频、商标或模型参与。

在订单成交交付后，对本次原创且有权授予的内容，允许客户按订单约定复制、展示、使用、改写、加工、训练与评测。对第三方软件本身不作转授权。不要求对原创部分另行注明第三方素材作者。来源标识 SparrowQuay。权利限于可实际授予的范围，未作纯人工创作声明，未替他人签字。

附件范围按 manifest.json 的 files 数组确定，逐项载明相对路径、字节数和 SHA-256。分卷外置散列索引另行核对。单件试做，成片时长 30 秒，每秒 25 元，按指定口径共 750 元。以客户看样答复为验收依据。
```

## rights/THIRD_PARTY.csv

```csv
group,redistributed_asset_count,license_evidence,credit
models_images_hdris,0,none_required,none
font_files,0,none_required,none
audio_video_stock,0,none_required,none
third_party_source_plugins,0,none_required,none
```

## rights/TOOLS.md

```text
# 工具与权利边界

本包不分发第三方工具或字体。三维与动画使用 Blender 5.0.0 和 Cycles。成片编码使用 FFmpeg 及 libx264。联系表和图像比较使用 Python、Pillow、NumPy 和本机界面字体生成扁平说明图。原始媒体没有引用外部素材。无采购凭证或素材许可需要另行附入。

- https://www.blender.org/about/license/
- https://ffmpeg.org/legal.html
- https://www.python.org/psf/license/
- https://github.com/python-pillow/Pillow/blob/main/LICENSE
- https://numpy.org/doc/stable/license.html
- https://learn.microsoft.com/typography/fonts/font-faq
```
