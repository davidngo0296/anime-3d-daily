# Anime Image-to-3D: Daily Top 10 X Posts

The daily top 10 X posts on turning one anime image into a posable, cloth-layered, 3D-printable 3D model.

Newest day first. Each fenced block is the original post text, verbatim. The newline that closes a fence is fence syntax, not part of the post.

- Site: https://davidngo0296.github.io/anime-3d-daily/
- JSON: https://davidngo0296.github.io/anime-3d-daily/data.json
- Markdown: https://davidngo0296.github.io/anime-3d-daily/feed.md

## Days

- [2026-12-18](#2026-12-18)
- [2026-12-17](#2026-12-17)

## 2026-12-18

- HTML: https://davidngo0296.github.io/anime-3d-daily/days/2026-12-18.html
- Markdown: https://davidngo0296.github.io/anime-3d-daily/days/2026-12-18.md
- Posts: 10

### Rank 1 · @nukosama

- Author: @nukosama
- Link: https://x.com/nukosama/status/2133572980089471079
- Date (ICT): 2026-12-17 21:40 ICT
- Likes: 40
- Reposts: 0
- Bookmarks: 56
- Pipeline stages: generation, rigging & posing, cloth layering

#### Full post text

```text
作り方👇
これをChatGPTにコピペするとたぶん作れるはず。

① 使用ツール
・NB3（Gemini）→キャラデザイン
・Tripo→3Dモデルの生成
・GPT-6.3 Astra（Codex）→モデルの調整、リギング、物理演算、アニメーション

② デザイン画と四面図の作成
まず手描きもしくは画像生成でキャラクターのデザイン画を作ります。画像生成するならNB3おすすめ。
・正面向きの全身
・白背景
・陰影は薄め
・手足を胴体から離す
・髪や衣装の細部まで描写
完成したイラストをTripoのImage to Multiviewに通して、前後左右の四面図を生成します。

③ 3D化するパーツを分ける
ここがかなり重要です。
TripoのEdit Multiviewを使って、生成した画像を次の2種類に加工します。
①髪・髪飾り・耳を含む頭部
②衣装を着た首から下の身体
頭部は表情をあとから作るため、目・眉・口・まつげを消して鼻だけ残します。
④ 身体はTポーズにする
身体は両腕を水平に伸ばしたTポーズにします。
指は1本ずつ離し、振袖は腰に接触しないように垂らします。
3D化したときに腕と胴体、衣装と身体がくっつくと動かすのが大変なので、画像の段階で調整しておきます。

⑤ Tripoで3Dモデルを生成
頭と身体をそれぞれTripoのImage to Modelで3D化。
今回使用したAPI設定はこちら。
・モデル：P2
・Quad Mesh：ON
・面数上限：25,000
・Texture：ON
・Texture Quality：Detailed
・PBR：OFF
生成したFBXをBlenderに読み込んで調整します。

⑥ Astraにモデルを調整させる
ここからはCodexでAstraに作業してもらいます。
以下のように指示します。
「Blenderを使って頭と身体を合体してください。元絵と頭身、肩幅、手足の長さを比較し、首の接続部分の形状と肌色を自然に統一してください。正面・背面・左右・斜めの8方向から確認してください」

⑦ 表情を作る
表情はイラストのかわいさを維持するため、テクスチャを切り替える方式を採用しました。
「目・眉・口を独立させ、顔の曲面に沿わせて配置してください。笑顔、閉じ目、ウインク、驚きなどの差分を作り、正面だけでなく横顔でも崩れないようにしてください」
今回は以前作ったキャラの表情素材も再利用しています。

⑧ リギング
次にキャラクターを動かすための骨を入れます。
「人体の形状に合わせて全身をリギングしてください。特に肩・股関節・膝・手首の回転中心を確認し、指も1本ずつ動かせるようにしてください。衣装は身体から分離し、専用のボーンとウェイトを設定してください」

⑨ 物理演算
キャラのかわいさに直結するのが揺れ物です。
今回の振袖は片側15節のボーンを使用。
「前髪、横髪、後ろ髪、アホ毛、振袖、帯、スカートに物理演算や衝突補正を設定してください。動き出しは遅れて追従し、停止後は自然に揺れ戻るようにしてください」

⑩ 動作確認と修正
いきなり踊らせる前に動作確認をします。
・バンザイ
・しゃがみ
・歩行
・握り拳
・ピース
・全身の回転
「関節の潰れ、衣装の貫通、ポリゴンの伸び、足滑りを検査し、修正前後を同じアングルで比較してください」
この工程を繰り返して完成度を上げます。

⑪ 費用と紹介リンク

ちなみに今回のキャラの採用分の生成費用は、
頭部：125 APIクレジット
身体：125 APIクレジット
合計：250 APIクレジット
※元絵・試作・仕上げは別途。StudioとAPIのクレジットは別です。

Tripoを試してみたい方はこちらからどうぞ👇
https://t.co/7PxzwCruiZ
#PR
```

### Rank 2 · @luccacerf

- Author: @luccacerf
- Link: https://x.com/luccacerf/status/2133652952355123286
- Date (ICT): 2026-12-18 02:57 ICT
- Likes: 13
- Reposts: 0
- Bookmarks: 14
- Pipeline stages: generation, rigging & posing, cloth layering

#### Full post text

```text
I wasn't prepared for how far this pipeline could go...

One reference image in, a fully rigged and animated game character out. And this is how I built my footman 

Visual reference
       ↓
Nano Banana 3
       ↓
Full character concept art
       ↓
Concept art of the separate components
       ↓
Tripo H3.5 (Image to 3D)
       ↓
6 textured base meshes generated
 ├── Mannequin
 ├── Head
 ├── Helmet
 ├── Chest plate
 ├── Pauldron
 └── Boot
       ↓
Automatic simplification (Meshoptimizer)
       ↓
Geometry prep with Python
       ↓
Mesh cutting, mirroring and fitting
       ↓
Procedural modeling of extra parts
 ├── Sword
 ├── Shield and strap
 ├── Gloves
 ├── Belt and buckle
 ├── Knee pads
 ├── Bracers
 ├── Tabard
 └── Other accessories
       ↓
Assembly of 29 modular components
       ↓
Proportion and fit adjustments
       ↓
Skinning and weight calculation with Python
       ↓
Blender + custom rig (50 bones)
       ↓
Binding parts to the skeleton
       ↓
Deformation and clipping tests
       ↓
Animations (14 clips)
       ↓
Game optimization
       ↓
GLB → Three.js
```

### Rank 3 · @BytePlusGlobal

- Author: @BytePlusGlobal
- Link: https://x.com/BytePlusGlobal/status/2133212140517392795
- Date (ICT): 2026-12-16 21:46 ICT
- Likes: 87
- Reposts: 16
- Bookmarks: 40
- Pipeline stages: generation, cloth layering, print prep

#### Full post text

```text
Finer geometry. More realistic materials. Precise part editing. 🚀
Meet Dola Seed3D 3.0, a native 3D generation model built for professional workflows.
• Geometry Generation — Five levels of geometric detail, up to 4096³ voxel resolution. Reconstruct complex structures from just 1–6 reference views.
• Texture Generation — 4K/8K textures with consistent details across views, and PBR materials for natural relighting.
• PartGen — Split assets into individual parts, complete missing surfaces, and refine selected components.
```

### Rank 4 · @Solenxp

- Author: @Solenxp
- Link: https://x.com/Solenxp/status/2133682696601674232
- Date (ICT): 2026-12-18 04:56 ICT
- Likes: 24
- Reposts: 1
- Bookmarks: 7
- Pipeline stages: generation, rigging & posing, cloth layering

#### Full post text

```text
this is f*cking insane.

tripo glued my frog's cape to his arms, and claude opus 5.5 just rebuilt it as one sheet of cloth and gave it real physics in under 5 minutes.

here are 12 github projects to put a cape on your own character:

CLAUDE x BLENDER
01 / MCP for Blender → claude controls blender directly
https://t.co/MgnumRvDbe
02 / Blender Skills → blender 5.3 workflows as skills for claude code
https://t.co/xJH0i0xSRr

IMAGE TO 3D
03 / TRELLIS.2 → one image in, a textured 3d asset out, by microsoft
https://t.co/CjTmCSap8q

RIG IT
04 / SkinTokens → skeleton and skin weights in one pass, from the authors of unirig
https://t.co/YuYzDHWpYP

CAPES THAT HANG RIGHT
05 / AC9 Cloth Sim → a blender add-on that sews garment patterns and drapes them on a body
https://t.co/iS3C3P8LNv
06 / PPF Contact Solver → cloth, rods and solids that never pass through each other
https://t.co/EYVzoRTwzh
07 / libuipc → contact that keeps cloth from going through a body, in python and c++
https://t.co/sRkuaam50F
08 / Newton → gpu physics engine on nvidia warp, the cloth solver ac9 runs on
https://t.co/Frrm2gVPkl
09 / OpenCloth → cloth simulation algorithms in short readable code
https://t.co/tXxoVOJqLs
10 / PositionBasedDynamics → the method my cape bones run on
https://t.co/9BA0JGHm97
11 / Ten Minute Physics → short demos with code for cloth and ropes, by the author of position based dynamics
https://t.co/hxmYNUruld

PUT IT IN A GAME
12 / Godot → a free engine, my frog plays in it from one .glb file
https://t.co/BiR0qKnU7I

chatgpt drew him twice: the frog with no cape, and the cape alone on an invisible body. tripo turned each one into a model and rigged the frog with 78 bones. my first try was one model, frog and cape together, and tripo skinned 82% of the cape to his upper arms, so it flew up every time he raised them.

claude's first script cut a simple cape pattern on his body, a 41 by 64 grid from the shoulders to the hem, took the red and the gold from tripo's cape and draped it on his back with blender cloth for 100 frames. the second gave it 48 bones, ran the cape physics over every clip and baked it into keys, so the game runs no physics at all. both scripts together took 254 seconds, and the same file plays in godot.

the full 12 step guide is in the article below, the cape prompt is in the reply.
```

### Rank 5 · @mugenrenpou

- Author: @mugenrenpou
- Link: https://x.com/mugenrenpou/status/2133263207926210975
- Date (ICT): 2026-12-17 01:09 ICT
- Likes: 17
- Reposts: 5
- Bookmarks: 8
- Pipeline stages: generation, print prep

#### Full post text

```text
Tripo（@TripoAI_Japan・@tripoai）に、正面のみのキャラクターイメージを読み込み、生成されたモデルを3Dプリントしました。

有料プランと同等の機能（マルチビュー生成やエクスポートなど）を使用させていただいております。AIモデルはTripo H3.5 Previewを用いました。現在は、最新のTripo H3.5が利用可能です。

Tripoは、テキストやイメージから3Dモデルを、短時間で生成・編集が可能なAIプラットフォームです。

先程、正面のみとしましたが、読み込んだ正面のイメージから背面・右面・左面のイメージ（マルチビュー）を生成し、モデルを生成する機能も実装されています。また、自分自身で用意した正面・背面・右面・左面のイメージからのモデル生成も可能です。

今回は、マルチビュー生成のステップを挟まずに、正面のイメージよりモデル生成を実行しました。生成されたモデルをOBJでエクスポートし、モデリングソフト上で台座と分離して、本体のみを3Dプリントしております。台座につきましては、別途作業を進める予定です。

感想ですが、再現力と表現力の高さはさることながら、情報が欠如する部分・部位の補完力についても、非常に高い精度を感じさせられます。背面の情報が無いことにより、デティール的な限界は感じますが、ボリューム感やフォルムの埋め合わせは秀逸と言わざるを得ません。マルチビューを工程に挟むことで、より思い通りの結果が得られるようになります。

今回の生成で使用したキャラクターは、当方のプロジェクトのためにご依頼したキャラクターイラストが根底にあります。そのイラストより、実際にキャラクターのモデリングをおこないました。そこから、可動モデル化のためボリュームの変更等を進めました。そのイメージから、さらに生成AIでフィギュア風にアレンジしたイメージを用いてモデル生成をしております。

今回のプロセスを経たことで、Tripoの有用性の高さを再認識させられました。

・完成度を高めるための指標が得られる。
・スマートメッシュにより見直しができる。
・埋め合わせにより妥協を最小に抑えられる。

結果的に、以下に繋がるのが最大の魅力です。

・より思い通りの結果が得易くなる。

生成AIを使用せず、そもそも存在していない状況下で、様々なプロジェクトに携わってきました。あの頃にTripoがあれば、さらに先に進めていたと実感させられます。

だからこそがあれば、それによって培った経験を活かすためにも、Tripoは強力な支えになってくれると考えます。

https://t.co/THWQuSiuQT

#TripoAI #3Dprint #3Dprinting
```

### Rank 6 · @ideogram_ai

- Author: @ideogram_ai
- Link: https://x.com/ideogram_ai/status/2133306901047787635
- Date (ICT): 2026-12-17 04:02 ICT
- Likes: 324
- Reposts: 51
- Bookmarks: 127
- Pipeline stages: generation

#### Full post text

```text
Introducing 3D in Ideogram, built for creative control.

State-of-the-art models including Tripo 3.1, Hunyuan 3D Pro, Meshy 7.5 and now Seed 3D 3.0. Start from an image or a prompt, then set the angles, polygon count and materials.

Live now in the app and in the API. https://t.co/b914FArE9B
```

### Rank 7 · @meng_shengyu

- Author: @meng_shengyu
- Link: https://x.com/meng_shengyu/status/2133361534147404197
- Date (ICT): 2026-12-17 07:40 ICT
- Likes: 16
- Reposts: 5
- Bookmarks: 44
- Pipeline stages: generation, rigging & posing

#### Full post text

```text
A new image-to-3D model that keeps the face count down so agents have less mesh to work with.

Alaya Lab's MeshAxiom takes an image and a target face count. It predicts vertices and topology in separate stages and outputs a low-poly mesh directly. On 500 held-out Unreal Engine assets, targets of 2K, 4K and 8K faces yielded averages of 1,978, 4,188 and 8,837, respectively. At 4K, median geometry generation time was 6.7 seconds on one H200. The authors' code is Apache-2.0, but they haven't issued a separate public license for their own weights, and some workflow tools aren't released. Check the terms before commercial use.

The authors call this AI operability. An asset can look good and still be expensive for an agent to handle. MeshAxiom sets the budget at generation time instead of decimating the finished mesh. In a small comparison against dense TRELLIS.2 assets across export, rigging, animation and scene assembly, the reported savings were about 2–32% in tokens and 7–76% in time. Those are results from these tasks, not a general guarantee.

Repo: https://t.co/kPGoMZLejY
Weights: https://t.co/CIrQTDc6Hd
Paper: https://t.co/azHJYf9B8t
```

### Rank 8 · @m4lkxx

- Author: @m4lkxx
- Link: https://x.com/m4lkxx/status/2133447448286613669
- Date (ICT): 2026-12-17 13:21 ICT
- Likes: 1476
- Reposts: 137
- Bookmarks: 2866
- Pipeline stages: generation, rigging & posing, print prep

#### Full post text

```text
stop generating ugly 3D slop with GPT-6.3 Astra until you send this list to Codex

a f*cking goldmine for turning GPT-6.3 Astra into a 3D studio...

370K+ GitHub stars across 20 open-source Blender, CAD, Splatting and 3D repos

no Blender MCP, no CAD engine, no 3D splatting = 15% of what Astra can actually build

20 repos to feed Codex first:

> 3D modeling, sculpting & CAD:

1. Blender MCP → lets GPT-6.3 Astra model, light and render in Blender 3D (39.5K ★)
https://t.co/eYk5Hiz1AC

2. FreeCAD → parametric 3D CAD modeler scripted straight in Python (36.6K ★)
https://t.co/5ROjP7DuiO

3. OpenSCAD → code-first solid 3D CAD for parts and 3D printing (10.9K ★)
https://t.co/x16dmGzVTa

4. CadQuery → clean Python API for precision mechanical 3D CAD (6.3K ★)
https://t.co/3gICb92huW

5. Manifold → fast watertight 3D boolean mesh geometry engine (2.5K ★)
https://t.co/mEzZz0TAOE

> AI text/image-to-3D & Gaussian Splatting:

6. 3D Gaussian Splatting → photoreal real-time 3D scene reconstruction (24.7K ★)
https://t.co/f3fxGtqyse

7. Hunyuan3D-2 → high-res open-source textured 3D asset generator (15.9K ★)
https://t.co/BdImrlUZwF

8. TRELLIS → Microsoft's structured 3D mesh and splat generator (14.6K ★)
https://t.co/nasKrU00xM

9. nerfstudio → modular studio for training neural 3D scenes (12.4K ★)
https://t.co/DzHfFsCRiV

10. TripoSR → sub-second single-image to 3D mesh reconstruction (7.7K ★)
https://t.co/GehtFwMmLj

> WebGL/WebGPU 3D worlds & shaders:

11. Three.js → 4K 3D worlds, lighting and shaders in one HTML file (121.4K ★)
https://t.co/V6zTkj4GeA

12. SuperSplat → browser editor and viewer for 3D Gaussian Splats (10.8K ★)
https://t.co/vRR6ElOy5T

13. model-viewer → drop-in interactive 3D and AR web showcase component (8.4K ★)
https://t.co/RaNBOhnx0m

14. gsplat → CUDA-accelerated rasterizer for fast Gaussian Splatting (6.1K ★)
https://t.co/ymSWvPNLLz

15. Lygia → cross-platform GLSL and WGSL shader library for 3D materials (3.6K ★)
https://t.co/NgOc5aYJp0

> digital humans, meshes & 3D pipelines:

16. LivePortrait → controllable facial expression and digital human animation (19.8K ★)
https://t.co/CA7poyrm16

17. Open3D → Python and C++ library for 3D point clouds and meshes (14.3K ★)
https://t.co/zKsbi8Txvm

18. MeshLab → automated 3D mesh cleanup, remeshing and repair (6.0K ★)
https://t.co/J5rYqQpLlh

19. InstantMesh → fast multi-view 3D mesh reconstruction from one image (4.7K ★)
https://t.co/39N0HBbe4D

20. trimesh → pure Python toolkit to inspect, slice and export STL/GLB (3.8K ★)
https://t.co/CMNZGiCz2d

start with 3, not 20: Blender MCP, Three.js, TRELLIS

paste this post into Codex and let it install what your 3D build actually needs

then read the full GPT-6.3 Astra guide below ↓
```

### Rank 9 · @0xKense1

- Author: @0xKense1
- Link: https://x.com/0xKense1/status/2132495464809271786
- Date (ICT): 2026-12-14 22:18 ICT
- Likes: 75
- Reposts: 8
- Bookmarks: 102
- Pipeline stages: generation, rigging & posing, cloth layering, print prep

#### Full post text

```text
THIS IS F*CKING WILD...

3 CLAUDE AGENTS CAN TURN ONE DRAWING INTO A GAME WARRIOR THAT WALKS WITH A SPEAR.

Turning your sketch into a 3D model. Cutting him into 20 parts. Giving him a skeleton. Locking a spear in his fist. Teaching him to walk.

Here are 13 GitHub projects to build your own:

TRIPO x CLAUDE

01 / Tripo Studio MCP → claude code generates, textures, edits parts and rigs models in tripo studio
https://t.co/SCKEL4wBXa

02 / Tripo Python SDK → send a drawing from a script, get a textured 3d model back
https://t.co/DSOOEjeNVX

03 / Tripo for Blender → tripo's official blender extension, make models without leaving blender
https://t.co/nHk26A9rI9

04 / UniRig → tripo's open source auto rigger for humans, animals and objects
https://t.co/wuxMRZ7a6j

CLAUDE x BLENDER

05 / Blender MCP → blender's own mcp from blender lab: claude runs python, reads the scene, searches the api docs and takes screenshots
https://t.co/xbXBntLoNZ

06 / Blender Skills → ready claude skills for rigging, baking, animation, export and checks
https://t.co/0oN0s6Z306

ARMOUR & SPEAR

07 / PyMeshLab → cleans, repairs and measures a 3d model from python
https://t.co/wIN6GUckPi

08 / build123d → write a spear shaft, a shield or a helmet as python code
https://t.co/Ee24Bil5OR

RIG & WALK

09 / Robust Weight Transfer → copies skin weights from a body in one click, armpits and between the legs included
https://t.co/g49DTFK3yC

10 / Dem Bones → EA's algorithm that pulls bones and skin weights out of example poses
https://t.co/p3jln70jMJ

11 / Animation Retargeting → copies a walk or any animation from one skeleton onto another
https://t.co/22HaavBIyL

12 / Mixamo Converter → turns mixamo animations into root motion that unreal plays right
https://t.co/mQ1m3wazFB

TEXTURES

13 / Texel Density Checker → gives every armour plate the same texture sharpness
https://t.co/6oSvHoonMm

my hoplite came out of tripo h3.5 as one solid model. my 3 opus 5.5 agents cut him into 20 parts, gave him 68 bones, built the 2.1 m spear shaft in code, locked it in his fist with 0 fingers through the shaft and taught him to walk with it. they wrote over 3,900 lines of code for that themselves

the full workflow is in the article below
```

### Rank 10 · @0x_rody

- Author: @0x_rody
- Link: https://x.com/0x_rody/status/2133656508944797999
- Date (ICT): 2026-12-18 03:12 ICT
- Likes: 57
- Reposts: 0
- Bookmarks: 29
- Pipeline stages: generation, rigging & posing, cloth layering

#### Full post text

```text
Grok Bot just modeled a rigged, animated wizard in Blender from scratch, off one prompt.

It drives Blender through an MCP server, so every move shows up in the console as real Python:

→ generates T-pose, profile and back refs and opens each in its own window
→ models the wizard in clay style from zero, matching all 3 views, and rigs him
→ sets up the blue robe, felt hat and wooden staff in the node editor
→ puts the staff in his left hand and lights a flame on top
→ checks the silhouette against the refs, loops an idle cast and renders

Free tools to build characters like this yourself:

1. TRELLIS.2 - Microsoft's model that turns one image into a full 3D asset with materials
https://t.co/KLlL0JTcRY

2. Hunyuan3D-2 - generates high-res textured 3D models from a picture
https://t.co/TsIhYpMasP

3. UniRig - auto-rigs almost any 3D character with one model (SIGGRAPH 2025)
https://t.co/pfhDjEcfEu
```

## 2026-12-17

- HTML: https://davidngo0296.github.io/anime-3d-daily/days/2026-12-17.html
- Markdown: https://davidngo0296.github.io/anime-3d-daily/days/2026-12-17.md
- Posts: 10

### Rank 1 · @dextune

- Author: @dextune
- Link: https://x.com/dextune/status/2128731027623268860
- Date (ICT): 2026-12-04 13:00 ICT
- Likes: 372
- Reposts: 23
- Bookmarks: 542
- Pipeline stages: generation, cloth layering

#### Full post text

```text
StdGEN

Generate a 3D character from a single image, with semantic parts kept separate

StdGEN prepares the reference in an A-pose, generates multiple views, reconstructs the character, then refines it across multiple layers. Decomposed generation is the default.

Model offloading can reduce VRAM use, but may slow inference. Training uses full body images, so half body photos may give poorer results.

The tool is research oriented, and its released checkpoints are for research purposes only.

https://t.co/Qb5OYVfSv3
```

### Rank 2 · @zer0point_eth

- Author: @zer0point_eth
- Link: https://x.com/zer0point_eth/status/2132125211768053930
- Date (ICT): 2026-12-13 21:47 ICT
- Likes: 790
- Reposts: 59
- Bookmarks: 960
- Pipeline stages: generation, cloth layering, rigging & posing

#### Full post text

```text
GPT-6.2 Astra is completely transforming 3D character workflows in Blender

By combining generative 3D tools with autonomous coding agents, modeling and rigging anime characters in Blender just became effortless

Here is the exact developer pipeline:

→ generate modular low-poly parts (head, hair, body, and clothing) separately using Tripo P2 for clean mesh separation
→ prompt GPT-6.2 Astra to merge, stitch, and clean up the meshes inside Blender automatically
→ rig the character using VRM 1.0, letting the agent assist on bone placement and skeleton setup
→ have Astra build a custom toon shader directly inside Blender using advanced node networks

From a 2D concept to a fully rigged, expressive 3D anime model. Zero manual pipeline friction
```

### Rank 3 · @0x_rody

- Author: @0x_rody
- Link: https://x.com/0x_rody/status/2126707460006392029
- Date (ICT): 2026-11-28 22:59 ICT
- Likes: 28
- Reposts: 2
- Bookmarks: 22
- Pipeline stages: generation, cloth layering, rigging & posing

#### Full post text

```text
holy f*ck, 3d modeling just got this easy

I dropped a toon girl in a tracksuit into my own 3d tool and every part has its own material: hair, jacket, stripes, sneakers

my grok bot did the heavy lifting

jev made every decision: which tool to use for each part, keep the render or redo it. I just directed.

if you work in design, this is what 2027 looks like.
learn these asap:

→ stdgen: one image of a character in, a 3d model already split into body, clothes and hair
https://t.co/eeLg7I6nO5

→ hunyuan3d 2.1: tencent's open model that builds a production-ready 3d asset with pbr materials from one image
https://t.co/lt0ZPzqxKT

→ trellis.2: microsoft's 4b model that turns an image into a fully textured 3d asset in seconds
https://t.co/ymWeBAH1GZ

→ holopart: breaks any 3d shape into complete, separate parts you can edit one by one
https://t.co/ruzE1ugbuJ

→ unirig: one model that rigs any 3d character, skeleton and skinning included
https://t.co/1kE1yeX5LN

→ lhm: a single photo of a person becomes an animatable 3d human in seconds
https://t.co/WQTgdcOv3D

→ mcp for blender: lets your ai agent model, light and render in blender from a prompt
https://t.co/WLd51EtG0n

send this to a 3d artist who still models every character by hand and read the article below:
```

### Rank 4 · @fe_yukichi

- Author: @fe_yukichi
- Link: https://x.com/fe_yukichi/status/2131355400444502497
- Date (ICT): 2026-12-11 18:48 ICT
- Likes: 56
- Reposts: 5
- Bookmarks: 38
- Pipeline stages: generation, cloth layering, print prep

#### Full post text

```text
NanoBanana 3 × Tripo H3.5
1枚の絵をレイヤー分けでパーツに分けて、フィギュア風の3Dモデルを作ってみました【PR:Tripo様】

H3.5は1回生成でもきれいだけど、パーツごとに作ったらめっちゃきれいに作れました！
可愛すぎて、3Dプリントもやりたくなってきた😂

作成方法はリプにまとめます https://t.co/PK21LUPALn
```

### Rank 5 · @SteveBlackbeard

- Author: @SteveBlackbeard
- Link: https://x.com/SteveBlackbeard/status/2127160499553108420
- Date (ICT): 2026-11-30 04:59 ICT
- Likes: 20
- Reposts: 3
- Bookmarks: 11
- Pipeline stages: generation, print prep

#### Full post text

```text
If you 3D print, you dont need any modeling skills.

This workflow is fast and simple

Generate a 360° / 8-view character or object image in ChatGPT → generate the model from those images with Hunyuan3D (free) / Tripo / Meshy (on the platform with MCP or API) → repair the mesh to manifold with Antigravity Gemini Neon/Kimi Code/Claude Code Fable/Codex ChatGPT Astra → use the same models (Gemini/Kimi/Claude/ChatGPT) to split it and add pins/sockets with the CatPin addon by @vtuberkaibou → export to CHITUBOX or your slicer → and if you want, the same Gemini/Kimi/Claude/ChatGPT can place the supports for you with supervision.

Ready to print 

No modeling knowledge required. The workflow is optimized to split the print into parts so you can create even larger pieces.

https://t.co/7erPTjSwQN

#3DPrinting #AI3D #ResinPrinting #Blender3D #3DPrint
```

### Rank 6 · @Sumus_Os

- Author: @Sumus_Os
- Link: https://x.com/Sumus_Os/status/2131069454809448902
- Date (ICT): 2026-12-10 23:52 ICT
- Likes: 1491
- Reposts: 30
- Bookmarks: 383
- Pipeline stages: generation, rigging & posing, cloth layering

#### Full post text

```text
OMG, we can finally make 3D animations of ANY character we love!

This isn't just an AI-generated video. It's the ENTIRE 3D production pipeline, from modeling to rendering!➡️https://t.co/uU3ASsrhU0

I gave Sumus just ONE image, and it built the 3D model in Blender on its cloud computer, rigged the skeleton, and keyframed the animation! 

It can even change my catgirl's outfits! 

From a single image to a fully animated 3D video, all done with Sumus.

You HAVE to try this!
```

### Rank 7 · @cutetoxicguy

- Author: @cutetoxicguy
- Link: https://x.com/cutetoxicguy/status/2132860734430191982
- Date (ICT): 2026-12-15 22:30 ICT
- Likes: 17
- Reposts: 0
- Bookmarks: 23
- Pipeline stages: cloth layering, rigging & posing

#### Full post text

```text
🧵 MeshTailor takes clothes cut from one 3D character and fits them to another

Import a body and some separate clothing pieces. The browser tool can fit the existing pieces by hand or build a new garment from a cutout, using its fit and paint as references.

It pairs with MeshShears, which separates clothes and props from a fused character mesh. Pieces marked as joined there, such as a bag and its strap, can arrive already connected.

👕 You can rebuild the clothing from panels

MeshTailor measures the source garment, grades the proportions to the new body and constructs flat panels that are sewn and draped in the simulation. Built-in patterns include a tunic, dress, robe and one-shoulder toga.

Set a piece to Cloth and gravity can pull it down, sideways or toward the body while you fit it. Solid pieces such as buckles keep their shape. There are manual tools for closing holes and repairing rough edges left by a cut.

🔎 Check the outfit in motion poses before export

The pose check can show a crouch, a stride or raised arms and mark intersections in red. It recognizes several rigs by bone name, including Mixamo, Rigify, Unreal and VRM.

You can pin notes to problem areas and export a ZIP with the notes, their coordinates and a marked screenshot. The tool also exports rigged GLB, and the browser version can run offline from a local copy.

Try it with the bundled test character
https://t.co/c06C60pEfA
GitHub
https://t.co/TWW7WIr5Tb

#CharacterArt #GameDev
```

### Rank 8 · @thegreatest_sv

- Author: @thegreatest_sv
- Link: https://x.com/thegreatest_sv/status/2125614738943934706
- Date (ICT): 2026-11-25 22:37 ICT
- Likes: 785
- Reposts: 80
- Bookmarks: 1267
- Pipeline stages: generation, rigging & posing

#### Full post text

```text
holy f*ck, 3D artists are not ready for this

the whole 3D pipeline is getting automated, piece by piece.

modeling. retopo. rigging. texturing. scanning.

one person with the right open-source stack can now go from a single photo to a rigged, textured model in an afternoon.

and every one of these tools is free on GitHub.

7 repos every 3D artist NEEDS to know in 2027:

1. SAM 3D Objects - META'S PHOTO-TO-3D MODEL

point at any object in a photo and get its full 3D shape, texture and position in the scene.

https://t.co/n8aLdOr6XU

2. Stable Fast 3D - IMAGE TO TEXTURED MESH IN SECONDS

one image in, a game-ready UV-unwrapped mesh out. built for speed.

https://t.co/Gbli1zIai2

3. MeshAnything V2 - AI RETOPOLOGY LIKE A REAL ARTIST

turns messy scans and AI meshes into clean, low-poly topology that looks hand-made.

https://t.co/w0kpQloQMU

4. UniRig - AUTO-RIG ANY 3D MODEL

generates skeletons and skin weights automatically. humans, animals, creatures, anything.

https://t.co/5Z8uaZoETK

5. Dream Textures - STABLE DIFFUSION INSIDE BLENDER

generate textures, concept art and project AI images onto your models without leaving Blender.

https://t.co/onLVpL0fgb

6. ComfyUI-3D-Pack - THE FULL 3D PIPELINE IN NODES

dozens of 3D models (Gaussian splats, NeRF, mesh generators) chained together in ComfyUI.

https://t.co/eCJrze874m

7. Gaussian Splatting - PHOTOREALISTIC 3D FROM YOUR PHONE

capture a real place with photos and get a 3D scene that renders in real time.

https://t.co/ONXMpZiyc2

here's the thing:

AI won't take your job as a 3D artist.

the artist who chains these 7 tools together...maybe

one of my latest experimental AI visuals:
Head with liquid and toys inside it

want the exact prompt?

comment HEAD and I'll send it to you.
```

### Rank 9 · @cutetoxicguy

- Author: @cutetoxicguy
- Link: https://x.com/cutetoxicguy/status/2133426970679468125
- Date (ICT): 2026-12-17 12:00 ICT
- Likes: 0
- Reposts: 0
- Bookmarks: 0
- Pipeline stages: generation, rigging & posing

#### Full post text

```text
🧍 Homunculus turns a character image into a textured, rigged 3D model that can copy a dance from video.

Shubhankar Abhay Kamthankar built it as a local web app. You can start with one picture, a four-view turnaround sheet, or an existing 3D model that needs a rig.

For a single image, the pipeline can redraw the character in a clean T-pose. It then builds a rough 3D shape and uses a depth render from behind to guide a matching back view before handing the images to Pixal3D.

🛠️ There’s a way to fix individual parts. If the fingers fuse together or the top of a helmet comes out wrong, you can mask the area, choose a corrected redraw, and rebuild that patch of geometry.

Make-It-Animatable gives the mesh a 52-bone Mixamo-style skeleton and skin weights. UltraTex can paint six views of the character and bake them onto the rig’s texture layout.

💃 For video motion, GVHMR estimates how the dancer moves, and the pipeline uses the background to compensate for camera movement. It can show the source clip and the retargeted character side by side.

You can also generate a short animation with a text prompt using UniMate or reuse existing motion-capture clips. The export package can contain the rig, textures, and all the clips together, with GLB available during editing and FBX among the final export options.

The documented setup uses Linux and a 24 GB RX 7900 XTX, with roughly 215 GB of disk for the full pipeline. Several included models have noncommercial terms.

GitHub
https://t.co/7l0XGwDzG6
Video motion workflow
https://t.co/KbscNRzCZQ

#3DAnimation #Blender
```

### Rank 10 · @skecchyvrrrrrrr

- Author: @skecchyvrrrrrrr
- Link: https://x.com/skecchyvrrrrrrr/status/1818808614976733435
- Date (ICT): 2024-08-01 07:39 ICT
- Likes: 49
- Reposts: 4
- Bookmarks: 62
- Pipeline stages: generation

#### Full post text

```text
[SIGGRAPH'24] CharacterGen: 2D →3D
https://t.co/gBu1ZnQcZg
https://t.co/Y6oSQMAGcT
https://t.co/JUCMgXdGjz https://t.co/byCooj0rwP
```
