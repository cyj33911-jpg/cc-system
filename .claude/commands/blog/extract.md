---
description: 수집된 YouTube 영상에서 블로그 인사이트 추출
argument-hint: <project-id> <channel-handle>
---

# 인사이트 추출

수집된 YouTube 영상 자막에서 블로그 글감이 될 인사이트를 추출합니다.

## 입력 정보

- **프로젝트 ID**: $1 (예: my-ai-article)
- **채널 핸들**: $2 (예: @techChannel)

## 수행 작업

1. 프로젝트 폴더 생성: `.blog-content/projects/$1/`
2. `.reference/contents/{channel}/` 폴더에서 영상 데이터 읽기
3. `insight-extractor` 에이전트를 사용하여 자막에서 인사이트 추출
4. 결과를 `01-insights/raw-insights.md`에 저장
5. `project.yaml` 파일 생성/업데이트

## 인사이트 추출 기준

- 독자에게 새로운 관점이나 정보 제공
- 구체적인 사례나 데이터 뒷받침
- 하나의 글로 발전 가능한 깊이

## 사용 예시

```bash
/blog/extract my-ai-article @techChannel
```

## 출력 파일

```
.blog-content/projects/my-ai-article/
├── project.yaml
└── 01-insights/
    └── raw-insights.md
```

## 다음 단계

추출 완료 후 `/blog/select {project-id}` 명령어로 글로 발전시킬 인사이트를 선정하세요.
