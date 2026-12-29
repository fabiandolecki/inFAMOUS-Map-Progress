# BCUS98119 native collision and scene checks

**Follow-up** — [Independent C18 pier collision](C18_PIER_COLLISION.md) covers the count-driven query, the rejected station sign replacement and the 107-record offline package. The original five-sector results below remain the baseline.

This study reads five original staged XPPs. Reproduce from aftershock-mod with Python and NumPy. It does not open any archive, patch data, launch the emulator or write to game directories.

~~~powershell
python tools/ec_collision.py
python tools/ec_collision_alignment.py
python tools/ec_collision_embedded.py
python -m unittest discover -s tests -p test_ec_collision.py -v
~~~

The first command accepts individual sector names. The others compare all five. Reports are in reports/empire/collision (local evidence). Each sector summary records the SHA-256 of the exact XPP read. Exports (local evidence) include separate OBJ files in raw XYZ and full JSON with indexed n-gons, rejected plane IDs, edges, surface slots and tree links. For Blender use Z up and -Y forward or directly pass each record's vertices and faces to mesh.from_pydata. Keep each sector separate. Variant geometry in the embedded JSON is resource local and can overlap. Do not apply another transform to merged_phys points.

## CONFIRMED on staged data

| Sector | Merged records | Vertices | Active planes | Exported faces | Implicit closure subset | Omitted | Embedded records |
|---|---:|---:|---:|---:|---:|---:|---:|
| C18 | 106 | 11292 | 9551 | 9489 | 1471 | 62 | 68 |
| A16 | 264 | 12214 | 12306 | 12224 | 1411 | 82 | 34 |
| A32 | 209 | 13487 | 11690 | 11605 | 1392 | 85 | 82 |
| C14 | 99 | 9905 | 8096 | 7916 | 1848 | 180 | 17 |
| C15 | 209 | 15153 | 11962 | 11872 | 2405 | 90 | 111 |
| Total | 887 | 62051 | 53605 | 53106 | 8527 | 499 | 312 |

The previous 4096-count limit excluded C18 record 3, the principal compound record with 8379 vertices and 6867 active planes. Range and topology checks now cover it. The largest absolute signed vertex-to-owning-plane error over the five merged sets was 0.000911 native units rounded upward. Stored center and radius errors were below 0.0005. Records may be nonconvex or multipart. All 184148 directed adjacency references have reciprocal reversed edges. All 26912 high-bit-set edges have negative signed dihedral, all clear-bit references positive.

### Layout

All offsets below are hexadecimal. Pointers are big-endian u32 byte offsets from the XPP payload. The named 0x01100000 wrapper has marker 0x228 at +10 and the manifest OID of the sector.merged_phys name at +1C. In the five sectors, +220 holds the record array pointer, +224 its count and +230 the following array pointer. The difference is exactly 0x70 per record. The count/pointer relation and the checks in [ec_collision.py](https://github.com/fabiandolecki/inFAMOUS-Collision-Tools/blob/main/tools/ec_collision.py) support the following layout.

| Record offset | Bytes | Big-endian type | Evidence |
|---|---:|---|---|
| 00 | 12 | 3 f32 | Midpoint of per-axis vertex extrema |
| 0C | 4 | f32 | Maximum vertex distance from stored center |
| 10,14 | 8 | 2 u32 | XYZ pointer and count, stride 12 |
| 18,1C | 8 | 2 u32 | Edge entry pointer and count, stride 4 |
| 20,24 | 8 | 2 u32 | Face descriptor pointer and count, stride 6, one trailing descriptor |
| 28,2C | 8 | 2 u32 | Surface table pointer and count, stride 28, aligned to 4 |
| 30,34 | 8 | 2 u32 | Plane pointer and slot count, stride 16, aligned to 16 |
| 38 | 4 | u32 | Active plane count, two fewer than slots |
| 3C | 4 | u32 | Duplicate plane pointer |
| 40,42 | 4 | 2 u16 | Plane slot count and stride 16 |
| 44,48 | 8 | 2 u32 | Tree array pointer and count, stride 6 |
| 50 | 4 | u32 | Tree count repeated |
| 5C | 4 | u32 | Collision name OID in staged manifest |

Plane j is (nx,ny,nz,d) in four f32 values, satisfying n·v = d. The active normals are unit length. Two extra slots have zero normals. Descriptor j holds three u16 values at +0, +2 and +4. First is the start entry in the edge array, ending before descriptor j+1's start. Second is a vertex on the plane and can be outside the loop. Third indexes the surface table. Each surface row retains seven u32 words. The first can be a name OID or 0xffffffff. C18 record 3 includes pm_pier_building_1 and pm_pier_building_2. Runtime material, traction and pathfinding behavior remain untested.

Each edge entry gives the destination vertex u16 and tag u16. 0xffff denotes no adjacent face reference and occurs at each run start as well as some internal boundaries. Otherwise the low 15 bits refer to the neighboring face across the preceding vertex to destination edge. Bit 15 follows sign((n_owner × n_neighbor)·(destination − source)) < 0. All accepted polygons have positive oriented area against their stored normal.

Tree entries give u16 plane index, child A and child B. Nodes 0 and 1 reference the two extra slots. Starting at node 2 every other index is reached exactly once by a strictly increasing link. Empty links are 0xffff. Across the five merged sets 145085 nodes meet these invariants. Spatial partition behavior, child-side choice, treatment of extra plane indices in deep branches and runtime traversal remain **HYPOTHESIS**.

### PARTIALLY CONFIRMED polygon boundaries

For a simple closed run the export drops only the repeated endpoint. For 8527 simple runs without a repeated endpoint the n-gon implicitly connects last to first. These IDs are flagged in implicit_closure and excluded from the point-to-face test. There are 499 active descriptors with fewer than three points or repeated indices after endpoint handling. No synthetic cap or convex hull is generated for these. See each record's omitted list. Preserve source plane IDs through face_ids when comparing to the source. Mesh validity does not establish in-game collision behavior.

### Resource-local collision

[ec_collision_embedded.py](https://github.com/fabiandolecki/inFAMOUS-Collision-Tools/blob/main/tools/ec_collision_embedded.py) uses the repeated plane pointer, counts and stride to locate candidates, then requires exact coverage by pointer/count pairs in the owning wrapper and the same full validation as merged records. It found 184 arrays in 123 wrappers, 312 records and 5382 exportable faces. These include multiple mutually overlapping states and named volumes. No claim of runtime state selection follows.

In A32 WF_BFP_G_1001 scene 870 the payload pointer at 0x1A06F0 leads to 0x1A2CC0 with four records named GAS_STATION, PHYS_BUILDING, PHYS_BUILDING_ROOF and PHYS_DOOR_SIGN. Seven other arrays include BROKEN, UNBROKEN and damage volumes. In this wrapper and independently in its C18 copy, 99 of 2311 unique local visual positions match local collision vertices within 0.01, and 149 hit an explicitly closed face. See A32 embedded records (local evidence). Both tests operate on the union of variants. They independently support local correspondence only.

## Scene placement experiment

Alignment report (local evidence) records every score, competitor and source. The single calibration pair is A16 scene 1579 and merged record 248, OID 19036 wf_debris_trashbag_pile_cbj. Subtract that translation from all 12 stored collision vertices, then multiply each row vector by the inverse stored 3×3 basis. On every other scene record of this OID, predict the ordered vertices as local @ basis + translation. Search all same-OID, equal-count physics records by minimum maximum Euclidean vertex error. The chosen target is distinct for each held-out instance. This avoids nearest-origin pairing errors such as A32 physics 151, whose closest same-name scene origin is 580 but whose full vertex match is 565.

**CONFIRMED** for this family. All 48 held-out placements passed a 0.01 threshold with worst error below 0.000732 native units. All runners-up exceeded 120. The test covered 13 A16, 18 A32, 3 C14, 11 C15 and 3 C18 instances including tilted bases. **FAILED** on every held-out instance for transposed row basis, unchanged vertices and translation alone. C18 records 61–63 align with scene 284, 283 and 285 respectively. The other seven C18 physics records of the same OID do not acquire a binding from this result.

Independent visual tests compare distinct wrapper positions to merged points and to closed n-gons at tolerance 0.01. Closed-face hits require plane proximity plus an odd/even projection or edge proximity. Counts are per visual point and can overlap between tests.

| Scene | Unique positions | Row vertex / face | Transposed vertex / face | Raw vertex / face |
|---|---:|---:|---:|---:|
| A32 868 Hex_K | 1077 | 249 / 792 | 0 / 70 | 2 / 247 |
| C18 578 Hex_K | 1077 | 249 / 792 | 0 / 69 | 2 / 246 |
| A16 1641 Hex_O | 509 | 17 / 509 | 1 / 186 | 1 / 216 |
| C14 546 WF_BFP_EDGE_A_EG | 2538 | 119 / 362 | 0 / 1 | 0 / 2 |
| C14 547 Hex_Edge_L | 848 | 90 / 628 | 1 / 156 | 7 / 262 |
| C15 829 Hex_F | 1528 | 105 / 419 | 88 / 392 | 28 / 225 |

**PARTIALLY CONFIRMED** across resource classes. Symmetric layouts like C15 Hex_F have a weaker separation. A32 870 has zero merged vertex and closed-face hits for all four variants. That negative test cannot determine its placement. A local collision match transformed by the same matrix as a render mesh would be circular placement evidence. An independent object-to-camera comparison or a verified boundary landmark is still needed. No origin, district assignment, real-world units or in-game physical response is inferred.

Next, inspect A32 wrapper-local pointer owners for variant gating, then test WF_BFP_G_1001 against independent draw data for both A32 870 and C18 568. For omitted merged planes inspect descriptor anchor use and edge splitting before attempting any triangulation.
