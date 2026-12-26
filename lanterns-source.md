# 双灯渡 · 在线查阅版

所有文本文件按工程内相对路径排列。下载完整目录请用 [TwoLanterns.zip](./TwoLanterns.zip)，本页供直接检视源码与验收材料。三个 PNG 截帧位于压缩包的 evidence 目录。

## acceptance/generate.py


````python
from collections import deque
from pathlib import Path
import json,random
rng=random.Random(1913)
W=9;H=7
directions={"L":(-1,0),"R":(1,0),"U":(0,-1),"D":(0,1),"F":(0,0)}
def solve(grid):
 flat=''.join(grid);g=(flat.index('X'),flat.index('Y'),0,0)
 required=int('a'in flat)+2*int('b'in flat)
 def landing(idx,dx,dy,keys):
  j=idx+dx+W*dy;c=flat[j]
  if c=='#' or c=='r'and not keys&1 or c=='c'and not keys&2:return idx
  return j
 seen={g};todo=deque([(g,'')])
 while todo:
  state,seq=todo.popleft()
  a,b,o,k=state
  if flat[a]=='A' and flat[b]=='B' and k==required:return seq,len(seen)
  for cmd,(dx,dy) in directions.items():
   na=landing(a,dx,dy,k);nb=landing(b,-dx if not o else dx,dy if not o else -dy,k)
   if na==nb or (na==b and nb==a):continue
   new=(na,nb,o^(cmd=='F'),k|(flat[na]=='a')|((flat[nb]=='b')<<1))
   if new in seen:continue
   seen.add(new);todo.append((new,seq+cmd))
 return None,0
levels=[];solutions=[]
def add(title,lines):
 path,count=solve(lines);assert path
 levels.append(dict(title=title,tiles=lines,par=len(path)))
 solutions.append(dict(inputs=path,states=count))
 print(title,path,count)
add('Still water',["#########","#..A.B..#","#.......#","#...#...#","#.......#","#X.....Y#","#########"])
add('Change the wind',["#########","#..A...Y#","#.......#","#...#...#","#.......#","#X...B..#","#########"])
for i,name in enumerate(['Two shores','Amber locks','Drawbridge','Still embers','The north pass','Fire and frost','Home by moonlight']):
 lo=[7,9,11,14,17,20,24][i]
 for trial in range(500):
  chars='XYAB'+(''if i==0 else ('ar'if i<3 else 'arbc'))
  cells=['#']*(W*H);interior=[x+y*W for x in range(1,W-1)for y in range(1,H-1)]
  rng.shuffle(interior)
  for j in interior[4+i:]:cells[j]='.'
  for ch,j in zip(chars,interior[4+i:]):cells[j]=ch
  lines=[''.join(cells[j*W:j*W+W])for j in range(H)]
  path,count=solve(lines)
  if path and lo<=len(path)<=lo+4 and 'F'in path and (i<4 or path.count('F')>=2):
   add(name,lines);break
 else:raise ValueError(name)
# Recreate the boards in memory. The default invocation does not overwrite the package.
d=Path(__file__).resolve().parent.parent/'reference'
for n,v in [('maps',levels),('paths',solutions)]: assert v==json.loads((d/(n+'.json')).read_text(encoding='utf8')), n
print("PASS maps and paths reproduce for seed 1913")
````

## acceptance/integrity.py


````python
"""Check only the portable content sealed in the shipped manifest."""
from pathlib import Path
import hashlib,csv
root=Path(__file__).resolve().parent.parent
rows=(root/'SHA256SUMS.txt').read_text(encoding='utf8').splitlines()
seen=set()
for row in rows:
    expected,name=row.split('  ',1)
    f=(root/name).resolve()
    if f.parent==root.parent or root not in f.parents or name in seen or not f.is_file():
        raise SystemExit('Bad manifest entry '+name)
    if hashlib.sha256(f.read_bytes()).hexdigest()!=expected:
        raise SystemExit('Hash mismatch '+name)
    seen.add(name)
with (root/'acceptance/rubric.csv').open(encoding='utf-8-sig') as fh:
    grades=list(csv.reader(fh))[1:]
assert len(grades)==13 and all(len(r)==6 for r in grades)
assert sum(int(r[4]) for r in grades)==100
assert {r[0]for r in grades}=={'R%02d'%i for i in range(1,10)}
print('PASS hashes=%d requirements=9 rubric=100'%len(seen))
````

## acceptance/oracle.py


````python
"""Compute exact distances with an independent reverse graph, never consulting GDScript or play traces."""
from pathlib import Path
import sys, json, collections, hashlib
root=Path(__file__).resolve().parent.parent
maps=json.loads((root/'starter/maps.json').read_text(encoding='utf8'))
assert (root/'reference/maps.json').read_bytes()==(root/'starter/maps.json').read_bytes()
routes=json.loads((root/'reference/paths.json').read_text(encoding='utf8'))
assert len(routes)==len(maps)==9
actions="LURDF"
def solve(board,route):
    cells=''.join(board['tiles'])
    assert len(board['tiles'])==7 and all(len(row)==9 for row in board['tiles'])
    assert all(c=='#' for i,c in enumerate(cells) if i<9 or i>=54 or i%9 in (0,8))
    assert set(cells)<=set('#.XYABabrc') and all(cells.count(c)==1 for c in 'XYAB')
    assert all(cells.count(s)==cells.count(t)<=1 for s,t in ('ar','bc'))
    required=('a' in cells)+2*('b' in cells)
    start=(cells.index('X'),cells.index('Y'),0,0)
    def dest(p,v,flags):
        d={'U':-9,'D':9,'L':-1,'R':1}[v]
        t=cells[p+d]
        return p if t=='#' or (t in 'rc' and not flags&{'r':1,'c':2}[t]) else p+d
    def step(v,k):
        x,y,a,b=v
        if k=='F':return (x,y,a^1,b)
        u=dest(x,k,b)
        w=dest(y,({'L':'R','R':'L'},{'U':'D','D':'U'})[a].get(k,k),b)
        if u==w or (u,w)==(y,x):return v
        return u,w,a,b | int(cells[u]=='a') | (int(cells[w]=='b')*2)
    def win(v):return cells[v[0]]=='A' and cells[v[1]]=='B' and v[3]==required
    prev=collections.defaultdict(list)
    seen={start}; todo=collections.deque([start]);goals=[]
    while todo:
        v=todo.popleft()
        if win(v):
            goals.append(v)
            continue
        for k in actions:
            w=step(v,k)
            prev[w].append(v)
            if w not in seen:todo.append(w);seen.add(w)
    # Distances are measured BACKWARDS from every possible victory; irrecoverable states have no entry.
    dist={v:0 for v in goals};todo.extend(goals)
    while todo:
        v=todo.popleft()
        for u in prev[v]:
            if u not in dist:dist[u]=dist[v]+1;todo.append(u)
    s=start
    for k in route:
        t=step(s,k)
        assert dist[t]+1==dist[s]
        s=t
    assert win(s) and dist[start]==len(route)==board['par']
    viable=sorted((d,v) for v,d in dist.items() if d>0)
    dead=sorted(seen-set(dist))
    picks=[viable[(len(viable)-1)*i//4][1] for i in range(5)]
    if dead:picks.append(dead[len(dead)//2])
    if goals:picks.append(sorted(goals)[0])
    tests=[dict(state=list(v),moves={k:list(step(v,k)) for k in actions},distance=dist.get(v,-1)) for v in picks]
    return tests,len(seen),len(dead),dist[start]
samples=[];total=0;traps=0
for i,(board,route) in enumerate(zip(maps,routes),1):
    t,n,d,par=solve(board,route['inputs'])
    samples.append(t);total+=n;traps+=d
    print('BOARD %d reachable=%d no_path=%d par=%d probes=%d'%(i,n,d,par,len(t)))
data=json.dumps(samples,ensure_ascii=True,separators=(',',':'))+'\n'
f=root/'reference/fixtures.json'
if '--write' in sys.argv and not f.exists():f.write_bytes(data.encode('utf8'))
assert f.read_text(encoding='utf8')==data, 'Fixture mismatch'
print('PASS reachable=%d no_path=%d probes=%d'%(total,traps,sum(map(len,samples))))
print('fixtures SHA256',hashlib.sha256(data.encode()).hexdigest())
````

## acceptance/play.md


````markdown
# Agent 试玩与评分

## 准备

用 Godot 4.5.1 打开 reference/project.godot 并运行，或者从题包根目录执行 godot --path reference。以下字母路线是输入记录。L、R、U、D 必须转换成左、右、上、下方向键，F 是键盘 F。游戏中按键 R 代表当前关重置。方向键每次按下再松开算一条指令。每次记下关号、指令串、实际步数与机关变化，意外行为附触发动作及重现次数。

## 试玩路线

1. 第一关先按下，两盏灯被墙挡住，仍显示 0 步。单击 H，确认显示建议和还需 6 步，位置不动。点击 F，界面从左右镜像变成上下镜像，计 1 步。Z 复原。输入 RRUUUU，两灯同时归位，出现 6 步纪录。按方向键不能改变结果。按 Z 退到 5 步，向上再过关。Enter 进到第二关。
2. 第二关先输入 RR，再按上。确认此时下方灯能上移、上方灯可被墙挡住，按 Z 回到 2 步。按 F 再按上四次，第二关 7 步完成。观察两灯在竖直方向上的反向响应。第三关路线见 reference/paths.json。
3. 第四关走 LULULFRRDD。留意琥珀灯激活自己的菱形机关后，橙色栏杆退到两边。用 Z 退回激活前，门必须恢复。重走后再次验证。第四关的初始数据与开门状态须来自本关。
4. 第六关先走 DRDLL，再按 H。应显示剩余 9 步，青色门已打开，橙色门保持关闭。提示不增加步数。按 R 重置，两个入口应重新关闭。依次完成第六至第八关，每关至少试一次提示与撤销。
5. 第九关输入 ULLFRRURULLDDLLLDLDFDRDR。确认两个机关都开、步数 24。按 Z 一次退出胜利，再恢复最后一条向右操作。点击过关按钮回到首关，最佳记录保留在本次会话。不能把通关后循环到第一关算成第十关。
6. 至少从一处不在记录路线上的状态按 H。每次照提示走一步再按 H，最少剩余步数应逐次减 1，直至通关。并列最优的第一步可以不同。具体异常请记录坐标、机关位、反射轴、触发操作和最短复现步骤。

## 评分规则

见 rubric.csv。每行满足全部列示条件给该项分值，否则该行 0 分并注明失败证据。先看硬性条件，再算总分。工程不能独立运行、任意一张必需地图不可通过正常输入解出、通过硬编码回放或篡改终局伪造通关，均直接判未通过。建议通过线为 85/100。资产授权不完整时暂停接收，补齐后再评。解法与像素风格不必和参考版一致。

交叉检查可使用 reference/verify.gd 的状态用例、reference/fixtures.json 的非初态及 acceptance/oracle.py。自动脚本默认测试随包的参考实现；评测独立实现时请使用其适配接口和同样的公开行为条件。不要以文件名、内部函数名或最优解字母顺序作为正确性的唯一依据。
````

## acceptance/rubric.csv


````text
需求,评分项,初态与操作,可核验通过条件,分值,证据入口
R01,工程及地图,分别启动两工程并由第一关进入第九关,无缺失依赖且起点和轴及机关位按图重置,3,starter 项目与 reference/playtest.gd
R02,反射方向,在空地分别向上下左右移动再按 F 复测,琥珀顺向且青灯只反转指定轴的分量,12,reference/crosscheck.gd 与试玩2
R02,计步和翻轴,开局翻轴并撤回，持续按方向键,翻轴只变轴且只记一步，长按不生成多步,8,reference/playtest.gd 与试玩1
R03,双目标碰撞,一灯受阻及相邻对穿和隔一格相向,单独受阻可动另一方，同格及交换整步拒绝，无效步不入栈,10,reference/verify.gd
R04,同帧开闸,在同一回合踩机关并尝试穿门，再测试错色,按旧闸判定且只由对应灯激活，走开后保持,10,reference/crosscheck.gd 与试玩3
R05,撤销,按有效路线逐步撤销再执行，另在胜利后按 Z,恢复两个位置及轴与门和计数，胜利可退回,10,reference/verify.gd 与 reference/pointer.gd
R05,重置,第六关 DRDLL 后按 H 再按 R,双门关闭，提示与历史清空，关号不变,5,reference/playtest.gd 与试玩4
R06,终局条件,对齐目标后分别测试缺一机关及全机关,仅双灯到位且全开时结关，胜后移动和翻轴不能继续计步,7,reference/crosscheck.gd 与 reference/verify.gd
R06,整轮进度,九关输入正常序列并逐关确认,每关留会话最佳且最后返回第一关，不可未过关跳关,8,reference/playtest.gd 与试玩5
R07,任意状态提示,在54组抽样状态运行求解和执行返回路径,状态不变，最短距离匹配独立反向图，正常执行达到终点,11,acceptance/oracle.py 与 reference/crosscheck.gd
R07,失败与提示失效,构造两盏灯都被隔墙锁死的图并在普通图翻轴,无解可退出且原提示在状态改变后消失,4,reference/crosscheck.gd 与 reference/playtest.gd
R08,视觉与操作,分别用键和屏幕按钮完成首关，检查第六关,颜色和形状可辨，步数目标轴和门可读，按钮与按键效果一致,7,reference/pointer.gd 与试玩1和4
R09,可达性及来源,核对地图和路线，读取环境和来源文件,九个最短步数与给定一致，依赖齐全，权利范围清楚，均可复跑,5,acceptance/generate.py 和 acceptance/oracle.py 及 rights/ORIGIN.md
````

## brief/requirements.md


````markdown
# 双灯渡 · 原始开发需求

## 使用场景与交付目标

请用 Godot 制作一个能在离线展台连续游玩的双角色解谜游戏。玩家带两盏灯穿过雪夜庭院，每次只发一条共同指令。初看像两边对称的运动，之后需要利用墙壁、门和镜像方向，让灯暂时错开，再同时抵达终点。一次完整体验含九个逐渐变难的庭院。初次玩家可借提示通关，熟练玩家可追求最少步数。最终界面必须能看清眼下控制方式、进度和反馈，不要求特定艺术风格。

交付可直接运行的 Godot 工程、源码及素材、运行与测试说明、逐条验收依据和来源授权清单。无网络依赖。只发给作答者本目录和 starter。设计稿、输入、运行时生成数据均由出题方为本题制作。

## 输入

每关有标题 title、最短步数参考值 par 和七行九列的 tiles。最外层为不可穿越的墙，实际活动范围为七列五行。坐标从外墙左上角零基开始，从左到右、从上到下，扁平编号为 9 × 行 + 列。状态用四个整数描述，依次是琥珀灯位置、青灯位置、反射轴编号、机关位集。

|地图符号|意义|
|---|---|
|# 与 .|不可穿越的墙与可走地面|
|X 与 Y|琥珀灯 Sun 和青灯 Mist 的起点，离开后作为地面|
|A 与 B|Sun 和 Mist 各自的终点，另一盏灯也可以经过|
|a 与 b|只允许 Sun 或 Mist 分别激活的机关，可被两盏灯踩过|
|r 与 c|受 a 或 b 控制的门，开启前阻挡所有灯，开启后作为地面|

## 行为合同

**R01　启动与地图。** 从第一关进入。每次载入时从地图读取两起点，反射轴和机关位集均为 0，步数为 0。全部九张图按给定顺序可玩。不要依赖安装目录、用户自备插件或远程字体。

**R02　同步移动。** 用方向键或 WASD 发出离散指令。琥珀灯跟随按键。轴为 0 时青灯颠倒左右而上下同向，轴为 1 时颠倒上下而左右同向。禁止按键长按自动重复。F 只翻转轴，计一个有效动作。动画可以平滑，但前后两次指令都必须生效。

**R03　墙壁与冲突。** 两盏灯分别尝试移动一格。遇墙或仍关闭的门，该灯独立原地停留。如果两候选落点相同，或者两灯面对面交换原位置，整步作废。可以跟进对方已经离开的格子。两灯均被挡及其他无变化输入都不能增加历史或计步。

**R04　机关与门。** 两盏灯先用回合开始时的同一组门状态计算落点，只有合法落点确定后再同时激活机关。Sun 踩 a 将最低位置 1，Mist 踩 b 将第二位置 1。错色不触发；走开后不自动关门。同一步不能借新开门穿过。地图中没有的机关不必激活。

**R05　撤销与重试。** Z 撤销最近一次有效动作，包括翻轴、开门及完成关卡的一步。恢复两位置、轴、机关、步数和过关状态。初始时撤销无效果。R 只重置当前关，清除本关动作历史和提示。撤销后可以走另一条路线。已有最佳值在本次会话中保留。

**R06　判胜与进度。** Sun 在 A、Mist 在 B 且所有存在的机关均激活时才完成。不能因仅一灯到位或先后经过各目标而完成。完成后冻结普通移动和翻轴，仍可撤销或重置。Enter 进入下一关，未过关时不得跳关。第九关完成后可回到第一关。每关保留会话内最低有效步数。

**R07　最短提示。** H 要从当前真实状态计算最短剩余操作数及一个具有最优后继的建议操作，翻轴和走一步的成本相同。不能移动角色、改历史、开门或替玩家执行。允许并列最优。非开局状态、已完成状态和额外构造的无解地图都要正确处理。无解时明确提示回退，不可死循环。不允许将开局路线表当成求解器。

**R08　视觉与输入。** 显示两灯、目标、墙、机关、门、反射方向、当前关、步数、参考最少步数、有效提示和过关反馈。两盏灯除颜色外还要有形状区分。状态变化要使过期提示失效。除键盘外设置可点击的移动、翻轴、提示、撤销、重试与过关入口。默认视口 1280 × 760，缩放时保持比例。

**R09　通关与复现。** 九关均有解，最少有效步数依次为 6、7、8、10、12、14、17、24、24。每关把按键送入与游戏共用的规则路径，不得直接设置胜利。保存可重放轨迹并实际校验。交付运行环境、操作说明、验收程序和清单，列出所有资源的来源以及是否允许改写、模型训练和评测。

## 接口约定

起点工程提供 RefCounted 的规则模块。load_map(item) 读取一关。result(before, action) 只给出移动或翻轴后的几何状态，不改输入。complete(state) 判胜。command(action) 是提交操作的入口，处理锁定、撤销、重置和历史。solve() 返回 found、moves 和 expanded。moves 使用 U、R、D、L、F；R 在这串字母中表示向右，重置的内部标识是 RESET。动作字符仅作数据交换，玩家用方向键或 WASD。

验收时会检查新布局或非初始状态。反向运动、整步冲突、开门时序、最短提示、反复撤销和连续换关必须遵守同一套状态定义。开发者可替换表现层，保持外部输入和测试语义即可。
````

## environment.md


````markdown
# 环境与复跑

实测 Windows 11 23H2，系统构建 22631，Godot 4.5.1.stable.official.f62fdbde1 标准版，Windows x86_64。渲染为 Compatibility / OpenGL 3.3，实测显卡 NVIDIA GeForce RTX 5060 Ti。独立图算法和文件校核使用 CPython 3.13.14，不安装 pip 包，不需要管理员权限。GDScript 游戏运行只依赖引擎。建议复现地图生成时使用相同的 Python 版本。

1. 从 Godot 官方存档下载标准版。Windows 控制台程序名为 Godot_v4.5.1-stable_win64_console.exe。将其所在目录加入当前进程的命令搜索路径，或改用本机绝对路径。不要将本包放进引擎安装目录。
2. 解压后进入 TwoLanterns。先运行 python acceptance/integrity.py 校验归档文件，再按 README 的命令操作。使用图形界面时，分别导入 starter 和 reference 两个项目再按 F5。启动时若出现权限问题，请改用普通可写目录。不要从压缩包浏览窗口直接运行。
3. 终端检查中以 --headless 启动时没有画面。--quit-after 6 是验证能启动并迭代六帧的快速检查参数，游玩时需移除。检查输出见 evidence/verification.txt。每条命令有自己的退出码，并检查引擎错误信息。
4. 首关路线为右、右、上、上、上、上。第六关记录为下、右、下、左、左、H。第九关记录为最后一步完成时的场景。要重新生成视觉材料，可在副本中运行下面命令。它会覆盖副本里的三个 PNG，需使用有图形驱动的环境。GPU 差异可能导致像素差异，原包校验值不适用于复渲副本。

~~~text
godot --path reference --fixed-fps 30 --disable-vsync --rendering-driver opengl3 --resolution 1280x760 --script res://capture.gd
~~~

测试中每个场景独立建立。程序不读取账号、绝对本机路径或第三方服务。成绩只在本次会话中存在。
````

## evidence/verification.txt


````text
$ Godot_v4.5.1-stable_win64_console.exe --version
4.5.1.stable.official.f62fdbde1
[exit 0]

$ python --version
Python 3.13.14
[exit 0]

$ Godot_v4.5.1-stable_win64_console.exe --headless --path starter --quit-after 6
Godot Engine v4.5.1.stable.official.f62fdbde1 - https://godotengine.org
[exit 0]

$ Godot_v4.5.1-stable_win64_console.exe --headless --path reference --quit-after 6
Godot Engine v4.5.1.stable.official.f62fdbde1 - https://godotengine.org
[exit 0]

$ Godot_v4.5.1-stable_win64_console.exe --headless --path reference --script res://verify.gd
Godot Engine v4.5.1.stable.official.f62fdbde1 - https://godotengine.org

MAP 1 PAR 6 EXPANDED 171 PLAY RRUUUU WIN true
MAP 2 PAR 7 EXPANDED 569 PLAY RRFUUUU WIN true
MAP 3 PAR 8 EXPANDED 848 PLAY LLLULFLU WIN true
MAP 4 PAR 10 EXPANDED 1766 PLAY LULULFRRDD WIN true
MAP 5 PAR 12 EXPANDED 1399 PLAY LDDLLLULLFUR WIN true
MAP 6 PAR 14 EXPANDED 3809 PLAY DRDLLDLFLLFDRR WIN true
MAP 7 PAR 17 EXPANDED 3586 PLAY URRUURUFLLDRUUUFR WIN true
MAP 8 PAR 24 EXPANDED 3165 PLAY DDFLLLURFUULUDRDRDDFRRRR WIN true
MAP 9 PAR 24 EXPANDED 4094 PLAY ULLFRRURULLDDLLLDLDFDRDR WIN true
VERDICT  maps=9 moves=122 checks=552 failed=0
[exit 0]

$ Godot_v4.5.1-stable_win64_console.exe --headless --path reference --script res://playtest.gd
Godot Engine v4.5.1.stable.official.f62fdbde1 - https://godotengine.org

UI  boards=9 checks=55 failed=0
[exit 0]

$ Godot_v4.5.1-stable_win64_console.exe --headless --path reference --script res://crosscheck.gd
Godot Engine v4.5.1.stable.official.f62fdbde1 - https://godotengine.org

CROSS  probes=54 checks=538 failed=0
[exit 0]

$ Godot_v4.5.1-stable_win64_console.exe --headless --path reference --script res://pointer.gd
Godot Engine v4.5.1.stable.official.f62fdbde1 - https://godotengine.org

POINTER checks=9 failed=0
[exit 0]

$ python acceptance/generate.py
Still water RRUUUU 313
Change the wind RRFUUUU 888
Two shores LLLULFLU 904
Amber locks LULULFRRDD 2608
Drawbridge LDDLLLULLFUR 1872
Still embers DRDLLDLFLLFDRR 3996
The north pass URRUURUFLLDRUUUFR 4031
Fire and frost DDFLLLURFUULUDRDRDDFRRRR 3360
Home by moonlight ULLFRRURULLDDLLLDLDFDRDR 4213
PASS maps and paths reproduce for seed 1913
[exit 0]

$ python acceptance/oracle.py
BOARD 1 reachable=2244 no_path=0 par=6 probes=6
BOARD 2 reachable=2244 no_path=0 par=7 probes=6
BOARD 3 reachable=1860 no_path=0 par=8 probes=6
BOARD 4 reachable=3308 no_path=0 par=10 probes=6
BOARD 5 reachable=3082 no_path=0 par=12 probes=6
BOARD 6 reachable=5318 no_path=0 par=14 probes=6
BOARD 7 reachable=4820 no_path=0 par=17 probes=6
BOARD 8 reachable=4156 no_path=0 par=24 probes=6
BOARD 9 reachable=4242 no_path=0 par=24 probes=6
PASS reachable=31274 no_path=0 probes=54
fixtures SHA256 21b35fd7a988408bafcfdbbd11ee1fd6cb4d8da1b98c8ea5f0e008fbbedad77e
[exit 0]
````

## history/iterations.md


````markdown
# 开发轨迹与实测反馈

制作方式为 AI 辅助设计、编程、执行检查、查看截图与修订。以下按实际工作阶段归纳。没有真人访谈、虚构模型测试或外部客户数据。

1. 初始玩法采用一组输入驱动两个角色。第一关让两灯左右迎向中间后一起上行，第二关把两盏灯放在上下不同的边界，迫使玩家理解切换轴。把翻轴计入总步数，消除免费翻轴导致的计分歧义。
2. 先在 Python 生成地图并筛查可达性。保留前两张教学图，后七张从固定种子 1913 生成的候选中按最短步区间、翻轴次数及机关数挑取。脚本保留筛选过程，最终两关实际均为 24 步。关卡后段的难度来自位置与开门次序，并未强行要求末关步数更大。
3. 在 GDScript 中拆出独立规则对象。每一步新增快照，先读取旧门闩，统一确认冲突后才写新门闩。用同一套规则对象执行正常输入和自动测试。对 122 个有效动作逐步撤销与重走，不以成功的终局截图代替过程核对。
4. 搭建雪夜庭院与两个独立的色形标记。首轮图形核对中，墙与关闭的门主要依赖色块，机关的归属在小尺寸下容易混淆。追加琥珀圆徽与青色菱徽、开关后的门柱和檐下轮廓，补上九关进度标记。第六关在 DRDLL 后保留一个展开青门、一个关闭橙门，供交互核查。
5. 输入测试有两层。场景检查把模拟按键送入真实主场景的输入处理函数，窗口检查将鼠标事件送入视口，经过按钮命中判定。复查胜利画面时发现底栏仍标示已禁用的翻轴，改成重置，并为此加了一条指针检查。触屏与系统模拟鼠标可能重复触发，已加入短时过滤。没有在实体触屏设备上测试。
6. 为防止只验证已知最优路线，对九张图遍历从起点可达到的 31,274 个状态，再从所有合法终点反向搜索。给定地图中每一可达状态都有通关路径。对每关挑五个不同距离位置和一个终局，共 54 个状态，独立核对五种后继与最短剩余步数。另造一个完全隔离的棋盘，确认无解时只展开两个轴状态后停止。

自动化覆盖规则、求解器、场景按键和鼠标。视觉复核来自运行时输出图像。模型能力分档交由评测方独立验证。
````

## README.md


````markdown
# 双灯渡 · Two Lanterns / Snow Passage

一款由同一指令驱动两盏灯的九关解谜游戏，也是一道由初始工程出发的 Godot 开发题。每一回合先读取上一帧的门闩状态，分别计算两盏灯的落点，再整体处理冲突与开锁。点亮所有必须的机关，让琥珀灯与青灯同时抵达各自的归位环。

- **运行**　Godot 4.5.1 标准版，GL Compatibility。完整工程从 reference/project.godot 打开。作答者只需 brief 与 starter。
- **操作**　方向键或 WASD 控制琥珀灯，青灯按当前轴镜像。F 切换镜像方向，Z 撤回，H 查看提示，R 重置，Enter 过关。也可使用场景下方的按钮。
- **检验**　独立的 Python 搜索器与 GDScript 检查器核对九张地图。最短解合计 122 步。初始工程不附带答案。
- **制作**　SparrowQuay，AI 辅助原创。游戏不联网，不要求插件，不包含外部美术或音频资产。Godot 引擎请独立安装，下载入口见 [Godot 官方存档](https://godotengine.org/download/archive/4.5.1-stable/)。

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

## 运行时画面

![初始庭院](evidence/frame-1.png)

![第六关的双门与提示](evidence/frame-6.png)

![最后一关完成](evidence/frame-9.png)
````

## reference/capture.gd


````gdscript
extends SceneTree
var screen
func _initialize():
    run.call_deferred()

func run():
    screen=load("res://pond.tscn").instantiate()
    root.add_child(screen)
    var ids=[0,5,8]
    for i in ids:
        screen.start(i)
        if i==5:
            for k in "DRDLL":
                screen.action(k)
            screen.action("H")
        if i==8:
            for k in "ULLFRRURULLDDLLLDLDFDRDR":
                screen.action(k)
        for q in range(10):
            await process_frame
        await RenderingServer.frame_post_draw
        var im=root.get_texture().get_image()
        var result=im.save_png(ProjectSettings.globalize_path("res://../evidence/frame-"+str(i+1)+".png"))
        print("SAVED ",i+1," ",im.get_size()," ",result)
    quit(0)
````

## reference/crosscheck.gd


````gdscript
extends SceneTree

const Rules=preload("res://rules.gd")
var checks:=0
var fails:=0
var cases:=0

func check(ok:bool,title:String):
    checks+=1
    if not ok:
        fails+=1
        printerr("FAIL ",title)

func ints(a:Array) -> Array:
    return [int(a[0]),int(a[1]),int(a[2]),int(a[3])]

func _initialize():
    var maps=JSON.parse_string(FileAccess.get_file_as_string("res://maps.json"))
    var tests=JSON.parse_string(FileAccess.get_file_as_string("res://fixtures.json"))
    var g=Rules.new()
    for i in range(maps.size()):
        for row in tests[i]:
            cases+=1
            g.load_map(maps[i])
            var start=ints(row.state)
            g.state=start.duplicate()
            g.win=g.complete(g.state)
            var label="map "+str(i+1)+" case "+str(cases)
            for a in "LURDF":
                check(g.result(g.state,a)==ints(row.moves[a]),label+" successor "+a)
            var oracle=g.solve()
            check(g.state==start and g.history.is_empty(),label+" pure solver")
            check(oracle.found==(row.distance>=0),label+" solvability")
            if oracle.found:
                check(oracle.moves.length()==int(row.distance),label+" shortest path")
                var accepted=true
                for a in oracle.moves:
                    if not g.command(a):
                        accepted=false
                check(accepted and g.win,label+" legal completion")
            if g.win and not g.history.is_empty():
                check(g.command("Z") and not g.win,label+" undo end")
    g.layout="#########"+"#Xar.cBY#"+"#b......#"+"#..A....#"+"#.......#"+"#.......#"+"#########"
    g.required=3
    check(g.result([20,12,0,3],"R")==[21,11,0,3],"do not lose either seal")
    check(g.result([20,10,1,0],"R")==[21,11,1,0],"jade on amber does not unlock")
    check(g.result([20,25,1,0],"L")==[19,24,1,0],"amber on jade does not unlock")
    check(g.result([10,13,0,0],"R")==[11,13,0,1],"cannot enter opening gate in same tick")
    check(g.result([11,13,0,1],"R")==[11,13,0,1],"conflict in newly open gate")
    check(not g.complete([30,15,0,1]) and g.complete([30,15,0,3]),"both endpoints require all seals")
    g.layout="#########"+"#X#A#B#Y#"+"#########"+"#########"+"#########"+"#########"+"#########"
    g.required=0
    g.reset()
    var answer=g.solve()
    check(not answer.found and answer.moves=="" and answer.expanded==2,"impossible artificial fixture")
    print("CROSS  probes=",cases," checks=",checks," failed=",fails)
    quit(1 if fails else 0)
````

## reference/fixtures.json


````json
[[{"state":[11,13,1,0],"moves":{"L":[10,12,1,0],"U":[11,22,1,0],"R":[12,14,1,0],"D":[20,13,1,0],"F":[11,13,0,0]},"distance":1},{"state":[14,43,0,0],"moves":{"L":[13,43,0,0],"U":[14,34,0,0],"R":[15,42,0,0],"D":[23,52,0,0],"F":[14,43,1,0]},"distance":6},{"state":[24,38,1,0],"moves":{"L":[23,37,1,0],"U":[15,47,1,0],"R":[25,39,1,0],"D":[33,29,1,0],"F":[24,38,0,0]},"distance":7},{"state":[37,19,1,0],"moves":{"L":[37,19,1,0],"U":[37,19,1,0],"R":[38,20,1,0],"D":[46,10,1,0],"F":[37,19,0,0]},"distance":8},{"state":[52,51,0,0],"moves":{"L":[52,51,0,0],"U":[43,42,0,0],"R":[52,50,0,0],"D":[52,51,0,0],"F":[52,51,1,0]},"distance":12},{"state":[12,14,0,0],"moves":{"L":[11,15,0,0],"U":[12,14,0,0],"R":[12,14,0,0],"D":[21,23,0,0],"F":[12,14,1,0]},"distance":0}],[{"state":[11,49,1,0],"moves":{"L":[10,48,1,0],"U":[11,49,1,0],"R":[12,50,1,0],"D":[20,40,1,0],"F":[11,49,0,0]},"distance":1},{"state":[11,30,1,0],"moves":{"L":[10,29,1,0],"U":[11,39,1,0],"R":[12,30,1,0],"D":[20,21,1,0],"F":[11,30,0,0]},"distance":6},{"state":[23,12,1,0],"moves":{"L":[22,11,1,0],"U":[14,21,1,0],"R":[24,13,1,0],"D":[32,12,1,0],"F":[23,12,0,0]},"distance":7},{"state":[34,51,1,0],"moves":{"L":[33,50,1,0],"U":[25,51,1,0],"R":[34,52,1,0],"D":[43,42,1,0],"F":[34,51,0,0]},"distance":8},{"state":[52,51,0,0],"moves":{"L":[52,51,0,0],"U":[43,42,0,0],"R":[52,50,0,0],"D":[52,51,0,0],"F":[52,51,1,0]},"distance":11},{"state":[12,50,0,0],"moves":{"L":[11,51,0,0],"U":[12,41,0,0],"R":[13,49,0,0],"D":[21,50,0,0],"F":[12,50,1,0]},"distance":0}],[{"state":[11,37,0,0],"moves":{"L":[10,38,0,0],"U":[11,28,0,0],"R":[11,37,0,0],"D":[20,46,0,0],"F":[11,37,1,0]},"distance":1},{"state":[49,10,1,0],"moves":{"L":[49,10,1,0],"U":[40,19,1,0],"R":[50,11,1,0],"D":[49,10,1,0],"F":[49,10,0,0]},"distance":6},{"state":[42,23,0,0],"moves":{"L":[41,24,0,0],"U":[33,14,0,0],"R":[43,22,0,0],"D":[51,32,0,0],"F":[42,23,1,0]},"distance":8},{"state":[16,10,1,0],"moves":{"L":[15,10,1,0],"U":[16,19,1,0],"R":[16,11,1,0],"D":[25,10,1,0],"F":[16,10,0,0]},"distance":10},{"state":[46,52,0,0],"moves":{"L":[46,52,0,0],"U":[37,43,0,0],"R":[47,51,0,0],"D":[46,52,0,0],"F":[46,52,1,0]},"distance":13},{"state":[20,46,0,0],"moves":{"L":[19,47,0,0],"U":[11,37,0,0],"R":[21,46,0,0],"D":[29,46,0,0],"F":[20,46,1,0]},"distance":0}],[{"state":[33,16,1,1],"moves":{"L":[32,15,1,1],"U":[24,25,1,1],"R":[34,16,1,1],"D":[42,16,1,1],"F":[33,16,0,1]},"distance":1},{"state":[19,32,1,0],"moves":{"L":[19,31,1,0],"U":[10,32,1,0],"R":[20,33,1,0],"D":[19,23,1,0],"F":[19,32,0,0]},"distance":7},{"state":[51,39,0,1],"moves":{"L":[51,40,0,1],"U":[42,30,0,1],"R":[52,39,0,1],"D":[51,48,0,1],"F":[51,39,1,1]},"distance":8},{"state":[43,24,1,0],"moves":{"L":[42,23,1,0],"U":[34,33,1,0],"R":[43,25,1,0],"D":[52,15,1,0],"F":[43,24,0,0]},"distance":10},{"state":[46,37,0,0],"moves":{"L":[46,37,0,0],"U":[46,37,0,0],"R":[47,37,0,0],"D":[46,37,0,0],"F":[46,37,1,0]},"distance":16},{"state":[42,16,0,1],"moves":{"L":[42,16,0,1],"U":[33,16,0,1],"R":[43,15,0,1],"D":[51,25,0,1],"F":[42,16,1,1]},"distance":0}],[{"state":[11,41,1,1],"moves":{"L":[10,40,1,1],"U":[11,50,1,1],"R":[12,42,1,1],"D":[20,41,1,1],"F":[11,41,0,1]},"distance":1},{"state":[41,50,1,0],"moves":{"L":[40,50,1,0],"U":[41,50,1,0],"R":[42,51,1,0],"D":[41,50,1,0],"F":[41,50,0,0]},"distance":6},{"state":[42,39,0,0],"moves":{"L":[41,40,0,0],"U":[33,30,0,0],"R":[43,38,0,0],"D":[51,39,0,0],"F":[42,39,1,0]},"distance":8},{"state":[28,10,0,0],"moves":{"L":[28,11,0,0],"U":[19,10,0,0],"R":[29,10,0,0],"D":[37,19,0,0],"F":[28,10,1,0]},"distance":10},{"state":[16,52,1,1],"moves":{"L":[15,51,1,1],"U":[16,52,1,1],"R":[16,52,1,1],"D":[25,43,1,1],"F":[16,52,0,1]},"distance":13},{"state":[20,41,0,1],"moves":{"L":[19,42,0,1],"U":[11,41,0,1],"R":[21,40,0,1],"D":[29,50,0,1],"F":[20,41,1,1]},"distance":0}],[{"state":[31,39,0,3],"moves":{"L":[30,40,0,3],"U":[31,30,0,3],"R":[32,38,0,3],"D":[40,48,0,3],"F":[31,39,1,3]},"distance":1},{"state":[21,51,0,2],"moves":{"L":[20,51,0,2],"U":[21,42,0,2],"R":[21,50,0,2],"D":[30,51,0,2],"F":[21,51,1,2]},"distance":7},{"state":[49,15,1,3],"moves":{"L":[48,14,1,3],"U":[40,15,1,3],"R":[50,15,1,3],"D":[49,15,1,3],"F":[49,15,0,3]},"distance":9},{"state":[46,30,1,1],"moves":{"L":[46,29,1,1],"U":[46,39,1,1],"R":[47,31,1,1],"D":[46,21,1,1],"F":[46,30,0,1]},"distance":12},{"state":[15,46,1,0],"moves":{"L":[14,46,1,0],"U":[15,46,1,0],"R":[15,47,1,0],"D":[15,46,1,0],"F":[15,46,0,0]},"distance":18},{"state":[40,48,0,3],"moves":{"L":[39,49,0,3],"U":[31,39,0,3],"R":[41,47,0,3],"D":[49,48,0,3],"F":[40,48,1,3]},"distance":0}],[{"state":[15,29,0,3],"moves":{"L":[15,30,0,3],"U":[15,20,0,3],"R":[16,29,0,3],"D":[24,38,0,3],"F":[15,29,1,3]},"distance":1},{"state":[16,42,0,3],"moves":{"L":[15,42,0,3],"U":[16,33,0,3],"R":[16,41,0,3],"D":[16,51,0,3],"F":[16,42,1,3]},"distance":8},{"state":[52,32,1,2],"moves":{"L":[51,31,1,2],"U":[52,41,1,2],"R":[52,33,1,2],"D":[52,23,1,2],"F":[52,32,0,2]},"distance":9},{"state":[42,30,0,0],"moves":{"L":[41,31,0,0],"U":[33,21,0,0],"R":[42,29,0,0],"D":[51,39,0,0],"F":[42,30,1,0]},"distance":11},{"state":[51,52,0,0],"moves":{"L":[50,52,0,0],"U":[42,52,0,0],"R":[51,52,0,0],"D":[51,52,0,0],"F":[51,52,1,0]},"distance":17},{"state":[24,38,0,3],"moves":{"L":[23,39,0,3],"U":[15,29,0,3],"R":[24,37,0,3],"D":[33,47,0,3],"F":[24,38,1,3]},"distance":0}],[{"state":[50,49,1,3],"moves":{"L":[49,48,1,3],"U":[41,49,1,3],"R":[51,50,1,3],"D":[50,49,1,3],"F":[50,49,0,3]},"distance":1},{"state":[20,23,0,3],"moves":{"L":[19,24,0,3],"U":[11,14,0,3],"R":[21,23,0,3],"D":[29,32,0,3],"F":[20,23,1,3]},"distance":10},{"state":[19,46,1,0],"moves":{"L":[19,46,1,0],"U":[10,46,1,1],"R":[20,47,1,0],"D":[19,37,1,0],"F":[19,46,0,0]},"distance":16},{"state":[32,24,1,2],"moves":{"L":[31,23,1,2],"U":[23,33,1,2],"R":[33,25,1,2],"D":[41,15,1,2],"F":[32,24,0,2]},"distance":21},{"state":[16,25,1,0],"moves":{"L":[15,24,1,0],"U":[16,25,1,0],"R":[16,25,1,0],"D":[16,25,1,0],"F":[16,25,0,0]},"distance":31},{"state":[51,50,0,3],"moves":{"L":[51,50,0,3],"U":[51,41,0,3],"R":[52,49,0,3],"D":[51,50,0,3],"F":[51,50,1,3]},"distance":0}],[{"state":[47,28,0,3],"moves":{"L":[47,28,0,3],"U":[38,19,0,3],"R":[48,28,0,3],"D":[47,37,0,3],"F":[47,28,1,3]},"distance":1},{"state":[38,49,1,3],"moves":{"L":[37,48,1,3],"U":[38,49,1,3],"R":[38,50,1,3],"D":[47,40,1,3],"F":[38,49,0,3]},"distance":11},{"state":[11,50,0,0],"moves":{"L":[10,50,0,1],"U":[11,41,0,0],"R":[12,49,0,0],"D":[11,50,0,0],"F":[11,50,1,0]},"distance":15},{"state":[32,37,1,1],"moves":{"L":[32,37,1,1],"U":[23,37,1,1],"R":[33,38,1,1],"D":[41,28,1,1],"F":[32,37,0,1]},"distance":18},{"state":[47,38,0,0],"moves":{"L":[47,38,0,0],"U":[47,38,0,0],"R":[48,37,0,0],"D":[47,38,0,0],"F":[47,38,1,0]},"distance":26},{"state":[48,28,0,3],"moves":{"L":[47,28,0,3],"U":[48,19,0,3],"R":[49,28,0,3],"D":[48,37,0,3],"F":[48,28,1,3]},"distance":0}]]
````

## reference/maps.json


````json
[
 {
  "title": "Still water",
  "tiles": [
   "#########",
   "#..A.B..#",
   "#.......#",
   "#...#...#",
   "#.......#",
   "#X.....Y#",
   "#########"
  ],
  "par": 6
 },
 {
  "title": "Change the wind",
  "tiles": [
   "#########",
   "#..A...Y#",
   "#.......#",
   "#...#...#",
   "#.......#",
   "#X...B..#",
   "#########"
  ],
  "par": 7
 },
 {
  "title": "Two shores",
  "tiles": [
   "#########",
   "#..#....#",
   "#.A.....#",
   "#......##",
   "#..#...X#",
   "#BY#....#",
   "#########"
  ],
  "par": 8
 },
 {
  "title": "Amber locks",
  "tiles": [
   "#########",
   "#..#...B#",
   "#...a...#",
   "##r.....#",
   "#.#..#AX#",
   "#..Y.#..#",
   "#########"
  ],
  "par": 10
 },
 {
  "title": "Drawbridge",
  "tiles": [
   "#########",
   "#..r#...#",
   "#.A.#..X#",
   "#....#.##",
   "#..a.B..#",
   "#Y.##...#",
   "#########"
  ],
  "par": 12
 },
 {
  "title": "Still embers",
  "tiles": [
   "#########",
   "##r#XY.##",
   "#...#.#.#",
   "#c.....b#",
   "##a.A...#",
   "#..B...##",
   "#########"
  ],
  "par": 14
 },
 {
  "title": "The north pass",
  "tiles": [
   "#########",
   "#rb.##c.#",
   "#.....A##",
   "##..a..##",
   "#.B.#..##",
   "#...#.XY#",
   "#########"
  ],
  "par": 17
 },
 {
  "title": "Fire and frost",
  "tiles": [
   "#########",
   "#a..#r..#",
   "#.b.#c..#",
   "##.#.X.##",
   "#..##.###",
   "#...YBA.#",
   "#########"
  ],
  "par": 24
 },
 {
  "title": "Home by moonlight",
  "tiles": [
   "#########",
   "#a.....##",
   "#Y###.Xr#",
   "#B###.b.#",
   "#..#....#",
   "##.A..#c#",
   "#########"
  ],
  "par": 24
 }
]
````

## reference/paths.json


````json
[
 {
  "inputs": "RRUUUU",
  "states": 313
 },
 {
  "inputs": "RRFUUUU",
  "states": 888
 },
 {
  "inputs": "LLLULFLU",
  "states": 904
 },
 {
  "inputs": "LULULFRRDD",
  "states": 2608
 },
 {
  "inputs": "LDDLLLULLFUR",
  "states": 1872
 },
 {
  "inputs": "DRDLLDLFLLFDRR",
  "states": 3996
 },
 {
  "inputs": "URRUURUFLLDRUUUFR",
  "states": 4031
 },
 {
  "inputs": "DDFLLLURFUULUDRDRDDFRRRR",
  "states": 3360
 },
 {
  "inputs": "ULLFRRURULLDDLLLDLDFDRDR",
  "states": 4213
 }
]
````

## reference/playtest.gd


````gdscript
extends SceneTree
var scene
var failures:=0
var count:=0
var keys:={"U":KEY_UP,"D":KEY_DOWN,"L":KEY_LEFT,"R":KEY_RIGHT,"F":KEY_F,"H":KEY_H,"Z":KEY_Z,"NEXT":KEY_ENTER,"RESET":KEY_R}

func check(p:bool,s:String):
    count+=1
    if not p:
        printerr("FAIL ",s)
        failures+=1

func press(k:String):
    var e=InputEventKey.new()
    e.keycode=keys[k]
    e.pressed=true
    scene._input(e)

func _initialize():
    run.call_deferred()

func run():
    scene=load("res://pond.tscn").instantiate()
    root.add_child(scene)
    await process_frame
    await process_frame
    var routes=JSON.parse_string(FileAccess.get_file_as_string("res://paths.json"))
    for i in range(9):
        check(scene.index==i,"board progression")
        press("H")
        check(scene.hint.begins_with("Try ") and scene.rules.history.is_empty(),"hint")
        press("F")
        check(scene.rules.state[2]==1 and scene.hint=="","flip")
        press("Z")
        check(scene.rules.state[2]==0 and scene.rules.history.is_empty(),"undo")
        press("R")
        press("RESET")
        check(scene.rules.history.is_empty(),"reset")
        for k in routes[i].inputs:
            press(k)
            await process_frame
        check(scene.rules.win and scene.best[i]==scene.rules.par,"win record")
        press("NEXT")
        await process_frame
    check(scene.index==0 and scene.best.size()==9,"full campaign")
    print("UI  boards=9 checks=",count," failed=",failures)
    quit(1 if failures else 0)
````

## reference/pointer.gd


````gdscript
extends SceneTree
var scene
var fails:=0
var checks:=0
func test(ok:bool,title:String):
    checks+=1
    if not ok:
        fails+=1
        printerr("FAIL ",title)
func _initialize():
    play.call_deferred()
func click(key:String):
    var e=InputEventMouseButton.new()
    e.position=scene.buttons[key].get_center()
    e.button_index=MOUSE_BUTTON_LEFT
    e.pressed=true
    root.push_input(e,true)
    e.pressed=false
    root.push_input(e,true)
func play():
    scene=load("res://pond.tscn").instantiate()
    root.add_child(scene)
    await process_frame
    await process_frame
    if not scene.buttons.has("H"):
        printerr("No button layout")
        quit(2)
        return
    click("D")
    test(scene.rules.history.size()==0,"edge")
    click("H")
    test(scene.hint!="" and scene.rules.history.is_empty(),"hint only")
    click("F")
    test(scene.rules.state[2]==1 and scene.hint=="","flip")
    click("Z")
    test(scene.rules.state[2]==0,"undo")
    click("U")
    click("RESET")
    test(scene.rules.history.size()==0 and scene.rules.state==[46,52,0,0],"reset both")
    for k in "RRUUUU":
        click(k)
        await process_frame
    await process_frame
    test(scene.rules.win and scene.best[0]==6 and scene.buttons.has("NEXT"),"finish")
    test(scene.buttons.has("RESET") and not scene.buttons.has("F"),"completion controls")
    click("Z")
    test(not scene.rules.win and scene.rules.history.size()==5,"reverse victory")
    click("U")
    await process_frame
    await process_frame
    click("NEXT")
    test(scene.index==1 and scene.rules.history.is_empty(),"next")
    print("POINTER checks=",checks," failed=",fails)
    quit(1 if fails else 0)
````

## reference/pond.gd


````gdscript
extends Node2D
const Rules=preload("res://rules.gd")
const GOLD=Color("#ffae60")
const JADE=Color("#65e3cd")
const IVORY=Color("#fff6df")
const GREY=Color("#9fbfd4")
const INK=Color("#0c2034")
const KEYS={KEY_LEFT:"L",KEY_A:"L",KEY_D:"R",KEY_RIGHT:"R",KEY_W:"U",KEY_UP:"U",KEY_S:"D",KEY_DOWN:"D",KEY_F:"F",KEY_Z:"Z",KEY_R:"RESET",KEY_H:"H",KEY_ENTER:"NEXT",KEY_SPACE:"NEXT"}
const EXPLAIN={"U":"UP","R":"RIGHT","D":"DOWN","L":"LEFT","F":"FLIP"}
var rules=Rules.new()
var maps
var index:=0
var clock:=0.0
var phase:=1.0
var starts:Array
var hint:=""
var best:Dictionary={}
var buttons:Dictionary={}
var hover:=Vector2(-100,-100)
var blocked:=0.0
var last_tap:=-1

func _ready():
    maps=JSON.parse_string(FileAccess.get_file_as_string("res://maps.json"))
    start(0)

func start(i:int):
    index=posmod(i,maps.size())
    rules.load_map(maps[index])
    starts=rules.state.duplicate()
    hint=""
    phase=1.0
    blocked=0.0
    buttons.clear()
    queue_redraw()

func action(key:String):
    if key=="NEXT":
        if rules.win:
            start(index+1)
        return
    if key=="H":
        var r=rules.solve()
        if rules.win:
            return
        hint="Try "+EXPLAIN[r.moves[0]]+"   /   "+str(r.moves.length())+" left" if r.found else "No route. Undo or reset."
        return
    starts=rules.state.duplicate()
    phase=1.0
    hint=""
    if rules.command(key):
        phase=0 if key!="RESET" else 1
        if rules.win:
            best[index]=mini(best.get(index,9999),rules.history.size())
    elif not rules.win:
        blocked=0.22

func _input(event):
    if event is InputEventKey and event.pressed and not event.echo:
        if KEYS.has(event.keycode):
            action(KEYS[event.keycode])
    if event is InputEventScreenTouch and event.pressed:
        last_tap=Time.get_ticks_msec()
    if event is InputEventMouseButton and last_tap>=0 and Time.get_ticks_msec()-last_tap<160:
        return
    if event is InputEventMouseMotion:
        hover=event.position
    if (event is InputEventMouseButton and event.pressed and event.button_index==MOUSE_BUTTON_LEFT) or (event is InputEventScreenTouch and event.pressed):
        for key in buttons:
            if buttons[key].has_point(event.position):
                action(key)
                return

func _process(delta:float):
    clock+=delta
    phase=minf(phase+delta*6,1)
    blocked=maxf(0,blocked-delta)
    queue_redraw()

func label(x,y,s,size=18,tint=IVORY,w=-1,align=HORIZONTAL_ALIGNMENT_LEFT):
    draw_string(ThemeDB.fallback_font,Vector2(x,y),s,align,w,size,tint)

func box(x,y,w,h,color,stroke=-1.0):
    draw_rect(Rect2(x,y,w,h),color,stroke<0,stroke)

func line(a,b,tint,width=1.0):
    draw_line(a,b,tint,width,true)

func polygon(arr,tint):
    draw_colored_polygon(PackedVector2Array(arr),tint)

func halo(p,r,tint,opacity):
    for j in range(9,0,-1):
        draw_circle(p,r*j/9.0,Color(tint,opacity*(10-j)/45.0),true,-1,true)

func moonlit():
    for i in range(95):
        box(0,i*8,1280,8,Color("#0e2039").lerp(Color("#365470"),sin(i*0.032)))
    var moon:=Vector2(301,97)
    halo(moon,150,IVORY,0.19)
    draw_circle(moon,39,Color("#ffe5b5"),true,-1,true)
    for i in range(38):
        var x=i*41-60
        var y=141+22*sin(i*0.67)+13*cos(i*1.34)
        polygon([Vector2(x-145,247),Vector2(x,y),Vector2(x+127,247)],Color("#2c4662"))
    for i in range(29):
        var x=i*51-65
        var y=190+24*sin(i*0.97)+19*cos(i*2.1)
        polygon([Vector2(x-150,265),Vector2(x,y),Vector2(x+139,265)],Color("#1c354e"))
    box(0,251,1280,509,Color("#10253a"))
    for j in range(100):
        var x=fposmod(104.5*j,1530)-210
        var y=253+fposmod(137*j,506)
        box(x+4*cos(j+clock*0.32),y,6+fposmod(133*j,171),1.6,Color(GREY,0.095))
    for j in range(31):
        var x=300+56*sin(j*13.7+clock*0.3)
        box(x-24,257+j*11,16+21*absf(cos(j*2)),1.5,Color(GOLD,0.29-j*0.008))
    for n in range(9):
        var x=1174+n*28 if n>=3 else 6+n*41
        var y=250.0
        var h=70.0+absf(cos(n*4))*116.0
        line(Vector2(x,y),Vector2(x,y-h),INK,4)
        for a in range(5):
            var b=y-h*(0.12+0.15*a)
            var w=h*(0.22-0.031*a)
            polygon([Vector2(x-w,b),Vector2(x,b-h*0.32),Vector2(x+w,b)],INK)
            line(Vector2(x-w,b),Vector2(x-4,b-h*0.28),Color(GREY,0.38),1.9)
    for j in range(144):
        var x=fposmod(j*157.93+sin(clock*0.45+j)*14+clock*6,1280)
        var y=fposmod(j*72.93+clock*(10+j%21),760)
        draw_circle(Vector2(x,y),0.7+(j%4)*0.38,Color(IVORY,0.15+(j%5)*0.09))

func pos(q:int) -> Vector2:
    return Vector2(485+104*((q%9)-1),173+104*(floori(q/9.0)-1))

func lozenge(p,r,tint):
    var tip=Vector2(0,r)
    var side=Vector2(r,0)
    polygon([p-tip,p+side,p+tip,p-side],tint)

func winter_roof():
    for k in range(39):
        var x=435.0+19*k
        var roof=48+absf(x-796)*0.062
        line(Vector2(x,roof+3),Vector2(x+(x-796)*0.030,91),Color("#3d5364"),4)
        line(Vector2(x-2,roof+2),Vector2(x-2+(x-796)*0.030,91),Color("#637785"),1)
        draw_circle(Vector2(x+(x-796)*0.030,92),4.4,Color("#12293c"),true,-1,true)
        draw_circle(Vector2(x+(x-796)*0.030,92),1.75,Color("#a39379"),true,-1,true)
    for signum in [-1,1]:
        var x=796+signum*406
        line(Vector2(x,54),Vector2(x,108),Color("#bc8354"),1.5)
        var p=Vector2(x+sin(clock+signum)*2,121+signum*4)
        halo(p,40,GOLD,0.4)
        draw_circle(p,11,Color("#eb7a48"),true,-1,true)
        box(p.x-8,p.y-13,16,26,GOLD)
        box(p.x-4,p.y-11,8,22,Color("#ffe3a1"))
        for k in [-1,1]:
            box(p.x-9,p.y+k*13-1,18,2,INK)
        line(p+Vector2(0,14),p+Vector2(2*cos(clock),27),GOLD,2)
    box(427,99,737,1,Color(GOLD,0.44))

func seal_icon(p,tint,r):
    if tint==GOLD:
        draw_circle(p,r,INK,true,-1,true)
        draw_circle(p,r*0.5,tint,true,-1,true)
    else:
        lozenge(p,r,INK)
        lozenge(p,r*0.54,tint)

func cell(i):
    var p=pos(i)
    var tile=rules.layout[i]
    var x=p.x-49
    var y=p.y-49
    if tile=="#":
        box(x,y+4,98,94,Color("#0c2033"))
        box(x,y,98,81,Color("#314761"))
        box(x,y,98,7,Color("#91afc5"))
        for k in range(3):
            box(x+10+k*27,y+25,21,36,Color("#243a51"))
            box(x+11+k*27,y+27,19,2,Color("#122941"))
            for slot in range(3):
                box(x+13+k*27,y+34+slot*8,15,2,Color("#344c66"))
        box(x,y+80,98,3,Color("#425870"))
        box(x-1,y,100,4,Color("#d0e3ef"))
        for z in range(4):
            var pix=x+12+fposmod(i*11+z*47,75)
            polygon([Vector2(pix-2,y+5),Vector2(pix+1,y+8+fposmod(i*z,10)),Vector2(pix+4,y+4)],Color("#91afc5"))
        return
    box(x,y+2,98,96,Color("#1b374d") if i%2 else Color("#1a334b"))
    box(x,y+1,98,2,Color(GREY,0.21))
    for k in range(3):
        box(x+fposmod(i*17+k*18,65),y+10+fposmod(i*31+k*58,76),13+k*8,1,Color(GREY,0.09))
    if i%5==1:
        var drift=Vector2(18*cos(i*6.4),12*sin(i*3.1))
        for k in range(2):
            var cycle=fposmod(clock*0.33+i*0.3+0.5*k,1)
            draw_arc(p+drift,4+cycle*24,0,TAU,30,Color(GREY,0.10*(1-cycle)),1,true)
    var tint=GOLD if tile in ["A","a","r"] else JADE
    var bit=1 if tint==GOLD else 2
    var unlocked=(rules.state[3]&bit)!=0
    if tile in ["A","B"]:
        halo(p,49,tint,0.33)
        for r in [33,39]:
            draw_arc(p,r,0,TAU,56,Color(tint,0.85),1.8,true)
        label(x,p.y+7,"SUN" if tile=="A" else "MIST",15,tint,98,HORIZONTAL_ALIGNMENT_CENTER)
    if tile in ["a","b"]:
        if unlocked:
            lozenge(p,16,Color(tint,0.26))
            lozenge(p,12,INK)
        else:
            halo(p,38,tint,0.22)
            lozenge(p,22,tint)
            seal_icon(p,tint,11)
    if tile in ["r","c"]:
        for k in [-1,1]:
            box(p.x+36*k-4,y+12,8,74,Color(tint,0.38 if unlocked else 1))
        if not unlocked:
            for k in range(5):
                box(x+12,y+22+k*13,74,4,tint)
            lozenge(p,17,tint)
            seal_icon(p,tint,9)

func lantern(i):
    var tint=GOLD if i==0 else JADE
    var p=pos(starts[i]).lerp(pos(rules.state[i]),smoothstep(0,1,phase))
    p.y+=2.8*sin(clock*2.8+i*PI)
    var x=p.x
    var y=p.y
    halo(p,75,tint,0.47)
    draw_arc(p+Vector2(0,-24),11,PI,TAU,18,tint,2,true)
    for k in [-1,0,1]:
        line(Vector2(x+4*k,y+20),Vector2(x+5*k+2*sin(clock*3),y+38-abs(k)*5),tint,2)
    var rim=Color("#d35d2b") if i==0 else Color("#179c9a")
    draw_circle(p,27,rim,true,-1,true)
    box(x-17,y-25,34,50,rim)
    for j in range(-24,25):
        var w=16+10*sqrt(1-pow(j/24.0,2))
        box(x-w,y+j,w*2,1.1,tint.lerp(IVORY,0.54-abs(j)/48.0))
    for j in [-2,-1,1,2]:
        var pts=PackedVector2Array()
        for k in range(-22,23):
            pts.append(Vector2(x+j*(5.7+4*sqrt(1-pow(k/22.0,2))),y+k))
        draw_polyline(pts,Color(rim,0.55),1.4,true)
    draw_circle(p+Vector2(-12,-12),3.8,Color(IVORY,0.65),true,-1,true)
    for k in [-1,1]:
        box(x-18,y+24*k-3,36,6,INK)
        box(x-15,y+24*k-1,30,2,IVORY)
    box(x-2,y-20,4,40,Color(IVORY,0.48))
    if i==0:
        draw_circle(p,12,INK)
        draw_circle(p,7,IVORY)
    else:
        lozenge(p,15,INK)
        lozenge(p,9,IVORY)

func button(key,x,y,w,title,bright=false):
    var area=Rect2(x,y,w,44)
    buttons[key]=area
    var over=area.has_point(hover)
    var tint=GOLD if bright else JADE
    box(x,y,w,44,tint if over or bright else Color("#203f54"))
    box(x,y,w,44,Color(tint,0.42),1)
    label(x,y+29,title,17,INK if over or bright else IVORY,w,HORIZONTAL_ALIGNMENT_CENTER)

func _draw():
    moonlit()
    buttons.clear()
    label(42,53,"S N O W    P A S S A G E",15,GOLD)
    label(40,111,"Two",55)
    label(40,168,"Lanterns",55)
    box(35,219,338,493,Color(INK,0.94))
    box(35,219,338,493,Color(GREY,0.22),1)
    for i in range(9):
        var p=Vector2(64+35*i,689)
        lozenge(p,6,GOLD if i==index else (JADE if best.has(i) else Color("#436079")))
        if i==index:
            lozenge(p,3,INK)
    label(57,257,"GARDEN   %02d   /   09"%(index+1),16,GREY)
    label(56,299,rules.name,26)
    label(57,345,"MOVES    %02d"%rules.history.size(),18,GOLD)
    label(232,345,"PAR    %02d"%rules.par,18,JADE)
    box(57,368,292,1,Color(GREY,0.27))
    label(57,404,"SUN",17,GOLD)
    label(126,404,"Arrows or WASD",17)
    label(57,435,"MIST",17,JADE)
    label(126,435,"Mirrors left / right" if rules.state[2]==0 else "Mirrors up / down",17)
    label(57,478,"Park both in matching rings.",18)
    label(57,508,"Diamonds unlock own bars." if rules.required else "Walls stop one or both.",18,GREY)
    label(57,544,"Flip counts as one move.",16,GREY)
    if rules.win:
        label(57,590,"Both home!   Best  %02d"%best[index],21,GOLD)
        button("NEXT",57,624,292,"ENTER    Next garden" if index<8 else "ENTER    Play again",true)
    else:
        label(57,591,hint if hint else ("Path blocked" if blocked>0 else "Need a route?   Press H."),18,JADE if hint else IVORY)
        button("H",57,625,140,"H   Hint")
        button("RESET",209,625,140,"R   Reset")
    box(415,102,764,563,Color("#081827"))
    box(421,108,752,551,Color(GOLD,0.62),1)
    for k in [0,1]:
        var s=421+k*752
        line(Vector2(s,663),Vector2(s,72),Color("#6d4040"),11)
        box(s-11,72,22,6,GOLD)
        box(s-13,652,26,10,GOLD)
    polygon([Vector2(373,43),Vector2(439,68),Vector2(796,46),Vector2(1154,68),Vector2(1220,43),Vector2(1167,93),Vector2(427,93)],Color("#24384c"))
    draw_polyline(PackedVector2Array([Vector2(373,43),Vector2(439,68),Vector2(796,46),Vector2(1154,68),Vector2(1220,43)]),Color("#c6dbe1"),5,true)
    box(421,93,750,8,Color("#8a4e44"))
    winter_roof()
    lozenge(Vector2(796,76),20,INK)
    lozenge(Vector2(796,76),15,GOLD)
    lozenge(Vector2(796,76),8,INK)
    for j in range(1,6):
        for i in range(1,8):
            cell(j*9+i)
    lantern(0)
    lantern(1)
    if rules.win:
        for n in range(27):
            var cycle=fposmod(n*0.153+clock*0.27,1)
            var p=Vector2(453+fposmod(n*241.3,686)+sin(clock*1.6+n*5)*15,626-480*cycle)
            lozenge(p,1.5+2*sin(cycle*PI),Color(GOLD if n%2 else JADE,sin(cycle*PI)))
    if rules.win:
        button("RESET",421,685,141,"R   Reset")
    else:
        button("F",421,685,141,"F   Flip axis",true)
    button("Z",574,685,117,"Z   Undo")
    for i in range(4):
        button(["L","U","D","R"][i],720+i*116,685,104,["Left","Up","Down","Right"][i])
````

## reference/pond.tscn


````text
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://pond.gd" id="1_pond"]

[node name="Courtyard" type="Node2D"]
script = ExtResource("1_pond")
````

## reference/project.godot


````text
; Original two-lantern puzzle.
config_version=5
[application]
config/name="Two Lanterns - Snow Passage"
run/main_scene="res://pond.tscn"
config/features=PackedStringArray("4.5","GL Compatibility")
[display]
window/size/viewport_width=1280
window/size/viewport_height=760
window/size/window_width_override=1152
window/size/window_height_override=684
window/stretch/mode="canvas_items"
window/stretch/aspect="keep"
[rendering]
renderer/rendering_method="gl_compatibility"
renderer/rendering_method.mobile="gl_compatibility"
environment/defaults/default_clear_color=Color(0.038,0.086,0.143,1)
````

## reference/rules.gd


````gdscript
extends RefCounted
# Saved state layout [amber tile, jade tile, axis, seal bits].
const W := 9
const ACTIONS := {"U":-9,"R":1,"D":9,"L":-1,"F":0}
var layout: String
var name: String
var state: Array
var required := 0
var history: Array
var par := 0
var win := false

func load_map(item: Dictionary):
    layout = "".join(item.tiles)
    name = item.title
    par = int(item.par)
    required = int(layout.contains("a")) + int(layout.contains("b"))*2
    reset()

func reset():
    state = [layout.find("X"),layout.find("Y"),0,0]
    history = []
    win = false

func next_cell(p:int,d:int,bits:int) -> int:
    var q := p+d
    var tile := layout[q]
    if tile == "#" or (tile=="r" and not (bits & 1)) or (tile=="c" and not (bits & 2)):
        return p
    return q

func result(before:Array,action:String) -> Array:
    if not ACTIONS.has(action):
        return before
    if action=="F":
        return [before[0],before[1],1-before[2],before[3]]
    var d:int=ACTIONS[action]
    var reflected:bool=(abs(d)==1)==(before[2]==0)
    var a:=next_cell(before[0],d,before[3])
    var b:=next_cell(before[1],-d if reflected else d,before[3])
    if a==b or (a==before[1] and b==before[0]):
        return before
    var unlocks:int=before[3]
    if layout[a]=="a":
        unlocks |= 1
    if layout[b]=="b":
        unlocks |= 2
    return [a,b,before[2],unlocks]

func complete(s:Array) -> bool:
    return layout[s[0]]=="A" and layout[s[1]]=="B" and s[3]==required

func command(action:String) -> bool:
    if action=="Z":
        if history.is_empty():
            return false
        state=history.pop_back()
        win=complete(state)
        return true
    if action=="RESET":
        reset()
        return true
    if win:
        return false
    var n:=result(state,action)
    if n==state:
        return false
    history.append(state)
    state=n
    win=complete(state)
    return true

func ident(a:Array) -> int:
    return (((a[0]*63+a[1])*2+a[2])*4+a[3])

# Compute the shortest continuation from any position, including states reached by undo.
func solve() -> Dictionary:
    var queue: Array=[state]
    var start:=ident(state)
    var via:Dictionary={start:""}
    var head:=0
    while head<queue.size():
        var cur:Array=queue[head]
        head+=1
        var path:String=via[ident(cur)]
        if complete(cur):
            return {"moves":path,"expanded":head,"found":true}
        for act in ACTIONS:
            var cand:=result(cur,act)
            var id:=ident(cand)
            if not via.has(id):
                queue.append(cand)
                via[id]=path+act
    return {"moves":"","expanded":head,"found":false}
````

## reference/verify.gd


````gdscript
extends SceneTree
const Rules=preload("res://rules.gd")
var fails:=0
var checks:=0

func check(cond:bool,label:String):
    checks+=1
    if not cond:
        fails+=1
        printerr("FAIL ",label)

func _initialize():
    var maps=JSON.parse_string(FileAccess.get_file_as_string("res://maps.json"))
    var routes=JSON.parse_string(FileAccess.get_file_as_string("res://paths.json"))
    var game=Rules.new()
    var steps:=0
    for i in range(maps.size()):
        game.load_map(maps[i])
        var root_state=game.state.duplicate()
        var search=game.solve()
        check(search.found and search.moves.length()==game.par,"minimal path "+str(i))
        var path:String=routes[i].inputs
        check(game.state==root_state and game.history.is_empty(),"solver is pure")
        check(path.length()==game.par,"par agrees with independent solver")
        for act in path:
            var prev:Array=game.state.duplicate()
            check(game.command(act),"command accepted")
            var after:Array=game.state.duplicate()
            check(after[0]!=after[1],"distinct")
            check(game.command("Z") and game.state==prev,"undo restores axis, positions and lock bits")
            check(game.command(act) and game.state==after,"deterministic replay")
            steps+=1
        check(game.win and game.history.size()==game.par,"simultaneous win")
        check(not game.command("F"),"finish locks ordinary input")
        print("MAP ",i+1," PAR ",game.par," EXPANDED ",search.expanded," PLAY ",path," WIN ",game.win)
        game.command("RESET")
        check(game.state==root_state and not game.win and game.history.size()==0,"reset")
    game.load_map(maps[0])
    check(not game.command("D"),"blocked down consumes nothing")
    check(game.result([19,21,0,0],"R")==[19,21,0,0],"no convergence to one tile")
    check(game.result([19,20,0,0],"R")==[19,20,0,0],"no exchange")
    check(game.result([19,24,0,0],"R")==[20,23,0,0],"horizontal mirror")
    check(game.result([19,24,1,0],"R")==[20,25,1,0],"vertical mirror")
    check(game.command("F") and game.command("Z") and game.state[2]==0,"undo axis")
    game.layout="#########"+"#Xar.cBY#"+"#b......#"+"#..A....#"+"#.......#"+"#.......#"+"#########"
    check(game.result([10,15,0,0],"R")==[11,15,0,1],"simultaneous read of old locks")
    check(game.next_cell(11,1,0)==11 and game.next_cell(11,1,1)==12,"amber lock")
    check(game.next_cell(15,-1,1)==15 and game.next_cell(15,-1,3)==14,"jade lock")
    check(game.result([24,20,0,0],"R")[3]==2,"jade pickup")
    print("VERDICT  maps=",maps.size()," moves=",steps," checks=",checks," failed=",fails)
    quit(1 if fails else 0)
````

## rights/ORIGIN.md


````markdown
# 工程及素材来源与使用范围

制作标识为 SparrowQuay。为本题单独制作，使用生成式 AI 辅助设计、代码编写、规则校对与文档整理。无外部委托原件、真实业务数据、个人资料、登录凭证、购买素材、其他项目的代码或既有游戏角色。

## 原创材料的授权

在交付方依法有权授予的范围内，允许本题接收方及其为本项目服务的评测和训练受托方复制、存储、标注、运行、拆分、改写、加工、组合本题原创需求、代码、程序图形、地图、动作样本、附图、测试和说明，并用于 AI 模型训练、验证、基准评测与结果分析。允许为上述用途制作和使用派生版本。本说明不声称对公共知识、引擎、系统字体或通用算法拥有专有权。对依法不产生排他权的材料不另行主张排他限制。

## 文件与制作方式

|范围|来源与依赖|
|---|---|
|brief、starter|本题的中文需求、独立地图查看器、GDScript 骨架与原生场景文件。没有导入外部作品。|
|reference 中的工程与脚本|独立编写的移动、回退、最短路、绘制和视口输入。模型和界面均为二维程序图形。运行时通过 ThemeDB 使用引擎回退字体，未提取或分发字体文件。|
|maps.json、paths.json|前两关人工可读的规则布局，后七关由本题的生成器按固定种子搜索。路径由独立求解器产生。|
|fixtures.json、acceptance|本题的反向图采样、操作说明、评分与校验工具。仅用 Python 标准库及原生 GDScript。|
|evidence、history|游戏视口直接输出的 PNG，真实运行输出与开发阶段记录。无第三方图像、录音、音乐及桌面截图。|

## 外部工具

Godot 4.5.1 标准版是独立安装的工具，使用 [MIT 许可](https://godotengine.org/license/)。[官方版本下载](https://godotengine.org/download/archive/4.5.1-stable/) 与 [引擎许可合规说明](https://docs.godotengine.org/en/stable/about/complying_with_licenses.html)。本包不含 Godot 二进制、引擎源文件或导出模板。如另行导出并分发引擎，应保留相应版权与第三方许可声明。

[Python](https://www.python.org/psf/license/) 只用于独立复核，未随包分发。没有外部美术或音频清单项目，不需要额外下载素材。文件范围及校验值见 SHA256SUMS.txt。
````

## SHA256SUMS.txt


````text
83d09897fb9cad8e2017f09a5f5ceef165897307b60a19f7486259ac5639d572  README.md
1f3fe2fe0b8923571d932063784201e533575b4ab17cf8b8f9093cf70a976f24  acceptance/generate.py
14aa775dcaec4ffc8ecf40c12564aaa26a0062cc07144ef8cd80ddccf93e53a3  acceptance/integrity.py
4679b8c3e1f0cc684904f12a990ed7fa391952869b6ededaf8e5a1fcb5dae54d  acceptance/oracle.py
7d07ef92e3222460a18ed6a6d703299e194b89d88724fc6b2eff2a6419135ade  acceptance/play.md
7f0e282ca79159e8bc68c7adbd8f52993cf3869983cbd12e9128341b6037a168  acceptance/rubric.csv
acdf7c1b4c542217c2754ad45003239792b61e1d3eb81a40222d579921b8589d  brief/requirements.md
c5006f029786527d90f1424c604abaef7958fc6b2928abdce716a36f2683f482  environment.md
9fa72015e608b37827e1306e0952f5387461e7b9eac185a9dcfd05b0af820fd7  evidence/frame-1.png
397b569d146512589298168ffb6006651b04acf99fc66c521cc08d15fe08ee42  evidence/frame-6.png
1f747de4639b2776521fdf5982c3a33ec87c9c002893f504badd80fe743af7d6  evidence/frame-9.png
d6a78183b5b1c00ed8878d1a226f0723e78caffc7033de2a325cd320b8ca3395  evidence/verification.txt
f8e3b4afb54334bdb5ea691d266bd7a33f4fec551cee0db38418b1ec4ba40b98  history/iterations.md
ee481401fd673d142661015fd17847e6194692ea311d8ee95a6dc7a17cfb4c99  reference/capture.gd
6524acf1b8f07982a537433ddee6e7685f9f453c2a390b2bf6860c0de015382e  reference/crosscheck.gd
21b35fd7a988408bafcfdbbd11ee1fd6cb4d8da1b98c8ea5f0e008fbbedad77e  reference/fixtures.json
09503327c9c9b50d3fd03de5869d24e52f15efe650383a26d8d0eda10bcc2bce  reference/maps.json
a9b5618736fde55ff1c850a13cff1125fa8186b077f76a17500c0e5d6968db7e  reference/paths.json
d218b0ecbddcc586aed2ed16dab90c4976adbf2728622110eb05ba126bde1f4d  reference/playtest.gd
ba21a792b8e157a21654f00802619270d864973464da217582a985289336466b  reference/pointer.gd
0223f5d64d3c0dfb9215bef65814e1090f009235866680a4c7fec6bae28831a3  reference/pond.gd
e0de9ccee108c2dbc9c65eb7ea0e186f6132cb63132df80b0eec0b104d2f08e3  reference/pond.tscn
ae889eabf360344d13fb591e046a504087608b81e5b60b3fbff501da36339a85  reference/project.godot
6ae9e3b405e5cb6ad15c8c11537e03224634636d1074f5e524845dec832585f5  reference/rules.gd
37901a50b9081beb60bfa1cb9a5b8a52aafcc2115b65afcfbed5291c9f04a84e  reference/verify.gd
b469331adc9951ec0b2f0c6ffa76bdde39a90da95a83d66be8c8e243ab442f74  rights/ORIGIN.md
a0eda63dfc2fccaa80515e281c902b9bd310bc5114b17e1c25802a3259f25546  starter/README.md
09503327c9c9b50d3fd03de5869d24e52f15efe650383a26d8d0eda10bcc2bce  starter/maps.json
03a4d7e754a56fbd356b0a64971a32b0e6a02dc4eaf6e00884e834912f095946  starter/project.godot
3fb700bc0fa51cd5d63ec2a69464e966c7430f777404e21a4b254dcee1a8cffa  starter/rules.gd
7852d720648670759a5805fe9b6c4811d1f3a49bf2313e938b1df33fa28e8057  starter/starter.gd
a67a75d9743ffc814f4584eeaddbeae40ffc9e34b88080530e833e25c1eaf17f  starter/starter.tscn
````

## starter/maps.json


````json
[
 {
  "title": "Still water",
  "tiles": [
   "#########",
   "#..A.B..#",
   "#.......#",
   "#...#...#",
   "#.......#",
   "#X.....Y#",
   "#########"
  ],
  "par": 6
 },
 {
  "title": "Change the wind",
  "tiles": [
   "#########",
   "#..A...Y#",
   "#.......#",
   "#...#...#",
   "#.......#",
   "#X...B..#",
   "#########"
  ],
  "par": 7
 },
 {
  "title": "Two shores",
  "tiles": [
   "#########",
   "#..#....#",
   "#.A.....#",
   "#......##",
   "#..#...X#",
   "#BY#....#",
   "#########"
  ],
  "par": 8
 },
 {
  "title": "Amber locks",
  "tiles": [
   "#########",
   "#..#...B#",
   "#...a...#",
   "##r.....#",
   "#.#..#AX#",
   "#..Y.#..#",
   "#########"
  ],
  "par": 10
 },
 {
  "title": "Drawbridge",
  "tiles": [
   "#########",
   "#..r#...#",
   "#.A.#..X#",
   "#....#.##",
   "#..a.B..#",
   "#Y.##...#",
   "#########"
  ],
  "par": 12
 },
 {
  "title": "Still embers",
  "tiles": [
   "#########",
   "##r#XY.##",
   "#...#.#.#",
   "#c.....b#",
   "##a.A...#",
   "#..B...##",
   "#########"
  ],
  "par": 14
 },
 {
  "title": "The north pass",
  "tiles": [
   "#########",
   "#rb.##c.#",
   "#.....A##",
   "##..a..##",
   "#.B.#..##",
   "#...#.XY#",
   "#########"
  ],
  "par": 17
 },
 {
  "title": "Fire and frost",
  "tiles": [
   "#########",
   "#a..#r..#",
   "#.b.#c..#",
   "##.#.X.##",
   "#..##.###",
   "#...YBA.#",
   "#########"
  ],
  "par": 24
 },
 {
  "title": "Home by moonlight",
  "tiles": [
   "#########",
   "#a.....##",
   "#Y###.Xr#",
   "#B###.b.#",
   "#..#....#",
   "##.A..#c#",
   "#########"
  ],
  "par": 24
 }
]
````

## starter/project.godot


````text
config_version=5
[application]
config/name="Two Lanterns - Starter"
run/main_scene="res://starter.tscn"
config/features=PackedStringArray("4.5","GL Compatibility")
[display]
window/size/viewport_width=1280
window/size/viewport_height=760
window/size/window_width_override=1152
window/size/window_height_override=684
window/stretch/mode="canvas_items"
window/stretch/aspect="keep"
[rendering]
renderer/rendering_method="gl_compatibility"
renderer/rendering_method.mobile="gl_compatibility"
environment/defaults/default_clear_color=Color(0.038,0.086,0.143,1)
````

## starter/README.md


````markdown
# 起始工程用法

用 Godot 4.5.1 标准版打开本目录中的 project.godot，按 F6 运行 starter.tscn 或按 F5 运行项目。命令行也可从上一级执行 godot --path starter。程序展示九张地图，按 Tab 循环换图。按方向键、WASD、F、H、Z、R 或 Enter，左栏回显指令。初始版本只做可视化和输入探测。

请先阅读随题提供的 brief/requirements.md。主场景转换按键，rules.gd 负责领域规则。四个待实现接口分别用于预测下一状态、检查目标、提交指令及求解。允许改造场景和输入布局。单独保留可测试的规则接口，最终成品应从第一关开始，移除开发用的 Tab 跳关。

所有数据在 maps.json。title 是显示名，tiles 是包含外墙的七行数据，par 是最短有效步数数值，用于显示成绩对照。未提供动作答案。项目不读取父目录。
````

## starter/rules.gd


````gdscript
extends RefCounted
var board_name:String
var layout:String
var state:Array
var history:Array
var win:=false

func load_map(item:Dictionary):
    board_name=item.title
    layout="".join(item.tiles)
    state=[layout.find("X"),layout.find("Y"),0,0]
    history=[]
    win=false

func result(before:Array,action:String) -> Array:
    # TODO Return the proposed full state; do not modify the argument.
    return before.duplicate()

func complete(s:Array) -> bool:
    # TODO Check all constraints, not the target tiles alone.
    return false

func command(action:String) -> bool:
    # TODO Validate the move and manage history and completion.
    return false

func solve() -> Dictionary:
    # TODO Compute the shortest continuation from the current state.
    return {"found":false,"moves":"","expanded":0}
````

## starter/starter.gd


````gdscript
extends Node2D
# A map viewer and input probe. No target logic or solution data.
const Model=preload("res://rules.gd")
const KEYS={KEY_LEFT:"L",KEY_A:"L",KEY_D:"R",KEY_RIGHT:"R",KEY_W:"U",KEY_UP:"U",KEY_S:"D",KEY_DOWN:"D",KEY_F:"F",KEY_Z:"Z",KEY_R:"RESET",KEY_H:"H",KEY_ENTER:"NEXT"}
var model=Model.new()
var boards:Array
var index:=0
var signal_name:="NONE"
func _ready():
    boards=JSON.parse_string(FileAccess.get_file_as_string("res://maps.json"))
    model.load_map(boards[index])
    queue_redraw()
func _input(e):
    if e is InputEventKey and e.pressed and not e.echo:
        if e.keycode==KEY_TAB:
            index=(index+1)%boards.size()
            model.load_map(boards[index])
            signal_name="MAP"
        elif KEYS.has(e.keycode):
            signal_name=KEYS[e.keycode]
            model.command(signal_name)
        queue_redraw()
func write_at(p:Vector2,s:String,size:int,col:Color):
    draw_string(ThemeDB.fallback_font,p,s,HORIZONTAL_ALIGNMENT_LEFT,-1,size,col)
func _draw():
    var warm=Color("#ffae60")
    var cold=Color("#65e3cd")
    var white=Color("#fff6df")
    write_at(Vector2(38,90),"TWO LANTERNS",34,white)
    write_at(Vector2(38,136),"MAP PREVIEW    /    %02d"%(index+1),20,cold)
    write_at(Vector2(38,190),model.board_name,25,white)
    write_at(Vector2(38,280),"TAB       Next map",21,white)
    write_at(Vector2(38,320),"INPUT    "+signal_name,21,warm)
    write_at(Vector2(38,406),"X  A  a  r     Sun",22,warm)
    write_at(Vector2(38,449),"Y  B  b  c     Mist",22,cold)
    write_at(Vector2(38,540),"Input probe only.",18,white)
    write_at(Vector2(38,577),"Implement rules and play.",18,white)
    for i in range(model.layout.length()):
        var p=Vector2(396+(i%9)*90,69+floori(i/9.0)*90)
        var t=model.layout[i]
        draw_rect(Rect2(p,Vector2(85,85)),Color("#304966") if t=="#" else Color("#193248"))
        var col=warm if t in ["X","A","a","r"] else cold if t in ["Y","B","b","c"] else Color("#9eb6c8")
        write_at(p+Vector2(32,54),t,31,col)
````

## starter/starter.tscn


````text
[gd_scene load_steps=2 format=3]

[ext_resource type="Script" path="res://starter.gd" id="1_board"]

[node name="MapWorkbench" type="Node2D"]
script = ExtResource("1_board")
````
