# C18 pier collision

**Offline result** — A reconstructed BCUS98119 package contains one additional collision box while retaining all 106 original merged records. The experiment ran in memory. Whether the game loads the expanded package and lets the player stand on the new surface remains open.

## Where to test

Use the open waterfront boardwalk near the stairs. The target lies about 391.5 native units inland from the light pole beside the float device, almost perpendicular to the railing. The cached scene identifies the pier as root 567, the lamp as child 281 and the float as child 321. The post spacing puts the center about 1.73 railing spans inland. Confirm the landmark in the clean game before comparing runs.

| Point | World X | World Y | World Z |
| --- | ---: | ---: | ---: |
| Box center | 530 | 51837.421875 | 622 |
| Minimum corner | 440 | 51747.421875 | 592 |
| Maximum corner | 620 | 51927.421875 | 652 |
| Proposed standing surface | 530 | 51837.421875 | 652 |
| Original deck at center | 530 | 51837.421875 | ≈591.1501 |
| Unchanged control | 330 | 51837.421875 | ≈591.1544 |

The local center is (530, 3340, 22). Add the C18 origin (0, 48497.421875, 600) once. The box measures 180 × 180 × 60. Its bottom clears the deck by roughly 0.85 units. The predicted change in standing height is about 60.85 units.

## Why the sign stayed in place

The first proposal replaced record 24 at a northbound station sign. Nine vertical probes passed, but the full survey found existing solid 3 in the proposed volume on 433 of 1,369 lines. A point inside both solids confirmed the overlap.

Header +0x68 on the sign selects row 18 of an ELECTRIC_TARGET table. The replacement would leave all four associated points outside the box. A separate pk_ledge_1 placement matches the sign about 35 units above the proposed top. The data establishes a spatial relationship. Its exact effect on targeting and climbing is unknown. All 34 C18 records with matching shape counts have a side link, so we kept the existing objects and tested an append.

## Evidence for an additional record

The merged wrapper's first component begins at payload 0x60. The component's +0x1C0 pointer and +0x1C4 count appear at wrapper +0x220 and +0x224. The original array starts at 0x250. After 106 headers of 112 bytes each, the next table starts immediately at 0x30B0.

In the local executable, a loop at 0x33EB80 reads an array pointer, adds the running record offset and passes record +0x3C to 0x369088. It increments the byte offset by 0x70 and checks the count again. The callee accesses a root halfword and a node pointer at offsets consistent with the tree header. This supports a count-driven query. The path from package loading to player collision registration remains unverified. Addresses are build-specific.

The prototype inserts header 106 at 0x30B0, shifts the following data and reserves space for its arrays before the target index stream. It uses the deck surface from record 3, plane 21, and the unlinked static value FFFFFFFF at +0x68. The unresolved +0x58 word was copied from static record 8. The owner field stays zero on disk with its own relocation entry. Both assumptions need runtime confirmation.

## Checks performed locally

| Check | Result |
| --- | --- |
| Complete volume and approach | All 106 original BSP trees clear the box and the local prism from (290, 3130, −8) to (760, 3550, 302) |
| Support | Solid 3 spans the layer from local Z −10 to −9. Five deck probes hit plane 21 |
| Nearby objects | No contact in 11,039 cached mesh candidates or 493 placed body bounds. No overlap with the tested bounds of 82 target rows or 1,115 placement rows |
| Native decode | 107 merged records, all original shapes retained, 68 embedded records reparsed |
| Scene preservation | 517 local mesh sections and 3,126 local placements agree after rebasing |
| Relocation | Three original ILNK streams re-encoded exactly. Eight new sites added, 90 PACK fixup rows unchanged |
| Behavior of generated box | 125 occupancy checks and six axial entry and exit tests passed |
| Negative tests | Nine deliberately corrupted fields rejected |
| Compression | 141 C18 blocks round-tripped. All 1,805 simulated archive offsets matched independent block-length sums |

The clearance check bounds each BSP plane over the entire prism and follows both branches when the prism may cross a plane. This covers edges, corners, containment and planes missing from polygon exports. Dynamic objects and actual player movement still require gameplay checks.

The XPP grew by 656 bytes. The simulated compressed layout grew by 3,220 bytes and moved 1,721 subsequent entries. A fixed-size two-block replacement cannot implement this change. No complete archive was built or installed.

## Gameplay test still required

1. **Original.** Confirm the lamp, float and railing. Record three passes across the flat lane and the control using one save and camera angle.
2. **Modified.** Only after a separate archive build, independent re-extraction, integrity checks and approval, repeat the route in an isolated runtime. Look for three stable five-second stands and safe step-offs at the predicted height.
3. **Restored.** Verify original hashes and repeat the same route. The deck should be flat again and the control unchanged throughout.

A snag, grip animation or uncertain location is inconclusive. Any crash, broken scene or changed control stops the test.

## Research credit

Steammaker212 contributed [runtime observations](https://github.com/fabiandolecki/inFAMOUS-Map-Progress/pull/1) and the [collision tree generator](https://github.com/fabiandolecki/inFAMOUS-Collision-Tools/pull/1). The site survey, local executable checks, native serialization and relocation rehearsal were performed separately against the staged BCUS98119 data. See the [original collision research](EC_COLLISION.md) for the five-sector baseline.
