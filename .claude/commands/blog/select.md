---
description: 추출된 인사이트 중 글로 작성할 항목 선정 (대화형)
argument-hint: <project-id>
---

# 인사이트 선정 (대화형)

추출된 인사이트 목록을 검토하고 블로그 글로 발전시킬 항목을 선정합니다.

## 프로젝트: $1

## 수행 작업

1. `01-insights/raw-insights.md`에서 추출된 인사이트 목록 읽기
2. 각 인사이트를 번호와 함께 사용자에게 제시
3. 사용자의 선택을 받음 (번호로 선택, 복수 선택 가능)
4. 선택된 인사이트에 대해 글 방향성 질문
5. `01-insights/selected-insights.md`에 저장

## 대화 흐름

### 1단계: 목록 제시

"다음은 추출된 인사이트 목록입니다. 글로 작성하고 싶은 항목의 번호를 선택해주세요. (여러 개 선택 가능, 쉼표로 구분)"

### 2단계: 선택 확인

선택된 각 인사이트에 대해:
"[인사이트 제목]에 대해 글의 방향성이나 강조하고 싶은 내용이 있으신가요?"

### 3단계: 저장 완료

"`selected-insights.md`에 저장되었습니다. 다음 단계로 `/blog/research $1`을 실행하세요."

## 사용 예시

```bash
/blog/select my-ai-article
```

## 출력 파일

```
.blog-content/projects/my-ai-article/
└── 01-insights/
    ├── raw-insights.md
    └── selected-insights.md  # 새로 생성
```

## 다음 단계

선정 완료 후 `/blog/research {project-id}` 명령어로 추가 리서치를 수행하세요.
