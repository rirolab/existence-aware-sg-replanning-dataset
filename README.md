<div align="center">

# Existence-Aware SG Replanning Dataset

### 환경 변화가 있는 실세계 주방 작업의 장면 그래프 갱신·재계획 평가 데이터셋

**RIRO Lab, KAIST**

[![Code](https://img.shields.io/badge/Code-existence--aware--sg--replanning--code-blue)](https://github.com/rirolab/existence-aware-sg-replanning-code)
![Recordings](https://img.shields.io/badge/Recordings-100-2ea44f)

</div>

로봇이 주방 작업을 하는 도중 사람이 물체를 놓고, 제거하고, 옮기고, 가리는 실세계 RGB-D 녹화입니다. 장면 그래프가 변화를 제대로 반영하는지(변화 감지)와, 그 그래프로 세운 계획이 실제 장면에서 성공하는지(재계획 성공)를 평가합니다. 녹화를 재생해 장면 그래프를 만들고 작업을 재계획하는 코드는 [existence-aware-sg-replanning-code](https://github.com/rirolab/existence-aware-sg-replanning-code)에 있습니다.

## 구성

- 작업 10개 × 변화 10개 = **녹화 100개** (ROS 2 bag, 합계 97분, 393 GB)
- 녹화마다 작업 초기 상태에서 `after_action`번째 행동까지 진행한 뒤, 환경 변화를 하나 줍니다.

| 범주 | 변화 | 시나리오 수 |
| --- | --- | --- |
| `object_addition` | 새 물체가 나타남 | 12 |
| `object_deletion` | 물체를 제거함 | 14 |
| `thin_object_deletion` | 얇은 물체(천, 코스터 카드, 도마)를 제거함 | 19 |
| `object_movement` | 물체를 다른 곳이나 container로 옮김 | 34 |
| `occlusion_persistence` | 물체가 가려지지만 그대로 있음(유지해야 함) | 21 |

- 센서: 로봇 base에 고정된 OAK-D RGB-D 카메라 1대(30 Hz RGB·depth, camera info, `/tf_static`). 행동과 변화의 시작·끝은 `/eval2/events`에 기록되어 있습니다.

| 작업 | 이름 | 작업 | 이름 |
| --- | --- | --- | --- |
| T01 | 과일 쟁반 및 컵 세팅 | T06 | 채소 냉장 보관 |
| T02 | 과일 도마 배치 및 컵 정리 | T07 | 과일 쟁반 및 식기 준비 |
| T03 | 컵받침별 컵 배치 | T08 | 식기 정리 및 채소 보관·배치 |
| T04 | 컵받침별 식기 배치 | T09 | 수프 재료 및 식기 준비 |
| T05 | 컵받침에 컵과 숟가락 배치 | T10 | 냄비 재료 및 컵 세팅 |

T06–T10은 냉장고를 엽니다. 영어 이름은 `tasks/task_names.json`에 있습니다.

## 파일

```text
recordings/index.json          녹화 100개 목록(시나리오, bag, 녹화 설정 경로; 이 폴더 기준 상대 경로)
recordings/<take>/events.json  행동·변화와 시작/끝 시각(ns)
recordings/<take>/gt.json      평가 시점마다의 정답 장면 그래프(노드, on/in 관계, 냉장고 문 상태)
recordings/<take>/timeline.json, bag_metadata.yaml   녹화 구간, bag 정보
recording_runs/<run>/          녹화 때 장면 그래프가 쓴 설정
tasks/                         시나리오별 작업 정의, 검출 어휘, PDDL 설정, LLM 작업 지시
scenarios.csv, bags.csv        시나리오 표, bag 크기·길이
bags/<take>/                   rosbag2 폴더(별도 다운로드, Git에 없음)
```

- take 이름은 `T<작업>_C<변화>_<월일>_<시분초>`(녹화 시각, KST)입니다.
- 평가 시점은 첫 행동 0.5초 전과, 행동이 끝날 때마다입니다. 같은 구간 안의 행동과 변화는 둘 다 끝난 뒤 한 번 평가합니다.
- T08_C10은 녹화 후 정의를 '냉장고 문 닫기'로 바꿨습니다(당근은 도마에 남음).

## bag 받기

bag 100개(393 GB)는 Hugging Face [rirolab/existence-aware-sg-replanning-dataset](https://huggingface.co/datasets/rirolab/existence-aware-sg-replanning-dataset)에 정답 파일과 함께 있습니다(`bags.csv`에서 크기 확인).

```bash
# 녹화 하나만
hf download rirolab/existence-aware-sg-replanning-dataset --repo-type dataset --local-dir existence-aware-sg-replanning-dataset --include "dataset/bags/T02_C10_1105_183137/*"
```

## 코드와 함께 쓰기

받은 bag 폴더를 코드 저장소의 재생 스크립트에 넘깁니다.

```bash
./scripts/play_rosbag_input.sh --profile workstation --input-config live_oak_rectified /path/to/bags/T02_C10_1105_183137
```

자세한 실행 순서는 코드 저장소 README를 따릅니다.

RIRO Lab, KAIST.
