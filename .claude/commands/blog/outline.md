---
description: 리서치 결과를 바탕으로 글 개요 작성
argument-hint: <project-id>
---

# 글 개요 작성

리서치 결과와 선정된 인사이트를 바탕으로 블로그 글의 개요를 작성합니다.

## 프로젝트: $1

## 수행 작업

1. `01-insights/selected-insights.md` 읽기
2. `02-research/research-notes.md` 읽기
3. 글의 구조, 각 섹션의 내용, 예상 분량 기획
4. 개요를 `03-outline/outline-v1.md`에 저장

## 개요 구성 요소

### 도입부
- Hook: 독자를 끌어들일 시작점
- 배경: 주제의 중요성
- 약속: 글에서 얻을 수 있는 것

### 본론
- 섹션별 주요 내용
- 각 섹션 예상 분량
- 사용할 사례/데이터

### 결론
- 핵심 요약
- Call to Action

### 메타 정보
- 예상 총 분량
- 글 유형 (분석글/가이드/사례연구 등)
- 참고 자료 목록

## 사용 예시

```bash
/blog/outline my-ai-article
```

## 출력 파일

```
.blog-content/projects/my-ai-article/
└── 03-outline/
    └── outline-v1.md  # 새로 생성
```

## 다음 단계

개요 작성 후 `/blog/review-outline {project-id}` 명령어로 피드백을 반영하세요.
