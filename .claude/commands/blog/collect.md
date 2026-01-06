---
description: YouTube 채널에서 블로그 글감이 될 영상들을 수집
argument-hint: <channel-handle> [max-results]
---

# 블로그 컨텐츠 수집

YouTube 채널에서 블로그 글감이 될 영상들을 수집합니다.

## 입력 정보

- **채널 핸들**: $1
- **최대 수집 개수**: $2 (기본값: 10)

## 수행 작업

1. `youtube-collector` skill을 사용하여 지정된 채널에서 영상 수집
2. 영상 메타데이터와 자막을 `.reference/contents/{channel}/` 폴더에 YAML 파일로 저장
3. 수집 결과 요약 제시

## 사전 요구사항

- YouTube Data API 키 설정 완료
- 채널이 `.reference/channels.yaml`에 등록되어 있어야 함 (없으면 자동 등록)

## 사용 예시

```bash
# 기본 사용 (10개 수집)
/blog/collect @techChannel

# 20개 수집
/blog/collect @techChannel 20
```

## 다음 단계

수집 완료 후 `/blog/extract {project-id} {channel-handle}` 명령어로 인사이트를 추출하세요.
