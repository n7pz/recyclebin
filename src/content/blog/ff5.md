---
title: "This might be the biggest map in an old Unity game that I've ripped"
description: 'Talking about the rip of the FF5 browser game map'
pubDate: 'Dec 7 2026'
heroImage: '../../assets/FF5topview.png'
pinned: false
---

Guess who's back. This time around I finally have something asset-extraction related to bring to the blog!
Last night, I managed to rip the entire map from the browser game "Fast Five", a promotional game for the movie Fast and Furious 5, which was set in Rio de Janeiro, just like this game's map.

# Quick recap

As I mentioned earlier Fast Five was a promotional Unity webgame where you would simply do several races/missions around this version of Rio, with licensed cars and viceversa. It's a game you can complete in less than 20 minutes, so there is that. **It's also infamous for being hot ass**

<figure align="center"><iframe width="560" height="315" src="https://www.youtube.com/embed/svi0UEMStcE?si=IUsJvnrSOFsPfPTq" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></figure>

I'll quote what the uploader from this video said when they played it: "*Seriously, this is one of the worst games I've played on Internet. The "Free Roam" mode is broken, cars have no sound, the loop-music is very annoying and the graphic is under average for a 2011 game.*"

The free roam one is that always had called my attention when playing it. Did not work, but in the final mission you had to drive through the complete map to get to the finish point (The vault from the movie)

# Map overview

Fast Five's map drives on one 8 × 6 km Rio de Janeiro: 48 km² of terrain, 836 buildings, 4,415 trees and an ocean, all in a single scene. **On Unity 3**. In my opinion, abysmal for a 2010-era Unity game, and the biggest I've worked with so far. 
It stays cheap through heavy reuse rather than clever engine features.  The whole city is built from 29 building meshes (3,154 unique triangles) instanced **836** times.  The ground is a 513 × 513 heightmap with cells about 15.6 m × 11.7 m, which is why the hills look smooth and blobby up close.

<figure align="center"><img src="/recyclebin/images/referencemedia/ff51.png"></figure>

###### p.d - the map pictures that show up with shadowing on its are because i ported the map to beamng =)

A 3.6 km camera far plane and exponential fog hide the rest of the map. Each of the ten levels switches on only the buildings along its own route, and the final vault level switches on the whole city.

# Game files and engine

The assets were built with Unity 3.3.0f4, which is shown in every serialized file. The game originally had its own .unity3d file however the one I parted from had already been repackaged onto an standalone .exe, which reports to use 3.4.1f5, so newer runtime, older content. The metadata sits at the end of each file, as in Unity 2.x, and full type trees are embedded, so every object can be decoded field by field.

Below I'll put a table of the higher sized files from the standalone build and what they contain.

| File | Size | Contents |
| --- | --- | --- |
| `mainData` | 45 KB  | Global managers (input, tags, player settings) |
| `level0` | 120 KB  | Main menu scene |
| `level1` | 1.6 MB  | The only gameplay scene: 5,227 GameObjects |
| `sharedassets0.assets` | 0.8 MB  | Menu assets and the MonoScript list |
| `sharedassets1.assets` | 26 MB  | Cars: 81 meshes, 73 textures |
| `sharedassets2.assets` | 54 MB  | Assets for `level1`: buildings, terrain data, trees, plus car and UI prefabs |
| `resources.assets` | 0.3 MB  | Fonts and UI textures |

The whole game data folder is about 83 MB, and the 48 km² map fits in the 1.6 MB scene file plus about 54 MB of shared assets.

# How is the map built in-game?

The entire map sits on the level1 scene. Initially I had theorized that there were different, smaller maps for each level, including the bigger one at the last mission / failed free roam mode. However, it is unified as a whole and set up the way I mentioned beforehand. The terrain, roads, sea and statue are shared by every level, and the buildings exist as several overlapping sets of instances.

To have a better visual perspective, my magical crystal ball named Opus 5.5 made a diagram for me to show.

<figure align="center"><img src="/recyclebin/images/referencemedia/ff5diagram.png"></figure>

The levels don't load different maps. Each "LevelsHolder/LevelN" group instances its own subset of buildings along its route, plus that level's barriers, money, NOS pickups, ramps and its finish line. Whatever there is left of free roam and the final vault level show the whole city. Take a look at this graph of instanced meshes per level, also made by yours truly.

<figure align="center"><img src="/recyclebin/images/referencemedia/ff5graph.png"></figure>

Level9 is the vault/freeroaming set with all of its buildings instanced, including the vault. Level0 is the tutorial level, with a few barriers and finish trigger.


## How does the map manage to stay cheap? 

The map is abysmal in area but far smaller data-wise. There's a constant trade between detail and coverage. The full visible map is a total of 3.64 million triangles, from which 80% are trees.

The developers used several techniques for the map to be swallowable in-game.

| Technique | Numbers | What it buys, and what it costs |
| --- | --- | --- |
| Coarse heightmap | 513 × 513 samples over 8000 × 6000 m; cells 15.625 m × 11.72 m; 2000 m height range | 48 km² of ground in one 0.5 MB heightmap, but no feature smaller than about 15 m, so hills are smooth blobs and roads can't be carved into the ground |
| Non-square terrain | X uses 15.6 m cells, Z uses 11.7 m cells | Fits Rio's wide coastline without wasting samples on open sea |
| Stretched splat textures | 10 layers, mostly 512²; tiles every 10–500 m; 512² control maps (one weight per 15.6 × 11.7 m) | Ground colour changes are soft and blurry; the base grass repeats only every 200 m and the forest layer every 500 m |
| Building instancing | 29 meshes, 3,154 unique triangles, placed 836 times (164,540 triangles) | The whole city is a few hundred kilobytes of meshes. The 128 favela clusters are one 602-triangle mesh; the simplest blocks are 34 triangles |
| Small building textures | 28 of 29 building textures are 512² (one is 2048²) | Facades blur quickly up close |
| Separate roads | 66 road meshes, about 11k visible triangles; dedicated textures (`road_tile`, `road_intersections`) | Roads sit on top of the terrain as their own meshes, so they stay sharp while the ground stays coarse |
| Low-poly trees | 9 tree meshes of 70–1,554 triangles; 4,415 placed (about 92 per km²) | Sparse forest that still costs 2.9M triangles if everything is drawn |
| Distance limits | Camera far plane 3,600 m; exponential-squared fog, density 0.0003 | Nothing beyond 3.6 km is drawn, and by then the fog has cut visibility to about 30% |
| Per-level culling | Each level switches on 6–837 mesh objects (see How the map is built) | Most levels draw only the strip of city along their route |
| Invisible collision | `road_collision-walls` and `road_collision-ground` have renderers off | Boundary walls up to 85 m tall stop the car without being drawn |
| No lightmaps in use | One lightmap slot, no renderer references it | Flat, uniform lighting, which is why the map looks the same in every direction |



# Ripping

Now it's a good time to talk about how the map was ripped, so I'll just list the steps I take. (For the record, I have ready-to-use scripts already, which I will show snippets from later on.)

1.  Identifying the build. List Fast and Furious 5_Data, read each file's header (format v8, metadata at the end) and the version strings in the serialized files and the exe.
2.  Decode everything. Load level1, the shared assets and unity default resources with UnityPy. 36,648 of 36,649 objects read back by type tree with zero byte-size mismatches; the one failure is an unused built-in MonoBehaviour.
3.  Map the level structure. Walk the scene roots and compare each level's set of (mesh, world position) pairs. This showed one shared world, and that Level9 equals the Free Roam set (836 of 837 match; the extra object is the Vault).
4.  Extract. extract_u4.py writes 5,227 nodes, 177 meshes, 114 materials and 94 textures, plus the heightmap, 10 splat layers and 4,415 tree instances.
5.  Check orientation. The heightmap is stored [x][z]: sampling it at the tree positions gives 0.47 m mean error, against 78 m for the transposed reading. The alphamaps are [z][x]: beach sand correlates −0.48 with slope and hillside grass +0.69, and the transposed reading flips both signs. Triangle winding agrees with the stored normals for 99.88% of triangles.
6.  Build in Blender. My build_blend.py script reads a per-game map_config.json that picks FreeRoamSetup/AllBuildings, the roads, the environment and the Vault, and puts the 319 leftover master-set buildings in a hidden collection. The terrain uses the exact 10-layer splat blend; a 4096² baked albedo is made for formats that can't blend.
7.  Look at it. Workbench renders: top view, city, Christ the Redeemer, the road to the vault, and a skyscraper close-up.
8.  Export. COLLADA (with and without terrain) and glTF, both 3,638,522 triangles, checked by reloading. The BeamNG level I exported has the terrain split into 8×8 tiles by surface type, the city with mesh collision, trees through the Forest system, a WaterPlane ocean at −3.67 m + volumetric clouds. The Vault is left out of the BeamNG version because it's useless.

#### For those who don't script?

Old fashioned way, just like I was doing it earlier this year: Identify the build version by opening level1 in a hex editor (Like HexD), the Unity version usually appears on the header. Then load up UnityPy. Format 8 files carry full type trees, so obj.read_typetree() returns every field as a Python dict, even where UnityPy has no class for it. **HEADS UP:** UnityPy will fail if the game is below Unity 3.5.0, just like AssetRipper and majority of the extraction tools available (UABE too if I recall, DisUnity can help with data however Mono and some meshes will not be ripped)

Afterwards the harder section of the work arrives: **Manual rebuilding**. You have to walk the Transforms, multiply local matrices up the parent chain and swap Y and Z for Blender. Then reverse the triangle winding, because that swap mirrors the scene. After that, rebuilding the terrain.  Unity stores the terrain as data, not a mesh. Build a grid from the heightmap (stored [x][z], divided by 32766 times the height scale) and blend the splat layers by their control maps (stored [z][x]).

### epic cool code snippets super swag mlg 360

Below I'll show some code snippets for you know.. proof of existence, because why not? I could upload these to Git (and should at one point), however I have to clean up code first.



Loading old Unity files in UnityPy - Most old repackaged standalones use the same names on their files.

```
import UnityPy
env = UnityPy.load('level1', 'sharedassets2.assets', 'sharedassets1.assets',
                   'Resources/unity default resources')
for obj in env.objects:
    tree = obj.read_typetree(check_read=True)   # raises if a single byte is left unread
```
Turning a triangle strip into triangles - Unity 3.3 stores most meshes as strips. Every second triangle flips its winding, and repeated indices stitch strips together without drawing anything.

```
def strip_to_tris(idx):
    tris = []
    for i in range(len(idx) - 2):
        a, b, c = idx[i], idx[i+1], idx[i+2]
        if a == b or b == c or a == c: continue      # degenerate stitch triangle
        tris.append((a, b, c) if i % 2 == 0 else (b, a, c))
    return tris
```

Unity to Blender coordinates -  Unity is Y-up and left-handed. Blender is Z-up and right-handed. Swapping Y and Z fixes the axes, but it's a mirror, so the triangle order must flip too.

```
C = np.array([[1,0,0,0],[0,0,1,0],[0,1,0,0],[0,0,0,1]], float)   # swap Y and Z

def trs(n):                      # one node's local matrix, in Blender axes
    M = np.eye(4); M[:3, :3] = rotation(n['rot']) * scale; M[:3, 3] = n['pos']
    return C @ M @ C

v   = d['v'][:, [0, 2, 1]]       # vertices: swap Y and Z
tri = d['tri'][:, [0, 2, 1]]     # triangles: reverse winding to undo the mirror
```

Heightmap orientation - Rather than guess whether the heights are stored [x][z] or [z][x], sample both ways at every tree and see which one puts the trees on the ground.

```
H = heights / 32766                     # normalized 0..1
x, y, z = trees[:, 0], trees[:, 1], trees[:, 2]   # tree positions, also normalized
def sample(A, u, v):
    n = A.shape[0] - 1
    return A[np.round(u * n).astype(int), np.round(v * n).astype(int)]
print('[x][z]', np.mean(np.abs(sample(H, x, z) - y)) * 2000, 'm')   # 0.47 m
print('[z][x]', np.mean(np.abs(sample(H, z, x) - y)) * 2000, 'm')   # 78 m
```

Picking the map out of the scene - Each object's full path is matched against the config, and the longest matching prefix decides where it goes.

```
def category(n):
    path = path_of(n)            # e.g. 'FreeRoamSetup/AllBuildings/building12', differs on games that have diff setups of course
    best = None
    for k in ROOTS:              # keys from map_config.json
        if (path == k or path.startswith(k + '/')) and (best is None or len(k) > len(best)):
            best = k
    return ROOTS[best] if best else None
```

The matching config from the former is just a few lines of JSON:

```
"map_roots": {
  "FreeRoamSetup/AllBuildings": "Buildings",
  "AllOtherGameElements/Roads": "TerrainBits",
  "AllOtherGameElements/Environment": "TerrainBits",
  "LevelsHolder/Level9/Finish Line": "TerrainBits"
},
"hidden_roots": {"AllBuildings": "UnusedBuildings"}
```


## Executing it

```
python3 -I extract_u4.py "Fast and Furious 5_Data" out level1
cp map_config.json out/
python3 -I bake_terrain.py out 4096
python3 build_blend.py out FF5_Rio_Map.blend
python3 export_dae.py FF5_Rio_Map.blend dae_out FF5_Rio ff5_rio
python3 beamng_export.py FF5_Rio_Map.blend out beamng
python3 beamng_level.py FF5_Rio_Map.blend out beamng "LevelsHolder/Level9/SpawnPoint" preview.png ff5_rio.zip
```
----

And with that we've got ourselves a new ripped map from our collection !

<figure align="center"><img src="/recyclebin/images/referencemedia/ff5blender.png"></figure>


# Closing thoughts

Ripping these maps is always a fun challenge, and learning material. Ever since I've gotten hands on with these scripts not only it's been trivial work but also much help to continue to relearn coding (I'm still burned out from the terrible school year I had to deal with a terrible programming teacher, which made me despise it, and still am trying to get to fully enjoy it again). I feel like my progress is a bit slow, but it is happening after all.

On the other hand it's a blast driving these around in BeamNG. I don't leave the elephant in the room away that is adding this as a custom map in **Carbon Combat: Refurbished**. However I'm still far away from re-adding the custom map framework for the game.

##### And before I go

Somehow it had been a month since I last posted on the blog. Oops. School ganked me, fortunately it went alright. I only have an exam later this month right before my winter break, but other than that I'm not too stressed finally. Since it is around the corner, expect some more posts (If I don't forget). Whereas it may be CC updates or other topics I have pending.

Until then, catch you driving around in Rio

<figure align="center"><img src="/recyclebin/images/referencemedia/ff5beam.png"></figure>


See you soon! 

~ N