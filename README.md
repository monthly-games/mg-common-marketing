# mg-common-marketing

UA 캠페인/크리에이티브 스키마, 공통 마케팅 룰/템플릿

## 구조

```
mg-common-marketing/
  ├─ schemas/
  │   ├─ campaign_schema.json     # 캠페인 스키마
  │   └─ creative_schema.json     # 크리에이티브 스키마
  ├─ templates/
  │   ├─ hooks_kr.json            # 한국어 훅/카피 패턴 템플릿
  │   ├─ store_description_kr.md  # 한국어 스토어 설명 템플릿
  │   └─ store_description_en.md  # 영어 스토어 설명 템플릿
  ├─ playbooks/
  │   └─ launch_30days.md         # 출시 전후 30일 마케팅 액션 플랜
  ├─ .github/workflows/marketing-ci.yml
  └─ README.md
```

## 주요 내용

### 캠페인 관리
- 캠페인 스키마 정의
- 채널별 설정 템플릿
- 예산 배분 가이드

### 크리에이티브
- 훅/카피 패턴
- 비디오/이미지 스펙
- A/B 테스트 가이드

### 스토어 최적화
- 앱 설명 템플릿
- 스크린샷 가이드
- ASO 체크리스트

## 사용법

각 게임 레포의 `marketing/` 폴더에서 이 템플릿들을 참조하여 게임별 마케팅 자료를 작성합니다.
