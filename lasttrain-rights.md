## rights/CONTRACT-SCHEDULE.md

```text
# 《末班换乘》交付附件

一件电影动画试做。01_project 中的单个原生 .blend 与可选生成程序，02_assets 与 03_cache 两份资源说明，04_render 内的 720 张分镜原帧，05_edit 的重建程序和说明，06_audio 的无声记录，07_output 的 30 秒成片，08_preview 的十二个逐镜视频、联系表、36 对复验画面、验证程序和原始记录，shotlist.csv 以及 rights 中的创作、工具与权利文件。按 manifest.json 逐项核对。本附件只记录交付内容，未替双方签署合同。
```

## rights/ORIGIN.md

```text
# 创作和授权

SparrowQuay 以 AI 辅助编程、三维造型、绑定、角色动画与渲染制作本件试作。七号站台末班车关门，值班员追赶试图赶车的旅客。复用本项目自制的造型函数、角色基础结构与两段关节解算方法，为本片独立制作两套制服造型、角色配色与表演、冲刺及双人扑倒、车厢、站台、几何字标、卷帘、飞票与分镜。客户提出题材及交付规格，未提供品牌、肖像或生产资料。无员工、外包或合作方提供素材，无外购模型、视频或音乐。

本单成交交付后，原创且依法有权许可的部分，允许客户按订单约定复制、展示、使用、改写、加工以及用于模型训练和评测。工具软件本身遵循各自许可。本件无需另署第三方素材作者。署名可使用 SparrowQuay。不作纯人工创作声明，不代任何人签字。

交付范围按 manifest.json 的 files 数组核查。逐项载明相对路径、字节数及 SHA-256。附件外的分卷校验表另交。成片实长 30 秒，按题面的 25 元每秒计 750 元，平台固定报价 104 美元，按客户看片答复验收。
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
