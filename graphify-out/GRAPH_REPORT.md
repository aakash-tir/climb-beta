# Graph Report - climb  (2026-12-03)

## Corpus Check
- 107 files · ~53,337 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 972 nodes · 1898 edges · 60 communities (48 shown, 12 thin omitted)
- Extraction: 76% EXTRACTED · 24% INFERRED · 0% AMBIGUOUS · INFERRED: 463 edges (avg confidence: 0.76)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `28355efd`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- parse_colour_config
- generate_diagram.py
- Design System
- climb-beta
- climb-beta — Plan
- Detection
- climb-beta — project context
- Stack, training hardware and demo hosting (researched 2026-11-08)
- climb-beta
- Datasets and labelling tools (researched 2026-11-08)
- Prior art and approach (researched 2026-11-08)
- pull_request_template.md
- Issue → PR → CI workflow (required for all development)
- Backlog (unscheduled)
- Colour step: why rules first, and how they handle chalk (2026-11-08)
- protect-main.sh
- CLAUDE.md
- progress.md
- __init__.py
- climb-beta
- chalk
- 2026-11-08.md
- masks.py
- test_masks.py
- __init__.py
- roboflow.py
- Detection
- load_script
- __init__.py
- convert_export
- sam_masks.py
- convert_ls_export
- README.md
- detect.py
- Runbook: labelling Basecamp photos
- test_train_detector.py
- __init__.py
- schema.py
- _dataset
- preprocess
- run
- test_labelling_compose.py
- __init__.py
- Detection
- colour_detections
- ClassStats
- group.py
- main
- group_routes
- RouteConfig
- Runbook: deploy the demo to Hugging Face Spaces
- build_space.py
- 2026-11-10
- evaluate
- test_colour_tape.py
- resolve_weights
- imageio.py
- test_detection_metrics.py
- 2026-12-03

## God Nodes (most connected - your core abstractions)
1. `Detection` - 47 edges
2. `group_routes()` - 38 edges
3. `2026-11-08` - 34 edges
4. `wall()` - 29 edges
5. `ColourConfig` - 27 edges
6. `evaluate()` - 25 edges
7. `load_script()` - 25 edges
8. `classify_hold()` - 24 edges
9. `draw_hold()` - 24 edges
10. `ladder()` - 22 edges

## Surprising Connections (you probably didn't know these)
- `main()` --calls--> `colour_detections()`  [INFERRED]
  colour/classify_rules.py → src/climb_beta/colour/batch.py
- `main()` --calls--> `load_classes()`  [INFERRED]
  colour/classify_rules.py → src/climb_beta/config.py
- `main()` --calls--> `load_colour_config()`  [INFERRED]
  colour/classify_rules.py → src/climb_beta/config.py
- `main()` --calls--> `CropClassifier`  [INFERRED]
  colour/eval_colour.py → src/climb_beta/colour/classifier.py
- `main()` --calls--> `classify_hold()`  [INFERRED]
  colour/eval_colour.py → src/climb_beta/colour/rules.py

## Import Cycles
- None detected.

## Communities (60 total, 12 thin omitted)

### Community 0 - "parse_colour_config"
Cohesion: 0.07
Nodes (41): Label each hold's colour in a photo with the rule-based colour step.  Usage:, main(), Cut a white-balanced, background-masked crop of every labelled hold.  Usage:, main(), Convert a Roboflow `coco-segmentation` export to a YOLO-seg dataset.  Usage:, main(), Check every Phase 1 exit criterion on the held-out test walls. Exit 0 only if al, main() (+33 more)

### Community 1 - "generate_diagram.py"
Cohesion: 0.18
Nodes (14): assign_columns(), endpoint(), esc(), group_chain(), layout(), main(), Node, (cx, cy, left, right, top, bottom, column) for a node OR group id. (+6 more)

### Community 2 - "Design System"
Cohesion: 0.12
Nodes (15): Architecture Diagram Skill, Auto-layout scaffold (local extension v1.2), Color Palette, Component Box Pattern, Design System, Export Toolbar (built-in), Info Card Pattern, Layout Structure (+7 more)

### Community 3 - "climb-beta"
Cohesion: 0.17
Nodes (11): Backlog (required), Before every PR merge (required), Change log (required), CI (required), climb-beta, Conventions, Don't commit secrets, Git workflow (required) (+3 more)

### Community 4 - "climb-beta — Plan"
Cohesion: 0.17
Nodes (11): Architecture, climb-beta — Plan, External dependencies, Milestones, Open questions, Phase 1 exit criteria (gate for Phase 2), Scope, Tech stack (+3 more)

### Community 5 - "Detection"
Cohesion: 0.13
Nodes (27): RleDecoder, convert_ls_export(), ExportReport, _latest_annotation(), photo_key(), Any, Mask, Path (+19 more)

### Community 6 - "climb-beta — project context"
Cohesion: 0.29
Nodes (6): Auth / secrets, climb-beta — project context, Data model, Goal, Known gaps, Pipeline

### Community 7 - "Stack, training hardware and demo hosting (researched 2026-11-08)"
Cohesion: 0.29
Nodes (6): Demo hosting: Hugging Face Spaces (Gradio, CPU Basic), Detector: Ultralytics YOLO11-seg, Package manager: uv, Python 3.11, Sources, Stack, training hardware and demo hosting (researched 2026-11-08), Training hardware

### Community 8 - "climb-beta"
Cohesion: 0.25
Nodes (7): climb-beta, Data and licences, Layout, Phase 1 exit criteria, Quick start, The two-step design, Workflow: photo to exit criteria

### Community 9 - "Datasets and labelling tools (researched 2026-11-08)"
Cohesion: 0.33
Nodes (5): Datasets and labelling tools (researched 2026-11-08), Labelling: Label Studio + SAM 2 ML backend, Our data: Basecamp Climbing photos, Public data: Roboflow "Climbing Holds and Volumes", Sources

### Community 10 - "Prior art and approach (researched 2026-11-08)"
Cohesion: 0.33
Nodes (5): Lessons we're taking, Prior art and approach (researched 2026-11-08), Question, Sources, What exists

### Community 11 - "pull_request_template.md"
Cohesion: 0.33
Nodes (5): Before merge, Follow-up issues filed, How it was tested, What changed, Why

### Community 12 - "Issue → PR → CI workflow (required for all development)"
Cohesion: 0.40
Nodes (4): Invariants, Issue → PR → CI workflow (required for all development), The loop, Writing issues

### Community 13 - "Backlog (unscheduled)"
Cohesion: 0.40
Nodes (4): Backlog (unscheduled), Data, Phase 2 and beyond, Reach

### Community 14 - "Colour step: why rules first, and how they handle chalk (2026-11-08)"
Cohesion: 0.40
Nodes (4): Colour step: why rules first, and how they handle chalk (2026-11-08), Decisions, Rejected, The hard part

### Community 17 - "progress.md"
Cohesion: 0.40
Nodes (4): 2026-11-08: Phase 1 code-complete; waiting on data, Blocked on the owner, Progress, Then, in order

### Community 21 - "chalk"
Cohesion: 0.05
Nodes (77): bool_, Image, slice, classify_hold(), classify_pixels(), ColourResult, _first_in_family(), hold_pixels() (+69 more)

### Community 22 - "2026-11-08.md"
Cohesion: 0.06
Nodes (34): 2026-11-08, Add Basecamp photo layout and split-by-wall (#13), Add chalk-aware per-pixel colour family voting (#4), Add COCO-segmentation to YOLO-seg converter (#9), Add colour/classify_rules.py CLI (#7), Add colour eval with per-colour confusion matrix (#22), Add detection metrics: mask matching, hold recall, mask mAP50 (#26), Add detector inference wrapper returning Detection masks (#19) (+26 more)

### Community 23 - "masks.py"
Cohesion: 0.09
Nodes (34): _bbox(), denormalise(), dilate(), distance_to(), edge_ring(), erode(), iou_matrix(), _kernel() (+26 more)

### Community 24 - "test_masks.py"
Cohesion: 0.21
Nodes (6): disk(), ndarray, test_dilate_grows_and_zero_is_copy(), test_edge_ring_is_inside_and_thin(), test_iou_matrix_matches_pairwise_and_skips_far_pairs(), test_polygon_roundtrip()

### Community 26 - "roboflow.py"
Cohesion: 0.13
Nodes (22): CaptureFixture, _load_dotenv(), main(), Download the pinned Roboflow Universe dataset (CC BY 4.0) as coco-segmentation., api_key(), download(), load_source(), parse_source() (+14 more)

### Community 27 - "Detection"
Cohesion: 0.13
Nodes (31): cmd_assign(), cmd_build(), main(), Assign Basecamp walls to train/val/test and build the YOLO-seg dataset.  Usage:, Namespace, assign_walls(), build_dataset(), BuildReport (+23 more)

### Community 28 - "load_script"
Cohesion: 0.14
Nodes (25): load_train_config(), merge_datasets(), parse_train_config(), Any, Path, ValueError, Detector training config: load/validate, and merge several YOLO-seg datasets.  T, Write one Ultralytics data yaml that trains on every dataset's train split. (+17 more)

### Community 30 - "convert_export"
Cohesion: 0.05
Nodes (65): BoxesXYXY, main(), Counter, best_polygon(), BoxOnly, ConversionReport, convert_export(), convert_split() (+57 more)

### Community 31 - "sam_masks.py"
Cohesion: 0.14
Nodes (22): main(), Push/pull data/basecamp/{raw,labels,exports} to/from a PRIVATE Hugging Face data, _api(), ensure_private(), HFSyncError, pull(), push(), Any (+14 more)

### Community 32 - "convert_ls_export"
Cohesion: 0.19
Nodes (8): DetectionAccumulator, DetectionReport, ImageMatch, match_masks(), Detection metrics on masks: greedy IoU matching, recall, VOC all-point AP50.  Ex, Feed (predictions, ground truth) image by image; read the report at the end., Matching for one image and one class., Greedy matching: highest-scoring prediction first, to its best unmatched GT.

### Community 34 - "detect.py"
Cohesion: 0.18
Nodes (9): Detector, ArrayLike, ImageBGR, Build Detections from per-instance pixel polygons (original image coords)., Ultralytics YOLO11-seg wrapper (needs the `ml` extra)., results_to_detections(), test_detector_smoke(), test_results_to_detections_empty() (+1 more)

### Community 35 - "Runbook: labelling Basecamp photos"
Cohesion: 0.20
Nodes (9): 0. Prerequisites, 1. Put photos in place, 2. Start, 3. Create the project, 4. Label (per photo), 5. Export → training data, Runbook: labelling Basecamp photos, Stop / reset (+1 more)

### Community 36 - "test_train_detector.py"
Cohesion: 0.16
Nodes (11): FakeClassifier, ImageBGR, Test doubles for the detector and the crop classifier., A 600x800 wall: a 5-hold red route with start tape, a 4-hold blue route, warm li, wall_scene(), test_handle_edge_cases(), Path, test_classifier_method_overrides_rules() (+3 more)

### Community 39 - "_dataset"
Cohesion: 0.08
Nodes (41): _as_json(), main(), Any, Print a per-colour confusion matrix for the rules and (optionally) the classifie, main(), Find the route of a chosen colour in a wall photo (detector + colour + route)., CropRecord, extract_crop() (+33 more)

### Community 40 - "preprocess"
Cohesion: 0.11
Nodes (21): augment(), load_split(), main(), Any, Path, Train the hold-colour crop classifier (timm MobileNetV3-Large or ResNet18).  Usa, Flips, 90-degree rotations and mild brightness. No hue/saturation changes., build_model() (+13 more)

### Community 41 - "run"
Cohesion: 0.17
Nodes (9): build_ui(), Any, climb-beta demo: upload a wall photo, pick a colour, see that route highlighted., default_detector_factory(), Logic behind the Gradio demo: photo + colour -> highlighted route + summary.  Ke, Run the YOLO11-seg detector and return full-resolution `Detection` masks.  Ultra, Photo -> detections -> hold colours -> routes, in one call.  detector (colour-bl, MonkeyPatch (+1 more)

### Community 44 - "Detection"
Cohesion: 0.18
Nodes (8): Detection, Core data types shared by detector, colour, route, eval and app., One detector instance: a mask and a class (hold, volume or tape)., (x, y) centroid of the mask in pixels., (x0, y0, x1, y1), inclusive-exclusive., test_detection_geometry(), test_empty_detection_is_safe(), test_imageio_roundtrip_and_missing()

### Community 45 - "colour_detections"
Cohesion: 0.32
Nodes (7): colour_detections(), ImageBGR, ndarray, Colour holds and tape in a photo: wall-referenced white balance, then the rules., Pixels outside every detection: the wall, used as the white-balance reference., Set `.colour`/`.colour_conf` on every detection of a coloured class (in place)., wall_mask()

### Community 46 - "ClassStats"
Cohesion: 0.29
Nodes (4): average_precision(), ClassStats, VOC all-point interpolated AP (area under the monotone precision-recall curve)., test_ap_hand_computed()

### Community 47 - "group.py"
Cohesion: 0.20
Nodes (10): RGB, _downscale(), draw_route(), hex_to_bgr(), ImageBGR, Draw a chosen route on the photo: everything else dimmed, route holds outlined,, Return a copy with the route highlighted. With no route, the whole photo is dimm, test_hex_to_bgr() (+2 more)

### Community 48 - "main"
Cohesion: 0.24
Nodes (8): DemoService, Grade picker options: "any", then the grade circuits easiest first., _no_weights(), Path, test_build_space_folder(), test_handle_highlights_route_and_summarises(), test_handle_without_weights_explains(), test_ui_builds()

### Community 49 - "group_routes"
Cohesion: 0.09
Nodes (32): ModuleType, load_routes_gt(), Load and validate routes.yaml.      Entries: {image: <file name in the test spli, FakeDetector, Mask, Returns fixed masks, as a perfect colour-blind detector would., load_script(), Load a top-level CLI script (e.g. colour/classify_rules.py) as a module for test (+24 more)

### Community 50 - "RouteConfig"
Cohesion: 0.07
Nodes (64): _attach_shared_starts(), _bbox(), _box_gap(), _centre(), _gap(), group_routes(), load_route_config(), _nearby_shared() (+56 more)

### Community 51 - "Runbook: deploy the demo to Hugging Face Spaces"
Cohesion: 0.33
Nodes (5): 1. Publish the detector weights, 2. Build the Space folder, 3. Create and push the Space, Check, Runbook: deploy the demo to Hugging Face Spaces

### Community 52 - "build_space.py"
Cohesion: 0.50
Nodes (4): build(), main(), Path, Assemble a self-contained Hugging Face Space folder (Gradio, CPU Basic).  Usage:

### Community 53 - "2026-11-10"
Cohesion: 0.22
Nodes (8): 2026-11-10, Colour tape diamonds as the route grade (#79), Group routes by hold colour plus diamond grade (#81), Label and export tape diamond colour (#90), Let grey and black holds join any route (#82), Mark start and finish holds from diamond tape (#80), Registered the first four Basecamp walls (#78), Score only complete routes keyed by hold colour and grade (#83)

### Community 54 - "evaluate"
Cohesion: 0.18
Nodes (12): check_no_wall_leakage(), evaluate(), ExitReport, LeakageError, Any, ColourMethod, Mask, Path (+4 more)

### Community 55 - "test_colour_tape.py"
Cohesion: 0.38
Nodes (6): _diamond(), Mask, ndarray, Tape diamonds get a colour too: at Basecamp it's the route's grade circuit., test_diamond_gets_its_circuit_colour(), test_volumes_stay_uncoloured()

### Community 56 - "resolve_weights"
Cohesion: 0.40
Nodes (5): Path, A local path, or `hf://<user>/<repo>/<file>` downloaded from the HF Hub., resolve_weights(), Path, test_resolve_weights()

### Community 57 - "imageio.py"
Cohesion: 0.18
Nodes (12): DetectorLike, Protocol, ClassifierLike, PipelineResult, Any, ColourMethod, ImageBGR, Protocol (+4 more)

### Community 58 - "test_detection_metrics.py"
Cohesion: 0.70
Nodes (4): box(), test_accumulator_recall_map_and_class_separation(), test_greedy_matching_highest_score_wins(), test_iou_threshold()

## Knowledge Gaps
- **129 isolated node(s):** `climb-beta`, `Tech stack`, `Conventions`, `Git workflow (required)`, `Issues, PRs and CI (required)` (+124 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **12 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Detection` connect `Detection` to `convert_ls_export`, `detect.py`, `test_train_detector.py`, `colour_detections`, `ClassStats`, `group.py`, `group_routes`, `RouteConfig`, `test_colour_tape.py`, `imageio.py`, `test_detection_metrics.py`, `convert_export`?**
  _High betweenness centrality (0.081) - this node is a cross-community bridge._
- **Why does `evaluate()` connect `evaluate` to `parse_colour_config`, `convert_ls_export`, `_dataset`, `group_routes`, `chalk`, `masks.py`, `imageio.py`, `convert_export`?**
  _High betweenness centrality (0.042) - this node is a cross-community bridge._
- **Why does `ColourConfig` connect `chalk` to `parse_colour_config`, `Detection`, `colour_detections`, `main`, `evaluate`, `imageio.py`?**
  _High betweenness centrality (0.036) - this node is a cross-community bridge._
- **Are the 19 inferred relationships involving `Detection` (e.g. with `YoloInstance` and `Detector`) actually correct?**
  _`Detection` has 19 INFERRED edges - model-reasoned connections that need verification._
- **Are the 22 inferred relationships involving `group_routes()` (e.g. with `run()` and `test_complete_route_has_start_and_finish()`) actually correct?**
  _`group_routes()` has 22 INFERRED edges - model-reasoned connections that need verification._
- **Are the 26 inferred relationships involving `wall()` (e.g. with `wall_scene()` and `_scene()`) actually correct?**
  _`wall()` has 26 INFERRED edges - model-reasoned connections that need verification._
- **Are the 8 inferred relationships involving `ColourConfig` (e.g. with `ColourResult` and `HoldPixels`) actually correct?**
  _`ColourConfig` has 8 INFERRED edges - model-reasoned connections that need verification._