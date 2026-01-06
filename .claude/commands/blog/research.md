---
description: 선정된 주제에 대한 웹 검색 기반 추가 조사
argument-hint: <project-id>
---

# 주제 리서치

선정된 인사이트에 대해 웹 검색으로 추가 조사를 수행합니다.

## 프로젝트: $1

## 수행 작업

1. `01-insights/selected-insights.md`에서 선정된 인사이트 확인
2. `topic-researcher` 에이전트를 사용하여 각 주제 조사
3. 최신 트렌드, 전문가 견해, 통계 데이터 수집
4. 결과를 `02-research/research-notes.md`에 저장

## 조사 항목

각 주제에 대해 다음을 조사:

- **최신 트렌드 및 동향**
- **전문가/업계 의견**
- **관련 통계 및 데이터**
- **구체적 사례**
- **반대 의견이나 한계점**

## 사용 예시

```bash
/blog/research my-ai-article
```

## 출력 파일

```
.blog-content/projects/my-ai-article/
└── 02-research/
    └── research-notes.md  # 새로 생성
```

## 다음 단계

리서치 완료 후 `/blog/outline {project-id}` 명령어로 글 개요를 작성하세요.
