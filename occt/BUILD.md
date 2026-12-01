# Rebel CAD's OpenCascade build

`rebel_occt.js` / `rebel_occt.wasm` are Open CASCADE Technology 8.0.1 compiled to WebAssembly, with JavaScript
bindings for the classes listed in `custom_build.yml`. The kernel loads them from here (src/cad/kernel/occ.ts, the
browser workers), as a separate file, unmodified after the build.

## What it is

- OCCT V8_0_1, commit `b8f597c677811d1f9f4d8a97f5ae2825c0353a42` (https://github.com/Open-Cascade-SAS/OCCT),
  LGPL-2.1 with the OCCT exception. Its source is at that commit; nothing in it is changed.
- Compiled and bound by opencascade.js (taucad's fork, https://github.com/taucad/opencascade.js, commit
  `ebd263f15337b440b391492af073662707e86482`), Emscripten 5.0.1, single-threaded, -O3, wasm exceptions, SIMD.
- The class list is replicad-opencascadejs 1.1.0's (https://github.com/sgenoud/replicad, packages/replicad-opencascadejs,
  commit `e4b05f67dc`), which the kernel used before, plus:
  BRepAlgoAPI_Defeaturing, BRepPrimAPI_MakeCone, BRepPrimAPI_MakeWedge, gp_Cone, gp_Torus, Geom_ToroidalSurface,
  BRepTools_WireExplorer, IntCurvesFace_ShapeIntersector, BRepFeat_SplitShape, BRepBuilderAPI_MakePolygon,
  BRep_Builder, BRepTools_History, BRepTools_ReShape, BRepClass3d_SolidClassifier, ShapeFix_Shape,
  ShapeAnalysis_FreeBounds, BRepLProp_SLProps, GeomLProp_SLProps, Law_Constant, TopExp,
  TopTools_IndexedDataMapOfShapeListOfShape, STEPCAFControl_Reader; and (1 Nov, second build) gp_Lin,
  BRepClass3d_SClassifier, BRepOffset_Status; and (20 Nov, third build) BRepBuilderAPI_GTransform (non-uniform scale
  and the ellipsoid, feedback F37; its gp_GTrsf and BRepBuilderAPI_ModifyShape were bound already).
- `wrappers/*.cpp` are replicad's helpers (mesh and edge extraction, hashing, B-rep I/O), unchanged, and Rebel CAD's
  own `wrappers/face-offset.cpp` (RebelFaceOffset: BRepOffset_MakeOffset with an offset per face, for move face on
  curved faces; the class itself has no compiled binding in the image, nor has DESTEP_Parameters).
- `custom_build.yml`'s `additionalBindCode` (1 Dec, fourth build) is Rebel CAD's own: C++ compiled with the bindings
  that gives 169 classes a destructor (below, "What `delete()` frees"). No class was added with it; `rebel_occt.d.ts`
  is byte for byte the third build's.

## Building it again

The image holds OCCT already compiled; the build binds the listed classes and links (about two minutes):

```
docker pull ghcr.io/taucad/opencascade.js@sha256:deb9be8470038652c060b47f2d2e7e2e46d899bb896ecabb007bf60307ee2d54
cd <a copy of this folder>
docker run --rm --network none -v "$(pwd):/src" -u "$(id -u):$(id -g)" \
  ghcr.io/taucad/opencascade.js@sha256:deb9be8470038652c060b47f2d2e7e2e46d899bb896ecabb007bf60307ee2d54 \
  link custom_build.yml
```

It writes `rebel_occt.js`, `.wasm`, `.d.ts`, a provenance file and a build manifest (the last two are not kept
here). Add a class to `custom_build.yml` (`- symbol:`) and build again to bind it; a class with
`DEFINE_STANDARD_ALLOC` in its own body also needs its header and a `REBEL_DESTROYS(<class>)` line in
`additionalBindCode`, or its `delete()` frees nothing (src/cad/kernel/occLifetime.test.ts names every such class).

The recipe is reproducible: linked unchanged on 1 Dec 2026, the third build's `custom_build.yml` gave the third
build's `rebel_occt.wasm` and `rebel_occt.js` byte for byte (2 min 7 s), so a difference in a new build is the change
made to the recipe.

After a build, bring `notice.json` up to date: the sha256 of the new `rebel_occt.wasm` and `rebel_occt.js`, and
whatever of the versions and commits changed. The app's open source notices (`licenses.txt`, written by
`npm run build:cad`: src/cad/server/notices.ts) are made from it, and the licence check (`npm run licences:cad`) and
the unit tests fail while the files are not the ones it is about.

## What `delete()` frees

Since the fourth build (1 Dec 2026) a wrapper's `delete()` runs its object's destructor and frees it, for every
bound class but the 21 that are not a wrapper's to destroy. In the three builds before it, and in
replicad-opencascadejs 1.1.0 before them, it destroyed and freed nothing for 190 of the 493 bound classes: every
`gp_*`, `TopoDS_*`, every `BRep*API` builder, `TopExp_Explorer`, `Bnd_Box`, `GProp_GProps`, the
`NCollection_Array1`s … (found 30 Nov 2026: the kernel never gave memory back, freed by hand or not).

- **Why it did not.** The image's binding generator (taucad/opencascade.js at `ebd263f1`,
  `src/ocjs_bindgen/codegen/embind/class_.py`, and donalffons/opencascade.js before it, `src/bindings.py`) gives a class
  an empty `emscripten::internal::raw_destructor<T>` when the class itself declares an `operator delete` of two
  arguments. That was meant for classes that have only a placement form (`DEFINE_NCOLLECTION_ALLOC`), for which
  embind's own `delete ptr` does not compile; but OCCT's `DEFINE_STANDARD_ALLOC` declares placement delete too, beside
  the ordinary `operator delete(void*)`, so nearly every class that is not reference-counted got the empty one. In
  the third build's wasm those 190 destructors are one function whose body is `end`.
- **Known upstream:** taucad/opencascade.js issue 40 (25 Sep 2026), fixed in its 3.1.0 (pull request 50, 12 Oct 2026):
  the specialization calls a function that deletes when `delete ptr` is well formed, and a wrapper made from a raw
  pointer OCCT returned no longer owns what it points at. That release is another image, with another build
  description than `custom_build.yml`.
- **What this build does about it.** The bindings' objects in the image are compiled already, with the empty
  destructors in them, so they are put right where embind keeps them: `additionalBindCode` in `custom_build.yml` is
  compiled with the bindings and linked first, and for each of 169 classes it hands embind's record of the class,
  when the class registers, a function that does `delete static_cast<T*>(object)` (`REBEL_DESTROYS`,
  `rebel_real_destructor`). The loaded module says what was done: `rebelDestructors` (the 169 names),
  `rebelDestructorsError` (unset; set if embind was not as expected, and then the class is left as it was: never a
  build that does not start).
- **The 21 left alone**, on purpose: `Standard_Failure` (an exception's object is the C++ runtime's),
  `Standard_Transient` and `CDM_Document`, the 17 `NCollection_HArray1_*` / `NCollection_HSequence_*` (counted
  objects: their handles destroy them, never a wrapper), and one `Extrema_GGExtPC_*` instantiation nothing here uses.
  A reference-counted class (`Geom_*`, the adaptors, `BRepMesh_IncrementalMesh`, a document) was never among the 190:
  it is constructed into a handle, and deleting its wrapper lets go of it, in every build.
- **Pointers OpenCascade lends.** With destructors that run, it matters which wrappers own their object: one a
  constructor made and one made of a value a function returned do, one made of a pointer a function returned to
  something OpenCascade keeps does not, and its `delete()` would destroy that under its owner. The block marks every
  wrapper record that comes through a pointer's type (`rebelPointer`; the module's `rebelPointerMarks` says the
  marks are there); a constructor's is marked too and is the kernel's own all the same. The mark changes nothing by
  itself: the kernel's lifetime checks read it (src/cad/kernel/occLifetime.ts, `CAD_OCC_DEBUG=1`), and what frees the
  kernel's temporaries (`CAD_OCC_RECLAIM=1`) never frees a marked one it did not construct.
- **What follows from it.** A new build moves where objects lie, and one that frees moves it with every piece of
  work: whatever the kernel orders by OpenCascade's own order of things can come out in another order (below,
  "Checked"). And a mistake in the kernel's own deletes (a wrapper deleted twice or used after its delete, a lent
  pointer deleted: the way two wrappers come to hold one object) now corrupts the heap where it did nothing before:
  `CAD_OCC_DEBUG=1` makes each of them an error with both places named; the kernel's tests and every saved project
  run clean under it.

## Licence

`notice.json` says what the notices print about this build. `LICENSE_LGPL_21.txt` and `OCCT_LGPL_EXCEPTION.txt` are
OCCT's own files at the commit above, unchanged; the notices carry them in full.

## Checked

- The same recipe with replicad's own list gave a `.d.ts` and `.js` identical to replicad-opencascadejs 1.1.0's, and
  all 42 saved projects regenerated the same with it (every feature's status, every part's solids, volume, face and
  edge names).
- The first build (1 Nov 2026): wasm sha256 `e4d8438f2fe542a40d7779833cdb68861f6130cdc3db2ddca2c96c2fc4b332de`,
  23 546 310 bytes (replicad's: 22 980 267).
- The second build (1 Nov 2026, afternoon): wasm sha256 `053df75ba55af2389a32bf8b93a407635362ea384b6e19a742d0d4c15b62eccf`,
  23 554 429 bytes.
- The third build (20 Nov 2026): wasm sha256 `9e186b81d39ae47d08d2d2e5b61d820bbd4ab9c0beb265ffd970d91ae9eb2518`,
  23 610 334 bytes; `rebel_occt.js` byte for byte the second build's. A first try showed that a new build moves
  whatever the kernel names by OCC's order of things: the two saved projects with a closed shell swapped their inner
  faces' names (`<shell>:inner<n>`, the offset's order, which follows where the wasm's memory puts things). Those are
  named from the offset's history now (the commit before this build's); with that, all 130 saved projects regenerated
  the same with this build as with the second (statuses, solids, volumes, face and edge names), before any kernel code
  used the new class.
- This build (1 Dec 2026, the fourth): wasm sha256 `72465fb686d826fe51fd0f14ae5eca0de46c8908ef29d824cd241e93dcf004a0`,
  23 614 419 bytes (4 085 more than the third build's); `rebel_occt.js` 60 613 bytes (504 more: the block's two
  functions, and every short name in it is another than before, so nothing may name one: a test did);
  `rebel_occt.d.ts` byte for byte the third build's. Linked at the first try (1 min 53 s). Checked against the third
  build with the same kernel code:
  - The module itself: 169 classes listed, no error, the pointer marks set; a shape's count 2 → 3 → 2 → 1 as a copy
    of it is made and deleted and its maker deleted; six million points, 20 000 boxes, 300 arrays and 1 500 cuts made
    and deleted with no growth of the heap (in Node, and the count in the built app's own kernel in Chromium).
  - All 211 saved projects regenerated the same (statuses, solids, volumes, face and edge names) but for one name
    set: a project's shell saved before stable names, whose twelve join faces `<shell>:x<k>` are numbered in
    OpenCascade's order, has its numbers on other faces of the twelve (and 33 of the part's 190 edge names with
    them). Of the 46 saved shells of that kind it is the only one with such a face, nothing saved refers to one of
    them, and no order that does not hang on the heap gives the numbers it had (its centres' order and its stable
    names' order were tried): `{op:"patch", id, set:{stableNames:true}}` is what ends it for that shell.
  - Under `CAD_OCC_DEBUG=1` (src/cad/kernel/occLifetime.ts): the kernel's, the features' and the server's tests (166
    files), the 211 projects and the shell matrix: no lifetime fault in the kernel's code, and no pointer
    OpenCascade lends is deleted by it (one function was seen to lend one, `OCJS.getStandard_FailureData`: read and
    left).
  - The shell matrix (scripts/cad/shell-matrix: 396 synthetic cases forward and reversed, and with the heap used and
    half given back before each case): every case of a shell made now comes out in the same class, made the same
    way, with the same faces, names and volume. Of shells made the way saved ones are (`--flags '{"sound":false}'`),
    whose result already hangs on the order of the cases in the third build (5 of 396 differ between forward and
    reversed there), three smooth-loft cases came out another of their ways.
  - The heap (src/cad/server/heapGrowth.test.ts, the synthetic robot, 40 calls of each kind, heap a call): a posed
    interference check 8805 → 644 KB, an edit 1288 → 322, a fillet 1181 → 322, a shell 966 → 215, a sketch's solve
    322 → 107, a part studio read 215 → 0, a posed cable check 6335 → 752; the kernel thread holds 164 MB after
    them, where it held 1162. With `CAD_OCC_RECLAIM=1`: 107 KB a posed check, nothing else, 46 MB held.
  - Time: in that harness's long-lived kernel thread no kind of call takes longer (an edit 166 → 141 ms, a posed
    check 584 → 496). A cold regeneration in a process of its own takes 4 to 7 % longer than on the third build (the
    perf gate's part studios of three projects, each build in turn, five rounds: 21.2 s → 22.6 s summed over each
    one's quickest; 12 % on the one that gives most back, 866 MB of heap → 187): the destructors' own work, which
    the third build never did. `CAD_OCC_RECLAIM=1` adds about 1 % to it. The gate's heap numbers fall by 20 to 80 %.

