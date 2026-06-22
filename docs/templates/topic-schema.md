# 주제 DB 스키마

각 학습 주제가 사전에 보유해야 하는 데이터 구조다 (`docs/development-plan.md` 5절 기준). 런타임 생성형 AI는 이 데이터를 입력으로 받아 상황·선택지를 생성하고, 채점은 여기 정의된 루브릭으로 수행한다.

## 필수 필드

| 필드 | 설명 |
|---|---|
| `id` | 주제 고유 식별자 |
| `title` | 주제명 |
| `gradeBand` | 대상 학년대 (예: 초4-6, 중1-2) |
| `difficulty` | 난이도 단계 (1단계부터 시작) |
| `learningObjectives` | 학습목표 (과학 지식 + 비인지 역량: 창의·협동·리더십) |
| `roles` | 선택 가능 역할 정의 (팀장 / 팀원) 및 역할별 질문·가중치 차이 |
| `flow` | 진행방식 — 질문·선택 라운드 수와 각 라운드의 의도 |
| `keyPoints` | 키포인트 (반드시 다뤄야 할 핵심 개념·갈등 상황) |
| `finalDeliverable` | 최종결과물 (수료증·연구 결과물과 연계) |
| `rubric` | 채점표 — 평가 축, 축별 만점, 별점 임계값, 탐구·협력 스타일 매핑 |

## 루브릭(`rubric`) 하위 구조

```yaml
rubric:
  axes:                      # 평가 축 (주제별 가감)
    - { key: creativity,        name: 창의,        max: 10 }
    - { key: collaboration,     name: 협동,        max: 10 }
    - { key: leadership,        name: 리더십,      max: 10 }
    - { key: scientificThinking, name: 과학적 사고, max: 10 }
  starThresholds:            # 마스터리 별점 (총합 또는 축 조합 기준)
    - { stars: 1, min: 0 }
    - { stars: 2, min: 18 }
    - { stars: 3, min: 28 }
  roleWeights:               # 역할별 축 가중치
    leader: { collaboration: 1.2, leadership: 1.3 }
    member: { creativity: 1.2, scientificThinking: 1.1 }
  leadershipTypes:           # 축 조합 → 탐구·협력 스타일 (친근한 유형명). 스키마 키명은 추후 정리
    - { key: visionary, name: 비전형 리더, when: "creativity 상위 & leadership 상위" }
```

## 설계 원칙

- 선택지는 정답/오답이 아니라 **다축 스타일**을 반영한다.
- 루브릭은 특정 축이 항상 유리/불리하지 않도록 균형 있게 설계한다.
- 미확정 항목(진행방식 단계 수, 노출 속성 수 등)은 `development-plan.md` 10절 확정 후 갱신한다.
