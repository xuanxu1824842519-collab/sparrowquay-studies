## README.md

```text
# 越过九号闸 · Sundog

少年让无人机从废弃厂房起飞，轨道巡逻机随即亮起红眼。少年压下摇杆，无人机钻过下落的卷闸，转弯爬升，穿出通风口。

先播放 07_output/Sundog.mp4，再打开 01_project/Sundog.blend。Blender 5.0.0，Cycles，24 fps，从第 1 帧到 720 帧，十二镜连贯计 30.00 秒。计费时长 30 秒，按每秒 25 元共 750 元。小键盘 0 切换相机画面。无需脚本自动执行或额外安装插件。设备性能有限时，可进入实体着色预览动作。

## 核实交付文件

将主包和 S01 至 S12 的逐帧包解压至同一上级目录，合并同名目录。进入 Sundog 运行以下命令，使用未开启 -O 的 Python 3.10 或更高版本。

    python 08_preview/check_delivery.py
    blender -b --factory-startup --disable-autoexec 01_project/Sundog.blend --python-exit-code 1 --python 08_preview/inspect_scene.py
    blender -b --factory-startup --disable-autoexec 01_project/Sundog.blend -o //../check/Sundog_###### -f 420

只下载主包可改为 python 08_preview/check_delivery.py --no-frames。此时只核查主包，逐帧图留到全包合并后再验。

## 复核动作

- 选择 RIG.Ren 的姿态骨骼与双手辅助点，重点检查 S06 双拇指跟随控制杆的动作。
- F408–431 穿闸，F420 机身中心经过 x=0 平面。变换包围盒与门底的最小竖向间距约 0.526 米，下方余量约 0.414 米。
- F534–577 穿环，F557 机身中心经过 x=4.5 平面，逐帧径向最小余量约 0.199 米。复验程序还核查无人机跟随镜头中 434 帧的中心点投影和相机到中心的场景遮挡。

shotlist.csv 列每镜起止、相机编号与复核帧。08_preview/contact.jpg 为总联系表，shots 为十二段短片，same_frame 为逐镜首中尾 36 对对照，logs 为实际运行记录。对照图在相同设备上重新打开迁移副本渲染，评价基于 8 位显示值。客户端设备的降噪细节可能略不同。相机遮挡按中心投射线检查，局部机翼的边缘遮挡须结合逐帧图观看。

素材与制作说明见 02_assets 和 03_cache，权属、素材清单、工具和附件范围见 rights。
```

## 02_assets/INVENTORY.md

```text
# 工程内的资源

模型与材质直接存入单个 .blend。初次交付含 2,527 个场景对象、10 个集合、41 个材质和 51 个动作数据块。RIG.Ren 包含 18 根骨骼，少年的发型、双眼、手指、服装和鞋底可编辑。遥控器两根摇杆各有对应的拇指接触点。飞行器含 109 个网格，四个旋翼各有独立转轴。轨道巡逻机、红色传感器、闸门、风管、采光窗、框架和厂房地面均可拆开调整。无外部图片、HDRI、字体文件或外链工程。

切至姿态模式可以直接改手臂和腿部骨骼。每帧都有局部变换关键帧，修改一段时请在动作编辑器内选区调节。也可复制 01_project/build_original.py 到空目录，在该目录另开一次干净的后台进程，使用 blender -b --factory-startup --disable-autoexec --python-exit-code 1 --python build_original.py -- alt01 生成 Sundog_alt01.blend。不要在有未保存工作的窗口中运行重建程序。日常审片、编辑、渲染无须运行脚本。
```

## 03_cache/README.md

```text
# 动作与缓存

场景按剧本定帧。双手和拇指通过骨架配合双摇杆的位置。辅助点用于量化控制接触，并非柔性手指接触模拟。检查程序对 720 帧、左右两侧分别比对一次。本机 1,440 个取样中，辅助点最大距离约 0.0029 毫米。

飞行器根节点记录位移与俯仰、偏航、侧倾，桨毂各自转动。闸门按时间闭合，巡逻机和传感器随剧情移动。检查程序逐帧将飞行器各网格的局部包围盒变换到世界空间，分别用通道平面、开口宽高和圆形半径核算。测量限定于穿越窗口，逐帧取样不等于连续的动力学碰撞求解。无需下载任何外部缓存、流体、烟雾或物理模拟。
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
# 按镜头重建成片

镜头使用绑定到十二个时间标记的相机。每段按 shotlist.csv 运行，起点与终点都包括在内，无交叠，无外部调色或剪辑工程。全片连续渲染的默认相对路径位于 04_render/continuous。提交的 16 位 PNG 原帧按 S01 至 S12 分开存放。

解开十二个逐帧包后，在项目根目录以 Python 3.10 或更高版本执行 python 05_edit/assemble.py Rebuilt.mp4，环境的 PATH 中需有带 libx264 的 FFmpeg，或者把 FFMPEG 环境变量指向可执行文件。输出名需未被使用。脚本读取 PNG 原图，将 720 帧按 24 fps 编码。使用其他 FFmpeg 版本时封装字节可能不同。
```

## 06_audio/README.md

```text
本片静音。MP4 仅含视频流，剧情依靠角色表演、物件变化和镜头切换传达。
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

## 08_preview/inspect_scene.py

```python
import bpy,math
from mathutils import Vector as V
s=bpy.context.scene
by=s.objects
p=by['FLIGHT.Pico'];door=by['LOCK.Shutter'];axis=by['CHECK.ThroatAxis']
dg=bpy.context.evaluated_depsgraph_get()
bounded={o:[V(v)for v in o.evaluated_get(dg).bound_box] for o in p.children_recursive if o.type=='MESH'}
rotors=[o for o in p.children if o.name.startswith('Rotor.')]
print('Drone meshes',len(bounded),'animated hubs',len(rotors))
assert len(rotors)==4 and len(bounded)>=75
gate=[];throat=[];pavement=[];positions=[];angles=[];height=[]
for i in range(1,721):
    s.frame_set(i)
    loc=p.matrix_world.translation
    positions.append(loc.copy())
    angles.append(p.matrix_world.to_quaternion())
    axispos=axis.matrix_world.translation
    points=[o.matrix_world@v for o,vs in bounded.items()for v in vs]
    floor=min(pt.z for pt in points)
    if i<185:pavement.append((floor-1.0035,i))
    else:pavement.append((floor,i))
    if min(pt.x for pt in points)<.154 and max(pt.x for pt in points)>-.154:
        gate.append((door.matrix_world.translation.z-max(pt.z for pt in points),i,min(pt.z for pt in points),1.942-max(abs(pt.y+.46)for pt in points)))
    if min(pt.x for pt in points)<axispos.x+.46 and max(pt.x for pt in points)>axispos.x-.46:
        throat.append((axis['Clear radius']-max(math.hypot(pt.z-axispos.z,pt.y-axispos.y)for pt in points),i))
    height.append((max((pt-loc).length for pt in points),i))
speed=[(b-a)*24. for a,b in zip(positions,positions[1:])]
print("Peak sampled speed",max(s.length for s in speed),"max step deg",max(math.degrees(2*math.acos(min(1,abs(x.dot(y))))) for x,y in zip(angles,angles[1:])))
print("Envelope radius",max(height),"ground or pad gap",min(pavement))
print("Shutter",len(gate),gate[0][1],gate[-1][1],"min z gap",min(gate),"lowest",min(g[2] for g in gate),"lateral",min(g[3] for g in gate))
print("Ring",len(throat),throat[0][1],throat[-1][1],"min radial",min(throat))
print("X=0, 4.5 samples",positions[419][:],positions[556][:])
assert abs(positions[419].x)<1e-5 and abs(positions[556].x-4.5)<1e-5
assert min(gate)[0]>.28 and min(t[2] for t in gate)>.2 and min(t[3]for t in gate)>1
assert min(throat)[0]>.14
assert min(pavement)[0]>-.00001
print("PASS full window check of transformed per-part boxes against the two apertures.")

from bpy_extras.object_utils import world_to_camera_view
from collections import Counter
mrk=sorted(s.timeline_markers,key=lambda m:m.frame)
print("Blender",bpy.app.version_string,"scene",s.name,"objects",len(s.objects),"collections",len(bpy.data.collections),"actions",len(bpy.data.actions),"materials",len(bpy.data.materials))
print("Cuts",[(m.name,m.frame,m.camera.name) for m in mrk])
r=s.render
print("Settings",r.engine,r.resolution_x,r.resolution_y,r.image_settings.color_depth,s.cycles.samples,s.view_settings.view_transform,s.view_settings.look,s.view_settings.exposure,r.filepath)
print('External files',len(bpy.utils.blend_paths(absolute=True,packed=False)),'linked libraries',len(bpy.data.libraries),'texts',len(bpy.data.texts))
assert not bpy.utils.blend_paths(absolute=True,packed=False) and not bpy.data.libraries and not bpy.data.texts
assert r.engine=='CYCLES' and s.cycles.samples==32 and r.resolution_x==1280 and r.resolution_y==720 and r.resolution_percentage==100
assert r.fps==24 and r.fps_base==1 and s.frame_start==1 and s.frame_end==720
assert r.image_settings.color_depth=='16' and r.image_settings.color_mode=='RGB' and r.filepath.startswith('//')
assert s.unit_settings.system=='METRIC' and s.unit_settings.scale_length==1.
assert [m.frame for m in mrk]==[1,77,135,193,245,303,343,404,466,531,588,648]
assert all(m.camera is not None and m.camera.animation_data.action and m.camera.name=='CAM.S%02d'%i for i,m in enumerate(mrk,1))
crew=by['RIG.Ren'];assert len(crew.pose.bones)==18
touch=[];seen=[];outside=[];obs=[];errors=[];turns=[];prior={};prev=None
for i in range(1,721):
    s.frame_set(i)
    mc=max((m for m in mrk if m.frame<=i),key=lambda m:m.frame)
    assert s.camera==mc.camera
    cam=s.camera
    for b in crew.pose.bones:
        m=crew.matrix_world@b.matrix
        q=m.to_quaternion()
        if b.name in prior:
            a=math.degrees(2*math.acos(min(1.,abs(q.dot(prior[b.name])))))
            turns.append((a,i,b.name))
        prior[b.name]=q
    for v in ['R','L']:
        a=by['Ren.Thumb.'+v+'.Check.Thumb.'+v]
        b=by['Check.Stick.'+v]
        touch.append(((a.matrix_world.translation-b.matrix_world.translation).length,i))
    if 135<=i<=192 or 245<=i<=302 or 343<=i<=587 or 648<=i<=720:
        eye=cam.matrix_world.translation;center=p.matrix_world.translation
        cp=world_to_camera_view(s,cam,center)
        seen.append((i,cp.x,cp.y))
        if not(.08<cp.x<.92 and .09<cp.y<.91 and cp.z>.08):outside.append((i,cp.x,cp.y))
        vec=center-eye
        hit,loc,normal,idx,obj,_=s.ray_cast(dg,eye,vec.normalized(),distance=vec.length+.01)
        if hit and obj not in bounded and obj.name!='WATCH.Scanner veil':
            obs.append((i,obj.name))
    if prev and prev[1]==cam:
        a=math.degrees(2*math.acos(min(1.,abs(prev[0].dot(cam.matrix_world.to_quaternion())))))
        if a>6:errors.append((i,a))
    prev=(cam.matrix_world.to_quaternion(),cam)
print("Measured controls",len(touch),"peak gap m",max(touch),"max bone rotation deg", max(turns))
print("Projected center",len(seen),"X",min(t[1] for t in seen),max(t[1] for t in seen),"Y",min(t[2]for t in seen),max(t[2]for t in seen))
print("Outside",len(outside),outside[:3])
print("Ray obstruction",len(obs),obs[:8],"lens spikes",errors[:6])
assert max(touch)[0]<1e-5 and len(touch)==1440
assert not outside and not obs and not errors
print('PASS camera, framing, crew and input contact')
```

## 01_project/build_original.py

```python
"""SUNDOG / Under the mill, an original drone chase.
Blender 5.0.0, metric world, frame rate of 24 fps.
Run in a clean background instance. The result needs no scripts at runtime.
"""
import bpy, bmesh, math, random, sys
from pathlib import Path
from math import pi,sin,cos,exp,sqrt,radians,atan2
from mathutils import Vector,Matrix,Euler
V=Vector
rand=random.Random(5394)
bpy.ops.wm.read_factory_settings(use_empty=True)
sc=bpy.context.scene
D=Path(__file__).resolve().parent
opts=sys.argv[sys.argv.index('--')+1:] if '--' in sys.argv else []
VERSION=opts[0] if opts else 'film'
assert VERSION.replace('_','').isalnum()
sc.name='Sundog | The mill'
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
r.filepath='//../04_render/continuous/Sundog_'
r.film_transparent=False
r.dither_intensity=.0
sc.view_settings.view_transform='AgX'
sc.view_settings.look='AgX - Medium High Contrast'
def col(name):
    c=bpy.data.collections.new(name);sc.collection.children.link(c)
    return c
SET=col('SET Rust mill | Lower hall')
FAR=col('SET Foundry | Casting floor')
CAM=col('CAM Shot cameras')
LIT=col('LGT After the squall')
PR=col('PRP Shutter and gantry')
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



# Amber reconnaissance model "Pico". All moving parts stay separate.
dr=col("CHR Pico | scout")
bot=col("CHR Watcher | rail inspector")
kid=col("CHR Ren | hand controls")
fx=col("FX Beams and loose scales")
deck=col("SET Works | detail and salvage")
GUN=surface("Brushed steel • heat blue","3B5663",.32,.77,.0015,.00023,.26)
INK=surface("Black TPE","14222D",.49,.10,.002,.00032)
RIM=mat("Pale aluminium","A9C6C5",.24,.76)
BLACK=mat("Lens • obsidian","091A28",.095,.42)
PANE=mat("Lens • ion blue","167684",.134,.51)
GILT=surface("Patrol • oxide yellow","DE6D24",.415,.35,.003,.0003,.31)
HONEY=surface("Pico • clearcoat","FFB123",.319,.24,.0037,.00018,.08)
OCHRE=mat("Pico • deep yellow","E36712",.31,.33)
IVORY=mat("Pico • markers","FFF0C8",.29,.09)
NAVY=surface("Corroded paint","2B4554",.47,.56,.005,.00051,.5)
RED=mat("Alarm • ruby","FF2914",.3,.11,6.0)
LOW=mat("Patrol • safety","9A2617",.37,.35)
COOL=mat("Transmitter • blue","51F3FB",.16,.0,4.3)
WHITE=mat("Cold glass","CBFDFF",.16,.14,1.8)
RUST=surface("Clinker • hot mill","784C35",.59,.58,.01,.0016,.49)
PIPE=surface("Zinc • chipped","6D837E",.43,.69,.015,.0014,.58)
def label(name,text,p,size,m,collection=SET,r=(pi*.5,0,0),align='CENTER',ex=.0005):
    data=bpy.data.curves.new(name,'FONT');data.body=text
    data.size=size;data.align_x=align;data.align_y='CENTER'
    data.extrude=ex;data.bevel_depth=.00008
    o=obj(name,data,collection);o.location=p;o.rotation_euler=r;data.materials.append(m)
    return o
def mount(par):
    return lambda o:anchor(o,par)
AZ=(0,pi/2,0)
AL=(pi*.5,0,0)
FWD=(pi*.5,0,pi*.5)
drone=point_parent("FLIGHT.Pico",dr)
M=mount(drone)
M(profile("Hull | amber crown",[(-.032,.101,.069,0),(-.024,.158,.099,0),(.014,.167,.112,0),(.049,.128,.091,0),(.075,.093,.071,-.003),(.086,.033,.052,-.004)],HONEY,dr,2))
M(box("Forward guard",(.137,0,.005),(.099,.191,.113),INK,dr,.038,steps=6))
M(box("Flight chassis",(-.006,0,-.032),(.276,.166,.075),GUN,dr,.026,steps=5))
M(box("Battery cartridge",(-.023,0,-.069),(.181,.121,.043),OCHRE,dr,.014))
M(box("Tail bar",(-.146,0,.003),(.032,.171,.07),INK,dr,.011))
M(box("Tail navigation",(-.163,0,.002),(.006,.098,.013),COOL,dr,.003))
M(box("Survey crest",(-.024,0,.078),(.114,.049,.022),IVORY,dr,.011))
M(box("Survey crest strip",(-.038,0,.09),(.024,.05,.002),OCHRE,dr,.001))
M(cyl("Receiver",(-.118,0,.044),.036,.073,GUN,dr))
M(link("Whip",(-.118,0,.066),(-.172,0,.142),.008,RIM,dr))
M(egg("Codec pilot light",(-.171,0,.142),(.011,.011,.011),COOL,dr))
props=[]
for v in (-1,1):
    for dx,rad,ln,paint in [(.184,.089,.019,NAVY),(.197,.072,.017,GUN),(.206,.064,.016,COOL),(.212,.051,.009,BLACK)]:
        M(cyl('Camera | stereo',(dx,v*.046,.009),rad,ln,paint,dr,AZ,.002,36))
    M(egg("Pico lens",(.215,v*.046,.009),(.009,.022,.022),PANE,dr,seg=24))
    M(egg("Lens pin",(.224,v*.046-.005,.017),(.003,.004,.004),WHITE,dr))
    M(box("Side vent",(-.019,v*.097,.008),(.129,.015,.042),INK,dr,.006))
    for n in range(5):
        M(box("Radiator",(-.061+n*.021,v*.106,.006),(.009,.005,.028),GUN,dr,.001,(0,.33,0)))
    M(link("Skid bar",(-.114,.092*v,-.112),(.117,.092*v,-.112),.016,INK,dr))
    for u in (-1,1):
        M(link("Landing gear",(.062*u,.065*v,-.038),(.093*u,.092*v,-.112),.013,RIM,dr))
        x,y=.153*u,.172*v
        M(beam("Carbon arm",(.048*u,.035*v,-.008),(x,y,.002),.023,INK,dr,.046,.007))
        M(link("Motor feeder",(.07*u,.046*v,.004),(x,y,.011),.006,OCHRE,dr))
        M(cyl("Bearing",(x,y,.012),.061,.073,GUN,dr,b=.006))
        M(cyl("Motor ring",(x,y,.028),.064,.018,HONEY,dr,b=.003))
        M(cyl("Stator",(x,y,.051),.048,.029,INK,dr))
        M(tor("Rotor cage",(x,y,.068),.129,.0065,IVORY if u==1 else HONEY,dr))
        for a in range(3):
            ang=a*2.0944+pi*(v>0)
            M(link("Cage tie",(x+.021*cos(ang),y+.021*sin(ang),.012),(x+.127*cos(ang),y+.127*sin(ang),.065),.0055,GUN,dr))
        hub=point_parent("Rotor.%s.%s"%('F'if u>0 else 'A','L' if v>0 else 'R'),dr,drone)
        hub.location=(x,y,.068)
        props.append((hub,u*v))
        H=mount(hub)
        H(cyl("Fan hub",(0,0,.003),.033,.023,BLACK,dr))
        H(cyl("Bearing cap",(0,0,.015),.018,.007,RIM,dr))
        for j in range(3):
            k=2*pi*j/3
            H(egg("Airfoil",(.066*cos(k),.066*sin(k),0),(.055,.012,.003),NAVY,dr,(.33*u*v,0,k),seg=16))
            H(box("Blade tip",(.109*cos(k),.109*sin(k),0),(.009,.014,.004),IVORY,dr,.001,(.33*u*v,0,k)))
# Kinematics. XY forward, Z height, attitude from acceleration and a timed bank.
flight=[
    (1,-4.64,-.86,1.1235),(117,-4.64,-.86,1.1235),(147,-4.61,-.873,1.585),
    (184,-4.198,-.905,2.345),(213,-3.81,-.73,2.409),(247,-3.118,-.651,2.392),
    (271,-2.72,-.571,2.271),(301,-2.355,-1.307,1.975),(326,-2.16,-1.426,2.408),
    (348,-1.867,-1.291,2.342),(387,-1.047,-.77,.969),(407,-.501,-.562,.574),
    (420,0,-.485,.544),(444,.929,-.596,.584),(469,1.883,-.864,.825),
    (504,2.813,-1.396,1.888),(529,3.533,-.661,2.303),(557,4.5,-.5,2.14),
    (580,5.42,-.342,2.203),(609,6.344,.065,2.558),(645,6.717,.193,2.366),
    (683,6.844,.224,2.245),(720,7.846,.36,3.535)]
def path(f):
    p=V([shove(f,[(k[0],k[j])for k in flight])for j in (1,2,3)])
    p.z+=.026*sin((f-117)*.171)*win(f,117,163)*(1-win(f,344,405))+.029*sin((f-594)*.13)*win(f,581,627)
    return p
def attitude(f):
    vel=(path(f+2)-path(f-2))*6
    acc=(path(f+4)-2*path(f)+path(f-4))*36
    y=shove(f,[(1,-24),(112,-24),(153,-22),(191,3),(212,-9),(255,22),(276,-4),(302,-39),(336,-19),(366,16),(420,5),(443,-8),(485,-36),(519,26),(553,2),(580,16),(633,-42),(663,-97),(681,-105),(720,-25)])
    pitch=math.degrees(atan2((rot(0,0,-y)@acc).x+.9*vel.x,9.81))*.81+10*bump(f,334,365,401)-7*bump(f,462,488,516)
    bank=-math.degrees(atan2((rot(0,0,-y)@acc).y+vel.y,9.81))*.86+8*bump(f,258,276,303)-9*bump(f,288,313,340)
    return rot(bank*win(f,117,129),pitch*win(f,117,129),y)
def shutterZ(f):
    return 4.516-3.53*win(f,265,464)-.973*win(f,465,514)
for f in range(1,721):
    locrot(drone,f,path(f),attitude(f))
    for i,(rotor,dir) in enumerate(props):
        runtime=(f-83) if f>=116 else (max(f-50,0)**2)/132
        angle=(runtime*(36.9+.023*i)+sin(f*.129)*1.95*win(f,94,146))*dir
        key(rotor,'rotation_euler',(0,0,angle),f)
drone['Guide']='Flight / launch at 117 / shutter crossing 420 / annular exit 557 / signal return 663'


def coverWall(q,mid,width,height):
    for u in [-1,1]:
        edge=mid+u*width
        x2=5.8*u
        M=(x2+edge)/2
        box("Pier | transverse",(q,M,2.94),(.265,abs(x2-edge),5.88),RUST,PR,.03)
        for n in range(5):
            y=edge+u*(n*.655+.225)
            if abs(y)>5.6:continue
            box("Pier brace",(q-.208,y,2.94),(.234,.128,5.88),PIPE,PR,.023)
        for i in (1,2,3):
            z=.45+i*1.34
            box("Pier belt",(q-.134,M,z),(.111,abs(x2-edge),.103),NAVY,PR,.009)
    box("Masonry head",(q,mid,(height+5.88)/2),(.241,width*2,5.88-height),NAVY,PR,.014)
    for u in (-1,1):
        for d in (-1,1):
            box("Arch profile",(q+.139*d,mid+u*(width+.076),2.928),(.142,.235,5.856),GUN,PR,.014)
            box("Arch corner",(q+.22*d,mid+u*(width+.101),2.91),(.021,.063,5.79),PIPE,PR,.005)
        box("Corner guard",(q,mid+u*(width+.104),.498),(.551,.265,.996),GILT,PR,.042)
        for n in range(3):
            box("Hazard band",(q,mid+u*(width+.104),.253+n*.229),(.57,.273,.092),INK,PR,.01)
coverWall(0,-.46,1.975,4.74)
gate=point_parent('LOCK.Shutter',PR)
gate['Description']='Lower edge pivot. Moving down beyond the vehicle at the exit.'
H=mount(gate)
# Every slat enters a hidden overhead cavity above the arch.
for n in range(24):
    z=.213*n+.175
    H(box("Interlock slat",(0,-.46,z),(.131,3.95,.202),PIPE if n%4==0 else NAVY,PR,.013))
    H(box("Rolled lip",(-.071,-.46,z-.068),(.034,3.95,.031),GUN,PR,.004))
    for d in (-1,1):
        H(cyl("Rivet",(-.073,-.46+d*1.77,z+.034),.039,.026,RIM,PR,AZ,.003,10))
H(box("LOCK.Sill",(0,-.46,.103),(.282,3.935,.206),GILT,PR,.016))
for d in (-1,1):
    for n in range(12):
        H(box('Warning stripe',(.142*d,-2.25+n*.318,.105),(.004,.134,.189),INK,PR,.002,(.52,0,0)))
    H(box("Signal",(.092*d,-.46,.463),(.069,1.4,.322),INK,PR,.013))
    H(label("Shaft ID","F   /   9",(.13*d,-.46,.463),.236,IVORY,PR,(pi/2,0,d*pi/2)))
    H(box("Position indicator",(.092*d,-.46,.746),(.025,1.055,.031),RED,PR,.004))
for f in range(1,721):key(gate,"location",(0,0,shutterZ(f)),f)
for d in (-1,1):
    box("Beam",(d*.143,-.46,4.64),(.254,4.626,.395),GUN,PR,.016)
    box("Beam wear",(d*.267,-.46,4.728),(.048,4.562,.121),GILT,PR,.014)
    for i in range(8):cyl("Anchor bolt",(d*.302,-2.42+i*.562,4.747),.075,.043,GUN,PR,AZ,.005,6)
def tunnel(name,x0,cy,cz,r_inner,r_outer,width,paint):
    verts=[];faces=[]
    for i in range(72):
        a=2*pi*i/72
        for x,r in [(-width/2,r_inner),(-width/2,r_outer),(width/2,r_outer),(width/2,r_inner)]:
            verts.append((x0+x,cy+cos(a)*r,cz+sin(a)*r))
    for k in range(72):
        for j in range(4):
            a=k*4+j;b=k*4+(j+1)%4
            faces.append((a,(a+4)%288,(b+4)%288,b))
    o=mesh(name,verts,faces,paint,PR,False)
    for p in o.data.polygons:p.use_smooth=p.index%4 in [1,3]
    m=o.modifiers.new('Rolled edge','BEVEL');m.width=.009;m.segments=3
    return o
x0,cy,cz=4.5,-.50,2.14
coverWall(x0,cy,1.402,3.538)
box("Vent sill",(x0,cy,.371),(.355,2.808,.742),NAVY,PR,.023)
for i in range(4):
    phase=i*pi/2
    vs=[];faces=[]
    # Filler between the circular throat and the square opening.
    for j in range(19):
        a=phase-pi/4+j*(pi/36)
        for radius in (1.21,1.408/max(abs(cos(a)),abs(sin(a)))):
            vs.append((x0,cy+cos(a)*radius,cz+sin(a)*radius))
        if j:faces.append((j*2-2,j*2-1,j*2+1,j*2))
    mesh("Panel corner",vs,faces,PIPE,PR,False)
tunnel("VENT.Throat",x0,cy,cz,.748,1.085,.852,GUN)
tunnel("VENT.Race",x0,cy,cz,1.06,1.362,.413,NAVY)
for d in (-1,1):
    tunnel("Seal",x0+d*.405,cy,cz,.748,.827,.105,GILT)
    tunnel("Brace ring",x0+d*.239,cy,cz,1.223,1.37,.086,PIPE)
    tunnel("Inner guide",x0+d*.439,cy,cz,.756,.777,.047,IVORY)
    for j in range(32):
        a=2*pi*j/32
        cyl("Stud",(x0+d*.29,cy+1.284*cos(a),cz+1.284*sin(a)),.071,.054,RIM,PR,AZ,.003,6)
        box("Stator fin",(x0+d*.318,cy+1.002*cos(a),cz+1.002*sin(a)),(.083,.342,.076),RUST if j%4 else GILT,PR,.013,(a+.11,0,0))
    for j in range(4):
        a=pi/2*j+pi/4
        box("Thermal stripe",(x0+d*.456,cy+.801*cos(a),cz+.801*sin(a)),(.014,.045,.256),COOL,PR,.004,(a,0,0))
vent=point_parent("CHECK.ThroatAxis",PR)
vent.location=(x0,cy,cz)
vent['Clear radius']=.748;vent['Depth half']=.458
floor=surface("Casting floor | rain","455662",.325,.24,.058,.0038,.48)
box('Floor',(0,0,-.166),(26,12,.33),floor,SET,.01)
box('Starter plinth',(-4.64,-.86,.455),(.847,.891,.91),NAVY,PR,.042)
box('Bench edge',(-4.64,-.86,.949),(.918,.947,.101),PIPE,PR,.022)
box('Foam',(-4.64,-.86,1.001),(.792,.823,.005),INK,PR,.001)
for i in (-1,1):
    box('Cradle lip',(-4.64,-.86+i*.41,1.019),(.821,.04,.051),RUST,PR,.009)


# A rail-bound foundry inspector. Separate running gear, pan, tilt and iris.
warden=point_parent('WATCH.Transit',bot)
W=mount(warden)
turret=point_parent('WATCH.Pan',bot,warden);turret.location=(0,0,1.562)
T=mount(turret)
eye=point_parent('WATCH.Tilt',bot,turret);eye.location=(0,0,.58)
E=mount(eye)
wheels=[];irises=[]
for v in [-1,1]:
    box("Track",(-3.945,1.305+v*.353,.068),(7.52,.103,.132),RUST,SET,.016)
    box("Rail",(-3.945,1.305+v*.353,.13),(7.52,.128,.047),PIPE,SET,.008)
    for i in range(12):
        box("Cross tie",(-.482-i*.605,1.305+v*.362,.044),(.141,.584,.088),NAVY,SET,.012)
    W(box("Wheel guard",(0,v*.422,.519),(1.414,.307,.533),GILT,bot,.154,steps=6))
    W(box("Trim rail",(0,v*.547,.528),(1.42,.057,.121),GUN,bot,.029))
    W(box("Heat sink",(0,v*.574,.546),(.574,.074,.316),INK,bot,.038))
    for j in range(7):
        W(box("Gill",(-.196+j*.064,v*.612,.535),(.028,.021,.208),NAVY,bot,.011,(0,.23,0)))
    for u in (-1,1):
        wheel=point_parent("WATCH.Axle",bot,warden)
        wheel.location=(.463*u,.353*v,.389)
        wheels.append(wheel)
        Dsk=mount(wheel)
        for h,r,l,m in [(0,.473,.221,INK),(.109,.393,.058,NAVY),(.131,.312,.034,RIM),(.154,.215,.046,GUN),(.183,.091,.043,GILT)]:
            Dsk(cyl("Rail bearing",(0,v*h,0),r,l,m,bot,AL,.011,36))
        for k in range(8):
            p=k*.7854
            Dsk(cyl("Wheel bolt",(.133*cos(p),.154*v,.133*sin(p)),.035,.036,GUN,bot,AL,.002,6))
        W(link("Armature brace",(.49*u,.278*v,.769),(.288*u,.235*v,1.342),.143,GUN,bot))
        W(link("Ram",(.472*u,.285*v,.829),(.278*u,.236*v,1.284),.096,RIM,bot))
        W(cyl("Axial pin",(.405*u,.32*v,.984),.097,.081,PIPE,bot,AL))
        W(box("Parking signal",(.691*u,.38*v,.622),(.041,.204,.052),RED,bot,.017))
W(box("Main chassis",(0,0,.623),(1.376,.735,.574),NAVY,bot,.12))
W(cyl("Ram boot",(0,0,.946),.609,.218,INK,bot,b=.019,n=40))
for i in range(6):
    W(tor("Boot lip",(0,0,.93+.061*i),.28,.041,GUN,bot))
W(cyl("Pan bearing",(0,0,1.386),.87,.244,GUN,bot,b=.029,n=64))
W(cyl("Pan wear",(0,0,1.464),.881,.073,PIPE,bot,b=.008,n=64))
T(cyl("Turret",(0,0,0),.947,.148,GILT,bot,b=.036,n=56))
for v in (-1,1):
    T(beam("Trunnion",(-.146,.483*v,.009),(.0,.524*v,.576),.174,NAVY,bot,.271,.047))
    T(cyl("Tilt drive",(0,.542*v,.58),.472,.219,GILT,bot,AL,.029,48))
    T(cyl("Cap",(0,.666*v,.58),.308,.082,GUN,bot,AL,.028,36))
    T(cyl("Cap lens",(0,.716*v,.58),.193,.039,INK,bot,AL,.009,36))
    for j in range(5):
        h=j*pi*.4
        T(cyl("Lug",(.189*cos(h),.663*v,.58+.189*sin(h)),.047,.037,RIM,bot,AL,.002,8))
    T(box("Indicator",(0,.736*v,.58),(.132,.011,.023),RED,bot,.003))
    T(tube("Supply loom",[(-.088,.38*v,.033),(-.359,.537*v,.074),(-.499,.569*v,.349),(-.136,.532*v,.512)],.032,INK,bot))
E(box("Sensor yoke",(-.074,0,0),(.919,.935,.748),NAVY,bot,.187,steps=6))
E(box("Hood",(-.028,0,.238),(1.01,.948,.368),GILT,bot,.128,steps=6))
E(box("Brow",(.459,0,.285),(.315,1.012,.16),GILT,bot,.059,steps=4))
E(box("Nameplate",(.599,0,.305),(.037,.468,.106),GUN,bot,.01))
E(label("Watcher ID","W - 17",(.624,0,.307),.074,IVORY,bot,FWD))
E(box("Transceiver",(-.322,0,.407),(.233,.39,.064),GUN,bot,.022))
E(link("Antenna",(-.325,.131,.402),(-.398,.155,.74),.031,PIPE,bot))
E(egg("Transceiver lamp",(-.398,.155,.74),(.037,.037,.037),RED,bot))
for u in (-1,1):
    E(box("Radio",(-.46,u*.211,-.053),(.198,.251,.487),GUN,bot,.053))
    for j in range(6):
        E(box("Rear grille",(-.568,u*.211,-.183+j*.063),(.031,.191,.026),INK,bot,.009))
    E(box("Cheek",(.344,.413*u,-.031),(.33,.171,.51),NAVY,bot,.062))
    E(box("Beacon",(.51,.422*u,-.019),(.036,.068,.31),INK,bot,.013))
    for j in range(3):
        E(box("Readout",(.534,.422*u,-.101+j*.074),(.02,.028,.051),RED,bot,.007))
for x,diam,length,matr in [(.298,.71,.324,INK),(.441,.665,.112,PIPE),(.477,.63,.145,GUN),(.561,.549,.033,LOW),(.581,.512,.014,RED),(.596,.477,.039,INK),(.623,.415,.043,GUN),(.648,.37,.047,BLACK),(.664,.312,.031,RED),(.681,.254,.023,LOW),(.697,.212,.036,INK),(.713,.179,.032,RED)]:
    E(cyl("Iris", (x,0,-.033),diam,length,matr,bot,AZ,.009,64))
E(tor("Aperture light",(.714,0,-.033),.094,.01,RED,bot,AZ))
E(egg("Hot pupil",(.735,0,-.033),(.039,.057,.057),IVORY,bot))
for i in range(12):
    a=pi*i/6
    root=point_parent("Focus iris",bot,eye)
    root.location=(.684,.194*cos(a),-.033+.194*sin(a))
    anchor(box("Aperture tooth",(0,0,.00),(.062,.087,.048),GUN,bot,.009),root)
    irises.append((root,a))
for v in (-1,1):
    E(cyl("Cheek bolt",(.544,.333*v,.134),.064,.029,RIM,bot,AZ,.004,8))
# The beam is a real spot. Dust and its pool on the set follow the gimbal.
d=bpy.data.lights.new('Scanner • ruby spot','SPOT');d.color=rgb('FF280A')[:3]
d.spot_size=.487;d.spot_blend=.31;d.shadow_soft_size=.078
spot=E(obj("WATCH.Optic",d,bot));spot.location=(.803,0,-.033);spot.rotation_euler=(0,-pi/2,0)
# Soft, tapering hologram uses an additive transparent shell rather than a texture.
beam_mat=bpy.data.materials.new("Visible scatter");beam_mat.use_nodes=True
nodes=beam_mat.node_tree.nodes;connect=beam_mat.node_tree.links.new
nodes.clear();out=nodes.new('ShaderNodeOutputMaterial');out.location=(477,0)
add=nodes.new('ShaderNodeAddShader');add.location=(227,0)
t=nodes.new("ShaderNodeBsdfTransparent");t.location=(-23,66)
em=nodes.new("ShaderNodeEmission");em.inputs[0].default_value=rgb('FF2807');em.inputs[1].default_value=.211;em.location=(-23,-115)
connect(em.outputs[0],add.inputs[1]);connect(t.outputs[0],add.inputs[0]);connect(add.outputs[0],out.inputs[0])
verts=[];fs=[]
for i in range(40):
    a=pi*i/20
    for x,r in [(0,.063),(1,.334)]:verts.append((x,r*cos(a),r*sin(a)))
    p=i*2;q=(p+2)%80;fs.append((p,q,q+1,p+1))
cone=E(mesh("WATCH.Scanner veil",verts,fs,beam_mat,bot,True));cone.location=(.777,0,-.033)
for k in ('visible_shadow','visible_glossy','visible_diffuse','visible_transmission','visible_volume_scatter'):
    setattr(cone,k,False)
def motor(f):
    return shove(f,[(1,-1.147),(94,-1.77),(162,-2.76),(218,-3.481),(248,-3.421),(301,-3.041),(341,-2.866),(399,-2.126),(460,-1.209),(498,-1.177),(528,-1.284),(589,-1.667),(720,-4.51)])
def track(f):
    p=path(f)
    # Screen direction stays on the -Y side of the rail.
    focus=vec(f,[(1,1.289,-2.41,1.249),(81,-1.448,-1.366,.11),(141,-3.221,.057,.521),(184,-5.646,-.093,1.476),(244,-2.64,-.448,2.134)])
    blend=win(f,194,218)*(1-win(f,417,455))
    fallback=vec(f,[(343,-.089,-.552,.839),(443,-.057,-.42,.576),(471,-.102,-.279,1.26),(492,-.121,-.068,.37),(528,-.12,-.785,1.728),(582,-2.47,-1.22,.27),(689,-4.565,-2.2,1.09)])
    return mix(mix(focus,fallback,win(f,264,308)),path(f-5),blend)
for f in range(1,721):
    x=motor(f)
    key(warden,"location",(x,1.305,0),f)
    for o in wheels:key(o,"rotation_euler",(0,(x+1.147)/.236,0),f)
    v=track(f)-V((x,1.305,2.108))
    key(turret,"rotation_euler",(0,0,atan2(v.y,v.x)),f)
    key(eye,"rotation_euler",(0,atan2(-v.z,hypot(v.x,v.y)),0),f)
    active=win(f,174,192)*(1-win(f,472,499))
    # Constrain the graphic to the near side of the shutter.
    k=max(.005,min(v.length-.885,(max(.885,(-.287-x)*v.length/max(.0001,v.x))-.835)))*active
    key(cone,'scale',(max(.0001,k),max(active,.0001),max(active,.0001)),f)
    key(d,'energy',49+active*194,f)
    for iris,a in irises:key(iris,'rotation_euler',(a+win(f,194,225)*.9-.43*win(f,442,535),0,0),f)


class Pilot:
    def __init__(self,label):
        self.label=label
        self.c=c=kid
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
            spec['Thumb'+t]=((.359,side*.147,1.08),'Palm'+t)
        spec['Remote']=((.363,0,1.016),'Spine')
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
    def mount(self,part,o):
        o.name=self.label+'.'+part+'.'+o.name
        o.parent=self.rig;o.parent_type='BONE';o.parent_bone=part
        o.matrix_parent_inverse=Matrix.Translation(-.096*Y)
        return o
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
# Amber reconnaissance model "Pico". All moving parts stay separate.


# Ren • hand-painted color blocking, knit cap, parka, a safety reflector
ren=Pilot('Ren')
def attach(b):
    return lambda o:ren.mount(b,o)
FLAX=surface("Waffle knit","FDA633",.76,.0,.002,.00081,.13)
REDKNIT=surface("Orange marled wool","DE5A23",.71,.0,.003,.001,.12)
MINT=surface("Storm jacket","309586",.47,.0,.004,.00059,.23)
DEEP=surface("Storm jacket | elbows","1A454B",.58,.0,.005,.00044,.08)
JEAN=surface("Slate denim","2F4255",.7,.0,.002,.00061,.16)
HAIR=surface("Espresso","391D1C",.47,.0,.0021,.00035,.21)
SKIN=mat("Freckled almond","EFA17A",.54)
ROUGE=mat("Sunburn","D46B52",.66)
LINING=mat("Biscuit sherpa","F1D9AC",.76)
COVE=mat("Garnet","682D32",.64)
TAN=surface("Suede","A45634",.68,.0,.006,.0004)
bone=attach('Spine')
bone(profile("Inner coat",[(.006,.115,.191,0),(.027,.178,.216,0),(.093,.161,.182,0),(.199,.154,.171,0),(.312,.153,.198,0),(.376,.141,.214,-.018),(.404,.133,.164,-.016),(.447,.087,.082,0)],MINT,kid,2))
bone(profile("Windstopper",[(.017,.133,.181,0),(.009,.171,.195,0),(.061,.174,.214,0),(.089,.148,.198,0)],DEEP,kid,1))
bone(tube("Zip",[(.158,0,.032),(.154,0,.159),(.147,0,.312),(.117,0,.373),(.097,0,.416)],.009,INK,kid))
bone(box("Zip pull",(.152,0,.344),(.013,.019,.042),RIM,kid,.005))
bone(egg("Hood",(-.167,0,.345),(.134,.195,.143),DEEP,kid,(0,.62,0)))
bone(tor("Fleece collar",(-.028,0,.396),.152,.049,LINING,kid,(0,.244,0)))
bone(cyl("Neck",(0,0,.454),.147,.206,SKIN,kid))
bone(egg("Backpack",(-.201,0,.18),(.088,.166,.197),TAN,kid))
bone(box("Back pocket",(-.279,0,.203),(.05,.264,.166),INK,kid,.024))
bone(box("Chest patch",(.127,-.102,.271),(.021,.065,.047),IVORY,kid,.005,(0,0,-.447)))
bone(box("Chest tick",(.138,-.105,.272),(.009,.044,.013),REDKNIT,kid,.003,(.233,0,-.447)))
hips=attach('Hips')
hips(egg("Seat",(-.026,0,.013),(.153,.188,.106),JEAN,kid))
for i in [-1,1]:
    bone(tube("Webbing",[(-.195,.101*i,.02),(-.184,.165*i,.31),(-.094,.155*i,.389),(.034,.141*i,.389),(.111,.11*i,.335),(.132,.097*i,.226),(.093,.15*i,.118),(-.145,.142*i,.055)],.022,DEEP,kid))
    bone(tube("Cord",[(.109,.053*i,.399),(.161,.056*i,.351),(.154,.048*i,.244)],.005,IVORY,kid))
    bone(cyl("Crimp",(.154,.048*i,.248),.014,.019,GILT,kid))
    t='.R' if i<0 else '.L'
    thigh=attach("Thigh"+t)
    thigh(profile("Jeans",[(0,.074,.072,0),(.027,.102,.093,0),(.174,.096,.087,.01),(.312,.082,.078,0),(.371,.065,.062,0)],JEAN,kid))
    thigh(box("Pouch",(0,.084*i,.135),(.132,.032,.13),DEEP,kid,.013))
    thigh(egg("Knee",(0,0,.358),(.081,.077,.087),JEAN,kid))
    leg=attach("Leg"+t)
    leg(profile("Cuff",[(0,.056,.067,0),(.038,.081,.083,0),(.122,.086,.09,0),(.211,.074,.076,0),(.32,.067,.057,0)],JEAN,kid))
    leg(cyl("Fold",(0,0,.259),.15,.061,DEEP,kid,b=.011))
    leg(cyl("Crew sock",(0,0,.31),.124,.104,REDKNIT,kid))
    boot=attach("Boot"+t)
    boot(box("Sole",(.045,0,-.0715),(.292,.151,.043),IVORY,kid,.019))
    boot(profile("Boot",[(-.065,.128,.073,.048),(-.035,.163,.084,.058),(.021,.127,.073,.034),(.057,.08,.069,0),(.112,.071,.071,0)],TAN,kid,2))
    boot(egg("Reinforced toe",(.149,0,-.027),(.06,.076,.038),GUN,kid))
    for j in range(3):
        boot(tube("Shoelace",[(.04+.027*j,-.068,.012-.012*j),(.05+.022*j,0,.065-.017*j),(.04+.027*j,.068,.012-.012*j)],.005,LINING,kid))
    arm=attach("Arm"+t)
    arm(egg("Shoulder pad",(0,0,.068),(.093,.102,.134),MINT,kid))
    arm(profile("Sleeve",[(.028,.063,.071,0),(.093,.098,.096,.009),(.169,.086,.084,0),(.251,.085,.079,0),(.287,.063,.061,.003)],MINT,kid))
    arm(cyl("Band",(0,0,.157),.188,.033,FLAX,kid,b=.005))
    arm(cyl("Piping",(0,0,.186),.182,.012,IVORY,kid,b=.003))
    arm(egg("Elbow",(0,0,.277),(.081,.08,.083),DEEP,kid))
    fore=attach("Sleeve"+t)
    fore(profile("Shirred cuff",[(-.021,.064,.067,0),(.039,.089,.094,0),(.08,.082,.081,0),(.188,.071,.068,0),(.216,.066,.062,0),(.247,.048,.051,0)],DEEP,kid))
    fore(cyl("Elastic",(0,0,.229),.139,.057,INK,kid,b=.011))
    fore(cyl("Wrist",(0,0,.268),.081,.062,SKIN,kid,b=.006))
head=attach("Head")
head(profile("Jaw",[(-.214,.063,.077,.056),(-.198,.133,.149,.041),(-.152,.181,.19,.027),(-.09,.219,.231,.014),(.021,.231,.24,.0),(.145,.211,.238,-.008),(.207,.147,.151,-.011),(.226,.06,.076,-.016)],SKIN,kid,2,44))
head(egg("Nose",(.229,0,-.078),(.029,.034,.025),SKIN,kid))
head(egg("Hair cap",(-.044,0,.052),(.234,.258,.232),HAIR,kid))
for j in range(17):
    a=.28+((2*pi-.56)/16)*j
    p=(.203*cos(a)-.029,.209*sin(a),.058+.032*cos(a*3))
    if abs(sin(a))<.791 and cos(a)>.0:continue
    head(egg("Locks",p,(.058,.054,.095),HAIR,kid,(.123*sin(a),-.199*cos(a),a)))
for j in range(8):
    a=.28-.16*j
    head(egg("Fringe",(.197*cos(a)+.009,.204*sin(a),.113+.016*cos(j*.871)),(.053,.06,.077),HAIR,kid,(.671+.13*j,-.093,a)))
cap=head(profile("Knitted toque",[(.088,.189,.197,0),(.111,.271,.275,-.009),(.17,.27,.271,-.012),(.245,.253,.243,-.034),(.296,.212,.209,-.049),(.325,.193,.173,-.067),(.337,.131,.127,-.086),(.369,.064,.06,-.12)],FLAX,kid,2,48))
head(profile("Turn up",[(.076,.251,.254,-.005),(.091,.283,.278,-.01),(.145,.291,.286,-.012),(.188,.276,.281,-.019),(.189,.255,.255,-.021)],REDKNIT,kid,2,52))
for j in range(84):
    a=2*pi*j/84
    if -.68<a-2*pi<-.221:continue
    head(egg("Knit rib",(.283*cos(a)-.014,.28*sin(a),.138),(.006,.007,.04),REDKNIT,kid,(0,-.134,a),seg=10,sub=0))
head(egg("Pompom",(-.127,0,.377),(.073,.072,.079),REDKNIT,kid))
badge=head(box("Woven patch",(.241,-.119,.132),(.017,.113,.069),LINING,kid,.007,(0,0,-.44)))
head(label("Woven wings",">>",(.253,-.125,.134),.048,DEEP,kid,(pi/2,0,pi/2-.44)))
eyes={};brows={}
for i in (-1,1):
    head(egg("Ear",(-.036,.232*i,-.054),(.064,.036,.071),SKIN,kid))
    head(egg("Ear inlay",(-.028,.261*i,-.052),(.034,.019,.043),ROUGE,kid))
    head(egg("Tint",(.178,.133*i,-.101),(.006,.035,.017),ROUGE,kid,(0,0,i*.58)))
    for j in range(3):
        head(egg("Freckle",(.205-j*.009,(.107+.013*j)*i,-.09-.009*(j%2)),(.004,.004,.004),HAIR,kid,seg=10))
    lid=head(point_parent("Blink",kid));lid.location=(.203,.09*i,-.028)
    a=mount(lid)
    a(egg("Eye contour",(0,0,.003),(.023,.053,.052),HAIR,kid))
    a(egg("Sclera",(.004,0,-.002),(.022,.052,.05),IVORY,kid))
    iris=a(point_parent("Gaze",kid))
    eyes[i]=(lid,iris)
    for x,z,size,mm in ((.025,0,.032,HAIR),(.03,-.003,.027,DEEP),(.034,.001,.021,BLACK),(.041,.012,.0065,WHITE)):
        anchor(egg("Reflection",(x,.009 if mm==WHITE else 0,z),(.005 if mm!=WHITE else .003,size,size*1.09),mm,kid),iris)
    brows[i]=head(egg("Brow",(.224,.091*i,.048),(.015,.048,.013),HAIR,kid))
lips=head(egg("Mouth",(.207,0,-.135),(.012,.036,.023),COVE,kid))
grin=head(tube("Smile",[(0,-.049,.011),(.003,-.021,.001),(.002,.018,0),(0,.05,.013)],.0045,HAIR,kid));grin.location=(.207,0,-.14)
head(box("Bandage",(.153,-.145,-.125),(.009,.074,.027),LINING,kid,.003,(-.248,0,-.727)))


control=attach("Remote")
control(box("Controller",(0,0,0),(.179,.318,.071),INK,kid,.029,steps=5))
control(box("Faceplate",(-.002,0,.024),(.157,.284,.038),GUN,kid,.017,steps=5))
control(box("Crest",(.089,0,.002),(.015,.162,.046),HONEY,kid,.006))
control(box("Display",(.001,0,.046),(.107,.092,.013),BLACK,kid,.005))
control(box("Display rim",(.001,0,.049),(.093,.081,.01),PANE,kid,.004))
for n in (-1,1):
    control(box("HUD",(.007,n*.029,.055),(.018,.003,.001),COOL,kid,.0004))
    control(box("HUD",(.004,n*.023,.055),(.004,.015,.001),COOL,kid,.0004))
control(tor("Sight",(.002,0,.055),.014,.0014,COOL,kid))
control(link("Antenna",(.058,.047,.026),(.137,.073,.118),.009,RIM,kid))
control(link("Antenna sleeve",(.123,.069,.103),(.147,.087,.141),.016,INK,kid))
control(box("Pair light",(.097,0,.002),(.004,.063,.011),COOL,kid,.001))
sticks={};stickBase={};thumb0={};marker={}
for d in [-1,1]:
    side='.L' if d==1 else '.R'
    control(egg("Controller grip",(-.038,d*.132,-.006),(.091,.04,.044),INK,kid))
    control(box("Trigger",(.067,d*.118,.034),(.036,.056,.032),OCHRE,kid,.009))
    stickBase[d]=V((-.012,.098*d,.052))
    control(cyl("Gimbal housing",stickBase[d],.077,.027,BLACK,kid,b=.005))
    control(tor("Gimbal ring",stickBase[d]+Z*.013,.034,.003,RIM,kid))
    sticks[d]=control(point_parent("Joystick"+side,kid))
    sticks[d].location=stickBase[d]
    stick=mount(sticks[d])
    stick(cyl("Joystick stem",(0,0,.026),.013,.052,RIM,kid))
    stick(cyl("Thumb pad",(0,0,.049),.043,.016,INK,kid,b=.005))
    stick(tor("Thumb rim",(0,0,.055),.018,.002,HONEY,kid))
    marker[d]=stick(point_parent("Check.Stick"+side,kid))
    marker[d].location=(0,0,.057)
    palm=attach("Palm"+side)
    palm(egg("Palm",(-.015,0,0),(.079,.046,.049),SKIN,kid))
    for k in range(4):
        x=-.048+k*.033
        palm(egg("Finger",(x,-.032*d,-.029),(.02,.048,.022),SKIN,kid,(-.47*d,0,.041)))
        palm(egg("Finger tip",(x,-.06*d,-.034),(.017,.025,.02),SKIN,kid,(.22*d,0,0)))
    thumb=attach("Thumb"+side)
    thumb(egg("Thumb",(.015,0,.036),(.023,.022,.048),SKIN,kid))
    thumb(egg("Thumb tip",(.019,0,.085),(.023,.021,.026),SKIN,kid))
    thumb0[d]=thumb(point_parent("Check.Thumb"+side,kid))
    thumb0[d].location=(0,0,.101)
def pilot_input(f,d):
    pitch=seq(f,[(1,0),(76,-.14),(107,.86),(142,.66),(186,.19),(233,.23),(261,-.07),(298,.527),(312,.15),(335,-1),(368,-.88),(409,.06),(435,.13),(461,.87),(505,.671),(549,.12),(588,.44),(615,.04),(662,.32),(670,.09),(703,.92),(720,.96)])
    steer=seq(f,[(1,.03),(93,.09),(116,.18),(159,-.17),(198,.33),(217,.16),(260,.23),(286,-.91),(309,-.11),(329,.88),(369,.27),(418,-.11),(451,-.23),(488,-.53),(511,.69),(537,.16),(569,.24),(589,-.245),(629,-.73),(670,-.13),(694,.51),(720,.5)])
    return rot(19*(steer if d<0 else -.23*pitch),18*(pitch if d>0 else .35*pitch),0)
bodyposes={}
for f in range(1,721):
    tuck=bump(f,243,341,435)
    relief=win(f,586,629)
    inhale=sin(f*.083)
    pelvis=V((-5.703,-.982,.777-.052*tuck+.003*inhale))
    yaw=-8+7*win(f,162,236)-9*tuck
    base=rot(0,0,yaw)
    chest=rot(-2-3*tuck,8.5+.94*inhale+10*tuck-6*relief,yaw-3+2.57*sin(f*.037))
    spine=pelvis+Z*.036
    angle=seq(f,[(1,14),(39,7),(79,31),(107,27),(142,-5),(173,-14),(213,-8),(253,-2),(309,17),(322,27),(339,-2),(381,10),(417,13),(543,-8),(580,-3),(598,16),(612,24),(632,-11),(641,-2),(656,-7),(720,-8)])
    heading=seq(f,[(1,-20),(48,12),(77,-31),(123,-16),(153,3),(199,26),(247,9),(308,-29),(335,-7),(373,11),(427,3),(551,9),(593,-21),(607,-32),(631,1),(721,6)])
    face=rot(4*sin(f*.043)-3*tuck,angle,heading)
    headpos=spine+chest@V((-.032,0,.463))+face@V((.024,0,.164))
    p=spine+chest@V((.411+.033*tuck,0,.313+.055*win(f,45,106)-.102*tuck-.094*relief+.009*inhale))
    remote=rot(-2+3*sin(f*.076)+14*tuck,-13+13*tuck-5*relief,yaw-5*tuck)
    mx=dict(Hips=matrix(pelvis,base),Spine=matrix(spine,chest),Head=matrix(headpos,face),Remote=matrix(p,remote))
    bodyposes[f]=(headpos,p)
    for d in (-1,1):
        side='.L' if d==1 else '.R'
        hip=pelvis+base@V((0,d*.093,0))
        foot=V((-5.694-.089*d,-.994+d*.172,.093))
        knee,_=ik(hip,foot,.358,.355,base@V((1,d*.29,0)))
        mx["Thigh"+side]=matrix(hip,lookz(hip,knee))
        mx["Leg"+side]=matrix(knee,lookz(knee,foot))
        mx["Boot"+side]=matrix(foot,rot(0,0,-9+15*d))
        sh=spine+chest@V((-.008,d*.198,.319))
        paw=p+remote@V((-.009,d*.179,-.014))
        wrist=paw+remote@V((-.061,d*.027,-.014))
        elbow,target=ik(sh,wrist,.28,.27,chest@V((-.391,.41*d,-1.0)))
        assert (target-wrist).length<1.e-5
        mx["Arm"+side]=matrix(sh,lookz(sh,elbow,chest@X))
        mx["Sleeve"+side]=matrix(elbow,lookz(elbow,wrist,chest@Z))
        mx["Palm"+side]=matrix(paw,remote)
        rot0=pilot_input(f,d)
        key(sticks[d],"rotation_euler",rot0.to_euler(),f)
        tip=p+remote@(stickBase[d]+rot0@V((0,0,.057)))
        knuckle=paw+remote@V((-.033,-d*.012,.018))
        turn=lookz(knuckle,tip,remote@Z)
        mx["Thumb"+side]=matrix(tip-(turn@Z)*.101,turn)
        blink=max(bump(f,b-3,b,b+3)for b in (38,68,103,127,201,239,293,315,344,407,466,501,539,587,618,644,685))
        lid,gaze=eyes[d]
        key(lid,'scale',(1,1,.058+.942*(1-blink)),f)
        key(gaze,'location',(-.002,.008*sin(f*.069)-.003*d,-.012*min(1,max(-1,angle/24))),f)
        key(brows[d],'rotation_euler',(d*(.147+.23*tuck-.32*relief),0,d*.42),f)
        key(brows[d],'location',(.216,.092*d,.039+.009*tuck+.006*relief),f)
    key(lips,"scale",(max(.01,.82-.81*relief),.87,.16+(.7*bump(f,180,282,403)+.46*tuck)*(1-relief)),f)
    key(grin,"scale",(1,.091+.94*relief,.019+.97*relief),f)
    ren.pose(f,mx)


# Foundry shell. No image textures, purchased props or linked collections.
WALL=surface("Smoke stain | concrete","706555",.741,.068,.023,.0046,.73)
SLATE=surface("Girders | desaturated blue","233C4B",.51,.574,.008,.0032,.56)
CHALK=surface("Bleached ochre | old lines","C8A56F",.7,.04,.004,.0005,.42)
DUST=surface("Broken casting sand","806D58",.83,0,.012,.001,.39)
GLASS=mat("Aged blue glass","406671",.148,.68,.19)
GLOW=mat("Sunlit panes","F8D9A7",.279,.19,2.32)
FADE=mat("Clouded panes","89B4BB",.45,.13,.65)
MOSS=surface("Sedge","69804A",.82,.0,.015,.0002,.4)
MOSS2=mat("Dry straw","AE964D",.68)
MOSS3=mat("Ground ivy","3D5B3D",.68)
WET=mat("Scrap | water","344E5E",.046,.51)
for side in [-1,1]:
    y=5.7*side
    box("Wall dado",(0,y,1.029),(22.4,.18,2.058),WALL,FAR,.028)
    box("Wall header",(0,y,5.984),(22.4,.18,.868),WALL,FAR,.04)
    box("Window ledge",(0,y-side*.115,2.07),(22.4,.411,.219),RUST,FAR,.011)
    for j in range(9):
        x=-10.4+j*2.6
        for z in (.52,1.09,1.655):
            box("Spalled brick",(x,y-.107*side,z),(2.176,.04,.493),WALL,FAR,.009)
        box("Column",(x,y-.138*side,3.15),(.124,.4,6.3),SLATE,FAR,.009)
        box("Column flange",(x,y-.339*side,3.15),(.35,.06,6.3),PIPE,FAR,.007)
        box("Column boot",(x,y-.21*side,.37),(.613,.647,.74),WALL,FAR,.025)
        if j==8:continue
        for step in range(1,4):
            box("Mullion",(x+step*.65,y,3.797),(.051,.098,3.74),SLATE,FAR)
        for k in range(5):
            box("Crossbar",(x+1.3,y,2.14+k*.841),(2.657,.118,.059),NAVY,FAR,.004)
        # Small gaps, fractured windows and varied glazing.
        for u in range(4):
            for v in range(4):
                cx=x+(u+.5)*.65;cz=2.14+(v+.5)*.841
                w=rand.random()
                if w<.35:continue
                if w<.48:
                    ht=.179+rand.random()*.476
                    vs=[(cx-.304,y,cz-.39),(cx+.302,y,cz-.39),(cx+.302,y,cz+ht-.39),(cx-.09,y,cz+ht*.41-.39),(cx-.304,y,cz+.19)]
                    mesh("Broken pane",vs,[(0,1,2,3,4)],GLASS,FAR,False)
                else:box("Glass",(cx,y+.021*side,cz),(.618,.016,.79),rand.choice([FADE,GLASS,FADE,GLOW]),FAR)
    for i in range(3):
        z=1.19+i*.23
        link("Return line",(-10.621,y-.548*side,z),(10.621,y-.548*side,z),.181 if i==2 else .119,PIPE if i!=1 else RUST,FAR,.003)
        for x in (-9,-6,-3,1,3,7,9.6):
            cyl("Split collar",(x,y-.548*side,z),.214,.089,SLATE,FAR,AZ,.009)
for v in (-1,1):
    x=v*10.607
    box("Far wall",(x,0,3.04),(.239,11.7,6.08),SLATE,FAR,.011)
    box("End opening",(x-v*.137,0,3.031),(.059,4.61,5.116),GLOW if v>0 else PIPE,FAR,.026)
    for i in range(7):
        box("Bay ribs",(x-v*.182,-2.49+i*.83,3.08),(.132,.06,5.45),NAVY,FAR,.007)
    for z in (.82,1.71,2.56,3.91,4.98):
        box("Bay header",(x-v*.186,0,z),(.124,4.967,.071),NAVY,FAR,.005)
for i in range(8):
    x=-9.58+i*2.731
    box("Girder web",(x,0,5.858),(.102,11.4,.314),GUN,FAR,.011)
    for z in (5.692,6.036):
        box("Girder cap",(x,0,z),(.304,11.41,.042),RUST,FAR,.009)
    for j in range(6):
        beam("Truss tie",(x,-5.62+j*1.887,6.08),(x,-4.7+j*1.887,6.96),.099,NAVY,FAR)
        beam("Truss strut",(x,-4.7+j*1.887,6.96),(x,-3.733+j*1.887,6.08),.094,SLATE,FAR)
for i in range(5):
    box("Roof strip",(0,-5.18+i*2.57,7.06),(21.5,1.7,.169),SLATE,FAR,.021)
# Disused tanks in an irregular row along the rear and two foreground corners.
def drum(x,y,r,h):
    c=deck
    mat0=rand.choice([PIPE,RUST,NAVY])
    cyl("Pressure vessel",(x,y,.15+h*.5),2*r,h,mat0,c,b=.107,n=40)
    for t in (.05,.39,.86):
        cyl("Binding hoop",(x,y,.15+h*t),2*r+.061,.078,GUN,c,b=.009,n=40)
    cyl("Top port",(x,y,.182+h),r*.793,.197,RUST,c,b=.026)
    tube("Port pipe",[(x,y,h+.251),(x,y,h+.564),(x+.295,y,h+.678),(x+r+.19,y,h+.565),(x+r+.24,y,.108)],.054,GUN,deck)
    for k in (-1,1):box("Iron stand",(x+k*r*.56,y,.119),(.227,r*1.46,.238),SLATE,c,.021)
    box("Pressure label",(x,y-r-.014,h*.654),(.654*r,.037,.19),CHALK,c,.012)
    for n in range(4):
        box("Strokes",(x-r*.237+n*.11*r,y-r-.037,h*.663),(.043*r,.009,.123),INK,c)
for x,r,ht in [(-9,.655,2.8),(-7.16,.876,3.261),(-5.31,.606,1.798),(-3,.917,3.68),(-1.196,.529,2.432),(1.426,.703,3.082),(3,.634,1.782),(6.44,.89,2.915),(8.92,.731,3.57)]:
    drum(x,rand.uniform(3.426,3.905),r,ht)
for x in [-8.246,-4.68,2.334,7.211]:
    drum(x,-4.74,.583,rand.uniform(1.13,2.681))
# Elevated inspection walk, broken ladders and disconnected belt drives.
for x in (-5.36,1.964,7.897):
    w=7.847 if x<0 else 3.433
    box("Grating",(x,3.564,4.027),(w,1.977,.142),RUST,FAR,.02)
    for z in (4.187,4.586,4.997):
        link("Ribbon rail",(x-.49*w,2.551,z),(x+.49*w,2.551,z),.057,PIPE,FAR)
    for j in range(8):
        k=x-w*.472+j*w*.135
        if j not in [2,6]:link("Post",(k,2.551,4.075),(k,2.551,5),.046,GILT,FAR)
    uu=x+w*.328
    for u in (-1,1):
        link("Ladder",(uu+.277*u,2.418,.388),(uu+.277*u,2.418,4.815),.049,RUST,FAR)
    for j in range(13):
        if j in (9,3):continue
        link("Rung",(uu-.289,2.418,.516+j*.322),(uu+.289,2.418,.516+j*.322),.048,PIPE,FAR)
for x in (-8.51,-4.702,-1.633,1.631,3.602,6.681):
    for v in (-1,1):
        y=2.23*v
        bottom=rand.uniform(3.46,5.2)
        tube("Cut cable",[(x-.66,y-.25,6.049),(x-.48,y+.06,5.469),(x+.042,y+.052,5.239),(x,y+.082,bottom)],.019,INK,FAR)
        cyl("Loose coupler",(x,y+.082,bottom),.071,.155,RUST,FAR,b=.007)
# Bent conveyors, crates of castings and the crumbled ends of a duct.
for x,y in ((-8.1,-1.561),(2.055,1.565),(7.981,2.334)):
    for k in range(5):
        xx=x+(k%3-1)*.541
        yy=y+.55*(k//3)
        h=rand.uniform(.55,.77)
        z=h*.5+.022
        box("Bin",(xx,yy,z),(.527,.51,h),NAVY,deck,.042)
        for a in (.083,h-.047):box("Bin rim",(xx,yy,z*2-a),(.546,.542,.062),GUN,deck,.012)
        for j in range(3):box("Bin rib",(xx-.132+j*.132,yy-.26,z),(.034,.032,h-.146),RUST,deck,.009)
        cyl("Flange",(xx,yy,.142+h),.397,.228,RUST,deck,b=.047)
for x,y in ((-7.37,1.033),(-3.61,2.077),(-.641,2.94),(3.478,1.716),(6.088,-2.914)):
    for v in (-1,1):cyl("Reel",(x,y+v*.245,.53),1.049,.054,RUST,deck,AL,.009,56)
    cyl("Cable core",(x,y,.53),.395,.49,GUN,deck,AL)
    for k in range(7):tor("Winding",(x,y-.183+k*.061,.53),.344,.041,INK,deck,AL)
    cyl("Reel hub",(x,y,.53),.308,.658,NAVY,deck,AL)
    cyl("Hole",(x,y,.53),.202,.68,INK,deck,AL)
# Expansion joints, weathered stripes, water and scattered concrete.
for i in range(15):box("Expansion groove",(-9.17+i*1.328,0,-.001),(.013,11.2,.002),INK,deck)
for sign in (-1,1):
    y=-.575+sign*1.565
    for i in range(17):
        x=-9.55+i*1.181
        if rand.random()<.11:continue
        box("Lane paint",(x,y,.0001),(rand.uniform(.475,1.1),.057,.002),CHALK,deck)
        if i%4==1:
            for j in range(4):
                box("Strokes",(x+j*.18,y+.148*sign,.0002),(.079,.182,.002),CHALK,deck,0,(0,0,-.34))
for x,y in ((-6.978,.483),(-3.855,-.223),(-1.485,-1.293),(.923,-.487),(2.941,-.449),(6.745,-1.676),(7.038,1.182)):
    pts=[(x,y,.0012)]
    for j in range(48):
        a=j*pi/24
        rad=1+.07*sin(7*a)+.04*cos(a*2)+.16*cos(a*5)+rand.random()*.07
        pts.append((x+cos(a)*rad*.821,y+sin(a)*rad*.273,.0012))
    mesh("Shallow rain",pts,[(0,j+1,(j+1)%48+1)for j in range(48)],WET,deck,False)
for i in range(149):
    x=rand.uniform(-9.26,9.02);y=rand.choice([rand.uniform(1.89,3.291),rand.uniform(-3.873,-1.739)])
    rad=rand.uniform(.016,.136)
    box("Fragment",(x,y,.376*rad),(rad*1.61,rad,.81*rad),rand.choice([DUST,PIPE,WALL,RUST]),deck,.011,(.19,.12,rand.uniform(-pi,pi)),1)
for i in range(44):
    x=rand.uniform(-9.,9.);y=rand.choice([rand.uniform(1.84,3.132),rand.uniform(-3.66,-1.97)])
    pts=[];fs=[]
    for j in range(rand.randint(21,45)):
        xx=x+rand.uniform(-.084,.084);yy=y+rand.uniform(-.084,.084)
        a=rand.uniform(0,6.28);h=rand.uniform(.06,.47);cx=cos(a);sy=sin(a)
        r=rand.uniform(.058,.134)
        k=len(pts)
        pts.extend([(xx-.011*sy,yy+.011*cx,0),(xx+.011*sy,yy-.011*cx,0),(xx+r*cx,yy+r*sy,h)])
        fs.append((k,k+1,k+2))
    mesh("Sedge | reclaimed",pts,fs,rand.choice([MOSS,MOSS2,MOSS3]),deck,False)
for x in (-8.406,-4.59,-.931,2.101,6.55,9.08):
    z=rand.uniform(4.159,5.338)
    link("Fixture wire",(x,1.03,z),(x,1.03,6.211),.014,INK,FAR)
    profile("Pendant shell",[(0,.297,.297,0),(.023,.288,.288,0),(.208,.102,.102,0),(.238,.045,.045,0)],SLATE,FAR,1,24,(x,1.03,z))
    cyl("Opaque glass",(x,1.03,z),.472,.066,FADE,FAR,b=.029)


# Oil, chipped primer, salt efflorescence and rust accumulate at several scales.
def patina(m,flaked,shade,high,streak=False):
    nt=m.node_tree;L=nt.links.new
    p=nt.nodes.get('Principled BSDF')
    o=nt.nodes.new('ShaderNodeTexCoord');o.location=(-1290,690)
    v=nt.nodes.new('ShaderNodeVectorMath');v.operation='MULTIPLY'
    v.location=(-1050,680);v.inputs[1].default_value=(2.9,2.9,.371)if streak else (.93,1.04,.867)
    L(o.outputs['Object'],v.inputs[0])
    base=nt.nodes.new('ShaderNodeTexNoise');base.location=(-811,781)
    base.inputs['Scale'].default_value=2.936
    base.inputs['Detail'].default_value=7.2
    base.inputs["Roughness"].default_value=.714
    base.inputs["Distortion"].default_value=.231
    L(v.outputs[0],base.inputs[0])
    tex=nt.nodes.new('ShaderNodeValToRGB')
    tex.location=(-564,822)
    ramp=tex.color_ramp
    ramp.elements[0].color=rgb(flaked);ramp.elements[0].position=.348
    ramp.elements[1].color=rgb(high);ramp.elements[1].position=.662
    ramp.elements.new(.412).color=rgb(shade)
    ramp.elements.new(.435).color=rgb(shade)
    ramp.elements.new(.456).color=tuple((i+j)*.5 for i,j in zip(rgb(high),rgb(shade)))
    L(base.outputs['Fac'],tex.inputs[0]);L(tex.outputs[0],p.inputs['Base Color'])
    bn=nt.nodes.new('ShaderNodeBump');bn.location=(-252,731);bn.inputs['Strength'].default_value=.4;bn.inputs['Distance'].default_value=.006
    if p.inputs['Normal'].is_linked:L(p.inputs['Normal'].links[0].from_socket,bn.inputs['Normal'])
    L(base.outputs['Fac'],bn.inputs['Height']);L(bn.outputs[0],p.inputs['Normal'])
patina(RUST,'281A1A','6B3422','AE7049',True)
patina(PIPE,'9C5327','223240','647C80',True)
patina(NAVY,'9D6140','172837','42535B')
patina(SLATE,'2C2822','202D39','455866')
patina(WALL,'353333','515454','797468',True)
patina(floor,'2B363F','30393B','53636A')
# Detached letters are on the vessel skin, not a screen layer.
for x in [-8.86,-6.712,-3.832,.708,2.062,7.961]:
    side=rand.choice([-1,1])
    root=(x,2.711,4.303)
    tube("Disused wiring",[(x-1.024,2.67,5.749),(x,2.624,4.105),(x+.32,2.611,3.741),(x+.503,2.591,3.63)],.013,INK,FAR)
# Cold inspection bunker, barred fan deck, a few remaining flaking numbers.
for x in (-7.99,-3.95,6.613):
    box("Gauge board",(x,2.61,3.277),(1.448,.15,.523),SLATE,deck,.04)
    label("Shed lettering","LINE   09",(x,2.531,3.269),.261,CHALK,deck)
    box("Safety marker",(x-.013,2.52,3.095),(1.094,.02,.021),GILT,deck,.001)
for i in range(69):
    x=rand.uniform(-9.18,8.873)
    y=rand.uniform(-2.238,2.283)
    if abs(y+.86)<.68 and x<-4.13:continue
    a=rand.uniform(0,2*pi);rad=rand.uniform(.008,.049)
    box("Rust chip",(x,y,.0024),(rad*1.5,rad,.0022),rand.choice([RUST,CHALK,SLATE]),deck,.0006,(0,0,a),1)
sc.view_settings.exposure=-.42


# Clear light from a wall of broken windows. Narrow hot accents and a cool fill.
world=bpy.data.worlds.new('Daybreak • sky')
world.use_nodes=True
world.node_tree.nodes.get('Background').inputs['Color'].default_value=rgb("ACDDEB")
world.node_tree.nodes.get('Background').inputs['Strength'].default_value=.52
sc.world=world
def soft(name,P,A,color,energy,w,h=None):
    d=bpy.data.lights.new(name,'AREA');d.shape='DISK'if h is None else 'RECTANGLE';d.size=w;d.energy=energy;d.color=rgb(color)[:3]
    if h is not None:d.size_y=h
    l=obj(name,d,LIT);l.location=P;aim(l,A)
    return l
def keySun(name,color,e,angle,P):
    l=bpy.data.lights.new(name,'SUN');l.energy=e;l.color=rgb(color)[:3];l.angle=math.radians(angle)
    t=obj(name,l,LIT);t.location=P;aim(t,(0,0,0))
keySun("Raking sun","FFD093",2.94,3.86,(1.7,6.41,4.38))
soft('Foundry sky',(-4.4,-2.11,5.49),(-3.71,.03,.39),'BADFFF',687,5.15,2.5)
soft('Glint',(-7.147,1.916,3.594),(-5.547,-.967,1.518),'FFB461',499,1.774,1.88)
soft('Track spill',(-3.86,3.379,3.54),(-3.12,.195,1.614),'91ECFF',458,4.04,1.143)
soft('Ren • key',(-4.291,-2.391,2.684),(-5.59,-.879,1.58),'FFE0BA',94,1.64)
soft('Ren • fill',(-5.062,-2.257,1.255),(-5.602,-.904,1.641),'C5DEFF',13,.927)
soft('Amber bank',(-1.27,-2.827,3.517),(-3.5,.617,1.324),'FFE8C6',407,2.01,1.15)
soft('Rail edge',(-1.25,.591,4.371),(-2.74,1.325,2.103),'FFD598',456,1.449,1.35)
soft('Gate exit',(.93,-1.72,1.372),(-.36,-.343,.312),'A7E3FF',103,1.751,1.02)
soft('Aisle', (2.132,-2.617,4.681),(2.,.436,.536),'D3EFFF',519,4.59)
soft('Vessel spill', (2.653,2.032,3.27),(2.71,-1.45,1.244),'FFC084',654,2.72,1.299)
soft('Exit beacon', (6.08,-1.291,2.821),(4.291,-.436,2.082),'FFE3B9',311,1.7,1.57)
soft('Gate glint', (3.178,-.911,3.69),(4.429,-.446,2.075),'CDE5FC',177,1.7,.579)
soft('Portal', (8.02,1.264,4.414),(5.215,.451,2.034),'FFD194',1005,3.38)
soft('Daylight', (8.543,-3.293,4.302),(6.484,.121,2.207),'B8E1FF',884,4.683,2.814)
# Sparse motes drift across the former foundry.
moteM=mat("Sun flecks","FEDCA6",.28,.17,1.13)
mote=point_parent("FX Drift",fx)
for j in range(119):
    x=rand.uniform(-6.579,8.24);y=rand.uniform(-1.38,2.52);z=rand.uniform(.16,4.4);scale=rand.uniform(.0013,.006)
    anchor(egg("Dust",(x,y,z),(scale*.888,scale,scale*.737),moteM,fx,seg=6,sub=0),mote)
for f in range(1,721,4):
    key(mote,'location',(f*.00028,.091*sin(f*.017),.118*cos(f*.028)),f)


shots=[('S01',1,76,'Abandoned'),('S02',77,134,'Wake up'),('S03',135,192,'Lift off'),('S04',193,244,'Watcher'),
       ('S05',245,302,'Find cover'),('S06',303,342,'Two sticks'),('S07',343,403,'Dive'),
       ('S08',404,465,'Clear the gate'),('S09',466,530,'Bank left'),('S10',531,587,'The vent'),
       ('S11',588,647,'A signal'),('S12',648,720,'Daylight')]
def framing(index,f,t):
    d=path(f)
    h,p=bodyposes[f]
    m=motor(f)
    g=lambda a,b:mix(V(a),V(b),t)
    aimActor=mix(h,p,.30)
    if index==1:
        eye=g((-2.921,-4.023,3.644),(-2.532,-3.423,1.63))
        return eye,g((-3.67,-.013,1.538),(-4.787,-.502,1.294)),mix(22,30,t),7.
    if index==2:
        return g((-4.14,-2.82,1.54),(-4.068,-2.014,1.485)),aimActor+V((.082,-.013,.028)),mix(39,33,t),4.36
    if index==3:
        return d+g((1.262,-.944,-.134),(1.224,-1.697,.438)),d+V((-.164,.099,-.039)),mix(45,48,t),4.66
    if index==4:
        # Track up from a moving wheel toward the sensor.
        lift=win(f,193,226)
        v=V((m,1.305,.717+1.351*lift))
        return g((-2.163,-1.504,.478),(-4.579,-1.153,2.58)),v,mix(34,40,t),4.7
    if index==5:
        focus=mix(d,V((m,1.305,2.139)),.21)+V((0,0,-.051))
        return d+g((1.403,-2.589,-.272),(1.707,-2.131,.418)),focus,mix(37,46,t),6.8
    if index==6:
        return p+g((-.098,-.714,.754),(.299,-.562,.617)),p+V((-.017,0,.055)),mix(45,41,t),6.6
    if index==7:
        return d+g((.564,-2.398,.491),(-.774,-1.819,.036)),d+g((.216,0,-.182),(.177,0,.107)),mix(33,32,t),5.18
    if index==8:
        return g((1.55,-2.678,.578),(2.655,-2.63,.934)),mix(d,V((0,-.463,.803)),.485-.259*t),mix(27,30,t),5.6
    if index==9:
        return d+g((-.931,-1.449,.067),(-1.343,-1.01,.512)),d+g((.156,0,.124),(.424,.08,-.011)),mix(32,34,t),5.43
    if index==10:
        pos=g((6.27,-.496,2.071),(6.849,-1.423,2.282))
        return pos,mix(V((4.5,-.50,2.14)),d,.41+.51*t),mix(32,44,t),5.4
    if index==11:
        return g((-4.201,-2.725,1.556),(-4.133,-2.096,1.621)),aimActor+V((.021,.013,.03)),mix(39,35,t),5.
    return g((7.37,-1.37,2.553),(6.521,-3.568,1.726)),d+g((0,-.045,.0),(.26,.0,-.251)),mix(48,32,t),5.64

for i,(s,a,b,title) in enumerate(shots,1):
    data=bpy.data.cameras.new('Lens.'+s)
    camera=obj('CAM.'+s,data,CAM)
    data.sensor_width=36;data.clip_start=.037;data.clip_end=140;data.dof.use_dof=True
    data.dof.aperture_blades=8
    marker=sc.timeline_markers.new(s+' | '+title,frame=a);marker.camera=camera
    if i==1:sc.camera=camera
    last=None
    for f in range(a,b+1):
        u=(f-a)/(b-a)
        t=mix(u,ease(u),.52)
        origin,tgt,lens,ap=framing(i,f,t)
        key(camera,'location',origin,f)
        aim(camera,tgt)
        if last:camera.rotation_euler.make_compatible(last)
        last=camera.rotation_euler.copy()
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
sc['Artist']='SparrowQuay / original animation'
sc['Flight']='Liftoff 117. Shutter center line at 420. Exit ring at 557.'
bpy.context.preferences.filepaths.save_version=0
output=D/('Sundog_'+VERSION+'.blend')
bpy.ops.wm.save_as_mainfile(filepath=str(output),compress=True)
print('Saved',len(sc.objects),'items,',len(bpy.data.actions),'actions',len(sc.timeline_markers),'cuts')
```
