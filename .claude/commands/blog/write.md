---
description: 확정된 개요를 바탕으로 최종 블로그 글 작성
argument-hint: <project-id>
---

# 최종 글 작성

확정된 개요와 리서치 자료를 바탕으로 블로그 글 본문을 작성합니다.

## 프로젝트: $1

## 수행 작업

1. `03-outline/outline-final.md` 개요 확인
2. `02-research/research-notes.md` 조사 자료 참조
3. `01-insights/selected-insights.md` 원본 인사이트 확인
4. `article-writer` 에이전트를 사용하여 글 작성
5. 초안을 `04-article/draft.md`에 저장
6. 사용자에게 초안 제시
7. 피드백 반영 후 `04-article/final.md`에 최종본 저장

## 글쓰기 원칙

- **독자 중심**: 전문 용어 설명, 공감 포인트 활용
- **구체성**: 사례/데이터/예시 적극 활용
- **가독성**: 짧은 문단, 명확한 구조
- **신뢰성**: 출처 명시, 과장 지양

## 사용 예시

```bash
/blog/write my-ai-article
```

## 출력 파일

```
.blog-content/projects/my-ai-article/
└── 04-article/
    ├── draft.md   # 초안
    └── final.md   # 최종본
```

## 완료

"블로그 글이 완성되었습니다! `04-article/final.md`를 확인해주세요."

## 워크플로우 완료 후

- 글을 블로그 플랫폼에 게시
- `project.yaml`의 status를 "completed"로 업데이트
- 필요시 글 수정 요청
