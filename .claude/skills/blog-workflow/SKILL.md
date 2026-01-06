---
name: blog-workflow
description: YouTube 영상 기반 블로그 컨텐츠 생성 워크플로우. 사용자가 (1) 블로그 글감 수집, (2) 인사이트 추출/선정, (3) 주제 리서치, (4) 글 개요/본문 작성을 요청할 때 사용. 단계별 명령어: /blog/collect, /blog/extract, /blog/select, /blog/research, /blog/outline, /blog/review-outline, /blog/write
---

# Blog Workflow

YouTube 영상에서 블로그 컨텐츠를 생성하는 7단계 워크플로우.

## 사전 요구사항

- `youtube-collector` skill 설정 완료 (API 키, 채널 등록)

## 워크플로우 개요

```
Research Phase:
/blog/collect    → YouTube 영상 수집 (youtube-collector 활용)
/blog/extract    → 자막에서 인사이트 추출
/blog/select     → (대화형) 인사이트 선정

Planning Phase:
/blog/research   → 선정 주제 추가 조사
/blog/outline    → 글 개요 작성
/blog/review-outline → (대화형) 개요 검토/수정

Implementation Phase:
/blog/write      → 최종 글 작성
```

## 데이터 저장 구조

모든 결과물은 `.blog-content/projects/{project-id}/` 아래 Markdown 파일로 저장됨:

```
.blog-content/projects/{project-id}/
├── project.yaml              # 프로젝트 메타데이터/상태
├── 01-insights/
│   ├── raw-insights.md       # 추출된 전체 인사이트
│   └── selected-insights.md  # 선정된 인사이트
├── 02-research/
│   └── research-notes.md     # 조사 결과
├── 03-outline/
│   ├── outline-v1.md         # 초안 개요
│   └── outline-final.md      # 최종 개요
└── 04-article/
    ├── draft.md              # 초안
    └── final.md              # 최종본
```

## 사용 예시

### 새 프로젝트 시작

```bash
# 1. YouTube 영상 수집
/blog/collect @techChannel 20

# 2. 인사이트 추출
/blog/extract my-ai-article @techChannel

# 3. 인사이트 선정 (대화형)
/blog/select my-ai-article

# 4. 추가 리서치
/blog/research my-ai-article

# 5. 개요 작성
/blog/outline my-ai-article

# 6. 개요 검토 (대화형)
/blog/review-outline my-ai-article

# 7. 최종 글 작성
/blog/write my-ai-article
```

### 대화형 사용

자연어로 각 단계 실행 가능:
- "techChannel에서 영상 10개 수집해줘"
- "my-ai-article 프로젝트의 인사이트 추출해줘"
- "개요 검토하고 싶어"

## 단계별 설명

### 1. /blog/collect - 리소스 수집

`youtube-collector` skill을 활용하여 YouTube 영상 수집.

**입력:** 채널 핸들, 최대 수집 개수
**출력:** `.reference/contents/{channel}/` 아래 영상 YAML 파일들

### 2. /blog/extract - 인사이트 추출

수집된 영상 자막에서 블로그 글감이 될 인사이트 추출.

**입력:** 프로젝트 ID, 채널 핸들
**출력:** `01-insights/raw-insights.md`

**insight-extractor** 에이전트가 다음 기준으로 추출:
- 독자에게 새로운 관점이나 정보 제공
- 구체적인 사례나 데이터 뒷받침
- 하나의 글로 발전 가능한 깊이

상세 형식: [references/insight-format.md](references/insight-format.md)

### 3. /blog/select - 인사이트 선정 (Human-in-the-loop)

추출된 인사이트 중 글로 작성할 항목 선정.

**대화 흐름:**
1. 인사이트 목록을 번호와 함께 제시
2. 사용자가 번호로 선택 (복수 선택 가능)
3. 선택 이유와 글 방향성 입력
4. `01-insights/selected-insights.md`에 저장

### 4. /blog/research - 고도화/리서치

선정된 주제에 대해 웹 검색으로 추가 조사.

**입력:** 프로젝트 ID
**출력:** `02-research/research-notes.md`

**topic-researcher** 에이전트가 조사:
- 최신 트렌드 및 동향
- 전문가/업계 의견
- 관련 통계 및 데이터
- 구체적 사례
- 참고 출처 URL

### 5. /blog/outline - 글 개요 작성

리서치 결과를 바탕으로 글 개요 작성.

**입력:** 프로젝트 ID
**출력:** `03-outline/outline-v1.md`

**개요 구성:**
- 도입부: 훅, 배경, 글의 목적
- 본론: 섹션별 주요 내용, 예상 분량
- 결론: 핵심 요약, Call to Action
- 참고 자료

### 6. /blog/review-outline - 개요 검토 (Human-in-the-loop)

작성된 개요 검토 및 피드백 반영.

**대화 흐름:**
1. 현재 개요를 사용자에게 제시
2. 각 섹션에 대한 피드백 요청
3. 피드백 반영하여 수정
4. 승인 시 `03-outline/outline-final.md`로 저장

### 7. /blog/write - 최종 글 작성

확정된 개요를 바탕으로 최종 글 작성.

**입력:** 프로젝트 ID
**출력:** `04-article/draft.md` → `04-article/final.md`

**article-writer** 에이전트가 작성 (글 작성 가이드: [references/article-guidelines.md](references/article-guidelines.md))

## 관련 에이전트

| 에이전트 | 역할 | 사용 도구 |
|---------|------|----------|
| insight-extractor | 자막에서 인사이트 추출 | Read, Glob, Grep, Write |
| topic-researcher | 웹 검색으로 주제 조사 | Read, Write, WebSearch, WebFetch |
| article-writer | 최종 글 작성 | Read, Write, Glob |

## 프로젝트 상태 관리

`project.yaml` 파일로 프로젝트 상태 추적:

```yaml
project_id: "my-ai-article"
title: "AI 에이전트 트렌드"
created_at: "2025-01-05T10:00:00Z"
status: "in_progress"
current_phase: "research"

source:
  type: "youtube"
  channels:
    - "@techChannel"
  video_ids:
    - "abc123"
    - "def456"

workflow:
  collect:
    completed_at: "2025-01-05T10:30:00Z"
    videos_collected: 15
  extract:
    completed_at: "2025-01-05T11:00:00Z"
    insights_count: 12
  select:
    completed_at: null
    selected_count: 0
  research:
    completed_at: null
  outline:
    completed_at: null
    version: 0
  write:
    completed_at: null
```
