# LG Aimers 8기 · EXAONE 경량화 · 설계와 검증

## 데이터 구조

캘리브레이션 표본 → 양자화 설정 → 패키지 버전 → 제출 기록. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["캘리브레이션 표본"] --> N1["양자화 설정"] --> N2["패키지 버전"] --> N3["제출 기록"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["캘리브레이션 표본"] --> N1["양자화"] --> N2["제출 패키지"] --> N3["서버 평가"]
```

최고 평가 제출은 표본 512개로 FP8 설정을 빌드했습니다. 실행 기록은 v37과 연결하고, AWQ와 확장 문맥을 다룬 v58은 다른 실험으로 읽습니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 제출용 빌드 | [01_workspace/final.py](https://github.com/jinsan02/LG_Aimers_2026/blob/419b167ec95bdcd7272a97182740c74252ec62bc/01_workspace/final.py) |
| 벤치마크 | [01_workspace/benchmark.py](https://github.com/jinsan02/LG_Aimers_2026/blob/419b167ec95bdcd7272a97182740c74252ec62bc/01_workspace/benchmark.py) |
| 후속 AWQ 실험 | [01_workspace/train_v50.py](https://github.com/jinsan02/LG_Aimers_2026/blob/419b167ec95bdcd7272a97182740c74252ec62bc/01_workspace/train_v50.py) |

## 검증 결과와 범위

팀 최종 115위/628팀. v37 FP8 제출은 Public 0.6153749319, 평가 시간 9분 45초였습니다. v58은 내부 후속 버전입니다.

[기존 상세 문서](https://github.com/jinsan02/LG_Aimers_2026/blob/419b167ec95bdcd7272a97182740c74252ec62bc/readme.md)

## 결과를 다시 확인하는 방법

재현할 때 v37의 캘리브레이션 512개·길이 1024와 v58의 AWQ 설정을 섞지 않습니다. 모델 가중치와 당시 base config는 공개 코드만으로 복원할 수 있는지 별도 확인합니다.
