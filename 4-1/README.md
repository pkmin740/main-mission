# 🐾 산책 — 강아지 산책 알바 탐색 앱 UI 시안

[세미나 A] AI 기반 UI/UX 디자인 시안 제작 미션 결과물입니다.
동네에서 강아지 산책 알바를 찾고 지원하는 모바일 앱의 화면 3개를 생성형 AI로 만들고, 후가공한 뒤 Figma 프로토타입으로 연결했습니다.

## Figma (보기 권한)

- **디자인 파일**: https://www.figma.com/design/s9dpDpESeND21tm6SbJ9tn/%EC%82%B0%EC%B1%85-UI-%EC%8B%9C%EC%95%88
- **프로토타입 실행**: https://www.figma.com/proto/s9dpDpESeND21tm6SbJ9tn/%EC%82%B0%EC%B1%85-UI-%EC%8B%9C%EC%95%88?node-id=1-5&starting-point-node-id=1-5

### 화면 흐름 (Hotspot)

| 출발 | 누르는 곳 | 도착 |
|---|---|---|
| 화면1 메인 | '산책 알바 찾기' 버튼 | 화면2 목록 |
| 화면2 목록 | 말티즈 카드 | 화면3 상세 |
| 화면2 목록 | 뒤로가기 ← | 화면1 메인 |
| 화면3 상세 | 뒤로가기 ← | 화면2 목록 |

![화면 흐름과 Hotspot](figma/flow_hotspot.png)

## UI 디자인 이미지 (모바일 9:16, 941×1672)

| 화면1 메인 | 화면2 목록 | 화면3 상세 |
|---|---|---|
| ![메인](ui/screen1_main.png) | ![목록](ui/screen2_list.png) | ![상세](ui/screen3_detail.png) |

## 사용한 도구

| 용도 | 도구 |
|---|---|
| 이미지 생성 | ChatGPT 이미지 생성 (무료 플랜) |
| 후가공 | ChatGPT 이미지 편집 (원본 첨부 후 부분 수정), Python Pillow (사진 합성·선명화) |
| 프로토타입 | Figma |

- 레퍼런스: 외부 레퍼런스 이미지는 사용하지 않았습니다. 모든 화면은 텍스트 프롬프트로 생성했고, 상세 화면의 산책 사진은 직접 생성한 목록 화면의 말티즈 사진만 레퍼런스로 첨부했습니다.

## 폴더 구조

```
.
├── README.md
├── 작업로그.md          # 프롬프트 초안 → 수정 → 최종, 후가공 기록
├── 코랩세션리포트.md     # 조원 코랩 세션 후 작성
├── ui/
│   ├── screen1_main.png      # 화면1 메인
│   ├── screen2_list.png      # 화면2 목록
│   └── screen3_detail.png    # 화면3 상세
└── figma/
    └── flow_hotspot.png      # 화면 흐름 + Hotspot 캡처
```

자세한 프롬프트와 수정 과정은 [작업로그.md](./%EC%9E%91%EC%97%85%EB%A1%9C%EA%B7%B8.md)에 있습니다.
