# 런타임 LLM 응답 JSON 스키마

런타임 생성형 AI가 반환하는 응답은 이 스키마로 강제한다 (`docs/development-plan.md` 3.3). 스키마 검증 실패 시 폴백 콘텐츠로 대체한다.

## 입력 (게임 → LLM)

- 선택된 주제 DB 항목 (학습목표·키포인트·루브릭 축)
- 선택된 팀원·선생님의 성격·장점·단점
- 본인 역할 (팀장 / 팀원)
- 현재까지의 누적 선택·진행 단계

## 출력 (LLM → 게임) — JSON

```json
{
  "situationText": "상황 설명 텍스트 (연령 적합 어휘, 캐릭터 성향 반영)",
  "speaker": "민수",
  "emotion": "eager",
  "choices": [
    {
      "id": "c1",
      "text": "선택지 문구",
      "rubricTags": { "creativity": 2, "collaboration": 1, "leadership": 0, "scientificThinking": 1 }
    }
  ],
  "isFinalRound": false
}
```

## 필드 규칙

- `situationText` — 이미지가 아닌 **텍스트**만 생성. 캐릭터 성향·역할을 실제로 반영한다.
- `speaker` / `emotion` — 사전 제작된 캐릭터·표정·애니메이션 라이브러리의 키와 일치해야 한다 (텍스트→비주얼 구동).
- `choices[].rubricTags` — 각 선택지의 보이지 않는 루브릭 점수. 키는 주제 루브릭의 `axes.key`와 일치한다. **채점은 이 태그의 결정론적 합산으로만 이뤄진다.**
- `isFinalRound` — 진행방식 단계 수에 도달하면 true. 이후 누적 벡터로 결과를 산출한다.

## 검증·안전

- 스키마 위반(필드 누락·타입 불일치·미정의 축 키) 시 즉시 폴백.
- 출력에 콘텐츠 모더레이션을 적용한 후 게임에 반영한다 (`safety-reviewer` 기준).
