## README.md

```text
# 末班换乘 · Last Train

七号站台末班车关上了门，一位红帽旅客还想赶上。值班员从后方追来。他们先后跳过施工护栏。眼看卷帘就要落下，值班员从侧后方抓住旅客，把她扑倒在闸门前。

先看 07_output/LastTrain.mp4，再打开 01_project/LastTrain.blend。Blender 5.0.0，24 fps，1 到 720 帧，12 镜共 30.00 秒，按 25 元每秒计 750 元，客户看样后验收。按小键盘 0 切换相机。可用实体模式预览，默认关闭脚本自动执行。

## 复验

把主包及 S01 到 S12 共十二个原帧包解压到同一上级目录，合并 LastTrain。进入 LastTrain 目录，使用 Python 3.10+（不加 -O）和 Blender 5.0.0 后台命令执行。

    python 08_preview/check_delivery.py
    blender -b --factory-startup --disable-autoexec 01_project/LastTrain.blend --python-exit-code 1 --python 08_preview/inspect_scene.py
    blender -b --factory-startup --disable-autoexec 01_project/LastTrain.blend --python-exit-code 1 --python 08_preview/check_sight.py
    blender -b --factory-startup --disable-autoexec 01_project/LastTrain.blend -o //../check/LastTrain_###### -f 348

仅下载主包时，第一条命令请增加 --no-frames。它会核实主包和原帧清单，逐张原帧的文件验证要等解压齐全后执行。两个 Blender 检查和画面复渲可直接进行。

## 看动作

- F151–195 红帽旅客扭头确认身后的追赶者。
- F307–369 同一机位连续拍两次越障。前者第 324 帧越过护栏中心，后者第 348 帧跟上。
- F460–529 以 Nico.Palm.L.Pressure 对照 Kit 脊柱局部坐标的外套落点，连续 70 帧。查看 F477–496 失去支撑、前倾及落地。
- F529 卷帘落下。F530 后转俯视，再降低镜头。值班员松开手，旅客回头，列车已经离站。

shotlist.csv 给出每镜起止、相机、动作与抽查帧。08_preview/contact.jpg 为首中尾联系表，shots 为十二段小样，same_frame 为移到另一位置重开复渲的 36 对缩略对照。误差在 8 位显示值下计算，原帧全部保留 16 位 RGB。设备与降噪差异可能引起画面细节变化。制作及权属资料见 02_assets、03_cache 和 rights。
```

## 02_assets/INVENTORY.md

```text
# 人物、场景与道具

本工程用 Blender 5.0.0 制作。场景中有 1,274 个对象，文件含 51 个动作数据块、8 个集合、53 个材质。RIG.Nico 为蓝衣值班员，RIG.Kit 为红帽旅客，每人 15 根骨骼。帽檐、耳麦、手套、口袋、鞋底和表情控制器都可以单独选中。站台牌用几何笔画搭建。七节车厢共享 Model | Type H carriage，整体运动由 07 | Last train 控制。搜索 Door | Interlock、Air | ticket 和 CAM.S 可定位卷帘、散票和镜头。

所有模型、材质、镜头和动作在同一原生工程内。无外部纹理、HDRI、字体、链接库或必需插件。角色的姿态和骨骼可以单独选择并在动作编辑器内调整。动作较密集，改动时可选中一段关键帧整体移动，或在单独副本里修改动作程序并重新生成。

01_project/build_original.py 为可选重建脚本。复制到空目录，在该目录另开 Blender 5.0.0 后台进程执行下列命令。它会重置当前进程的场景，不能在有未保存工作的窗口里执行。

    blender -b --factory-startup --disable-autoexec --python-exit-code 1 --python build_original.py -- alt01

结果为 LastTrain_alt01.blend。正常看片、改动作或渲染均不需要运行制作脚本。
```

## 03_cache/README.md

```text
# 动作与测试边界

两人使用不同的起跑延迟、加速段、步频相位与推进距离。以脚底落点和膝盖弯曲方向解算下肢，越栏时收膝，着地时压低骨盆。值班员在 460–529 帧以左手抓住红衣旅客上背，两人前倾、腾起、支地、缓冲并停在卷帘前。

人物、纸片、列车、车门、闭锁闸、警示灯与相机均使用原生关键帧。列车为集合实例。飞纸用三维运动曲线与旋转表现压差，角色使用手工设计轨迹和解析关节解算，没有运行时物理解算、布料、流体、刚体、粒子、烟火或几何节点模拟，无需外置模拟缓存。

08_preview/inspect_scene.py 读取重开后的骨骼世界变换，复验四肢骨段长度、网格采样点离地高度、跨越护栏的净距、两人头部中心距离以及与卷帘的间距。08_preview/check_sight.py 沿机位光轴向前检测 0.70 米，另外检查指定镜头中关键落点的画幅位置。采样不能排除所有表面之间的穿插，需结合成片查看。
```

## 05_edit/assemble.py

```python
from pathlib import Path
import subprocess,sys,tempfile,os
root=Path(__file__).resolve().parents[1]
frames=sorted((root/'04_render').glob('S*/f_*.png'))
assert len(frames)==720 and all(p.name=='f_%06d.png'%i for i,p in enumerate(frames,1))
out=Path(sys.argv[1] if len(sys.argv)>1 else 'Rebuilt.mp4').resolve()
with tempfile.TemporaryDirectory() as d:
 with subprocess.Popen([os.getenv('FFMPEG','ffmpeg'),'-nostdin','-n','-loglevel','error','-f','image2pipe','-framerate','24','-c:v','png','-i','pipe:0','-frames:v','720','-c:v','libx264','-crf','17','-preset','fast','-pix_fmt','yuv420p','-an','-movflags','+faststart',str(out)],stdin=subprocess.PIPE)as proc:
  for p in frames:proc.stdin.write(p.read_bytes())
  proc.stdin.close()
  assert proc.wait()==0
print('Rebuilt',out.name)
```

## 05_edit/RECONSTRUCT.md

```text
# 成片重建

镜头由十二个绑定相机的 marker 依次接续，区间按 shotlist.csv 首尾均计。一条时间轴直接切镜，没有依赖额外剪辑、字体或合成工程。相对渲染目录是 04_render/continuous，提交时将 16 位原帧分入 S01 至 S12。

解开所有逐帧包后在 LastTrain 目录运行 Python 3.10+ 和带 libx264 的 FFmpeg。PATH 里找不到 FFmpeg 时请设置 FFMPEG 环境变量。输出名须未被占用。

    python 05_edit/assemble.py Rebuilt.mp4

程序按帧号顺序读 720 张原图，输出 24 fps 的 H.264。不同设备和编码器版本生成的封装字节可能不同。
```

## 06_audio/README.md

```text
本片静音。发车、追逐与闭锁信号由动作、灯光和站台标识交代。无外部声音依赖。
```

## 08_preview/check_delivery.py

```python
"""Python 3.10+ offline integrity check. Use after extracting all twelve shots."""
from pathlib import Path
import hashlib,json,csv,struct,sys
partial="--no-frames" in sys.argv
D=Path(__file__).resolve().parents[1]
m=json.loads((D/'manifest.json').read_text(encoding='utf8'))
assert m['fps']==24 and m['frames']==720 and m['blender']=='5.0.0'
items={x['path']:x for x in m['files']}
assert len(items)==len(m["files"])
for name,entry in items.items():
 if partial and name.startswith("04_render/"): continue
 p=(D/name).resolve()
 assert D in p.parents and p.is_file() and p.stat().st_size==entry['bytes'],name
 assert hashlib.sha256(p.read_bytes()).hexdigest()==entry['sha256'],name
print('SHA256 verified',sum(not partial or not k.startswith('04_render/') for k in items),'of',len(items))
shots=list(csv.DictReader((D/'shotlist.csv').open(encoding='utf-8-sig')))
assert len(shots)==12
idx=0
for shot in shots:
 lo=int(shot['start']);hi=int(shot['end']);k=shot['shot']
 assert lo==idx+1<=hi and abs((hi-lo+1)/24-float(shot['seconds']))<1e-7
 assert '08_preview/shots/'+k+'.mp4' in items
 if not partial:assert len(list((D/'04_render'/k).glob('f_*.png')))==hi-lo+1
 for idx in range(lo,hi+1):
  f='04_render/%s/f_%06d.png'%(k,idx)
  assert f in items,f
  if partial:continue
  with open(D/f,'rb') as p:
   assert p.read(8)==b'\x89PNG\r\n\x1a\n';p.seek(16);assert struct.unpack('>IIBB',p.read(10))==(1280,720,16,2)
 print(k,lo,hi,'checked')
assert idx==720 and len(list(D.rglob('*.blend')))==1
assert len(list((D/'08_preview'/'same_frame').glob('*.jpg')))==36
print('PASS compact review set. Full-resolution frame files not checked.' if partial else 'PASS 720 RGB16 frames / 24 fps / 30 seconds / 12 shots / 36 rerender pairs')
```

## 08_preview/check_sight.py

```python
"""Sample sight lines and image-space landmarks after loading the master."""
import bpy
from bpy_extras.object_utils import world_to_camera_view
from mathutils import Vector
sc=bpy.context.scene
cuts=sorted(sc.timeline_markers,key=lambda x:x.frame)
minima={};seen={};samples=[];tags={}
for f in range(1,721):
    sc.frame_set(f)
    c=next(x.camera for x in reversed(cuts)if x.frame<=f)
    origin=c.matrix_world.translation
    look=c.matrix_world.to_3x3()@Vector((0,0,-1))
    g=bpy.context.evaluated_depsgraph_get()
    hit,pos,normal,face,ob,m=sc.ray_cast(g,origin,look,distance=.70)
    if hit:samples.append((f,ob.name,round((pos-origin).length,3)))
    def check(name,point):
        v=world_to_camera_view(sc,c,point)
        a=min(v.x,1.-v.x,v.y,1.-v.y)
        k=(name,c.name)
        seen[k]=seen.get(k,0)+int(a>=0 and v.z>0)
        minima[k]=min(minima.get(k,(100.0,0)),(round(a,4),f))
        tags[k]=tags.get(k,0)+1
    for n in ['Nico','Kit']:
        bones=sc.objects['RIG.'+n].pose.bones
        if (19<=f<98 or 196<=f<261 or 307<=f<=369 or 419<=f<=720 or (98<=f<=150 and n=='Nico') or (151<=f<=195 and n=='Kit') or (261<=f<=306 and n=='Kit')):
            check(n+' head',bones['Head'].matrix.translation)
        if 49<=f<=97 or 196<=f<=260 or 307<=f<=369 or 467<=f<=529:
            for b in ('.R','.L'):
                check(n+' boot'+b,bones['Boot'+b].matrix.translation)
    if 460<=f<=529:
        check('Stop',sc.objects['Nico.Palm.L.Pressure'].matrix_world.translation)
for k in sorted(tags):print(k,seen[k],tags[k],minima[k])
print('Near geometry hits',len(samples),samples[:6])
print('Framing exceptions',[(k,t-seen[k])for k,t in tags.items()if seen[k]<t])
assert not samples and all(tags[k]==seen[k]for k in tags)
print('PASS optical centre clear for 0.70 m, all 720 frames. Projected landmarks within crop',sum(tags.values()))
```

## 08_preview/inspect_scene.py

```python
import bpy, math
s=bpy.context.scene
o=bpy.data.objects
for n in ('Nico','Kit'):
    assert len(o['RIG.'+n].data.bones)==15
m=sorted(s.timeline_markers,key=lambda x:x.frame)
print('Scene',s.name,'version',bpy.app.version_string,'objects',len(s.objects),'actions',len(bpy.data.actions),'collections',len(bpy.data.collections),'materials',len(bpy.data.materials))
print('Cuts',[(k.name,k.frame,k.camera.name)for k in m])
assert [k.frame for k in m]==[1,49,98,151,196,261,307,370,419,467,530,608]
assert all(k.camera.name=='CAM.S%02d'%i and k.camera.animation_data and k.camera.animation_data.action for i,k in enumerate(m,1))
assert not bpy.utils.blend_paths(absolute=True,packed=False)and not bpy.data.libraries and not bpy.data.texts
assert s.unit_settings.system=='METRIC' and s.unit_settings.scale_length==1.0
r=s.render
assert r.engine=='CYCLES' and s.cycles.samples==32 and r.image_settings.file_format=='PNG' and r.image_settings.color_depth=='16'
assert (r.resolution_x,r.resolution_y,r.resolution_percentage,r.fps,r.fps_base,s.frame_start,s.frame_end)==(1280,720,100,24,1.,1,720)
print('Relative path',r.filepath,'Cycles',s.cycles.samples,s.view_settings.view_transform,s.view_settings.look,s.view_settings.exposure)
print('External file paths',len(bpy.utils.blend_paths(absolute=True,packed=False)),'linked libraries',len(bpy.data.libraries),'scripts',len(bpy.data.texts))
assert r.filepath.startswith('//') and s.view_settings.view_transform=='AgX'


import numpy as np
from mathutils import Vector as V
from collections import defaultdict
sc=s
s.frame_set(1)
limbsets=defaultdict(list)
deps=bpy.context.evaluated_depsgraph_get()
for obj in s.objects:
    if obj.type!='MESH' or obj.parent_type!='BONE' or not obj.parent: continue
    if obj.parent.name not in ('RIG.Kit','RIG.Nico'):continue
    role=obj.parent.name[4:]; bone=obj.parent_bone
    x=obj.evaluated_get(deps)
    xyz=np.empty(len(x.data.vertices)*3,np.float32)
    x.data.vertices.foreach_get('co',xyz)
    world=obj.parent.pose.bones[bone].matrix.inverted()@x.matrix_world
    xyzw=np.column_stack((xyz.reshape((-1,3)),np.ones(len(xyz)//3,dtype=np.float32)))
    limbsets[role,bone].append(np.array(world,dtype=np.float32)@xyzw.T)
limbsets={k:np.ascontiguousarray(np.hstack(v))for k,v in limbsets.items()}
assert len(limbsets)==30
gaps=[];steps=[];last={};hold=[];bar=[];floor=[];heads=[];pairs=[];block=[]
for f in range(1,721):
    sc.frame_set(f)
    assert s.camera==max((q for q in m if q.frame<=f),key=lambda q:q.frame).camera
    bones={n:o['RIG.'+n].pose.bones for n in ('Kit','Nico')}
    N=bones['Nico'];K=bones['Kit']
    if 460<=f<=529:
        w=o['Nico.Palm.L.Pressure'].matrix_world.translation
        u=K['Spine'].matrix@V((-.199,-.103,.244))
        hold.append(((w-u).length,f))
    heads.append(((N['Head'].matrix.translation-K['Head'].matrix.translation).length,f))
    for (role,bone),v in limbsets.items():
        p=bones[role][bone].matrix
        k=role+':'+bone
        q=p.to_quaternion()
        if k in last:
            a=math.degrees(last[k].rotation_difference(q).angle)
            steps.append((min(a,360-a),f,k))
        last[k]=q.copy()
        A=np.array(p,dtype=np.float32)
        z=A[2]@v
        floor.append((float(z.min()),f,k))
        if 298<=f<=369:
            x=A[0]@v
            hit=z[np.abs(x-28.882)<=.187]
            if len(hit):bar.append((float(hit.min())-.502,f,k))
        if f>=467:
            x=A[0]@v;block.append((50.594-float(x.max()),f,k))
    for n,G in bones.items():
        for t in ['.R','.L']:
            for j1,j2,dist in [('Arm','Sleeve',.32),('Sleeve','Palm',.296),('Thigh','Leg',.395),('Leg','Boot',.39)]:
                gap=(G[j1+t].matrix.translation-G[j2+t].matrix.translation).length
                gaps.append((abs(gap-dist),f,n,j1+t))
    if f in [1,80,301,324,348,460,477,495,529,720]:
        pairs.append((f,*(tuple(round(u,3)for u in g['Hips'].matrix.translation)for g in (N,K))))
print('Hips (Nico then Kit)',pairs)
print('Hurdle',min(bar),'head separation',min(heads),'shutter clearance',min(block))
print('Minimum by part',[(k,round(z,5),f)for k,(z,f) in sorted((k,min((z,f)for z,f,g in floor if g==k))for k in last) if z<.04])
print('Palm to jacket target max',max(hold),'worst bone distance variation',max(gaps))
print('Max angular step',max(steps),'max numeric hold count',len(hold))
assert min(bar)[0]>.01 and min(heads)[0]>.55 and min(block)[0]>.2 and max(gaps)[0]<.0001 and max(steps)[0]<45
assert len(hold)==70 and max(hold)[0]<.0001 and min(floor)[0]>-.001
print('PASS 720 frames / 12 cuts / 30 bones / 70 consecutive grip samples. Measurements in metres and degrees.')
```

## 01_project/build_original.py

```python
"""LAST TRAIN / Platform Seven, an original action short.
Blender 5.0.0, metric world, frame rate of 24 fps.
Run in a clean background instance. The result needs no scripts at runtime.
"""
import bpy, bmesh, math, random, sys
from pathlib import Path
from math import pi,sin,cos,exp,sqrt,radians,atan2
from mathutils import Vector,Matrix,Euler
V=Vector
rand=random.Random(2048)
bpy.ops.wm.read_factory_settings(use_empty=True)
sc=bpy.context.scene
D=Path(__file__).resolve().parent
opts=sys.argv[sys.argv.index('--')+1:] if '--' in sys.argv else []
VERSION=opts[0] if opts else 'film'
assert VERSION.replace('_','').isalnum()
sc.name='Last Train | Track 07'
sc.frame_start=1; sc.frame_end=720
sc.unit_settings.system='METRIC'
sc.unit_settings.scale_length=1
sc.render.engine='CYCLES'
sc.cycles.samples=32;sc.cycles.use_denoising=True
sc.cycles.max_bounces=4
sc.cycles.diffuse_bounces=2
sc.cycles.glossy_bounces=2
sc.cycles.use_adaptive_sampling=True
sc.cycles.adaptive_threshold=.036
r=sc.render
r.resolution_x=1280;r.resolution_y=720;r.resolution_percentage=100
r.fps=24;r.fps_base=1
r.image_settings.file_format='PNG';r.image_settings.color_mode='RGB';r.image_settings.color_depth='16'
r.filepath='//../04_render/continuous/LastTrain_'
r.film_transparent=False
r.dither_intensity=.0
r.use_motion_blur=True;r.motion_blur_shutter=.274
sc.view_settings.view_transform='AgX'
sc.view_settings.look='AgX - Medium High Contrast'
def col(name):
    c=bpy.data.collections.new(name);sc.collection.children.link(c)
    return c
SET=col('ARCH | Departure hall')
FAR=col('RAIL | Line 7')
CAM=col('CAM Shot cameras')
LIT=col('LGT Night service')
PR=col('PROP Turnstile')
def rgb(h):
    h=h.strip('#')
    def lin(n):
        n=int(n,16)/255
        return n/12.92 if n<=.04045 else ((n+.055)/1.055)**2.4
    return tuple(lin(h[i:i+2])for i in [0,2,4])+(1.,)
def mat(label,h,rough=.5,metal=0,em=0,noise=0):
    m=bpy.data.materials.new(label)
    m.use_nodes=True;m.diffuse_color=rgb(h)
    n=m.node_tree.nodes; link=m.node_tree.links.new
    p=n.get('Principled BSDF'); p.inputs['Base Color'].default_value=rgb(h)
    p.inputs['Roughness'].default_value=rough;p.inputs['Metallic'].default_value=metal
    if em:
        p.inputs['Emission Color'].default_value=rgb(h)
        p.inputs['Emission Strength'].default_value=em
    if noise:
        t=n.new('ShaderNodeTexNoise');t.inputs['Scale'].default_value=noise
        t.inputs['Detail'].default_value=2.0;t.location=(-600,-120)
        b=n.new('ShaderNodeBump');b.inputs['Strength'].default_value=.16;b.inputs['Distance'].default_value=.008
        b.location=(-340,-120)
        link(t.outputs['Fac'],b.inputs['Height']);link(b.outputs['Normal'],p.inputs['Normal'])
    return m
def mesh(name,vs,fs,m,c,smooth=True,sub=0):
    me=bpy.data.meshes.new(name);me.from_pydata(vs,[],fs);me.update()
    if m:me.materials.append(m)
    for p in me.polygons:p.use_smooth=smooth
    ob=bpy.data.objects.new(name,me);c.objects.link(ob)
    if sub:
        mod=ob.modifiers.new('Soft edges','SUBSURF');mod.levels=1;mod.render_levels=sub
    return ob
def egg(name,p,s,m,c=SET,rot=(0,0,0),taper=0.,seg=24,sub=1):
    # Shaped ellipsoid with quad bands and small polar caps.
    a,b,d=s;vs=[];fs=[];rows=14
    for j in range(1,rows):
        v=pi*(j/rows-.5);q=cos(v)*(1-taper*sin(v))
        for i in range(seg):
            u=2*pi*i/seg
            vs.append((a*q*cos(u),b*q*sin(u),d*sin(v)))
    for j in range(rows-2):
        for i in range(seg):
            l=j*seg+i;z=j*seg+(i+1)%seg
            fs.append((l,z,z+seg,l+seg))
    fs.append(tuple(reversed(range(seg))));fs.append(tuple(range(len(vs)-seg,len(vs))))
    o=mesh(name,vs,fs,m,c,True,sub);o.location=p;o.rotation_euler=rot;return o
def lathe(name,p,rings,m,c=SET,seg=32,sub=1):
    vs=[];fs=[]
    for j,(z,rx,ry,dx) in enumerate(rings):
        for i in range(seg):
            u=2*pi*i/seg;vs.append((dx+rx*cos(u),ry*sin(u),z))
            if j:
                x=(j-1)*seg+i;y=(j-1)*seg+(i+1)%seg
                fs.append((x,y,y+seg,x+seg))
    fs.extend([tuple(reversed(range(seg))),tuple(range(len(vs)-seg,len(vs)))])
    ob=mesh(name,vs,fs,m,c,True,sub);ob.location=p;return ob
def tube(name,pts,rad,m,c=SET,closed=False):
    cr=bpy.data.curves.new(name,'CURVE');cr.dimensions='3D';cr.bevel_depth=rad;cr.bevel_resolution=3;cr.resolution_u=10
    sp=cr.splines.new('BEZIER');sp.bezier_points.add(len(pts)-1)
    for bp,p in zip(sp.bezier_points,pts):
        bp.co=p;bp.handle_left_type=bp.handle_right_type='AUTO'
    sp.use_cyclic_u=closed;cr.use_fill_caps=True;cr.materials.append(m)
    ob=bpy.data.objects.new(name,cr);c.objects.link(ob);return ob
def key(ob,field,value,frame):
    setattr(ob,field,value);ob.keyframe_insert(data_path=field,frame=frame)
def obj(name,data,c):
    t=bpy.data.objects.new(name,data);c.objects.link(t);return t
def aim(cam,look):
    cam.rotation_euler=(V(look)-cam.location).to_track_quat('-Z','Y').to_euler()
def smooth(t):
    t=min(1,max(t,0));return t*t*(3-2*t)
def win(f,a,b):return smooth((f-a)/(b-a))
def bump(f,a,b,k):
    return win(f,a,b)*(1-win(f,b,k))
def ds(v):return tuple(radians(i)for i in v)

# All distances authored in metres. XYZ +X is an upright character's forward.
from mathutils import Quaternion
from math import hypot,acos,floor
I=Matrix.Identity(3)
X,Y,Z=V((1,0,0)),V((0,1,0)),V((0,0,1))
def rot(x=0,y=0,z=0):return Euler(ds((x,y,z)),'XYZ').to_matrix()
def matrix(p,r=I):
    u=r.to_4x4()
    u.translation=p
    return u
def lookz(a,b,front=X):
    z=(V(b)-V(a)).normalized()
    x=front-z*front.dot(z)
    if x.length<.0001:x=Y-z*z.dot(Y)
    x.normalize()
    y=z.cross(x).normalized()
    return Matrix((x,y,z)).transposed()
def mix(a,b,t):return a+(b-a)*t
def ease(t):return smooth(t)
def ease3(t):return t*t*t*(10+t*(-15+6*t))
def seq(f,keys):
    if f<=keys[0][0]:return keys[0][1]
    for (a,x),(b,y) in zip(keys,keys[1:]):
        if a<=f<=b:return mix(x,y,win(f,a,b))
    return keys[-1][1]
def vec(f,keys):
    return V([seq(f,[(pt[0],pt[j])for pt in keys])for j in (1,2,3)])
def blendrot(a,b,t):return a.to_quaternion().slerp(b.to_quaternion(),t).to_matrix()
def shove(t,pairs):
    # Piecewise C1 monotone cubic with harmonic mean interior speeds.
    if t<=pairs[0][0]:return pairs[0][1]
    if t>=pairs[-1][0]:return pairs[-1][1]
    i=next(i for i in range(len(pairs)-1)if pairs[i+1][0]>=t)
    d=[(y-x)/(b-a)for(a,x),(b,y)in zip(pairs,pairs[1:])]
    slope=lambda k:0. if k==0 or k==len(pairs)-1 or d[k]*d[k-1]<=0 else 2*d[k-1]*d[k]/(d[k-1]+d[k])
    a,x=pairs[i];b,y=pairs[i+1];s=(t-a)/(b-a)
    return mix(x,y,ease(s))+(b-a)*(slope(i)*s*(1-s)**2-slope(i+1)*s*s*(1-s))
def box(name,p,size,m,c=SET,b=.0,r=(0,0,0),steps=3):
    x,y,z=[n*.5 for n in size]
    pts=[(x*s,y*t,z*u) for u in [-1,1]for s,t in [(-1,-1),(1,-1),(1,1),(-1,1)]]
    faces=[(3,2,1,0),(4,5,6,7)]+[(i,(i+1)%4,4+(i+1)%4,i+4)for i in range(4)]
    o=mesh(name,pts,faces,m,c,False)
    o.location=p;o.rotation_euler=r
    if b:
        bmod=o.modifiers.new('Rolled edges','BEVEL')
        bmod.width=min(min(size)*.49,b);bmod.segments=steps;bmod.harden_normals=True
        weight=o.modifiers.new('Face normals','WEIGHTED_NORMAL');weight.keep_sharp=True
    return o
def cyl(name,p,diam,length,m,c=SET,rot=(0,0,0),b=.003,n=24):
    a=diam/2;z=length/2
    rings=[(-z,a,a,0),(z,a,a,0)]
    o=lathe(name,p,rings,m,c,n,0)
    o.rotation_euler=rot
    for face in o.data.polygons:face.use_smooth=len(face.vertices)==4
    if b>0:
        mod=o.modifiers.new('Radius','BEVEL');mod.width=min(a*.32,z*.7,b);mod.segments=3
        mod.harden_normals=True
    return o
def link(name,a,b,d,m,c=SET,bevel=.001,n=16):
    x,y=V(a),V(b)
    return cyl(name,(x+y)*.5,d,(y-x).length,m,c,(y-x).to_track_quat('Z','Y').to_euler(),bevel,n)
def beam(name,a,b,d,m,c=SET,w=None,bevel=.003):
    x,y=V(a),V(b)
    return box(name,(x+y)*.5,(w or d,d,(y-x).length),m,c,bevel,(y-x).to_track_quat('Z','Y').to_euler())
def tor(name,p,r1,r2,m,c=SET,r=(0,0,0),n=40):
    v=[];fs=[]
    for j in range(n):
        a=2*pi*j/n
        for k in range(10):
            b=2*pi*k/10
            rr=r1+cos(b)*r2
            v.append((rr*cos(a),rr*sin(a),r2*sin(b)))
            s=j*10+k;t=(j+1)%n*10+k
            fs.append((s,t,(j+1)%n*10+(k+1)%10,j*10+(k+1)%10))
    o=mesh(name,v,fs,m,c,True);o.location=p;o.rotation_euler=r;return o
def profile(name,rows,m,c=SET,sub=1,n=28,p=(0,0,0)):
    return lathe(name,p,[(z,rx,ry,dx)for z,rx,ry,dx in rows],m,c,n,sub)
def anchor(o,par):
    o.parent=par
    return o
def point_parent(name,c,par=None):
    o=obj(name,None,c)
    o.empty_display_type='PLAIN_AXES';o.empty_display_size=.07
    if par:o.parent=par
    return o
def locrot(o,frame,p,r):
    key(o,'location',p,frame)
    o.rotation_mode='QUATERNION'
    q=r.to_quaternion()
    if q.dot(o.rotation_quaternion)<0:q.negate()
    key(o,'rotation_quaternion',q,frame)
def fn(n,a,b):
    return set(range(a,b+1,n))|{a,b}

# Woven cotton in object space, glazing, electrostatic paint, cast alloy and rubber.
def surface(name,color,rough,metal=0.,grain=.002,depth=.0003,mottle=.0):
    m=mat(name,color,rough,metal)
    nd=m.node_tree.nodes;connect=m.node_tree.links.new
    p=nd.get('Principled BSDF')
    tex=nd.new('ShaderNodeTexCoord');tex.location=(-930,-200)
    small=nd.new('ShaderNodeTexNoise');small.location=(-670,-175)
    small.inputs['Scale'].default_value=1/grain;small.inputs['Detail'].default_value=2.35
    connect(tex.outputs['Object'],small.inputs['Vector'])
    if depth:
        bump=nd.new('ShaderNodeBump');bump.location=(-245,-240)
        bump.inputs['Distance'].default_value=depth;bump.inputs['Strength'].default_value=.22
        connect(small.outputs['Fac'],bump.inputs['Height']);connect(bump.outputs['Normal'],p.inputs['Normal'])
    remap=nd.new('ShaderNodeMapRange');remap.location=(-410,100)
    remap.inputs['To Min'].default_value=max(0,rough-.12);remap.inputs['To Max'].default_value=min(.98,rough+.12)
    connect(small.outputs['Fac'],remap.inputs[0]);connect(remap.outputs[0],p.inputs['Roughness'])
    if mottle:
        big=nd.new('ShaderNodeTexNoise');big.location=(-690,410)
        big.inputs['Scale'].default_value=2.3;big.inputs['Detail'].default_value=5
        connect(tex.outputs['Object'],big.inputs['Vector'])
        ramp=nd.new('ShaderNodeValToRGB');ramp.location=(-385,410)
        for k,i in enumerate(ramp.color_ramp.elements):i.color=tuple(j*(1+(2*k-1)*mottle)for j in rgb(color)[:3])+(1,)
        connect(big.outputs['Fac'],ramp.inputs[0]);connect(ramp.outputs[0],p.inputs['Base Color'])
    return m
DARK=mat('Ink rubber','102034',.43)
RUBBER=surface('Non slip grips','17232F',.57,grain=.003,depth=.00055)
LEATHER=surface('Waxed boot leather','624036',.52,grain=.004,depth=.0008)
GLOVES=surface('Saffron grain leather','F6CE72',.52,grain=.004)
PATCH=surface('Cordura corners','24324A',.54,grain=.004)
SLEEVE=surface('Deep indigo twill','2D4258',.69,grain=.0025,depth=.00061)
SLATE=surface('Blue canvas work pants','314A62',.69,grain=.0027)
BONE=mat('Ivory enamel','F9EFD5',.3)
TRIM=mat('High visibility tape','FCF0B7',.32,.17,.19)
COP=surface('Ribbed anodized aluminium','C57341',.35,.53,grain=.0025,depth=.00014)
STEEL=surface('Brushed steel','9AADB3',.29,.83,grain=.0016,depth=.00016)
IRON=surface('Blackened steel','344254',.34,.71,.003,.00026,.22)
NAVY=surface('Blue powder coat','214059',.36,.46,.003,.00036,.21)
SUN=surface('Amber chassis paint','F4A32D',.33,.28,.005,.00042,.11)
WARN=mat('Safety red','ED4223',.28,.18)
RUST=surface('Orange coated rack','C25732',.42,.26,.005,.0005,.16)
VERM=surface('Transit jacket','174272',.61,0,.0026,.0004)
CYAN=surface('Speedway anorak','C21B48',.61,0,.0025,.00054)
OCH=mat('Twill cap','2F4A73',.25,.12)
AQUA=mat('Jade helmet panel','148389',.26,.1)
INSET=mat('Helmet gasket','1A2E39',.48)
SAND=surface('Chipboard panels','D19B68',.68,0,.014,.00088,.31)
PAPER=mat('Paper label','FFF2D9',.64)
LED=mat('Glowing red signal','FF391B',.28,.12,4.0)
COOL=mat('Display glass','6BFFF0',.21,.08,2.25)
GLOW=mat('Strip lamps','FFE3B7',.28,.05,5)
GOLD=mat('Reflector gold','FFB632',.29,.3,.12)
EYE=mat('Iris','402231',.19)
PUPIL=mat('Pupil','0C1425',.14)
CATCH=mat('Eye glint','FFFFFF',.18,0,.65)
LIP=mat('Lip crease','622C2D',.57)
INSIDE=mat('Mouth interior','401E2A',.53)
TONGUE=mat('Mouth blush','DB7163',.62)

class Person:
    def __init__(self,label,guard):
        self.a=guard
        self.label=label
        self.c=c=col('CHR | '+label)
        arm=bpy.data.armatures.new(label+'.Deform')
        self.rig=obj('RIG.'+label,arm,c)
        arm.display_type='STICK'
        # Uniform-length motion controls. The rig is solvable FK with baked IK results.
        spec={'Hips':((0,0,.82),None),'Spine':((0,0,.87),'Hips'),'Head':((0,0,1.43),'Spine')}
        for side in (-1,1):
            t='.R' if side<0 else '.L'
            spec['Thigh'+t]=((0,side*.107,.82),'Hips')
            spec['Leg'+t]=((0,side*.12,.465),'Thigh'+t)
            spec['Boot'+t]=((0,side*.12,.108),'Leg'+t)
            spec['Arm'+t]=((0,side*.211,1.18),'Spine')
            spec['Sleeve'+t]=((0,side*.235,.91),'Arm'+t)
            spec['Palm'+t]=((.05,side*.24,.62),'Sleeve'+t)
        self.spec=spec
        self.last={}
        bpy.context.view_layer.objects.active=self.rig
        self.rig.select_set(True)
        bpy.ops.object.mode_set(mode='EDIT')
        for name,(point,up) in spec.items():
            bone=arm.edit_bones.new(name)
            bone.head=V(point)
            bone.tail=V(point)+Y*.096
            if up:bone.parent=arm.edit_bones[up]
        bpy.ops.object.mode_set(mode='OBJECT')
        self.rig.select_set(False)
        for k in self.rig.pose.bones:
            k.rotation_mode='QUATERNION'
        self.jacket=VERM if guard else CYAN
        self.helmet=OCH if guard else BERRY
        self.hair=surface(label+' curls','382C36' if guard else '452039',.62,0,.004,.0006)
        self.skin=surface(label+' skin','C67751' if guard else 'FFD4AC',.54,0,.004,.00012)
        self.rosy=mat(label+' cheeks','B15843' if guard else 'E59072',.61)
        self.iris=mat(label+' eyes','482733' if guard else '3A5251',.2)
        self.pants=SLATE if guard else PANTS
        self.head_rig=[];self.lids={};self.brows={};self.gaze={}
        self.make_suit()
        self.make_head()
        for side in [-1,1]:
            self.make_leg(side)
            self.make_arm(side)
        self.rig['Controls']='Pelvis, spine, head and two solved forearm / foot chains. Euler-free local transforms on the pose bones.'
    def mount(self,part,o):
        o.name=self.label+'.'+part+'.'+o.name
        o.parent=self.rig;o.parent_type='BONE';o.parent_bone=part
        o.matrix_parent_inverse=Matrix.Translation(-.096*Y)
        return o
    def make_suit(self):
        c=self.c
        mount=lambda k:self.mount('Hips',k)
        mount(egg('Trouser yoke',(0,0,.017),(.153,.226,.141),self.pants,c))
        mount(profile('Belt',[(-.002,.16,.209,0),(.006,.175,.218,0),(.057,.175,.218,0),(.067,.16,.209,0)],RUBBER,c))
        mount(box('Buckle',(.173,0,.035),(.023,.098,.056),STEEL,c,.008))
        mount(box('Latch',(.185,0,.035),(.012,.066,.034),DARK,c,.003))
        for d in [-1,1]:
            mount(box('Belt loop',(.059,.199*d,.034),(.032,.028,.069),self.pants,c,.005))
        m=lambda o:self.mount('Spine',o)
        m(profile('Work jacket',[(-.007,.135,.183,0),(.012,.154,.212,0),(.08,.155,.202,.003),(.195,.172,.225,.005),(.304,.16,.229,0),(.364,.137,.241,-.009),(.397,.11,.186,-.015),(.425,.093,.112,-.013)],self.jacket,c,2))
        m(profile('Gilet',[(.016,.151,.202,0),(.024,.171,.225,0),(.045,.171,.225,0),(.118,.169,.22,.003),(.228,.187,.232,.0),(.333,.16,.243,-.008),(.372,.152,.247,-.008),(.395,.137,.22,-.007),(.42,.11,.147,-.012)],self.jacket,c,2))
        self.trim(m,c)
        m(tube('Zip',[ (.179,0,.03),(.177,0,.109),(.187,0,.222),(.157,0,.34),(.132,0,.405)],.008,DARK,c))
        m(box('Zip pull',(.177,-.001,.333),(.018,.014,.048),STEEL,c,.004,(0,-.3,0)))
        m(cyl('Neck',(-.012,0,.464),.173,.197,self.skin,c,b=.022))
        for j in range(3):
            m(tor('Loose collar',(-.011,0,.418+j*.015),.11-j*.003,.026,PATCH,c,(0,.08,0)))
    def make_leg(self,d):
        c=self.c;t='.R' if d==-1 else '.L'
        a=lambda o:self.mount('Thigh'+t,o)
        a(profile('Trouser leg',[(-.025,.073,.076,0),(.015,.108,.107,0),(.087,.105,.112,0),(.174,.098,.101,0),(.274,.09,.095,.003),(.333,.088,.088,.008),(.357,.083,.083,.006),(.38,.066,.062,0)],self.pants,c))
        a(box('Side pocket',(0,.094*d,.176),(.127,.036,.14),self.jacket,c,.015))
        a(box('Pocket flap',(0,.112*d,.144),(.131,.025,.061),PATCH,c,.01))
        a(box('Safety label',(.031,.127*d,.153),(.04,.005,.015),GOLD if self.a else AQUA,c,.002))
        a(egg('Knee',(0,0,.385),(.089,.086,.092),self.pants,c))
        a(egg('Kneepad',(.064,0,.37),(.052,.078,.09),RUBBER,c))
        b=lambda o:self.mount('Leg'+t,o)
        b(profile('Gaiter',[(-.02,.062,.066,0),(.038,.081,.084,0),(.12,.09,.085,-.009),(.203,.079,.078,-.008),(.249,.078,.079,.002),(.262,.089,.089,0),(.299,.085,.083,0),(.326,.064,.073,0)],self.pants,c))
        b(cyl('Reflective band',(0,0,.252),.166,.031,TRIM,c,b=.004))
        b(cyl('Gaiter seam',(0,0,.306),.154,.031,LEATHER,c))
        b(cyl('Binding',(0,0,.334),.167,.063,RUBBER,c,b=.015))
        boot=lambda o:self.mount('Boot'+t,o)
        boot(profile('Toe boot',[(-.080,.148,.083,.056),(-.065,.163,.088,.057),(-.033,.169,.084,.06),(.018,.145,.082,.041),(.045,.091,.08,.004),(.09,.085,.08,-.009),(.117,.075,.074,-.007)],LEATHER,c,2))
        boot(box('Sole',(.055,0,-.080),(.317,.173,.049),RUBBER,c,.023,steps=4))
        for n in range(7):
            boot(box('Tread',(-.071+n*.041,0,-.104),(.025,.158,.008),DARK,c,.003))
        boot(egg('Scuff cap',(.158,0,-.033),(.069,.083,.05),DARK,c))
        for n in range(3):
            boot(tube('Lace',[(.051+.018*n,-.079,.018-.012*n),(.07+.02*n,0,.064-.009*n),(.051+.018*n,.079,.018-.012*n)],.006,GLOVES,c))
        boot(box('Heel pull',(-.083,0,.028),(.026,.094,.082),RUBBER,c,.008))
    def make_arm(self,d):
        c=self.c;t='.R' if d==-1 else '.L'
        a=lambda o:self.mount('Arm'+t,o)
        a(egg('Shoulder',(0,0,.028),(.099,.095,.117),self.jacket,c))
        a(profile('Upper sleeve',[(-.014,.057,.067,0),(.047,.093,.092,0),(.129,.094,.091,.003),(.193,.087,.081,0),(.255,.073,.076,-.004),(.293,.08,.074,0),(.319,.066,.065,0)],self.jacket,c))
        a(cyl('Sleeve patch',(0,0,.113),.197,.051,self.jacket,c,b=.011))
        a(cyl('Hi viz arm tape',(0,0,.145),.197,.016,TRIM,c))
        a(egg('Elbow',(0,0,.307),(.077,.071,.076),self.jacket,c))
        f=lambda o:self.mount('Sleeve'+t,o)
        f(profile('Forearm',[(-.012,.064,.067,0),(.031,.081,.076,0),(.062,.087,.083,.005),(.083,.079,.081,0),(.155,.067,.066,.002),(.224,.057,.059,0),(.259,.059,.059,0),(.288,.047,.05,0)],self.jacket,c))
        f(cyl('Reflector',(0,0,.209),.131,.021,TRIM,c,b=.005))
        f(cyl('Cuff',(0,0,.255),.131,.068,RUBBER,c,b=.015))
        f(cyl('Binding',(0,0,.266),.134,.016,self.jacket,c,b=.006))
        m=lambda o:self.mount('Palm'+t,o)
        m(egg('Glove',(0.046,0,.002),(.073,.055,.04),GLOVES,c))
        m(box('Palm grip',(.068,0,-.027),(.064,.087,.025),RUBBER,c,.011))
        m(box('Back seam',(.044,0,.035),(.048,.067,.012),LEATHER,c,.006))
        m(egg('Thumb',(.054,-d*.054,-.014),(.045,.022,.022),GLOVES,c,(0,.26,-d*.57)))
        for i in range(4):
            length=[.060,.068,.064,.054][i]
            yy=(i-1.5)*.024*d
            m(egg('Finger',(.09+length*.36,yy,-.004),(length*.61,.0145,.017),GLOVES,c,(0,.20,d*(i-1.5)*.05),seg=14))
            m(egg('Grip tip',(.075+length*.94,yy,-.017),(.019,.014,.018),LEATHER,c,(0,.32,0),seg=12))
        o=m(point_parent('Pressure',c));o.location=(.068,0,-.0395)
    def make_head(self):
        c=self.c
        add=lambda o:self.mount('Head',o)
        bind=lambda o,p:anchor(o,p)
        # A continuous jaw and cheek silhouette; central head pivot at eye height.
        add(profile('Head form',[(-.215,.043,.069,.053),(-.206,.107,.116,.044),(-.174,.154,.159,.029),(-.121,.181,.197,.019),(-.078,.195,.218,.012),(-.015,.197,.223,0),(.061,.203,.227,-.011),(.143,.192,.207,-.011),(.19,.12,.155,-.01),(.226,.049,.081,-.01)],self.skin,c,2,36))
        for d in (-1,1):
            add(egg('Ear',(-.023,.221*d,-.051),(.052,.046,.061),self.skin,c))
            add(egg('Concha',(-.022,.252*d,-.052),(.029,.018,.037),self.rosy,c))
            add(egg('Cheek',(.163,.123*d,-.078),(.017,.044,.023),self.rosy,c,(0,0,.58*d)))
            for j in range(3):
                add(egg('Freckle',(.181-.009*j,d*(.108+.013*j),-.075+.009*(j%2)),(.003,.004,.004),LIP,c,seg=12,sub=0))
        add(egg('Nose',(.207,0,-.071),(.04,.041,.031),self.skin,c,(0,.24,0),-.16))
        for d in [-1,1]:
            t='.R' if d==-1 else '.L'
            base=add(point_parent('Eye bean'+t,c));base.location=(.181,d*.082,-.005);base.rotation_euler.z=.3*d
            self.lids[d]=base
            bind(egg('Sclera',(.0,0,0),(.033,.052,.064),BONE,c,seg=28),base)
            bind(tube('Lash',[(.004,-.053,.005),(.012,-.029,.052),(.013,.007,.061),(.004,.046,.032)],.0045,self.hair,c),base)
            gaze=bind(point_parent('Iris travel'+t,c),base)
            self.gaze[d]=gaze
            bind(egg('Iris',(.028,0,0),(.012,.034,.046),self.iris,c),gaze)
            bind(egg('Pupil',(.0375,0,.002),(.006,.023,.032),PUPIL,c),gaze)
            bind(egg('Catchlight',(.044,-.010,.023),(.004,.009,.009),CATCH,c,seg=12),gaze)
            bind(egg('Side shine',(.043,.013,-.014),(.002,.004,.004),BONE,c,seg=10),gaze)
            brow=add(point_parent('Brow expression'+t,c));self.brows[d]=brow
            brow.rotation_euler.z=.29*d
            bind(tube('Brow',[(0,-.045*d,-.001),(.006,-.016*d,.007),(.003,.023*d,.004),(-.009,.046*d,-.004)],.011 if self.a else .009,self.hair,c),brow)
        self.mouth=add(point_parent('Speech',c));self.mouth.location=(.195,0,-.137)
        bind(egg('Open mouth',(0,0,0),(.012,.049,.036),INSIDE,c,(0,.31,0)),self.mouth)
        bind(egg('Lower lip',(.005,0,-.013),(.005,.03,.011),TONGUE,c),self.mouth)
        self.grin=add(point_parent('Smile',c));self.grin.location=(.196,0,-.133)
        bind(tube('Smile crease',[(-.007,-.053,.01),(.006,-.023,0),(.007,.004,-.004),(.004,.025,-.001),(-.006,.053,.01)],.0056,LIP,c),self.grin)
        self.hat(add,c)
    def face(self,f,blink,alarm,smile,yaw,up,brow):
        for d in [-1,1]:
            key(self.lids[d],'scale',(1,1,.08+.92*(1-blink)*(.88+.13*alarm)),f)
            key(self.gaze[d],'location',(-.003*(abs(yaw)+abs(up)),.017*yaw-d*.008,.014*up-.004),f)
            b=self.brows[d]
            key(b,'location',(.184-.004*alarm,d*.080,.065+.015*alarm+.0065*brow*d-.014*blink),f)
            key(b,'rotation_euler',((.04-.19*alarm+.21*brow)*d,.01,.31*d),f)
        key(self.mouth,'scale',(.95,.66+.36*alarm,max(.035,alarm*(1-smile))),f)
        key(self.grin,'scale',(1,.69+.31*smile,max(.03,smile)),f)
    def pose(self,t,world):
        for name,(rest,parent) in self.spec.items():
            target=world[name]
            if parent is not None:
                rel=Matrix.Translation(V(self.spec[parent][0])-V(rest)) @ world[parent].inverted() @ target
            else:rel=Matrix.Translation(-V(rest)) @ target
            q=rel.to_quaternion()
            if name in self.last and q.dot(self.last[name])<0:q.negate()
            self.last[name]=q.copy()
            b=self.rig.pose.bones[name]
            key(b,'location',rel.to_translation(),t)
            key(b,'rotation_quaternion',q,t)


    def trim(self,m,c):
        for h in [(.077,.032),(.115,.007)] if self.a else [(.125,.012)]:
            z,s=h
            m(profile('Piping',[(z-.006,.172,.22,.004),(z,.177,.227,.004),(z+s,.179,.228,.004),(z+s+.005,.168,.224,.004)],PALE if self.a else BONE,c))
        if self.a:
            for d in (-1,1):
                m(box('Shoulder board',(-.017,.189*d,.394),(.151,.074,.028),DARK,c,.011,(.0,.15,.0)))
                for x in [.016,.047]:
                    m(box('Stripe',(x,.189*d,.409),(.012,.074,.008),GOLD,c,.003,(0,.16,.0)))
                m(box('Chest pocket',(.161,.104*d,.219),(.022,.122,.098),VERM,c,.012,(0,-.095,d*.35)))
                m(box('Flap',(.166,.106*d,.259),(.023,.12,.029),OCH,c,.006,(0,.0,.35*d)))
            m(cyl('Transit token',(.153,-.095,.304),.079,.021,GOLD,c,(0,pi/2,-.34),.004))
            m(cyl('Token centre',(.166,-.099,.304),.044,.008,DARK,c,(0,pi/2,-.34),.002))
            m(box('Pass',(.169,.091,.28),(.021,.11,.057),BONE,c,.003,(0,-.14,.3)))
            m(box('Pass detail',(.18,.091,.282),(.006,.079,.012),NAVY,c,.002,(0,-.14,.3)))
            for h in [.227,.258,.289]:
                m(box('Back stripes',(-.186,0,h),(.021,.269,.015),PALE,c,.005))
        else:
            # Small track-club patches and a ripstop inset down the back.
            m(tube('Sling strap',[(.177,-.059,.092),(.186,0,.185),(.18,.065,.27),(.121,.106,.39),(-.015,.122,.433),(-.124,.151,.39),(-.17,.109,.299),(-.198,0,.193),(-.147,-.151,.1),(-.003,-.216,.063),(.123,-.149,.056),(.177,-.059,.092)],.021,BERRY,c))
            m(box('Ticket pouch',(.187,-.049,.149),(.108,.234,.147),PEACH,c,.035,(.3,0,-.14)))
            m(box('Ticket tab',(.243,-.047,.169),(.019,.059,.051),PAPER,c,.009,(.3,0,-.14)))
            for d in [-1,1]:
                m(tube('Hood',[(-.211,.02*d,.27),(-.187,.112*d,.276),(-.126,.183*d,.375),(.021,.162*d,.401),(.106,.079*d,.402)],.045,BERRY,c))
                m(tube('Anorak string',[(.095,.062*d,.425),(.151,.046*d,.364),(.178,.052*d,.287)],.006,PALE,c))
                m(egg('Toggle',(.179,.052*d,.287),(.011,.012,.022),PEACH,c))
    def hat(self,add,c):
        add(egg('Hair',(-.108,0,.017),(.142,.225,.185),self.hair,c))
        for d in [-1,1]:
            add(egg('Lock',(.013,.204*d,.028),(.087,.037,.088),self.hair,c,(0,.3,d*.03)))
            if self.a:
                add(cyl('Comms',(-.026,.261*d,-.03),.081,.028,DARK,c,(pi/2,0,0),.007))
                add(cyl('Receive',(-.026,.277*d,-.03),.039,.009,COOL,c,(pi/2,0,0)))


            else:
                add(tor('Loop',(-.024,.253*d,-.112),.028,.005,GOLD,c,(pi/2,0,0)))
                for j in range(4):
                    add(egg('Fringe',(.091-.092*j,.198*d,-.007-j*.027),(.073,.051,.097+.011*j),self.hair,c,(0,.29+.12*j,.0)))
        if self.a:
            add(tube('Mic boom',[(-.026,-.273,-.046),(.083,-.253,-.134),(.215,-.099,-.139)],.006,DARK,c))
            add(egg('Mic',(.215,-.099,-.139),(.016,.027,.017),DARK,c))
            add(profile('Rail cap',[(.091,.21,.231,-.016),(.112,.25,.249,-.021),(.144,.247,.254,-.014),(.166,.258,.267,.0),(.221,.281,.289,.008),(.26,.258,.275,.008),(.267,.17,.173,.006),(.268,.052,.052,.003)],self.helmet,c,2,40))
            add(tor('Braided cord',(-.009,0,.153),.249,.009,GOLD,c))
            add(egg('Peak',(.153,0,.118),(.179,.221,.024),DARK,c,(0,.09,0)))
            add(cyl('Winged wheel',(.271,0,.206),.087,.023,GOLD,c,(0,pi/2,0),.004))
            add(box('Wings',(.278,0,.207),(.018,.154,.019),GOLD,c,.006))
            add(cyl('Hub',(.289,0,.206),.033,.011,NAVY,c,(0,pi/2,0),.003))
        else:
            for j in range(8):
                a=(j-3.5)*.288
                add(egg('Curl',(.174*cos(a)-.003,.211*sin(a),.116-.016*cos(j*3.1)),(.046,.056,.038),self.hair,c,(0,.0,a)))
            add(profile('Knit cap',[(.082,.201,.222,-.014),(.107,.234,.245,-.017),(.166,.234,.247,-.029),(.243,.197,.218,-.058),(.289,.133,.157,-.089),(.31,.05,.076,-.092)],BERRY,c,2,36))
            add(egg('Pom',(-.123,0,.318),(.073,.077,.07),PEACH,c))
            for j in range(3):add(tor('Cuff piping',(-.021,0,.125+j*.025),.235,.024,PEACH if j==1 else CYAN,c,(0,.051,0)))
            for j in range(20):
                a=j*pi/10;ca=cos(a);sa=sin(a)
                add(tube('Rib knit',[(-.013+.224*ca,.239*sa,.19),(-.055+.193*ca,.206*sa,.233),(-.084+.115*ca,.125*sa,.29),(-.105+.022*ca,.023*sa,.306)],.005,CYAN,c))
BERRY=surface('Blackcurrant knit','881E49',.73,0,.003,.00055)
PANTS=surface('Denim','3D304E',.71,0,.003,.00044)
PEACH=surface('Melon neon','FF9639',.37,.11,.003,.00036)
PALE=mat('High visibility cyan','82F3EE',.31,.08,.29)


def keyframes(f,seqs):
    return V([shove(f,[(row[0],row[i])for row in seqs])for i in (1,2,3)])
def footstep(f,start,legs):
    x,y,yaw=start
    for a,b,xx,yy,ry,h in legs:
        if f<a:break
        if f<=b:
            u=(f-a)/(b-a);t=ease(u);v=sin(pi*u)
            pitch=min(16.0,h*217)*v*v*sin(2*pi*u)
            return V((mix(x,xx,t),mix(y,yy,t),.108+h*v*v)),rot(0,pitch,mix(yaw,ry,t))
        x,y,yaw=xx,yy,ry
    return V((x,y,.108)),rot(0,0,yaw)
def ik(a,b,length1,length2,pole,cap=True):
    # Physical two-link solve. Pole is a world bend direction.
    v=(b-a);dist=v.length;u=v.normalized()
    if dist>length1+length2-.001 and cap:
        dist=length1+length2-.001
        b=a+dist*u
    elbow=(pole-u*pole.dot(u)).normalized()
    c=(length1**2-length2**2+dist**2)/(2*dist)
    h=sqrt(max(.0,length1**2-c*c))
    return a+u*c+elbow*h,b
def shoulder(P,d):return P['body']+P['rot']@V((.0,.219*d,.347))

def guided(person,label,a,b,front):
    # Carry the previous frame along the joint tangent, then gently
    # correct roll toward the actor's reference when it is unambiguous.
    tangent=(b-a).normalized()
    frame=lookz(a,b,front)
    if not hasattr(person,'guide'):person.guide={}
    if label in person.guide:
        before=person.guide[label]
        ref=(before@Z).rotation_difference(tangent)@(before@X)
        weight=min(.125, .145*tangent.cross(front).length)
        aim=ref.lerp(frame@X, weight).normalized()
        frame=lookz(a,b,aim)
    person.guide[label]=frame
    return frame

BARR=28.882
LAND=501
def motion(f,a):
    # Continuous acceleration, then the officer gains 0.408 m/s.
    x,v,start,grow=(-1.15,.126,92,36)if a else(1.305,.109,53,36)
    n=max(0,min(468,f)-start)
    x+=v*(n*n/(2*grow)if n<grow else n-grow*.5)
    if f>468:
        t=min(30,f-468)
        x+=v*t-.5*.011*(t/30)*t
        v-=.011
    if f>498:
        t=min(27,f-498)
        x+=v*t*(1-t/54)
    if f>525:
        x+=seq(f,[(525,0),(548,-.057),(582,-.139),(636,-.202),(659,-.158),(692,-.189),(720,-.167)] if a else [(525,0),(573,-.028),(618,.03),(720,.055)])
    if a:x-=shove(f,[(457,0),(469,.059),(498,.422),(525,.56),(554,.524),(621,.394),(720,.386)])
    if f>524:
        target=shove(f,[(524,0),(549,0),(563,-.032),(584,-.119),(606,-.211),(637,-.176),(667,-.137),(693,-.142),(720,-.18)])if a else .0
        x=mix(x,motion(524,a)+target,win(f,524,543))
    return x
def lane(f,a):
    t=win(f,109,182)
    if a:return -.327-.148*t+.306*win(f,222,317)-.137*win(f,348,451)-.082*win(f,460,484)-.059*win(f,552,653)
    return .169+.212*t-.18*win(f,197,296)-.082*win(f,361,417)+.082*win(f,467,510)
def stride(f,a):
    j=348 if a else 324
    delta=f-j
    # Single support at 13 frames either side of the leap, then alternate steps.
    clock=delta+13 if delta<0 else delta-13+27
    g=cos(pi*clock/9)
    h=sin(pi*clock/9)
    return delta,clock,g,h
def heel_height(deg):
    t=radians(deg)
    return max(.108*cos(t)+.208*sin(t),.108*cos(t)-.103*sin(t),.105*cos(t)+(.208 if deg>=0 else -.097)*sin(t))+.0006
def running_boot(f,a,d):
    delta,clock,g,h=stride(f,a)
    phase=(clock+(9 if d==1 else 0)+3)%18-3
    # The running foot stays on a fixed world patch during stance.
    step=win(f,90,128) if a else win(f,51,87)
    adv=.031*d*(1-step)
    def spot(u):return V((motion(u,a)+adv,lane(u,a)+d*(.142-.019*step),0))
    if phase<=3:
        p=spot(f-phase)
        pitch=seq(phase,[(-3,-10),(-1.4,0),(1.87,0),(3,19)])*step
        p.z=heel_height(pitch)
        p.x+=seq(phase,[(-3,-.019),(-1.4,0),(1.87,0),(3,.043)])*step
    else:
        t=(phase-3)/12
        p=spot(f-phase).lerp(spot(f-phase+18),mix(ease(t),ease3(t),.33))
        p.x+=shove(t,[(0,.043),(.13,.056),(.32,-.031),(.57,-.051),(.8,-.074),(1,-.019)])*step
        pitch=shove(t,[(0,19),(.23,52),(.33,58),(.63,24),(.86,-8),(1,-10)])*step
        p.z=heel_height(pitch)+step*shove(t,[(0,0),(.25,.111),(.4,.142),(.65,.125),(.92,.021),(1,0)])
        p.y+=sin(t*pi)*d*.027*step
    return p,pitch


def hurdle_boot(f,a,d):
    delta,clock,_,_=stride(f,a)
    if abs(delta)>10:
        return running_boot(f,a,d)
    j=348 if a else 324
    start,sp=running_boot(j-10,a,d);end,ep=running_boot(j+10,a,d)
    start=V((start.x-motion(j-10,a),start.y-lane(j-10,a),start.z))
    end=V((end.x-motion(j+10,a),end.y-lane(j+10,a),end.z))
    if d>0:
        k=[(-10,*start),(-6,.213,.159,.784),(0,.382,.145,1.118),(4,.316,.147,.916),(8,.368,.132,.407),(10,*end)]
        r=[(-10,sp),(-6,8),(0,-24),(5,-21),(10,ep)]
    else:
        k=[(-10,*start),(-6,-.478,-.173,.537),(-1,-.422,-.182,1.114),(4,-.255,-.161,.98),(7,-.273,-.154,.747),(10,*end)]
        r=[(-10,sp),(-5,65),(1,58),(7,56),(10,ep)]
    return keyframes(delta,k)+V((motion(f,a),lane(f,a),0)),shove(delta,r)
def hip_at(f,a):
    x,y=motion(f,a),lane(f,a)
    delta,clock,g,h=stride(f,a)
    start=92 if a else 53
    go=win(f,start-2,start+37)
    jump=win(delta,-29,-11)*(1-win(delta,11,26))
    fall=win(f,470,505)
    rebound=bump(f,499,506,515)
    strength=go*(1-fall)
    z=mix(.837-.117*bump(f,start-24,start+1,start+34)+.011*sin(.149*f),.741+.096*h*h,go)
    if abs(delta)<=10:
        u=delta/10
        z=.785+.772*(1-u*u)
    elif abs(delta)<=18:
        z+=seq(abs(delta),[(10,.016),(12,-.079),(14,-.075),(18,0)])
    parts={}
    for d in (-1,1):
        p,pitch=hurdle_boot(f,a,d) if f<=469 else hurdle_boot(469,a,d)
        if f>=469:
            k=V((p.x-motion(469,a),p.y-lane(469,a),p.z))
            if a:
                move=[(469,*k),(477,-.384 if d>0 else -.21,.14*d,.348 if d>0 else .157),(484,-.538,.17*d,.464 if d>0 else .313),(491,-.635,.198*d,.433),(501,-.67,.156*d,.377),(507,-.677,.179*d,.498),(519,-.691,.154*d,.349),(561,-.691,.154*d,.342),(621,-.506,.184*d,.281),(720,-.491,.191*d,.294)]
            else:
                move=[(469,*k),(478,-.19 if d>0 else -.302,.145*d,.174 if d>0 else .369),(485,-.542,.129*d,.278 if d>0 else .462),(493,-.642,.139*d,.393),(499,-.682,.136*d,.357),(506,-.596,.151*d,.513),(517,-.747,.167*d,.272),(531,-.753,.168*d,.261),(566,-.751,.168*d,.261),(599,-.717,.158*d,.352),(619,-.745,.152*d,.281),(682,-.747,.163*d,.266),(720,-.745,.172*d,.272)]
            p=keyframes(f,move)+V((x,y,0))
            pitch=shove(f,[(469,pitch),(480,34),(494,43),(505,33),(522,42 if a else 15),(587,35),(616,26 if a else 15),(720,29 if a else 19)])
            p.z=max(p.z,heel_height(pitch))
        parts[d]=p,rot(0,pitch,d*3.1)


    if f>=468:
        z=shove(f,[(468,.766),(476,.716),(485,.612),(495,.331),(500,.235),(506,.296),(516,.256),(544,.264),(566,.343),(604,.467),(656,.431),(694,.42),(720,.451)]if a else[(468,.774),(475,.738),(482,.694),(489,.454),(496,.243),(502,.271),(514,.243),(555,.245),(591,.282),(613,.262),(658,.257),(694,.294),(720,.267)])
    hip=V((x,y+.019*g*strength,z))
    yaw=5.4*h*strength*(1-jump)-6*jump
    root=rot(-2.8*g*strength,seq(f,[(462,0),(489,41),(498,71 if a else 81),(543,64 if a else 78),(612,16 if a else 57),(720,19 if a else 55)]),yaw)
    if f>=498:
        # Plant the knees and toe tips once the slide ends.
        for d in (-1,1):
            x0=hip+root@V((0,.106*d,0));p,ang=parts[d]
            k=V((-.1,d*.032,.116-x0.z))
            k.x=-sqrt(max(.00001,.395**2-k.y*k.y-k.z*k.z))
            knee=x0+k
            angle=54 if a else 43
            height=heel_height(angle)+(.001 if a else .0)+(.119*bump(f,564,598,622) if not a and d==-1 else 0.)
            vec3=V((0,.051*d,height-knee.z));vec3.x=-sqrt(max(.0,.39**2-vec3.y*vec3.y-vec3.z*vec3.z))
            weight=win(f,507,526)
            parts[d]=(p.lerp(knee+vec3,weight),blendrot(ang,rot(0,angle,d*3.1),weight))
    for d in (-1,1):
        limb=hip+root@V((0,.106*d,0));q=parts[d][0]-limb
        hip.z=min(hip.z,hip.z+q.z+sqrt(max(0,.777**2-q.x**2-q.y**2)))
    voice=sin(f*.128)
    if a:
        pitch=shove(f,[(1,7),(28,3),(58,0),(72,6),(90,29),(108,23),(235,16),(334,25),(348,30),(358,18),(364,26),(373,17),(425,20),(455,29),(467,26),(478,41),(490,61),(499,76),(520,70),(555,62),(594,31),(619,22),(646,19),(665,30),(699,34),(720,22)])
        twist=seq(f,[(1,11),(48,18),(79,15),(105,1),(441,0),(459,5),(479,-3),(499,-2),(555,4),(615,4),(657,14),(693,13),(720,15)])
        look=seq(f,[(1,-26),(37,-9),(66,14),(119,8),(227,10),(297,3),(333,7),(369,3),(436,18),(466,13),(498,-22),(514,-6),(543,14),(578,-16),(622,4),(645,49),(690,64),(720,36)])
        chin=seq(f,[(1,13),(28,31),(62,-14),(94,9),(226,-5),(292,7),(326,14),(348,1),(362,14),(399,3),(453,5),(481,24),(500,59),(529,42),(555,33),(595,-12),(609,-9),(645,29),(662,36),(700,26),(720,15)])
    else:
        pitch=shove(f,[(1,0),(24,6),(42,22),(54,33),(87,18),(147,13),(187,15),(269,19),(309,28),(322,30),(334,22),(338,29),(369,16),(419,13),(437,7),(459,16),(469,10),(477,33),(487,57),(497,81),(502,73),(519,82),(547,78),(580,61),(607,57),(650,61),(680,50),(720,55)])
        twist=seq(f,[(1,-12),(19,10),(34,-14),(81,0),(149,0),(176,-26),(198,0),(366,1),(421,-12),(451,-29),(462,-21),(481,0),(497,7),(535,4),(590,-7),(670,-12),(720,-9)])
        look=seq(f,[(1,-14),(22,39),(43,-8),(81,-6),(134,-11),(171,-98),(182,-88),(203,4),(260,13),(305,-4),(327,-2),(380,3),(407,12),(445,-109),(459,-98),(477,-19),(490,-21),(497,-15),(522,-32),(557,0),(586,21),(619,5),(659,-70),(680,-92),(720,-68)])
        chin=seq(f,[(1,-14),(27,-29),(48,4),(99,0),(147,-8),(174,4),(209,7),(268,-2),(303,19),(325,7),(339,19),(357,1),(405,-13),(438,-2),(459,4),(485,27),(497,63),(514,54),(530,61),(552,39),(582,-11),(616,-8),(642,7),(670,19),(699,7),(720,10)])


    r=rot(-2.4*g*strength+1.3*voice,pitch+1.65*g*g*strength,twist-8*h*strength*(1-jump)+9*jump)
    face=rot(-3*g*strength+2.7*voice,chin+1.45*g*g*strength,look-2.8*h*strength)
    body=hip+root@V((0,0,.052))
    head=body+r@V((-.012,0,.435))+face@V((.027,0,.181))
    return dict(pelvis=hip,base=root,parts=parts,rot=r,face=face,head=head,body=body,ang=yaw,x=x,y=y,jump=jump,clock=clock,g=g,h=h,step=go,strength=strength,delta=delta,fall=fall)
FRONT=V((.068,0,-.0395))
def grip(f,A,B,d,a):
    P=A if a else B
    v=-d*sin((P['clock']+1.9)*pi/9)
    go=P['step']
    arm=shoulder(P,d)
    if a and d==1:
        off=vec(f,[(1,.06,.08,-.54),(37,.025,.076,-.565),(56,.34,.088,-.293),(68,.489,.106,.225),(78,.504,.164,.166),(96,.198,.074,-.258)])
    elif not a and d==-1:
        off=vec(f,[(1,.112,-.056,-.534),(17,.247,-.011,-.405),(30,.366,.073,-.094),(54,.354,-.031,-.103)])
    else:off=V((.048,.069*d,-.547))
    flight=V(( .096+.307*v,d*(.062+.011*(1-v)),-.263+.128*v+.022*P['g']))
    jump=P['jump']
    if d<0:
        fling=vec(P['delta'],[(-28,-.19,-.146,-.231),(-14,.1,-.149,-.353),(-6,.383,-.147,.093),(1,.421,-.149,.137),(10,.29,-.22,-.267),(22,-.167,-.155,-.252)])
    else:
        fling=vec(P['delta'],[(-28,.26,.198,-.219),(-14,-.239,.196,-.25),(0,-.311,.244,-.184),(10,.149,.249,-.174),(22,.289,.11,-.043)])
    desired=off.lerp(flight,go).lerp(fling,jump)
    wrist=arm+P['rot']@desired
    palm=rot(-d*59,mix(76,-9+v*-18,go),-d*9)
    if a and d>0:
        reach=win(f,440,460)
        grasp=B['rot']@rot(2,81,3)
        anchor=B['body']+B['rot']@V((-.199,-.103,.244))
        wrist=wrist.lerp(anchor-grasp@FRONT,reach)
        palm=blendrot(palm,grasp,reach)
    else:
        w=win(f,456 if a else 465,490 if a else 487)
        # Brace for impact, press the platform and slowly straighten the elbows.
        t=win(f,486,498)
        if a:
            goal=V((motion(f,a)+.663,lane(f,a)-.343,.044))
        else:
            goal=V((motion(f,a)+(.764 if d>0 else .628),lane(f,a)+(.335 if d>0 else -.332),.044))
        goal.z+=seq(f,[(473,.457),(483,.42),(496,.0),(515,.001),(615,.0)])
        palm=blendrot(palm,rot(0,0,16*d),w)
        wrist=wrist.lerp(goal-palm@FRONT,w)
    if a and d>0 and f>529:
        dest=B['body']+B['rot']@V((-.178,-.176,.191))
        roll=rot(21,32,6)
        wrist=wrist.lerp(dest-roll@FRONT,win(f,529,570))
        palm=blendrot(palm,roll,win(f,529,570))
    if a and d>0 and f>550:
        release=win(f,550,585)
        wrist=wrist.lerp(arm+V((.268,.095,-.381)),release)
        palm=blendrot(palm,rot(-39,31,17),release)
    if a and d<0 and f>542:
        free=win(f,542,583)
        rest=arm+V((.263+.101*bump(f,578,617,651),-.08,-.493+.406*bump(f,578,617,651)))
        wrist=wrist.lerp(rest,free);wrist.z+=.09*bump(f,542,560,582);palm=blendrot(palm,rot(35,32,0),free)
    return wrist,palm


overreach=[];legs=[];limbs={}
def do_pose(person,f,A,B):
    a=person.a;P=A if a else B
    hip,root,r,face=P['pelvis'],P['base'],P['rot'],P['face']
    mx={'Hips':matrix(hip,root),'Spine':matrix(P['body'],r),'Head':matrix(P['head'],face)}
    for d in(-1,1):
        t='.R' if d<0 else '.L'
        foot,orientation=P['parts'][d]
        start=hip+root@V((0,d*.106,0))
        pole=V((1,.167*d,0)).lerp(V((.075,.31*d,-1)),win(f,476,500))
        knee,lo=ik(start,foot,.395,.39,pole)
        if f>=507:
            k=V((0,d*.032,.116-start.z))
            k.x=-sqrt(max(.00001,.395**2-k.y*k.y-k.z*k.z))
            pole=pole.lerp((k-(foot-start)*.5).normalized(),win(f,507,526))
            knee,lo=ik(start,foot,.395,.39,pole)
        legs.append(((foot-lo).length,round(knee.z,5),round(hip.z,5),f,a,d))
        normal=pole.cross(foot-start).normalized()
        thigh=lookz(start,knee,(knee-start).cross(normal))
        calf=lookz(knee,foot,(foot-knee).cross(normal))
        mx['Thigh'+t]=matrix(start,thigh)
        mx['Leg'+t]=matrix(knee,calf)
        mx['Boot'+t]=matrix(foot,orientation)
        origin=shoulder(P,d)
        dest,hand=grip(f,A,B,d,a)
        roll=win(f,449 if a else 468,488)* (1-.4*win(f,558,590))
        local=r.transposed()@(dest-origin)
        back=V((min(-.093,local.z),.09*d,-local.x)).normalized()
        pole=(r@back).lerp(V((-.375,1.14*d,.261)),roll)
        elbow,w=ik(origin,dest,.32,.296,pole)
        overreach.append((round((w-dest).length,4),f,t,a))
        mx['Arm'+t]=matrix(origin,guided(person,'arm'+t,origin,elbow,r@X))
        mx['Sleeve'+t]=matrix(elbow,guided(person,'sleeve'+t,elbow,w,r@X))
        mx['Palm'+t]=matrix(w,hand)
    limbs[f,a]=mx
    person.pose(f,mx)
    blinks=[14,44,77,93,135,208,278,336,386,422,461,486,524,560,618,664,697]if a else [11,33,54,91,154,188,248,309,359,401,433,471,538,555,604,644,681,711]
    blink=max([bump(f,n-2,n,n+3)for n in blinks]+[win(f,488,495)*(1-win(f,505 if a else 518,523 if a else 526))])
    if a:
        opening=seq(f,[(1,.16),(42,.06),(54,.29),(68,.95),(86,.72),(113,.28),(191,.19),(236,.45),(325,.28),(346,.6),(363,.21),(439,.64),(455,.95),(496,.15),(559,.35),(573,.89),(642,.19),(673,.49),(694,.21),(717,.1)])
        glance=seq(f,[(1,-.56),(39,-.21),(48,.7),(73,.15),(236,.34),(341,.3),(434,.31),(447,.66),(519,.24),(565,-.42),(620,.51),(658,.17),(699,.36)])
        height=seq(f,[(1,-.46),(42,-.49),(54,.57),(110,.1),(212,-.06),(325,-.58),(344,.07),(362,-.37),(411,.3),(463,-.57),(536,-.34),(568,.42),(612,.76),(635,-.69),(704,-.51)])
    else:
        opening=seq(f,[(1,.21),(27,.77),(56,.31),(96,.12),(142,.19),(179,.81),(217,.27),(289,.1),(317,.21),(341,.7),(415,.31),(445,.67),(463,.94),(490,.23),(509,.14),(547,.41),(576,.85),(618,.46),(660,.52),(704,.16)])
        glance=seq(f,[(1,.08),(24,.58),(39,-.42),(141,-.11),(168,-.94),(195,-.3),(322,.15),(391,-.07),(436,-.94),(461,-.78),(487,-.23),(542,.37),(590,.65),(644,-.81),(671,-.69),(719,-.39)])
        height=seq(f,[(1,.57),(31,.26),(120,.04),(179,.12),(250,.25),(296,-.72),(334,-.44),(398,.1),(460,.03),(529,-.19),(561,.16),(606,.67),(671,.45),(711,-.13)])
    grin=win(f,671 if a else 691,716)*(.67 if a else .39)
    person.face(f,blink,opening,grin,glance,height,.3*sin(f*.076)+.52*bump(f,428,456,482))


A=Person('Nico',True);B=Person('Kit',False)
poses={}
for f in range(1,721):
    p,q=hip_at(f,True),hip_at(f,False)
    poses[f]=(p,q)
    do_pose(A,f,p,q);do_pose(B,f,p,q)
for a in (True,False):
    print('Guard',a,'reach',[(start,max(t for t in overreach if start<=t[1]<=end and t[-1]==a))for start,end in [(1,427),(428,459),(460,477),(478,530),(531,570),(571,720)]])
    print('Legs',max(t for t in legs if t[-2]==a),'Low knee',min(t[1:]for t in legs if t[-2]==a),'Low hip',min(t[2:]for t in legs if t[-2]==a))
    print('Low head',min((round(p['head'].z,3),f) for f,k in poses.items() for p in [k[0 if a else 1]]))
print('Head separation',min(((p['head']-q['head']).length,f)for f,(p,q)in poses.items()))
print('Hips separation',min(((p['pelvis']-q['pelvis']).length,f)for f,(p,q)in poses.items()))
print('Palm low',min((round((m[j]@FRONT).z,4),f,a,j) for (f,a),m in limbs.items()for j in ('Palm.L','Palm.R')))
print('Elbow low',min((round(m[j].translation.z,4),f,a,j) for (f,a),m in limbs.items()for j in ('Sleeve.L','Sleeve.R')))


# Custom station alphabet, no font files. Strokes in a five-by-seven design grid.
GLYPHS={
 'A':'00 26 46 66 80|12 72','B':'00 06 56 75 74 53 03|53 72 71 50 00',
 'C':'76 16 05 01 10 70','D':'00 06 46 75 71 40 00',
 'E':'76 06 00 70|03 53','F':'00 06 76|03 53','G':'76 16 05 01 10 60 71 73 43',
 'H':'00 06|03 73|70 76','I':'06 66|36 30|00 60','J':'06 76 71 60 20 01 02',
 'K':'00 06|02 76|24 70','L':'06 00 70','M':'00 06 43 86 80',
 'N':'00 06 70 76','O':'10 01 05 16 66 75 71 60 10','P':'00 06 66 75 74 63 03',
 'Q':'10 01 05 16 66 75 71 60 10|42 80','R':'00 06 66 75 74 63 03|33 70',
 'S':'76 16 05 04 13 63 72 71 60 00','T':'06 86|46 40','U':'06 01 10 60 71 76',
 'V':'06 30 50 86','W':'06 00 43 80 86','X':'06 80|00 86','Y':'06 43 86|43 40',
 'Z':'06 76 00 70','0':'10 01 05 16 66 75 71 60 10|12 64','1':'14 36 30|00 60',
 '2':'05 16 66 75 74 01 00 70','3':'06 66 75 74 63 23|63 72 71 60 00',
 '4':'56 02 72|50 54','5':'76 06 03 63 72 71 60 00','6':'76 16 05 01 10 60 71 72 63 03',
 '7':'06 76 75 20','8':'10 01 02 13 63 74 75 66 16 05 04 13|63 72 71 60 10',
 '9':'00 60 71 75 66 16 05 04 13 73',':':'32 31|35 34','>':'16 73 10',
 '-':'03 73','.':'31 30','/':'00 76'
}
def poster(word,p,height,m,c=SET,angle=0,th=.124):
    vs=[];fs=[]
    def stroke(x1,y1,x2,y2):
        dr=V((x2-x1,0,y2-y1)).normalized()
        h=th*.5
        w=V((-dr.z,0,dr.x))
        u=V((x1,0,y1))-dr*h*.91;v=V((x2,0,y2))+dr*h*.91
        i=len(vs)
        vs.extend((q+s*w*h)*height for q,s in [(u,-1),(v,-1),(v,1),(u,1)])
        fs.append((i,i+1,i+2,i+3))
    for i,ch in enumerate(word):
        if ch==' ':continue
        x=(i-len(word)*.5)*.86+.157
        for pt in GLYPHS[ch].split('|'):
            pts=[(x+int(j[0])*.071,int(j[1])/6-.5)for j in pt.split()]
            for a,b in zip(pts,pts[1:]):stroke(*a,*b)
    o=mesh('Print | '+word,vs,fs,m,c,False);o.location=p;o.rotation_euler.z=angle
    return o
MINT=surface('Glacier green enamel','11857F',.296,.33,.004,.00022,.11)
GLASS=mat('Midnight glazing','12334C',.206,.51,.137)
CHALK=surface('Salt porcelain','E8E0CF',.33,.1,.002,.00019,.086)
STONE=surface('Sealed terrazzo','657786',.287,.23,.0069,.00043,.29)
FINS=surface('Ceiling rails','1A293E',.44,.54,.006,.00047)


ORBIT=mat('Lime strip','82FFDB',.21,0,4.6)
OIL=mat('Platform amber','FFA13D',.22,.11,2.87)
WHITE=mat('Overhead LEDs','D4F3FF',.24,.09,4.52)
MONO=mat('Destination','FBF7E1',.35,0,.81)
VIO=mat('Iris blue','3F51B7',.39,.17,.062)
JAM=mat('Tunnel','122038',.66)
PAL=surface('Tactile paving','F8B02F',.43,.03,.004,.00024,.161)
MUST=surface('Maintenance yellow','FFA721',.29,.22,.003,.000395)
def repeat(o,n,delta):
    mod=o.modifiers.new('Spacing','ARRAY');mod.count=n
    mod.use_relative_offset=False;mod.use_constant_offset=True;mod.constant_offset_displace=delta
    return o
box('Concrete pad',(21,-2.608,-.385),(89,10.456,.696),IRON)
repeat(repeat(box('Terrazzo slab',(-18,-6.618,-.035),(1.291,1.291,.07),STONE,b=.006,steps=2),64,(1.3,0,0)),7,(0,1.3,0))
box('Track margin',(22,2.444,-.05),(82,.357,.105),CHALK,b=.009)
box('Safety limit',(22,1.979,.001),(82,.127,.003),PAL)
box('Stand clear',(22,2.129,.002),(82,.049,.003),PALE)
repeat(box('Warning zone',(-18,2.239,.002),(1.02,.133,.006),DARK),64,(1.3,0,0))
repeat(box('Keep back',(-18,2.236,.006),(.072,.127,.004),MUST,r=(0,0,-.4)),352,(.23,0,0))
repeat(box('Guidance tiles',(-18,1.401,-.011),(.643,.364,.035),PAL,b=.004,steps=1),126,(.65,0,0))
repeat(repeat(cyl('Tactile stud',(-18.31,1.253,.009),.041,.015,MUST,b=.0009,n=8),973,(.084,0,0)),4,(0,.099,0))
for y in [-1.808,-2.07]:
    box('Direction stripe',(22,y,.0008),(82,.033,.003),TRIM)
for i in range(-2,13):
    x=i*5.2-.49
    poster('07',(x,1.774,.004),.206,MONO).rotation_euler.x=-pi*.5
    poster('>',(x+.386,1.774,.004),.206,MONO).rotation_euler.x=-pi*.5
    for j in range(3):
        poster('>',(x+.27*j,-1.943,.004),.146,MINT if j<2 else MONO).rotation_euler.x=-pi*.5
box('Far tile wall',(21,-7.84,2.28),(96,.15,5.391),MINT)
box('Ceiling',(24,-.6,4.812),(103,15,.32),JAM)
repeat(box('Track vault ribs',(-19,-1.487,4.477),(.073,14.66,.349),FINS,b=.018,steps=1),275,(.312,0,0))
for y in [-6.8,-3.45,.962,2.87]:
    box('Lamp track',(24,y,4.273),(92,.525,.15),NAVY,b=.048)
    repeat(box('Lamp trough',(-18,y,4.161),(4.822,.208,.086),WHITE if y<0 else GLOW,b=.02),17,(5.2,0,0))
    box('Runner',(24,y-.211,4.181),(92,.041,.034),COOL if y<0 else OIL)
for x in [-17,64]:box('End wall',(x,0,2.64),(.24,16,7),FINS)
box('Down line',(18,6.494,2.4),(112,.41,7.21),JAM)
box('Track pan',(23,4.55,-.899),(103,5.0,.413),RUBBER)
for y in [3.628,5.055]:box('Track',(24,y,-.49),(103,.116,.227),STEEL,b=.012)
repeat(box('Sleeper',(-18,4.31,-.65),(.264,2.656,.177),IRON),141,(.62,0,0))


box('Line edge',(22,2.042,-.018),(82,.447,.035),STONE)
for i in range(-2,12):
    x=i*6.24-2.715
    for y in (-6.383,6.029):
        box('Steel pier',(x,y,2.169),(.828,.519,4.399),NAVY if y>0 else MINT,b=.104)
        box('Foot guard',(x,y,.21),(.86,.558,.42),STEEL,b=.068)
        for z in (.482,3.518):box('Pier trim',(x,y,z),(.856,.551,.064),PAL,b=.024)
        if y>0:
            box('Vertical light',(x,5.759,2.16),(.178,.024,2.62),GLOW if i%2 else ORBIT)
            box('Station frieze',(x+2.996,6.156,1.633),(5.641,.14,2.89),MINT if i%3 else VIO,b=.037)
            poster('HARBOR',(x+3,6.075,1.779),.671,MONO)
            box('Frieze rail',(x+3,6.052,1.018),(5.456,.04,.048),ORBIT)
        else:
            poster('07',(x,y+.266,2.544),.353,BONE,angle=pi)
    box('Station glazing',(x+3,-7.344,2.118),(5.481,.346,2.652),GLASS,b=.077)
    box('Seat',(x+3,-6.413,.481),(4.017,.536,.116),PEACH,b=.042)
    box('Back rest',(x+3,-6.718,.8),(4.031,.116,.614),PEACH,b=.04)
    for dx in [1.6,4.4]:
        box('Seat support',(x+dx,-6.405,.241),(.165,.427,.482),STEEL,b=.04)
# Hanging enamel boards with route number, time and track destination
def station_sign(x,y,id,timecode,rev=0):
    c=PR
    s=point_parent('Station | board %02d'%id,c);s.location=(x,y,0);s.rotation_euler.z=rev
    def B(*args,**kw):return anchor(box(*args,c=c,**kw),s)
    def T(msg,u,z,h,m):return anchor(poster(msg,(u,-.123,z),h,m,c),s)
    for dx in (-1.42,1.42):B('Tie rod',(dx,0,3.979),(.045,.045,1.818),STEEL)
    B('Departure board',(0,0,3.052),(3.832,.207,.812),DARK,b=.057)
    B('Platform tab',(-1.454,-.108,3.052),(.832,.023,.758),MINT,b=.025)
    T('07',-1.452,3.059,.41,MONO)
    T('LAST TRAIN' if id%3==1 else 'EXPRESS' if id%3==2 else 'NIGHT LINE',-.184,3.178,.15,MONO)
    T('HARBOR >',-.284,2.906,.189,ORBIT)
    T(timecode,1.225,3.061,.251,OIL)
    B('Sign light',(0,0,2.632),(3.691,.073,.067),WHITE,b=.017)
for i in range(7):station_sign(-.432+8.614*i,1.371,i+1,'23:59')
for i in range(5):station_sign(2.115+12.28*i,-5.728,i+8,'23:59',pi)


EXPRESS=point_parent('07 | Last train',FAR)
for f in range(1,721):
    t=max(0,f-52)
    key(EXPRESS,'location',( .141*t*t/(2*158) if t<158 else .141*(t-79),0,0),f)
WINP=mat('Lit rail windows','FFBC6B',.36,.03,.548)
CAR=bpy.data.collections.new('Model | Type H carriage')
def carbox(name,p,d,m,b=.018):
    return box(name,p,d,m,CAR,b)
s=carbox('Enamel body',(0,4.225,1.355),(12.113,2.779,3.059),CHALK,.214)
carbox('Silk blue belt',(0,2.81,1.609),(12.042,.106,1.379),GLASS,.049)
carbox('Jade skirt',(0,2.805,.533),(12.04,.117,.749),MINT,.038)
carbox('Threshold',(0,2.766,.047),(12.017,.166,.155),STEEL,.015)
carbox('Cantrail',(0,2.81,2.525),(12.008,.108,.265),MINT,.027)
carbox('Livery stripe',(0,2.731,.795),(11.996,.034,.057),PAL)
carbox('Livery pinstripe',(0,2.731,.725),(11.996,.034,.017),CHALK)
carbox('Amber rail',(0,2.735,2.403),(11.996,.011,.021),OIL)
carbox('Vent fairing',(0,4.128,2.939),(11.61,1.728,.27),NAVY,.097)
carbox('Connection',(6.136,4.224,1.282),(.228,2.39,2.801),RUBBER)
SHADOW=mat('Silhouette','233442',.796)
for x in (-4.433,-.847,.847,4.433):
    carbox('Gasket',(x,2.773,1.621),(1.534,.15,1.151),DARK,.073)
    carbox('Bronze glazing',(x,2.71,1.62),(1.43,.039,1.076),GLASS,.018)
    carbox('Glowing windows',(x,2.677,1.658),(1.36,.03,.872),WINP,.014)
    for j in range(3):
        carbox('Grab pole',(x-.52+.523*j,2.643,1.662),(.022,.02,.875),STEEL,.009)
    carbox('Seat back',(x,2.645,1.322),(1.348,.031,.222),NAVY,.015)
    carbox('Reading light',(x,2.643,2.054),(1.348,.034,.041),GLOW)
    for k in [-.35,.37]:
        anchorpoint=(x+k,2.623,1.951)
        tor('Grab ring',(x+k,2.619,1.851),.066,.012,DARK,CAR,(pi/2,0,0),n=12)
        carbox('Loop tie',(x+k,2.621,1.995),(.012,.012,.148),DARK,.003)
    if x in (-4.433,.847):
        for k in ([-.272,.277] if x<0 else [.21]):
            egg('Passenger head',(x+k,2.634,1.67+.052*cos(7*x+k*11)),(.119,.021,.143),SHADOW,CAR,sub=0,seg=14)
            carbox('Scarf',(x+k,2.63,1.556),(.147,.022,.121),SHADOW,.01)
            egg('Passenger coat',(x+k,2.63,1.468),(.187,.021,.121),SHADOW,CAR,sub=0,seg=16)
for x in (-2.664,2.664):
    carbox('Door well',(x,2.729,1.222),(1.726,.153,2.365),DARK,.047)
    carbox('Interior portal',(x,2.635,1.231),(1.558,.028,2.245),WINP,.009)
    carbox('Floorplate',(x,2.622,.196),(1.613,.029,.304),IRON)
    for d in (-1,1):
        u=x+.397*d
        pl=point_parent('Slide leaf',CAR)
        def leaf(n,px,z,y,sz,m,b=.012):return anchor(carbox(n,(u+px,y,z),sz,m,b),pl)
        leaf('Door',0,1.184,2.607,(.771,.069,2.246),MINT,.032)
        leaf('Window seal',0,1.636,2.563,(.591,.024,1.04),DARK,.013)
        leaf('Door glazing',0,1.639,2.547,(.529,.011,.952),WINP,.005)
        leaf('Threshold paint',0,.133,2.569,(.713,.023,.076),CHALK)


        leaf('Rubber edge',-.371*d,1.188,2.563,(.041,.033,2.25),RUBBER)
        leaf('Door warning',0,.788,2.569,(.767,.034,.063),PAL)
        leaf('Safety line',-.327*d,1.19,2.56,(.017,.021,2.08),BONE)
        leaf('Push plate',-.146*d,1.012,2.551,(.057,.063,.128),GLOW)
        for f in [1,16,25,35,40,43,50]:
            key(pl,'location',(.704*d*(1-win(f,14,41))+.005*d*bump(f,41,43,50),0,0),f)
    carbox('Destination',(x,2.673,2.538),(1.731,.08,.193),GLASS,.034)
    poster('07 HARBOR',(x,2.625,2.542),.142,OIL,CAR)
    for d in (-1,1):carbox('Pilot',(x+.736*d,2.615,2.54),(.148,.035,.06),LED)
for d in [-1,1]:
    x=5.641*d
    poster('07',(x,2.738,1.737),.287,MONO,CAR)
    carbox('Reflector',(x,2.735,.485),(.37,.017,.101),OIL)
for i in range(7):
    unit=point_parent('Coach H%d'%(i+1),FAR,EXPRESS)
    unit.instance_type='COLLECTION';unit.instance_collection=CAR;unit.location=(-5.653+i*12.29,0,0)
for y in [3.225,5.132]:
    anchor(box('Tail light',(-11.721,y,1.081),(.063,.194,.304),LED,FAR,.031),EXPRESS)
anchor(box('Cab window',(-11.714,4.201,1.874),(.076,2.2,1.137),GLASS,FAR,.037),EXPRESS)
anchor(poster('NIGHT LINE',(-11.771,4.194,2.125),.198,OIL,FAR,-pi/2),EXPRESS)


# First obstacle is a folded maintenance rail. The station shutter is a second danger.
for d in [-1,1]:
    box('Brace foot',(BARR,d*.988,.046),(.339,.175,.092),RUBBER,PR,.031)
    box('Brace leg',(BARR,d*.988,.29),(.131,.112,.48),MUST,PR,.027)
    box('End lamp',(BARR,d*.988,.563),(.121,.111,.082),OIL,PR,.031)
    for q in (-1,1):cyl('Hinge castle',(BARR+.069*q,.988*d,.338),.103,.019,STEEL,PR,(0,pi/2,0))
box('Rail',(BARR,0,.366),(.119,1.937,.272),MUST,PR,.032)
box('Secondary rail',(BARR,0,.143),(.072,1.913,.064),STEEL,PR,.014)
for q in [-1,1]:
    for j in range(11):
        box('Black stripe',(BARR+.061*q,-.817+j*.164,.366),(.012,.079,.228),DARK,PR,.004,(.42*q,0,0))
    box('Hazard plate',(BARR+.073*q,0,.366),(.02,.661,.21),WARN,PR,.009)
    poster('STOP',(BARR+.085*q,0,.366),.151,MONO,PR,q*pi/2)
# A segmented fire door drops ahead, isolated from the moving train.
gateX=50.742
for y in (-2.556,1.946):
    box('Shutter housing',(gateX,y,2.172),(.578,.563,4.473),IRON,PR,.062)
    for z in [.234,3.43]:
        box('Hazard sleeve',(gateX,y,z),(.604,.588,.352),MUST,PR,.034)
    for d in [-1,1]:
        box('Beacon strip',(gateX+.314*d,y,1.749),(.039,.222,2.291),LED,PR,.019)
        box('Beacon reflector',(gateX+.312*d,y,3.393),(.036,.41,.12),MONO,PR,.008)
box('Counterweight',(gateX,-.305,3.871),(.825,4.998,.829),IRON,PR,.086)
box('Gate M07 fascia',(gateX-.424,-.305,3.881),(.063,4.134,.514),DARK,PR,.027)
poster('KEEP BACK',(gateX-.459,-.305,3.893),.331,OIL,PR,-pi/2)
for y in (-1.963,1.365):
    cyl('Stop roundel',(gateX-.467,y,3.88),.39,.041,LED,PR,(0,pi/2,0),.013)
    box('No access',(gateX-.497,y,3.88),(.022,.28,.069),MONO,PR,.009)
GATE=point_parent('Door | Interlock',PR)
for i in range(13):
    z=.172+i*.273
    anchor(box('Volet %02d'%i,(gateX,-.305,z),(.151,4.144,.266),NAVY if i%4 else MINT,PR,.023),GATE)
    anchor(box('Seam',(gateX-.087,-.305,z-.09),(.023,4.053,.017),STEEL,PR,.006),GATE)
anchor(box('Trip bar',(gateX,-.305,.09),(.207,4.144,.18),MUST,PR,.036),GATE)
for n in range(17):anchor(box('Trip chevron',(gateX-.106,-2.152+n*.233,.095),(.012,.122,.162),DARK,PR,.004,(.53,0,0)),GATE)
anchor(box('Stop disc',(gateX-.102,-.305,1.546),(.055,2.148,.703),WARN,PR,.022),GATE)
anchor(poster('STOP',(gateX-.134,-.305,1.557),.463,MONO,PR,-pi/2),GATE)
for f in range(1,721):
    z=shove(f,[(1,3.489),(407,3.489),(424,3.276),(456,2.659),(491,1.714),(517,.644),(529,.0),(532,.063),(536,.0)])
    key(GATE,'location',(0,0,z),f)


# Inlaid wayfinding at the two ends, broken service door light.
for x,q in [(-16.774,1),(63.777,-1)]:
    box('End cladding',(x,-.088,2.09),(.115,10.32,4.324),NAVY,PR,.03)
    box('End fascia',(x+.206*q,-.227,2.271),(.321,5.724,4.637),MINT,PR,.124)
    box('Glass door',(x+.407*q,-.224,1.508),(.105,3.516,2.981),GLASS,PR,.024)
    for y in (-2.137,1.713,-.238):
        box('Divider',(x+.511*q,y,1.523),(.123,.102,3.044),STEEL,PR,.029)
        box('Door light',(x+.581*q,y,1.523),(.031,.042,2.903),COOL,PR,.01)
    poster('EXIT >',(x+.549*q,-.181,3.417),.483,GLOW,PR,q*pi/2)
    box('Track end',(x,4.842,1.636),(.366,4.26,3.731),MINT,PR,.044)
# Service brackets in the equipment channel.
for i in range(15):
    x=i*5.2-12.31
    for y in (-4.77,3.08):
        for z in [3.77,3.948]:
            box('Tray',(x,y,z),(4.827,.124,.09),STEEL,PR,.018)
        for delta in (-1.711,1.73):
            box('Suspension',(x+delta,y,4.096),(.073,.163,.847),IRON,PR,.018)
        box('Reflective edge',(x,y-.086,3.783),(4.791,.021,.029),OIL if y<0 else COOL,PR,.005)
# Raised leaves and paper chads move once through the frame on the pressure wave.
def scatter(n,f0,span,base,vel,s,loft,roll):
    o=point_parent('Air | ticket %02d'%n,PR)
    anchor(box('Card',(0,0,0),(s,s*.55,.0017),[BONE,PALE,PEACH,PAPER][n%4],PR,.0004,steps=1),o)
    for z in (-.001,.001):
        anchor(box('Punch',(-.19*s,0,z),(.084*s,.55*s,.0004),NAVY,PR),o)
    for frame in sorted(fn(2,f0,f0+span)):
        u=(frame-f0)/span
        z=loft*(4*u*(1-u))**1.36
        p=V(base)+V(vel)*(.34*u+.66*(1-(1-u)**2))
        p.z=.002+z+.11*sin(4*pi*u)*sin(pi*u)**2
        locrot(o,frame,p,rot(64*sin(3*pi*u)*sin(pi*u),360*roll*ease(u),33*n+90*u))
for i in range(13):
    # All floaters stay outside the two running lanes.
    shutter=i>=6
    seed=rand.uniform(.0,1.0)
    scatter(i,(488 if shutter else 302)+i*3,rand.randint(41,66),
      (50.382 if shutter else BARR+rand.uniform(-.78,.243), -1.088-seed*.941,.0),
      (-3.352 if shutter else 3.723,-.221*seed,0),.087+.074*seed,.271+seed*.758,rand.choice([-2,-1,1,2]))


world=bpy.data.worlds.new('Platform 7 / after hours')
sc.world=world;world.use_nodes=True
bg=world.node_tree.nodes.get('Background')
bg.inputs[0].default_value=(.23,.323,.57,1)
bg.inputs[1].default_value=.17
def lamp(name,p,to,energy,size,h,spec=1,kind='AREA',angle=None):
    light=bpy.data.lights.new(name,kind)
    light.energy=energy
    if kind=='AREA':
        light.shape='DISK';light.size=size
    if kind=='SUN':light.angle=angle
    light.color=rgb(h)[:3];light.specular_factor=spec
    o=obj(name,light,LIT);o.location=p;aim(o,to);return o


for i in range(13):
    x=-3.707+i*4.976
    lamp('Key %02d'%i,(x+1.074,-2.601,3.742),(x,.219,.972),238,3.127,'FFD7BE' if i%3 else 'C4F6FF')
    lamp('Cantrail %02d'%i,(x+.091,2.206,3.716),(x-.597,-.091,.871),319,1.516,'FFB35F' if i%3!=2 else '64EEFF')
    lamp('Ceiling %02d'%i,(x-1.193,-4.3,3.19),(x-.412,-2.5,.275),109.37,2.569,'AADDF7')
    lamp('Train %02d'%i,(x+2,1.771,3.27),(x+1,3,1.247),74.6,1.974,'B8E2FF')
lamp('Return open',(1.934,-1.554,1.939),(.305,.02,1.112),49.3,1.806,'FFECDA')
lamp('Gantry',(29.87,-.94,3.74),(28.65,.1,1.392),120,2.467,'FFFBD8')
lamp('Brake return',(50.18,-1.067,1.96),(48.6,.097,1.0),94.2,1.728,'FFDEAE')
for i,y in enumerate([-2.1,1.86]):
    glow=lamp('Alarm %d'%i,(50.18,y,2.12),(48.6,0,.53),32,1.27,'FF401B')
    for f in range(1,721,2):
        key(glow.data,'energy',5+win(f,393,445)*(1-win(f,554,638))*203*(.5+.5*cos(f*.395+i*pi)),f)
sc.view_settings.exposure=.057


shots=[('S01',1,48,'23:59 / Final call'),('S02',49,97,'She breaks away'),('S03',98,150,'The officer follows'),('S04',151,195,'A glance behind'),('S05',196,260,'Faster than the doors'),('S06',261,306,'Track work'),('S07',307,369,'Double hurdle'),('S08',370,418,'The shutter moves'),('S09',419,466,'A handful of red'),('S10',467,529,'Caught in stride'),('S11',530,607,'Brake dust'),('S12',608,720,'Still here')]
def framing(index,f,t):
    A,B=poses[f];a,b=A['head'],B['head'];ah,bh=A['pelvis'],B['pelvis']
    x=(A['x']+B['x'])*.5
    foot=V((x,0,0))
    tcenter=(a+b)*.5
    g=lambda s,e:V(s).lerp(V(e),t)
    if index==1:
        return g((.625,-3.724,2.727),(2.279,-3.85,1.244)),g((-.399,1.243,3.068),(.54,.278,1.087)),mix(41,32,t),5.42
    if index==2:
        return foot+g((-1.454,-4.412,.725),(.271,-5.179,.526)),foot+g((.068,.051,.987),(.147,.088,.91)),mix(36,25,t),5.31
    if index==3:
        return ah+g((2.851,-1.995,-.51),(2.267,-1.231,-.32)),a.lerp(ah,.466)+V((.034,0,.024)),mix(32,38,t),3.57
    if index==4:
        return bh+g((1.147,-1.985,.851),(-.71,-2.129,.479)),b+g(( .136,.048,-.156),(-.097,.063,-.083)),mix(41,47,t),3.17
    if index==5:
        return foot+g((2.951,-5.197,.485),(-1.03,-5.57,1.564)),foot+g((.458,.15,.941),(.034,.091,.89)),mix(23,30,t),4.42
    if index==6:
        return foot+g((-2.196,-2.715,1.761),(-2.757,-1.505,2.132)),bh+g((.764,.035,.31),(1.485,-.16,-.157)),mix(33,39,t),7.61
    if index==7:
        peak=win(f,308,320)*(1-win(f,350,367))
        return foot+g((.724,-4.748,.79),(-1.021,-4.592,.416)),foot+V((.019,.022,.943+peak*.24)),mix(28,30,t),6.44
    if index==8:
        return foot+g((-2.929,-1.337,.748),(-2.421,-1.721,1.94)),foot+g((.507,-.21,1.101),(5.91,.594,1.851)),mix(29,28,t),7.21
    if index==9:
        return foot+g((1.841,-3.091,1.712),(.759,-2.826,1.673)),tcenter+g((.121,0,-.278),(.102,-.063,-.153)),mix(41,48,t),4.64
    if index==10:
        jitter=.045*bump(f,493,497,510)*sin(f*2.226)
        return foot+g((.124,-3.973,1.084),(.678,-3.53,.548)),foot+V((mix(.182,.638,t),.038,shove(f,[(466,.994),(479,.899),(497,.462),(521,.514),(529,.554)])+jitter)),mix(36,32,t),5.914
    if index==11:
        return g((50.337,-.719,1.971),(50.356,-.714,.719)),tcenter+g((.144,.068,.009),(.023,.092,-.012)),mix(29,25,t),5.97
    return g((49.184,-2.177,1.327),(50.228,-2.935,1.38)),tcenter+g((.09,0,.041),(.106,.054,-.119)),mix(35,38,t),5.72


for i,(s,a,b,title) in enumerate(shots,1):
    data=bpy.data.cameras.new('Lens.'+s)
    camera=obj('CAM.'+s,data,CAM)
    data.sensor_width=36;data.clip_start=.037;data.clip_end=140;data.dof.use_dof=True
    data.dof.aperture_blades=8
    marker=sc.timeline_markers.new(s+' | '+title,frame=a);marker.camera=camera
    if i==1:sc.camera=camera
    for f in range(a,b+1):
        u=(f-a)/(b-a)
        t=mix(u,ease(u),.52)
        origin,tgt,lens,ap=framing(i,f,t)
        key(camera,'location',origin,f)
        aim(camera,tgt)
        camera.keyframe_insert(data_path='rotation_euler',frame=f)
        key(data,'lens',lens,f)
        key(data.dof,'focus_distance',(origin-tgt).length,f)
        data.dof.aperture_fstop=ap
sc['Cuts']=' | '.join('%s %03d-%03d %s'%s for s in shots)

sc.frame_set(1)
for screen in bpy.data.screens:
    for area in screen.areas:
        if area.type=='VIEW_3D':
            sp=area.spaces.active
            sp.overlay.show_overlays=False
            sp.region_3d.view_perspective='CAMERA'
            sp.shading.color_type='MATERIAL'
sc['Artist']='SparrowQuay / original animated short'
sc['Master']='1–720, 24 fps, metric, silent'
sc['Blocking']='A missed departure. Chase on the platform, two leaps, mid-stride catch and fall.'
bpy.context.preferences.filepaths.save_version=0
output=D/('LastTrain_'+VERSION+'.blend')
bpy.ops.wm.save_as_mainfile(filepath=str(output),compress=True)
print('BUILD:',len(sc.objects),'objects,',sum(len(x.bones)for x in bpy.data.armatures),'bones,',len(sc.timeline_markers),'camera markers')
```
