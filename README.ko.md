# Y8K

[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

### 니치하고 프리미엄한 미학 시스템 (2027 트렌드 에디션)

**58가지 비주얼 스타일 + 컬러 시스템 + 이미지 생성 워크플로. AI에 바로 넘길 수 있는 미학 표준.**

> Y8K = 서기 8000년의 시점에서 2027년의 유행 스타일을 돌아보기. 모든 스타일 위에 미래 레이어를 얹는다: 홀로그래픽 포일, 크롬, 궤도 HUD 링, 공간 컴퓨팅 패널, 발광 블루. 스타일의 상징 요소는 유지하고 미래감은 끝까지 끌어올린다.

![styles](https://img.shields.io/badge/styles-58-ff5c8a) ![families](https://img.shields.io/badge/families-8-7a5cff) ![trend](https://img.shields.io/badge/trend-2027-00b8a9) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## 이게 뭔가요

Y8K는 온라인에서 유행하는 비주얼 스타일의 큐레이션 라이브러리입니다. Pinterest 등 검색 키워드에 흩어진 미학 스타일을 **검색 가능하고, 선택 가능하며, 이미지 생성 프롬프트에 바로 쓸 수 있는** 표준으로 체계화했습니다:

- 모든 스타일에 **영어 이름 + 중국어 이름**. 영어 이름 자체가 검색어라 레퍼런스 탐색과 프롬프트 작성에 바로 사용 가능
- **8개 패밀리**로 분류하고 공통 특징, 용도, 원래 검색 구절을 명시
- **컬러 시스템**(스와치+헥스 코드), **디자인 테크닉 체크리스트**, **무드별 선택표**, **생성 워크플로** 수록

셀링 포인트는 둘뿐: **니치함과 프리미엄함**. 양산형 템플릿 느낌을 피하고, 기억에 남는 비주얼 방향만 고릅니다.

[Muse](https://muse.ai)에서 **이미지 생성의 기본 미학 표준**이기도 합니다. 포스터, 커버, 브랜드 비주얼, UI 배경, 소셜 그래픽은 다른 스타일을 명시하지 않는 한 Y8K로 스타일·팔레트·레이아웃·프롬프트를 정합니다.

## 예시

같은 "포스터 만들어줘"라도 패밀리가 다르면 세계가 달라집니다. 아래 네 장은 Y8K 프롬프트+미래 레이어로 직접 생성, 후처리 없음:

| Soft Gradient | Underground Noise | Kpop Trend | Y2K Desktop |
|---|---|---|---|
| ![Soft Gradient](assets/soft-gradient.webp) | ![Underground Noise](assets/underground-noise.webp) | ![Kpop Trend](assets/kpop-trend.webp) | ![Y2K Desktop](assets/y2k-desktop.webp) |
| 확산 글로우 패밀리 | 콜라주/레이아웃 실험 패밀리 | 한국/Kpop 패밀리 | 디지털/Y2K/사이버 패밀리 |

## 왜 만들었나

AI 이미지 생성의 가장 큰 문제는 화력이 아니라 **미학의 평균화**입니다. 방향을 주지 않으면 모델은 지구상 가장 흔한 포스터를 반환합니다. Y8K는 "미학"을 실행 가능한 선택으로 분해합니다:

1. **패밀리 먼저, 스타일 다음**: 몽환적이면 확산 글로우, 소란스러우면 언더그라운드 노이즈, 인터넷 감성이면 데스크톱 윈도우 목업
2. **색상은 헥스 코드까지**: "프리미엄 팔레트"가 아니라 정홍/로열 블루/연한 생강색, 또는 웜 크림 `#EFDC8E` / 딥 버건디 `#3D0707`
3. **레이아웃 템플릿**: 중앙 타이틀+주변 콜라주, 전면 콜라주, 프리 스택, 그리드 매트릭스
4. **프롬프트는 실제 검색어**: `soft gradient dreamy poster`는 지어낸 형용사보다 정확합니다. 검증된 미학 라벨이기 때문입니다

## 스타일 라이브러리

| 패밀리 | 수 | 대표 스타일 | 무드 |
|---|---|---|---|
| A 확산 글로우 | 6 | Soft Gradient, Soft Bloom Diffusion, Ethereal Glow | 저채도 핑크/블루/바이올렛, 소프트 포커스 몽환, 힐링 |
| B 한국/Kpop | 6 | Korean Free Stack, Kpop Trend Layout, K-pop Deco-core | 스티커 스크랩북, 달콤하고 쿨한 반짝임 |
| C 초현실/드림코어 | 5 | Dreamcore Pop, Surrealist Collage, New Surrealism | 어긋난 콜라주, 기묘한 꿈 |
| D 콜라주/레이아웃 실험 | 5 | Underground Noise, Shredded Editorial, Layer Type | 블랙+레드 타이포, 하프톤 입자, 펑크 |
| E 디지털/Y2K/사이버 | 10 | Desktop Window Mockup, Cyber-Y2K, Y3K, Liquid Metal | 윈도우 목업, 글리치 네온, 크롬 |
| F 스위트/나이이브 | 7 | Lolita Script, Pastel Doodle, Naive Illustration, French Lace | 파스텔, 동심, 수공예감 |
| G 레트로/클래식/아트 | 7 | Retro Disco, 90-00s Japanese Mag, Ukiyo-e, Swiss Style | 인쇄 입자, 그리드, 회화×영화 |
| H 단발 | 12 | New Ugly Grunge, Rave Culture, Arte-Povera, Diagrammatic | 필요할 때 사용 |

주도 방향(온라인 등장 빈도순): **확산 글로우 ≈ 한국/Kpop > 초현실/드림코어 ≈ 사이버 Y2K**. 컬러는 독립 트랙.

## 컬러 시스템

로직: **고채도 충돌 트리오를 주축으로, 저채도 프리미엄 그레이를 보조**로.

- 정홍 / 로열 블루 / 연한 생강색 — 레트로 공연 포스터
- 웜 크림 `#EFDC8E` / 딥 버건디 `#3D0707`
- 올리브 `#7A7710` / 딥 그린 `#0F5318` / 연한 세이지 `#D4DCD1`
- **HOLLYWOOD SADCORE**: 민트 / 말차 / 연한 라벤더 — 우울하고 향수 어린 영화감
- 고빈도 컬러명: 타로 퍼플, 레몬 옐로, 연한 누드 핑크, 피치 핑크, 드래곤프루트 핑크, 라벤더, 연한 호수 블루, 차콜, 헤이즈 블루, 형광 그린, 아몬드 크림

## 빠른 시작

### AI 스킬로

[SKILL.md](SKILL.md)를 AI 어시스턴트의 스킬/시스템 프롬프트로 로드하고(Muse, Codex, Cursor 등) 이렇게 말하세요:

> 향수 브랜드 포스터 만들어줘, 몽환적이고 프리미엄하게

어시스턴트가 Y8K 선택표에서 후보 스타일(예: Soft Gradient)을 고르고 팔레트·레이아웃·서체 기질·질감을 정해 프롬프트를 쓰고 생성합니다.

### 프롬프트 직접 복사

템플릿:

```text
[style English name], [palette], [layout], [texture], [mood],
Pinterest aesthetic, niche premium design trend 2027, poster design, high detail
```

예시(확산 글로우 패밀리+미래 레이어):

```text
Y8K Soft Gradient, pastel pink blue mint diffused glow, holographic light orbs,
floating glass flowers, orbital rings, soft sci-fi HUD lines,
dreamy poster from year 8000, iridescent foil sheen, soft grain,
Pinterest aesthetic, niche premium design trend 2027, high detail
```

기본 네거티브 프롬프트: `generic stock photo, corporate template, dull colors, cluttered unreadable text` (소란스러운/콜라주 패밀리는 예외. 거기서는 가득하고 충돌하는 게 정답).

### 디자인 테크닉 체크리스트

| 문제 | 해결 |
|---|---|
| 화면 장력이 약함 | 주체를 확대 |
| 분위기가 안 맞음 | 배경 추가 |
| 디테일 부족 | 질감 추가 |
| 너무 뻣뻣함 | 서체 교체 |
| 너무 평면적 | 요소 겹치기 |
| 너무 단조로움 | 대비 추가 |

## 트렌드 시그널 (온라인 수집, 지속 업데이트)

- **Pinterest Predicts 2026**: Gimme Gummy, Neo Deco, Poetcore, Vamp Romantic, Cool Blue, FunHaus, Glitchy Glam. 미니멀리즘에서 질감·향수·환상·맥시멀리즘으로. 출처: [Pinterest Predicts 2026](https://business.pinterest.com/pinterest-predicts/2026/), [Pinterest Newsroom](https://newsroom.pinterest.com/news/pinterest-predicts-nonconformity-self-preservation-and-escapism-drive-21-trends-for-2026/?filters=trends)
- **2026–2027 그래픽 트렌드**: CRT/글리치/픽셀 레트로 스크린, 액체 크롬, 입자 질감, 따뜻한 색의 귀환, 딥 배경 네온, 손그림의 불완전함, 큰 타이포, 초현실적 일상물. 출처: [Top Design Trends for 2026 and 2027](https://www.kiyoarts.com/blogs/news/design-trends-2026-2027), [Graphic Design Trends 2027](https://brandlic.studio/graphic-design-trends-2027/)
- **2027 촉감 방향**: 푹신한 클레이 3D 타이포, 크롬과 액체 유리, 공판 인쇄, 콜라주 컷아웃, 키네틱 타이포, Y2K 픽셀/LED 타이포, 복사기 거칠음, 입자 그라데이션. 출처: [Graphic design trends 2027](https://paletoo.com/learn/design-trends-2027), [Graphic Design Trends 2027: 12 Signals](https://www.lovart.ai/blog/design-trends-2027)

## 저장소 구조

```text
Y8K/
├── README.md        # 프로젝트 소개 (简体中文)
├── README.en.md     # Project intro (English)
├── README.ja.md     # プロジェクト紹介（日本語）
├── README.ko.md     # 프로젝트 소개 (한국어)
├── SKILL.md         # 미학 시스템 본체 (AI 스킬)
├── skill.yaml       # 스킬 메타데이터
├── CONTRIBUTING.md  # 참여 방법
├── assets/          # 예시 포스터
└── LICENSE          # MIT
```

## 참여

Issue / PR 환영: 새 스타일(영어 검색어와 특징 설명 포함), 컬러 수정, Y8K로 만든 작품. 새 스타일 조건: 온라인 검색 가능, 시각적 특징 명확, 기존과 중복 없음.

Y8K가 "AI 평균 얼굴" 포스터를 피하는 데 도움이 됐다면 ⭐ Star로 더 많은 사람에게 닿게 해주세요.

## License

[MIT](LICENSE)
