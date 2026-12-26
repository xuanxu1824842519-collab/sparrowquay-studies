# 双灯渡 · Two Lanterns / Snow Passage

一款由同一指令驱动两盏灯的九关解谜游戏，也是一道由初始工程出发的 Godot 开发题。每一回合先读取上一帧的门闩状态，分别计算两盏灯的落点，再整体处理冲突与开锁。点亮所有必须的机关，让琥珀灯与青灯同时抵达各自的归位环。

- **运行**　Godot 4.5.1 标准版，GL Compatibility。完整工程从 reference/project.godot 打开。作答者只需 brief 与 starter。
- **操作**　方向键或 WASD 控制琥珀灯，青灯按当前轴镜像。F 切换镜像方向，Z 撤回，H 查看提示，R 重置，Enter 过关。也可使用场景下方的按钮。
- **检验**　独立的 Python 搜索器与 GDScript 检查器核对九张地图。最短解合计 122 步。初始工程不附带答案。
- **制作**　SparrowQuay，AI 辅助原创。游戏不联网，不要求插件，不包含外部美术或音频资产。Godot 引擎请独立安装，下载入口见 [Godot 官方存档](https://godotengine.org/download/archive/4.5.1-stable/)。

## 下载与核对

[下载全部源码及材料](./TwoLanterns.zip) · [在线浏览源码](./lanterns-source.md) · [委托需求](./LANTERNS-BRIEF.md) · [逐项评分](./lanterns-rubric.csv) · [实测日志](./lanterns-tests.txt) · [来源与授权](./LANTERNS-RIGHTS.md)

压缩包 SHA-256 为 `f49b956563123f3a2ca4890c8d196c84a2e86fe83dde7ed2e087d8c280edf73c`，包含 33 个文件。解压后从 TwoLanterns 目录运行。下表中的路径均为压缩包内路径。

![第六关运行画面](./lanterns.png)

## 第一次使用

从本目录运行。把下面的 godot 换成本机官方版可执行文件名或完整路径。Windows 建议使用控制台版，命令末尾的脚本路径相对各自项目根目录。

~~~text
godot --path reference
godot --path starter
~~~

第一条进入完整游戏，第二条进入可独立运行的地图查看器。两个工程各自有 project.godot，不要把上级目录当作项目打开。Godot 4.5.1 为实测版本，GL Compatibility，逻辑视口 1280 × 760。无需导出模板。退出游戏使用窗口关闭按钮。

## 出题与验收

|给谁|目录与入口|
|---|---|
|作答者|只发 brief/requirements.md 与整个 starter 目录。内含地图、输入、可运行骨架和未实现接口。|
|审题者|reference 为成品。安装说明及参数见 environment.md。完整复测命令在下方。|
|试玩者|acceptance/play.md 有输入序列和反例。acceptance/rubric.csv 按原始需求编号计 100 分。|
|审核者|evidence 有三张运行时截帧与原始检查日志。history/iterations.md 记录改版及反馈。rights/ORIGIN.md 列明来源、工具和使用范围。|

~~~text
godot --headless --path reference --script res://verify.gd
godot --headless --path reference --script res://playtest.gd
godot --headless --path reference --script res://crosscheck.gd
godot --headless --path reference --script res://pointer.gd
python acceptance/generate.py
python acceptance/oracle.py
python acceptance/integrity.py
~~~

前四条均可独立执行。verify 是规则、完赛及撤销回放测试，playtest 是真实主场景的键盘处理测试，crosscheck 使用独立位置样本，pointer 走视口输入命中。后三条需要 Python。默认不会覆盖地图、答案或测试记录。非零退出码代表检查未通过。清单不含自身和打开项目时引擎创建的本地缓存。
