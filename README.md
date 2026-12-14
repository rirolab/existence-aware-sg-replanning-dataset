# SG-LLM Replanning Dataset

**환경 변화 반영 컨셉그래프 생성 정확도 검증용 데이터셋** (CoTaP 공개 DB, 정량 평가 100 시나리오)

Real-world RGB-D recordings of kitchen tasks in which the environment changes while the task is
under way. The dataset measures whether a scene graph follows the change (change detection)
and whether task replanning from that scene graph succeeds (replanning success).
Code that replays and scores it: [rirolab/sg-llm-replanning](https://github.com/rirolab/sg-llm-replanning).

## Contents

- 10 tasks × 10 change scenarios = **100 recordings** (ROS 2 bags, 97 minutes, 393 GB).
- Each recording starts from the task's initial state, runs the task actions up to
  `after_action`, then makes one environment change:

  | Category | Change | Scenarios |
  | --- | --- | --- |
  | `object_addition` | a new object appears | 12 |
  | `object_deletion` | an object is taken away | 14 |
  | `thin_object_deletion` | a thin object (cloth, coaster card, cutting board) is taken away | 19 |
  | `object_movement` | an object is moved to another place or container | 34 |
  | `occlusion_persistence` | an object is hidden but stays (must be kept) | 21 |

- Sensor: one OAK-D RGB-D camera with a fixed transform to the robot base (`/tf_static`), 30 Hz
  RGB (raw and rectified, JPEG), depth and camera info. Task actions and changes are marked on
  `/eval2/events`.

| Task | 한국어 | English |
| --- | --- | --- |
| T01 | 과일 쟁반 및 컵 세팅 | arrangeFruitTrayAndCup |
| T02 | 과일 도마 배치 및 컵 정리 | arrangeFruitsAndStoreCup |
| T03 | 컵받침별 컵 배치 | placeCupsOnCoasters |
| T04 | 컵받침별 식기 배치 | placeUtensilsOnCoasters |
| T05 | 컵받침에 컵과 숟가락 배치 | placeCupsAndSpoonOnCoasters |
| T06 | 채소 냉장 보관 | storeVegetablesInFridge |
| T07 | 과일 쟁반 및 식기 준비 | prepareFruitTrayAndTableware |
| T08 | 식기 정리 및 채소 보관·배치 | organizeTablewareAndPlaceVegetables |
| T09 | 수프 재료 및 식기 준비 | prepareSoupAndTableware |
| T10 | 냄비 재료 및 컵 세팅 | preparePotIngredientsAndCup |

T06–T10 use a refrigerator (open, store or take out, close).

## Layout

```text
recordings/index.json                 100 recordings: scenario, bag, recording run (paths relative to this folder)
recordings/<take>/events.json         task actions and the change, with start/end time stamps (ns)
recordings/<take>/gt.json             ground-truth scene graph at every evaluation point
recordings/<take>/timeline.json       recording bounds used to place the evaluation points
recordings/<take>/bag_metadata.yaml   rosbag2 metadata (topics, message counts, duration)
recording_runs/<run>/                 configuration the scene graph ran with during recording
tasks/scenarios/T##_C##.json          task definition per scenario (objects, containers, initial graph, steps)
tasks/kitchen_replanning_scenarios.json  source definition of the 10 tasks and 100 changes
tasks/scenes/, tasks/planning/        detector vocabulary and planning domain settings per task
tasks/llm_task_instructions.yaml      natural-language task instructions given to the LLM replanner
tasks/label_aliases.json              renamed labels (older recordings use the earlier names)
scenarios.csv                         one row per scenario (category, change, expected graph change, GT plan)
bags.csv                              bag size, duration and message count per recording
bags/<take>/                          rosbag2 (sqlite3) folders, downloaded separately (not in Git)
```

A take name is `T<task>_C<change>_<MMDD>_<HHMMSS>` (recording time, KST).
Scenario T08_C10 was redefined after recording: the change is "close the refrigerator door"
(the carrot stayed on the board).

## Ground truth and evaluation points

`gt.json` holds one snapshot per evaluation point: object and container nodes, `on` / `in`
relations, and container states (refrigerator open/closed). Evaluation points are 0.5 s before
the first action and at the end of every action window (an action and a change made in the same
window are evaluated once, after both).

- **Change detection:** the method's scene graph at the final evaluation point equals `gt.json`.
- **Replanning success:** at every evaluation point, the plan made from the method's scene graph
  is executable in the ground-truth state and reaches the task goals.

## Rosbags

The 100 bag folders (393 GB) are distributed separately; download links will be added here.
Place them as `bags/<take>/` next to `recordings/`. `bags.csv` lists the expected sizes.

## Use with the code

```bash
ln -s /path/to/sg-llm-replanning-dataset/recordings /path/to/sg-llm-replanning/outputs/evaluation2/recordings
```

Then follow "Reproducing the evaluation" in the code repository.

Recorded by RIRO Lab, KAIST.
