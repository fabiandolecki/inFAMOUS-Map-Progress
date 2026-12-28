# inFAMOUS (2009): how collision and models work in the running game

By **Steammaker212** (Discord: **Steam_DuB**), from the work on inFAMOUS NX, 28 December 2026. Disc version BCUS98119 1.01.

Written for fabiandolecki's [Empire City map research](https://github.com/fabiandolecki/inFAMOUS-Map-Progress), whose record layout ([EC_COLLISION.md](https://github.com/fabiandolecki/inFAMOUS-Map-Progress/blob/main/EC_COLLISION.md)) this
builds on. That work reads the files. This one looks from the other side: at the memory of the running game, at the game's own functions, and at who calls them. No game data is in here.

Marks: **measured** (a number from the running game), **read** (from the game's code), **likely** (fits, not proven).

## Answers to the open questions

| Question in the research | Answer | Mark |
|---|---|---|
| Which side of a tree node is which child? | `+2` child **behind** the plane, `+4` child **in front** | read, measured |
| What does an empty link (`FFFF`) mean? | behind: **solid**. In front: **air**. It is a solid BSP tree | read, measured |
| What are the two extra planes and nodes 0 and 1? | normal 0, distance +10^10 and -10^10: "always behind" and "always in front", so a node on the first one is a leaf that is always solid | measured |
| Where does the walk start? | at the node number in the record's `+54` (signed 16 bit): 2 in all 3,138 records | read, measured |
| What are the 499 planes without a polygon? | most are planes the tree cuts along, with too few corners left for a face; **the tree uses every one, never drop them**. Others are faces with **several outlines** | measured |
| Where does a sector's merged collision stand? | in the sector's own space; the sector stands on a hexagon grid, see below | measured |
| How does the game choose between variants and levels of detail? | small byte-code programs, one per model, with a 128 bit mask; see "Models" | read, measured |

The same record layout, looked for in the memory of the running game: 3,138 records, 117,404 points, 106,799 faces, all of them pass every check of `collision_tree.py`.

## Where things stand

One unit is one centimetre, Z is up. A sector is a hexagon, 21,000 units (210 m) from side to side. Its middle lies on a grid:

    x = 10500 * i      y = 6062.18 * j      i + j even      (6062.18 = 10500 / sqrt 3)

| Sector | x | y | i, j |
|---|---:|---:|---|
| A16 | -31500 | -6062.18 | -3, -1 |
| A21 | -21000 | 0 | -2, 0 |
| A22 | -21000 | -12124.36 | -2, -2 |
| A23 | -21000 | -24248.71 | -2, -4 |
| A27 | -10500 | -6062.18 | -1, -1 |
| A28 | -10500 | -18186.53 | -1, -3 |
| A32 | 0 | -12124.36 | 0, -2 |
| C13 | -21000 | 12124.36 | -2, 2 |

These eight were loaded at the time. The place is that of the object which carries `<sector>.merged_phys`, one level below the sector's root (its matrix at `+B0`, place at `+E0`); there is no turn and no size.

**Test that does not go round in a circle**: the hero's own position, taken from the player object, minus the place of A27, lies 3.3 units above face 456 of A27's largest merged record, inside its outline. A line straight down through him, asked with the
tree, turns solid at exactly that face. One place was tested, on one roof.

For the negative test of A32 870: check its place against this grid and against draws, not against its own local collision.

## The collision record (0x70 bytes, big-endian)

Known from EC_COLLISION.md: centre, radius, points, edges, faces, surfaces, planes. In addition:

| Offset | Type | What | Mark |
|---|---|---|---|
| `3C` | 28 bytes | a tree header of its own, the thing the game's functions are given: planes, slots and stride, nodes (`44`), how many (`48`), room (`50`), root (`54`, s16) | read |
| `60` `64` `68` | | 3, `FFC00000`, `FFFFFFFF` in most records; meaning open | measured |
| `6C` | pointer | the wrapper the record belongs to | measured |

**Faces with several outlines.** In a face's run of edge entries the tag `FFFF` starts an outline. 78 of the 587 faces without a simple polygon (20 merged records) use a corner twice because there are two or more outlines in the run; cut at the tags, 67 of
the 78 fall into clean closed loops.

**Surface row** (28 bytes), from 3,435 rows: name of the surface for path finding (`pm_...`); a tag (`OBSTACLE`, `PATH_OBSTACLE`); flags (`01010000` or `00010000`); name of a part (`hood`, `wheel_front_left`, `no_break`); two floats, -1 for "as usual",
else 0.35 to 2 (mostly 0.7) and 0.1 to 0.35 (mostly 0.3), likely friction and bounce; always 2.

## The tree

    node: u16 plane, s16 child behind, s16 child in front        plane: nx ny nz d, a point p is in front when n.p > d

    solid(p):  k = root
               loop:  ahead = n.p > d of the plane of node k
                      k = ahead ? front : behind
                      if k < 0:  return not ahead

Measured on 5,440 faces of nine merged records, 0.05 units off the middle of a triangle of the face: behind it solid in **100.00 %**, in front of it air in 77.8 %. The rest are faces that lie inside another body, as buildings and ground were merged without
cutting. Steps to an answer: 31 in the middle, 138 at most.

Children always come after their parents. The game's functions do not need that every node is reached only once.

## Who asks

Found by letting the processor report every access to one floor under the hero, for five seconds of standing still.

| Function | What it does |
|---|---|
| `0x369118` | a line against a tree. Gives the **solid stretches**: start, end, plane at the start, plane at the end (0x70 bytes each). The plane's number is the face's number, and the face names the surface row |
| `0x369698` | the same with a placement: turns the line into the solid's space first |
| `0x369B30`, `0x369FA8` | the part of a tree that lies within a sphere, copied into a small tree of its own. Answers 0 or 1 when the sphere is wholly on one side. Room for 10,922 nodes |
| `0x172E58`, `0x1711C0` | overlap of a body with a solid, built on those |
| `0x35F460`, `0x35DBC0`, `0x35E5D8` | contacts between two bodies: parts whose spheres touch, corners of one inside the other, edges through the other |
| `0xCF3C0` | the solver that turns contacts into pushes |

So the ground under the feet, bullets, the camera and falling debris all ask the same trees. There is no separate, simpler floor. (The readable versions of these functions that we use come from inFAMOUSreborn-tuned by dombom645.)

## Models

What is drawn is decided by small **programs** in main memory. The visibility job on the SPUs (17 KB of code) walks them for every camera and every shadow map and writes a list of draws; a second job makes the graphics commands. Our own rewrite of the
walk gave the same 21.8 million draws as the original, none different, so the table is exact. In the memory picture 11,322 pointers with a size lead to a readable program, and of 15,623 calls in them 15,501 lead to another one.

The first byte of a record is the operation. Numbers are big-endian, "call" means {address, size in bytes}, a size of 0 is no call.

| Op | Bytes | Fields | What it does |
|---:|---:|---|---|
| 0 | 4 and more | u16 `+2` | go on `+2` bytes further |
| 1 | 12 | u16 skip `+2`, box `+4` | box not in view: skip that many bytes behind this record |
| 2 | 16 | box `+4`, call {`+12`, u16 `+2`} | box in view: call |
| 3 | 12 | level `+1`, point `+2`, u16 skip `+8` | farther than the level's distance: skip |
| 4 | 16 | level `+1`, point `+2`, call {`+12`, u16 `+8`} | nearer: call |
| 5 | 24 | as 4, and call {`+16`, u16 `+20`} | nearer: the first, farther: the second |
| 6 | 24 | as 5, bit number `+22` | bit **not** set in the mask: the second at once. Else as 5 |
| 7 | 8 | byte `+1`, u16 `+2`: 3 bits views, 13 bits **number of the draw header**, pointer `+4` | draw, if one of the 3 bits fits this view |
| 10 | 24 | call {`+4`, u16 `+2`}, plane `+8` | only when the eye is in front of the plane |
| 11 | 72 | call {`+4`, u16 `+10`}, draw headers `+16`, second table `+20`, 3x3 `+24`, move `+60` | **place a model**: a new matrix and a new table of draw headers |
| 12 | 20 | level `+1`, call {`+4`, u16 `+2`}, point `+8` (3 floats) | as 4 |
| 13 | 28 | as 12, and call {`+20`, u16 `+24`} | as 5 |
| 14 | 28 | as 13, bit number `+26` | as 6 |

- **Box**, 8 bytes: shift, 3 signed bytes of the middle, shift, 3 bytes of half the size.
- **Point** of 3, 4, 5, 6: three signed 16 bit numbers, times four.
- **Levels** 0 to 5 are at 400, 750, 1500, 3500, 6000 and 12,000 units (table at `0x78AD84`); the last is "always". The distance is measured to the point, and once a level is passed the finer tests below it are not asked again.
- **The mask** for 6 and 14 (16 bytes) comes with the camera's parameters: the state of the world that swaps one variant for another. Who sets which bit is open.

**From a draw to triangles** (4,000 of 4,000 tested draws led to a valid mesh; 69,009 headers, 8,525 meshes, 822,012 triangles were in memory):

    draw header (32 bytes) = table of the last op 11 + number * 32
        +0  flags in the first byte (40: not drawn; 18: skinned, goes through Edge)
        +4  mesh | vertex kind in the low 4 bits (0, 2 or 8)
        +8  place inside the model: three rows of 16 bytes
        +C  matrix: four rows of 16 bytes
    mesh (112 bytes)
        +0 name   +4 u16 triangles   +8 material   +10 box: lowest, highest corner   +28 own origin
        +34 +3C +44 up to three vertex streams, +4C the indices (u16, three a triangle): each {address, the same as the graphics chip sees it}, FFFFFFFF: none
        +54 how many vertices

    world position = ((vertex + own origin) * place) * matrix

Checked on all 8,525 meshes: the highest index plus one is the number at `+54`, every time. The first stream holds the positions as three floats; read that way they lie inside the mesh's box in 95 % of the 4,753 meshes whose stream is in main
memory (12 bytes a vertex in four of five, else 16 to 32).

So a model's visible place and its collision come from different objects. When they do not line up, compare the matrix of op 11 with the place of the physics object.

## An inFAMOUS 2 map in this game: what has to fit

Nothing of this was tried in the game yet. What the formats ask for:

| Limit of one record | Most | Largest found in the game |
|---|---:|---:|
| points | 65,535 | 8,127 |
| edge entries (a face's start is a u16) | 65,535 | 34,453 |
| faces (15 bits in the edge tags) | 32,765 | 8,176 |
| tree nodes (signed links) | 32,767 | 24,756 |

A way in small steps, each of which can fail by itself:

1. **One box.** Build a record with `collision_tree.py`, put it in the place of a small one that stands alone, stand on it. This proves the loader takes a record that is not Sucker Punch's.
2. **One building**: a handful of convex bodies in one record, with one model. The two are placed separately, so this shows whether both places are understood.
3. **One hexagon.** Cut the map into cells of 21,000 units; overlapping bodies are fine, the original does it too. Keep every record under the limits.
4. **Does inFAMOUS 2 use the same record?** Run the tool's search over an unpacked sector of it. The signature is strong: pointer to the planes twice, slots = faces + 2, stride 16. If it hits, its trees can be taken as they are. **Not tested.**
5. Models come last: they need meshes, materials and a program (one op 11, then op 7 for each mesh is enough: always drawn, no levels of detail).

A new record needs its last word (`+6C`) pointed at its wrapper, and its pointers in the fix-up list of the package.

## The tool

`collision_tree.py` (Python 3, NumPy, no game data):

    python tools/collision_tree.py FILE        every record in a block of data, each checked
    python tools/collision_tree.py --test      tests itself

    s = Solid(data, find(data)[0]);  s.solid(p);  s.line(a, b);  s.loops(face)
    data, record = build([box((0, 0, 0), (500, 500, 30)), hull(points, faces)])

`build` takes convex bodies that may overlap. Its test makes 40 records of 1 to 25 bodies and compares 16,000 points and 1,000 lines with plain mathematics. 400 boxes over a whole sector give 2.7 nodes a face; the game's own merged records have 4 to 5.

## Not known

- Who sets the bits of the variant mask, and which bit is which story state.
- Words `+60` to `+68` of a record.
- Whether path finding and climbing take anything from the collision besides the surface rows.
- Whether the game accepts a record made by `build`.

## Thanks

fabiandolecki (record layout, city model, tools), dombom645 (readable physics functions in inFAMOUSreborn-tuned), whompay (inFAMOUSreborn: player object).
