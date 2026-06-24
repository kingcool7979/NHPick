# NHPick 데이터 모델 설계

## 개요

NHPick의 모든 기능을 지원하는 9개 핵심 데이터 모델. 각 모델은 SITEMAP.md의 기능 요구사항을 충족하도록 설계되었습니다.

---

## 1️⃣ Product (상품)

**목적**: 농협 쇼핑몰의 모든 상품 정보 관리

```typescript
interface Product {
  id: string;                    // 상품 ID (고유값)
  name: string;                  // 상품명
  description: string;           // 상품 설명
  price: number;                 // 가격 (원)
  image: string;                 // 상품 이미지 URL
  categoryId: string;            // 카테고리 ID
  shoppingMallId: string;        // 농축협 쇼핑몰 ID
  mallUrl: string;               // 쇼핑몰 상품 링크 (외부)
  inventory: number;             // 현재 재고량
  salesCount: number;            // 주간 판매량
  trend: 'new' | 'hot' | 'discount' | 'featured'; // 트렌드 라벨
  
  seasonalBadges: {
    label: string;               // "추석 특선", "여름 추천 음식"
    emoji?: string;              // 🎊, 🌞, 💧
    season: 'spring' | 'summer' | 'autumn' | 'winter';
    lunarTerm?: string;          // "입추", "백로", "추분" (24절기)
  }[];
  
  tags: string[];                // 태그 배열 (절기, 이벤트 등)
  region: string;                // 산지 (지역)
  
  // 인증 정보 (선택)
  certification?: string[];      // ["유기농", "GAP", "지리적표시"]
  
  source: 'internal' | 'external'; // 데이터 출처
  createdAt: Date;
  updatedAt: Date;
  isActive: boolean;
}
```

**데이터 관리** (MVP - 해커톤):
- **초기 로드**: 엑셀/CSV에서 DB로 한 번만 로드
- **업데이트**: 관리자가 수동으로 엑셀 재업로드 또는 DB 직접 편집

**seasonalBadges 생성**:
- AI 자동 제안 (Product 데이터 + 현재 절기 기반)
- 관리자가 수정/승인 (하이브리드 방식)

---

## 2️⃣ WeeklyPick (주간 농축협 피처링)

**목적**: WeeklyFresh 상품을 판매하는 농축협을 피처링하는 디지털 매거진

```typescript
interface WeeklyPick {
  id: string;
  issueNumber: number;           // 누적 호수 (1, 2, 3...)
  week: number;                  // 연도 내 주차 (1-52)
  year: number;                  // 연도
  
  // 피처링 대상
  shoppingMallId: string;        // WeeklyFresh 상품 판매 농축협 ID
  mallImage: string;             // 농축협 대표 이미지 URL
  introduction: string;          // AI 작성 도입부 (2-3문장)
  
  // WeeklyFresh 연계
  weeklyFreshId: string;         // 연계된 WeeklyFresh ID
  featuredProductId: string;     // WeeklyFresh TOP PICK 상품 ID
  
  // AI 분석 포인트 3개
  analysisPoints: {
    searchVolume: number;        // 네이버 검색량 (주간)
    averagePrice: number;        // 시세 (AT KAMIS)
    trendRate: number;           // 전년 동기 대비 증감률 (%)
  };
  
  // TOP 3 상품 (농축협의 유사 제품)
  topProducts: Product['id'][];  // 상품 ID 배열 (3개)
  
  createdAt: Date;
  publishedAt: Date;
}
```

**편성 알고리즘** (WeeklyPick 연계):
1. WeeklyPick의 TOP PICK 상품 확인
2. 해당 상품을 판매하는 농축협 조회
3. 그 농축협을 Magazine의 주인공으로 선택
4. 그 농축협의 유사 카테고리 상품 TOP 3 추가
5. AI로 농축협 소개 문구 생성

**예시**:
- WeeklyPick TOP PICK = "딸기" (경남 딸기농협 상품)
- Magazine 주인공 = "경남 딸기농협"
- Magazine TOP 3 = 딸기 + 딸기 잼 + 딸기 케이크

**발행 주기**: 주 1회 (WeeklyPick과 동시 발행, 월요일)

---

## 3️⃣ WeeklyFresh (주간 특산물 추천)

**목적**: 매주 월요일 발행, 절기/날씨 맞춤형 상품 추천

**화면 레이아웃** (상하단 구성):

```
┌──────────────────────────────────┐
│    WeeklyFresh                   │
│    (주간 특산물 추천)             │
├──────────────────────────────────┤
│                                  │
│  상황 칩 (절기·날씨·요일)         │
│  "초여름 / 맑음 / 월요일"         │
│                                  │
│  AI 카피: "벚꽃 피는 봄날..."    │
│                                  │
│  🏆 에디터 TOP PICK 1개           │
│  (메인 상품 이미지 + 설명)        │
│                                  │
├──────────────────────────────────┤
│  상황별 필터 5가지 (아이콘)       │
│  ┌─────┬─────┬─────┬─────┬─────┐ │
│  │ 절기 │날씨 │축제 │건강 │인기 │ │
│  └─────┴─────┴─────┴─────┴─────┘ │
├──────────────────────────────────┤
│  AI 레시피 추천 (요리 사진)       │
│  "두릅 바지락 오이냉채"           │
│  [조리법 링크]                    │
│                                  │
├──────────────────────────────────┤
│  추천 상품 5개 (카드)             │
│  ┌─────┐ ┌─────┐ ┌─────┐         │
│  │상품1│ │상품2│ │상품3│...      │
│  └─────┘ └─────┘ └─────┘         │
│                                  │
└──────────────────────────────────┘
```

```typescript
interface WeeklyFresh {
  id: string;
  weekStartDate: Date;           // 주간 시작일 (월요일)
  
  // 상황 칩
  situationChip: {
    season: string;              // "초여름", "장마철", "한여름"
    weather: string;             // "맑음", "흐림", "비"
    dayOfWeek: string;           // "월요일"
  };
  
  // AI 작성 콘텐츠 (GPT 생성)
  aiCopywriting: string;         // 따뜻하고 공감적인 2문장 카피 (위트 포함)
                                 // 예: "요즘 날씨 정말 미치죠? 싱싱한 딸기와 봄나물로 피크닉을 준비해보세요 🌸"
  
  // TOP PICK (에디터 선택 1개)
  editorTopPickId: string;       // 상품 ID (1개)
  editorTopPickImage: string;    // 상품 대표 이미지
  
  // 상황별 필터 5가지 (AI 큐레이션 기반)
  situationFilters: {
    filterType: 'seasonal' | 'weather' | 'event' | 'health' | 'trend';
    label: string;               // 필터 이름 + 아이콘
    description?: string;        // 필터 설명
    score: number;               // 추천 점수 (0-25)
    products: string[];          // 상품 ID 배열 (3~5개)
  }[];
  
  // AI 레시피 추천 (1개, 대표 요리 사진)
  featuredRecipe: {
    productId: string;           // TOP PICK 상품과 연계
    dishName: string;            // "두릅 바지락 오이냉채"
    dishImage: string;           // 요리 사진
    naverSearchUrl: string;      // 네이버 검색 링크
  };
  
  // 추천 상품 5개 (카드 리스트)
  recommendedProductIds: string[];
  
  createdAt: Date;
  publishedAt: Date;
}
```

**생성 알고리즘** (매주 월요일 자동):
1. 기상청 주간 날씨 수집
2. 24절기 + 이벤트 캘린더 확인
3. 농협 내부 DB (재고, 매출) 분석
4. AI로 상품 추천 + 카피 생성 (5가지 큐레이션 기준 + GPT 프롬프트)
5. 레시피 추천 (TOP PICK 상품으로 만들 수 있는 요리)
6. 네이버 검색 링크 생성

**AI 카피라이팅 프롬프트 (GPT)**:

```
당신은 농산물 마케팅 전문가입니다.
현재 상황에 맞는 재미있고 자연스러운 카피를 작성해주세요.

[현재 상황]
- 절기: {lunarTerm} ({season})
- 날씨: {weather}
- 추천 상품: {productName}
- 상품 특징: {productDescription}

[작성 요구사항]
1. 2문장 (최대 100자)
2. 톤: 따뜻하고 공감적, 약간의 위트 포함
3. 구조: 상황 공감 → 감정 유도 → 행동 유도
4. 이모지: 1-2개 포함 (과하지 않게)
5. 딱딱한 표현 제외 ("추천합니다", "어울립니다" 등)

[톤 가이드]
- 친구가 추천해주는 따뜻한 느낌
- 소비자의 현재 감정에 공감하며 시작
- 공감에서 자연스럽게 상품으로 연결

[좋은 예시]
입력: 여름, 폭염, 수박
출력: "요즘 날씨 정말 미치죠? 싱싱한 수박 한입이면 더위도 행복함으로 바뀌어요 🍉"

입력: 봄, 맑음, 딸기
출력: "봄날은 야외 나들이의 계절이에요. 싱싱한 딸기를 들고 벚꽃길을 거닐어보세요 🌸"

[절대 금지]
- 의료 효능 표현
- 과장된 표현
- 너무 캐주얼한 존댓말

---
위 상황과 요구사항에 맞는 한국어 카피 2문장을 생성해주세요.
```

**상황별 필터 5가지 정의** (AI 큐레이션 기준):

| 필터 | 아이콘 | 가중치 | 설명 |
|------|--------|--------|------|
| **절기 기반** | 🌾 | 25점 | 24절기, 제철 농산물 중심 |
| **날씨·감성** | 🌤️ | 20점 | 실시간 날씨 + 계절 풍경 |
| **축제·이벤트** | 🎉 | 20점 | 명절, 지역축제, 시즌 |
| **건강·테마** | 💪 | 10점 | 보양식, 영양, 건강 |
| **인기·트렌드** | 🔥 | 25점 | 판매량, 검색량, 인기 |

**개발 예상 시간**:
- 프론트엔드 레이아웃 (헤더 + 필터 + 레시피 + 상품 카드): 12시간
- 백엔드 API (상품 추천 로직): 8시간
- AI 큐레이션 (절기/날씨 기반 필터링): 6시간
- 레시피 생성 (Naver 링크): 3시간
- 합계: **29시간**

---

## 4️⃣ Category (카테고리)

**목적**: 상품을 계층적으로 분류 (대분류 → 소분류)

```typescript
interface Category {
  id: string;
  name: string;                  // "야채", "과일", "고기", "곡물", "특산물"
  slug: string;                  // URL-safe (vegetables, fruits, meat 등)
  description: string;           // 카테고리 설명
  icon?: string;                 // 이모지나 아이콘
  displayOrder: number;          // 정렬 순서
  
  parentCategoryId?: string;     // 상위 카테고리 ID (선택, 계층 구조)
  
  createdAt: Date;
  updatedAt: Date;
}
```

**계층 구조 예시**:
```
야채 (vegetables)
├─ 잎채소 (leafy-vegetables)
├─ 뿌리채소 (root-vegetables)
└─ 기타채소 (other-vegetables)

과일 (fruits)
├─ 딸기류 (berries)
├─ 감귤류 (citrus)
└─ 기타과일 (other-fruits)

축산물 (livestock)
├─ 소고기 (beef)
├─ 돼지고기 (pork)
└─ 닭고기 (chicken)

곡물 (grains)
├─ 쌀 (rice)
├─ 보리 (barley)
└─ 기타곡물 (other-grains)

특산물 (specialty)
├─ 지역특산 (regional-specialty)
└─ 가공식품 (processed-foods)
```

---

## 5️⃣ ShoppingMall (농축협 쇼핑몰)

**목적**: 170개 농축협 정보 관리

```typescript
interface ShoppingMall {
  id: string;
  name: string;                  // 농축협명 ("서울 강남 농축협")
  url: string;                   // 쇼핑몰 URL
  region: string;                // 지역 (서울, 경기, 부산, 대구 등)
  logo?: string;                 // 로고 이미지 URL
  description?: string;          // 농축협 소개 (200자)
  representativeImage: string;   // Magazine 피처 시 대표 이미지
  
  productCount: number;          // 현재 판매 중인 상품 수
  totalSales: number;            // 누적 판매액 (통계용)
  
  isActive: boolean;             // 활성/비활성
  joinedAt: Date;
  updatedAt: Date;
}
```

**용도**:
- Magazine 순환 편성 (월 4회)
- Product와의 관계설정
- Insight Dashboard 분석 대상

---

## 6️⃣ Admin (관리자)

**목적**: NHPick의 관리자 인증 및 권한 관리

```typescript
interface Admin {
  id: string;                    // 관리자 ID (기존 농축협 DB의 ID)
  email: string;                 // 이메일
  name: string;                  // 관리자 이름
  role: 'mall_owner' | 'system_admin'; // 역할
  
  // 소속
  shoppingMallId?: string;       // 농축협 쇼핑몰 ID (mall_owner의 경우)
  
  // 권한
  permissions: {
    canCreateContent: boolean;   // AI Content Studio 사용 권한
    canViewAnalytics: boolean;   // Insight Dashboard 접근 권한
  };
  
  // 인증 정보
  lastLoginAt: Date;
  isActive: boolean;
  
  // 동기 정보
  syncedAt: Date;                // 기존 농축협 DB와 마지막 동기 시간
  externalId: string;            // 기존 DB의 관리자 ID (레퍼런스)
  
  createdAt: Date;
  updatedAt: Date;
}
```

**데이터 동기화**:
- **방식**: NHPick 자체 캐시 테이블 + 정기 동기
- **주기**: 일 1회 (밤중 배치)
- **목적**: 로그인 속도 향상 + 권한 캐싱

**인증 흐름**:
1. 관리자가 `/admin/login` 방문
2. 기존 농축협 DB에 인증 요청
3. 성공 시 NHPick Admin 테이블 동기
4. 세션 생성 (JWT 토큰)

---

## 7️⃣ GeneratedContent (생성된 콘텐츠)

**목적**: AI Content Studio에서 생성한 마케팅 콘텐츠 저장

```typescript
interface GeneratedContent {
  id: string;
  adminId: string;               // 생성한 관리자 ID
  productId: string;             // 기반 상품 ID
  
  // 콘텐츠 타입
  contentType: 'banner' | 'text' | 'cardnews' | 'message';
  
  // 생성 결과
  imageUrl?: string;             // 생성된 이미지 URL (배너, 카드뉴스용)
  textContent?: string;          // 생성된 텍스트 (마케팅 문구)
  description?: string;          // AI 생성 설명
  
  // 메타데이터
  generatedAt: Date;
  aiModel: string;               // 사용한 AI 모델 (GPT-4, Gemini 등)
  
  // 사용 통계
  downloadCount: number;         // 다운로드 횟수
  usageCount: number;            // 실제 쇼핑몰에서 사용된 횟수
  
  // 보관
  isArchived: boolean;           // 보관 여부
  archivedAt?: Date;
}
```

**용도**:
- AI Content Studio의 갤러리 기능
- 생성 히스토리 추적
- 콘텐츠 재사용 및 통계 분석

**생성 프로세스**:
1. 관리자가 Product 정보 입력
2. AI (GPT + Gemini) 콘텐츠 생성
3. GeneratedContent 테이블에 저장
4. 관리자가 다운로드/사용

---

## 8️⃣ AnalyticsData (분석 데이터)

**목적**: Insight Dashboard를 위한 시장 분석 데이터

```typescript
interface AnalyticsData {
  id: string;
  date: Date;                    // 집계 날짜
  shoppingMallId: string;        // 농축협 ID
  productId: string;             // 상품 ID
  
  // 네이버 데이터랩 (검색량)
  searchVolume: number;          // 일일 검색량
  searchTrend: number;           // 전주 대비 증감률 (%)
  
  // AT KAMIS (시세)
  avgPrice: number;              // 평균 거래가 (원)
  priceChange: number;           // 전주 대비 변화 (%)
  
  // 내부 DB (매출)
  salesCount: number;            // 판매량 (개)
  salesAmount: number;           // 판매액 (원)
  inventory: number;             // 재고량
  
  // 트렌드
  yoyGrowth: number;             // 전년 동기 대비 증감률 (%)
  
  // 데이터 출처
  source: 'internal' | 'external'; // 내부/외부
  
  createdAt: Date;
}
```

**데이터 수집 주기**:
- **내부 데이터**: 일 1회 (자동)
- **외부 데이터**: 주 1회 (자동)
- **보관 정책**: 최근 1년 상세 + 월별 요약

**보관 전략**:
```
최근 1년: 일일 데이터 (상세 분석용)
1-3년: 월별 요약 (트렌드 분석용)
3년 이상: 삭제 또는 아카이브
```

**사용처**:
- Insight Dashboard (판매 트렌드, 인기 상품, 지역별 수요)
- 농축협 경영 의사결정 (가격 전략, 재고 관리)

---

## 9️⃣ Recipe (AI 레시피 추천)

**목적**: WeeklyPick과 Product 페이지에서 AI 생성 레시피 추천

```typescript
interface Recipe {
  // 영속성: 없음 (비저장)
  // 용도: 실시간 AI 생성 + 네이버 검색 링크
  
  productId: string;             // 기반 상품 ID
  dishName: string;              // "두릅 바지락 오이냉채"
  naverSearchUrl: string;        // 네이버 검색 결과 URL
  
  // 생성 정보 (참고용)
  generatedAt: Date;
  aiModel: string;               // 사용한 AI 모델
}
```

**생성 프로세스**:
1. AI가 Product 정보 분석
2. 상품에 어울리는 요리명 생성 (AI 창의성)
3. 네이버 검색 URL로 변환 (상품명 + 요리명 조합)
4. 사용자가 클릭 → 네이버 검색 결과로 이동

**특징**:
- DB 저장 X (매번 신규 생성)
- 외부 (네이버) 콘텐츠 활용
- 상품과 절기의 조합으로 창의적 추천

---

## 📊 데이터 흐름 다이어그램

```
입력 데이터 소스
├─ 기상청 API (날씨)
├─ 농력 API (24절기)
├─ 캘린더 API (이벤트)
├─ 농협 내부 DB (Product, 매출, 재고)
├─ KAMIS API (시세)
├─ 네이버 데이터랩 (검색 트렌드)
└─ 외부 쇼핑몰 웹 수집

       ↓ (AI 분석 엔진: GPT + Gemini)

NHPick 데이터베이스
├─ Product (상품 마스터)
├─ Category (카테고리)
├─ ShoppingMall (농축협)
├─ Admin (관리자)
├─ Magazine (주간 매거진)
├─ WeeklyPick (주간 추천)
├─ GeneratedContent (생성 콘텐츠)
└─ AnalyticsData (분석 데이터)

       ↓ (출력)

사용자 인터페이스
├─ 소비자 경로 (공개)
│  ├─ WeeklyPick (추천 + 레시피)
│  ├─ Magazine (매거진)
│  ├─ 검색 / 카테고리 브라우징
│  └─ 상품 상세 페이지
└─ 관리자 경로 (로그인)
   ├─ AI Content Studio (콘텐츠 생성)
   └─ AI Insight Dashboard (시장 분석)
```

---

## 🔗 모델 간 관계도

```
ShoppingMall
├─ 1:N ─→ Product
└─ 1:N ─→ Admin

Product
├─ N:1 ─→ Category
├─ N:1 ─→ ShoppingMall
├─ 1:N ─→ GeneratedContent
└─ 1:N ─→ AnalyticsData

Magazine
├─ N:1 ─→ ShoppingMall
└─ N:M ─→ Product (TOP 3)

WeeklyPick
├─ 1:1 ─→ Product (TOP PICK)
├─ 1:M ─→ Product (필터별 추천)
├─ 1:M ─→ Product (추천 5개)
└─ 1:M ─→ Recipe (레시피)

GeneratedContent
├─ N:1 ─→ Admin
└─ N:1 ─→ Product

AnalyticsData
├─ N:1 ─→ ShoppingMall
├─ N:1 ─→ Product
```

---

## 📝 설계 원칙

1. **단일 책임**: 각 모델은 하나의 목적만 담당
2. **정규화**: 데이터 중복 최소화 (ID 참조)
3. **확장성**: 향후 기능 추가 대비 필드 구성
4. **성능**: 자주 쿼리되는 필드는 인덱싱 대상
5. **감사 추적**: createdAt, updatedAt, source 등으로 데이터 출처 추적

---

## 🚀 다음 단계 (MVP 기준)

1. **데이터 준비**: ShoppingMall 170개 + Product 5,100개 엑셀/CSV 준비
2. **DB 선택**: SQLite 또는 PostgreSQL (로컬 개발은 SQLite)
3. **API 설계**: 핵심 엔드포인트만 REST로 (GET만 우선)
4. **자동화**: WeeklyPick/Magazine은 수동 트리거 또는 매우 단순한 스케줄러


# NHPick 사이트맵 & 구조 설계

## 프로젝트 개요
- **목표**: 소비자가 농산물, 축산물, 특산물을 발견하고 농협/축협 쇼핑몰으로 연동
- **타겟**: 소비자 (B2C) + 농축협 관리자 (B2B)
- **인증**: 로그인 불필요 (소비자) / 기존 농축협 관리자 DB 연동 (관리자)

---

## 📱 전체 사이트맵

### 1️⃣ PUBLIC (로그인 불필요)

#### 소비자 진입점
- `/` - 메인 페이지
  - WeeklyPick, Magazine, 검색, 카테고리 네비게이션
  - "관리자 로그인" 버튼 제공

#### 발견 경로 1️⃣: WeeklyFresh (주간 특산물)
- `/weekly-fresh` - 주간 추천 특산물

**알고리즘**
- 매주 월요일 AI가 다음 데이터 종합 분석:
  - 기상청 주간 날씨
  - 24절기 (계절)
  - 일별 이벤트 (추석, 벚꽃, 장마, 어버이날, 크리스마스 등)
  - 내부 농협 쇼핑몰 DB (재고, 매출)
  
**추천 로직**
- "오늘에 어울리는 상품" 추천 (상황 맞춤형)
- AI 상황 칩 (절기·날씨·요일) 표시
- Editor's TOP PICK 1개 + 상황별 필터 5가지 + 추천 상품 5개

**콘텐츠 생성**
- **AI 카피라이팅**: 오늘의 상황을 재미있고 신선한 2문장으로 표현
- **AI 레시피 추천**: WeeklyPick 상품으로 만들 수 있는 요리 추천
  - 데이터 출처: 네이버 검색 연동 (자체 레시피 DB 없음)
  - 예) 두릅 + 따뜻한 날씨 → "두릅 바지락 오이냉채" 추천
  - 클릭 시 네이버 검색 결과로 이동 (외부 레시피 다양성 활용)

**화면 구성**
```
상황 칩 (절기·날씨·요일)
    ↓
EDITOR'S TOP PICK 1개
    ↓
상황별 필터 (5가지)
    ↓
추천 상품 5개 (각 상품별 레시피 연결)
```

---

#### 발견 경로 2️⃣: WeeklyPick (주간 농축협)
- `/weekly-pick` - 지역 이야기와 특산물

**컨셉**
- 매주 1개 농·축협을 집중 피처링하는 디지털 매거진 발행
- 170개 범농협이 월 4회씩 자동 순환 피처링
- 비활성 사이트도 매출 기회를 얻음

**순환 알고리즘**
- 매출 하위 쇼핑몰 우대 가중치
- 절기 연관성 고려
- 지역 다양성 고려한 자동 편성
- ※ 구체적 가중치는 시연 단계에서 정의 예정

**AI 분석 데이터 출처**
- **검색량**: 네이버 데이터랩 + 자체 검색 로그
- **시세**: AT KAMIS + 외부 쇼핑몰 가격 평균
- **트렌드**: 내부 매출 DB (전년 동기 대비)

**화면 구성**
```
매거진 호수 (누적)
    ↓
농·축협 대표이미지 + AI 작성 도입부
    ↓
AI 분석 포인트 3개 (검색량, 시세, 트렌드)
    ↓
TOP 3 상품
```

---

#### 검색 & 카테고리
- `/search?q=검색어` - 검색 결과
  - 데이터 출처: 자체 검색 로그 + 네이버 데이터랩
  
- `/category/vegetables` - 야채류
- `/category/meat` - 축산물
- `/category/specialty` - 지역 특산물

#### 상품 상세
- `/product/:id` - 상품 상세 페이지
  - 상품 정보 (이미지, 가격, 설명)
  - 관련 콘텐츠 (레시피, 지역 이야기, 시장 분석)
  - "농협 쇼핑몰로 이동" 버튼 → 외부 링크

#### 정보 페이지
- `/about` - NHPick 소개
- `/faq` - 자주 묻는 질문
- `/contact` - 문의

#### UI 컴포넌트
- Navbar (로고, 메뉴, "관리자 로그인" 버튼)
- Footer (로고, 저작권, 정보 페이지 링크)

---

### 2️⃣ ADMIN (로그인 필수 - 농축협 관리자 DB 연동)

#### 인증
- `/admin/login` - 관리자 로그인 페이지
  - 기존 농축협 관리자 DB 검증
  - SSO/직접 연동 방식

#### 관리자 대시보드
- `/admin/dashboard` - 관리자 메인 화면
  - 서브 메뉴 네비게이션
  - 로그아웃 버튼

#### 기능 2️⃣: AI Content Studio (콘텐츠 생성 도구) — B2B
- `/admin/content-studio` - 농·축협 운영자 지원 기능

**목적**
- 농·축협 쇼핑몰 운영자가 상품 사진과 기본 정보만 입력하면, AI가 상품 홍보 콘텐츠 초안을 자동으로 생성

**화면 레이아웃** (3개 영역):

```
┌──────────────────────────────────────────────────┐
│  AI 콘텐츠 스튜디오                              │
├─────────────────┬──────────────┬────────────────┤
│                 │              │                │
│  좌측: 입력     │ 중앙: 생성   │ 우측: 갤러리   │
│  영역          │ 옵션         │ (결과물)       │
│                 │              │                │
│  ✅ 상품 이미지 │ 🎯 콘텐츠   │ 📸 생성된     │
│  업로드         │ 타입 선택    │ 배너/이미지    │
│                 │              │                │
│  ✅ 기본 정보   │ 🎨 스타일   │ 📝 생성된     │
│  입력           │ 선택         │ 텍스트         │
│  - 상품명       │              │                │
│  - 설명         │ ▶️ 생성      │ ⬇️ 다운로드   │
│  - 가격         │ 시작 버튼    │                │
│  - 카테고리     │              │ 🗂️ 버전       │
│                 │              │ 관리           │
│                 │              │                │
└─────────────────┴──────────────┴────────────────┘
```

**1️⃣ 좌측 — 입력 영역**
```typescript
interface ContentStudioInput {
  productImage: File;            // 상품 이미지 업로드
  productInfo: {
    name: string;               // 상품명
    description: string;        // 상품 설명 (200자)
    price: number;              // 가격
    category: string;           // 카테고리
    region?: string;            // 산지 (선택)
    certification?: string[];   // 인증 정보 (선택)
  };
}
```

**2️⃣ 중앙 — 생성 옵션**
```typescript
interface ContentGenerationOptions {
  // 콘텐츠 타입 선택 (중복 선택 가능)
  contentTypes: {
    'promotional-text': boolean;    // 마케팅 문구 (텍스트)
    'cardnews': boolean;            // 카드뉴스 (이미지)
    'banner': boolean;              // 배너 (이미지)
    'sns-message': boolean;         // SNS 메시지 (텍스트)
  };
  
  // 스타일/톤 선택 (선택사항)
  style?: 'formal' | 'casual' | 'trendy';
  
  // 생성 시작 버튼
  generateButton: action;
}
```

**3️⃣ 우측 — 갤러리/결과 영역**
```typescript
interface ContentStudioGallery {
  // 생성된 콘텐츠 목록
  generatedContents: [
    {
      id: string;
      contentType: 'promotional-text' | 'cardnews' | 'banner' | 'sns-message';
      imageUrl?: string;             // 이미지 (배너, 카드뉴스)
      textContent?: string;          // 텍스트 (문구, SNS 메시지)
      description?: string;          // AI 생성 설명
      generatedAt: Date;
      downloadButton: action;
    }
  ];
  
  // 관리 기능
  features: {
    preview: boolean;               // 미리보기
    download: boolean;              // 다운로드 (PNG, PDF)
    delete: boolean;               // 삭제
    regenerate: boolean;           // 재생성 (같은 설정으로)
  };
}
```

**처리 흐름**:
1. 관리자가 상품 이미지 + 정보 입력
2. 콘텐츠 타입 선택 ("마케팅 문구 + 배너" 등)
3. "생성 시작" 클릭
4. AI 처리 (GPT + Gemini)
5. 결과물 갤러리에 표시
6. 다운로드 또는 재생성

**AI 처리** (MVP):
- **텍스트** (GPT API): 마케팅 문구, SNS 메시지
- **이미지** (Gemini API): 배너, 카드뉴스 (선택사항, 시간 여유시)

**개발 예상 시간**:
- 프론트엔드 UI (3영역): 10시간
- 백엔드 API (업로드 + 생성): 8시간

- GPT 연동: 5시간
- Gemini 연동 (선택): 4시간
- 갤러리 + 다운로드: 3시간
- 합계 (텍스트만): **26시간** / (이미지 포함): **30시간**

**우선순위** (MVP):
1. ✅ 텍스트 생성 (마케팅 문구, SNS)
2. ⚠️ 이미지 생성 (시간 여유시)

**기대효과**
- 마케팅 인력 부족한 농·축협도 손쉽게 디지털 판로 진입 가능
- 콘텐츠 제작 부담 경감
- 지역 농산물 온라인 노출 기회 확대

---

#### 기능 3️⃣: AI Insight Dashboard (시장 분석) — B2B
- `/admin/insight-dashboard` - 시장 비교 분석 서비스

**목적** (MVP - 해커톤)
- 농협 운영자가 "우리 사이트 vs 외부 시장"을 한 화면에서 비교·판단

**대시보드 레이아웃** (4개 섹션):

```
┌─────────────────────────────────────────────┐
│     AI 인사이트 대시보드                      │
├─────────────────────┬───────────────────────┤
│                     │                       │
│  좌상단: 검색량      │  우상단: 가격 비교    │
│  🔍 네이버 데이터랩  │  💰 KAMIS vs 내부    │
│  - 일일 검색량       │  - 상위 5개 상품     │
│  - 주간 변화율       │  - 경쟁력 표시       │
│  (꺾은선 그래프)     │  (막대 차트)         │
│                     │                       │
├─────────────────────┼───────────────────────┤
│                     │                       │
│  좌하단: 매출 분석   │  우하단: 인기 상품   │
│  📈 내부 판매 트렌드 │  🏆 TOP 5 랭킹      │
│  - 주간 판매량       │  - 판매량 기준      │
│  - 재고 현황         │  - 검색량 기준      │
│  (선 그래프)         │  - 지역별 수요       │
│                     │                       │
└─────────────────────┴───────────────────────┘
```

**각 섹션 상세**:

**1️⃣ 좌상단 — 검색량 분석**
```typescript
interface SearchInsight {
  dailyVolume: number;          // 어제 검색량
  weeklyAverage: number;        // 주간 평균
  changeRate: number;           // 전주 대비 증감 (%)
  topKeywords: string[];        // 상위 검색어 3개
  chart: 'line';                // 꺾은선 그래프 (7일)
}
```
데이터 출처: 네이버 데이터랩 (주 1회 수집, 엑셀)

**2️⃣ 우상단 — 가격 비교**
```typescript
interface PriceComparison {
  productName: string;
  internalPrice: number;        // 내부 가격
  kamisPrice: number;           // KAMIS 시세
  competitiveness: 'high' | 'medium' | 'low';  // 경쟁력 등급
  priceGap: number;             // 가격 차이 (%)
  chart: 'bar';                 // 막대 차트 (TOP 5 상품)
}
```
데이터 출처: KAMIS API + 내부 DB (일 1회 수집, 엑셀)

**3️⃣ 좌하단 — 매출 분석**
```typescript
interface SalesAnalysis {
  weeklyRevenue: number;        // 주간 매출액
  weeklySalesVolume: number;    // 주간 판매량
  inventoryStatus: number;      // 현재 총 재고
  trendRate: number;            // 전주 대비 증감 (%)
  chart: 'line';                // 선 그래프 (4주 추이)
}
```
데이터 출처: 내부 DB (실시간)

**4️⃣ 우하단 — 인기 상품**
```typescript
interface PopularProductsInsight {
  products: [
    {
      rank: number;
      productName: string;
      salesVolume: number;      // 주간 판매량
      searchVolume: number;     // 검색량
      region: string;           // 주요 지역
    }
  ];
  chart: 'table' | 'ranking';
}
```
데이터 출처: 내부 DB + 네이버 데이터랩

**기술 스택** (MVP):
- Chart.js (꺾은선, 막대 차트)
- Bootstrap 테이블 (인기 상품 랭킹)
- 반응형 레이아웃 (CSS Grid 4열)

**개발 예상 시간**:
- 백엔드 API (4개 데이터 소스): 8시간
- 프론트엔드 UI + 차트: 5시간
- 데이터 통합 + 테스트: 3시간
- 합계: 16시간

**우선순위** (시간 부족 시):
1. ✅ 좌상단 (검색량) — 기본
2. ✅ 우상단 (가격) — 기본
3. ⚠️ 좌하단 (매출) — 선택
4. ⚠️ 우하단 (인기상품) — 선택

**기대효과**
- 농협 운영자의 "시장 위치" 인식 제고
- 가격 전략, 상품 기획 의사결정 지원
- 외부 시장 데이터 자산화

---

## 📊 사용자 여정 (User Journey)

### 소비자
```
메인 페이지
  ↓
[WeeklyPick 또는 Magazine 또는 검색/카테고리]
  ↓
상품 상세 페이지 (이미지, 설명, 관련 콘텐츠)
  ↓
"농협 쇼핑몰로 이동" 클릭
  ↓
외부 농협 쇼핑몰 (구매)
```

### 농축협 관리자
```
"관리자 로그인" 버튼 클릭
  ↓
/admin/login (인증)
  ↓
/admin/dashboard
  ├─ /admin/content-studio (마케팅 이미지 생성)
  └─ /admin/insight-dashboard (시장 분석)
```

---

## 🎯 우선순위 (MVP — 해커톤 3주)

### Phase 1 (MVP — 필수, 3주 내 완성)

**소비자 경로**:
- [ ] `/` 메인 페이지
- [ ] `/weekly-pick` WeeklyPick (AI 추천 5가지 필터)
- [ ] `/magazine` Magazine (WeeklyPick 연계)
- [ ] `/product/:id` 상품 상세 페이지
- [ ] `/category/:slug` 카테고리 브라우징
- [ ] `/search` 검색 (기본 텍스트 검색)

**관리자 경로**:
- [ ] `/admin/login` 관리자 로그인
- [ ] `/admin/content-studio` AI Content Studio (텍스트 생성)
- [ ] `/admin/insight-dashboard` AI Insight Dashboard (기본 차트)

### Phase 2 (확장 — 후속)
- [ ] Insight Dashboard 고급 필터링
- [ ] Content Studio 이미지 생성
- [ ] 정보 페이지 (about, faq, contact)
- [ ] 개인화 추천

---

## 📝 기술 노트 (MVP - 해커톤)

- **Frontend**: HTML5 + CSS3 + Vanilla JavaScript
- **Backend**: Supabase (REST API 자동 생성, Node.js Express 불필요)
- **Database**: Supabase PostgreSQL (클라우드)
- **Storage**: Supabase Storage (이미지 업로드)
- **Authentication**: Supabase Auth (관리자 로그인)
- **Styling**: Bootstrap 또는 Tailwind CSS CDN
- **Data Input**: Supabase 대시보드에서 CSV import 또는 직접 입력
- **Realtime**: Supabase 실시간 구독 (선택사항)
- **External Link**: 상품 → 농협 쇼핑몰 URL로 리다이렉트

**기술 선택 이유**:
- 빠른 프로토타입 (백엔드 API 자동 생성)
- 시간 절감 (Backend 25시간 → 8시간)
- 배포 간단 (클라우드 호스팅)
- 확장성 (PostgreSQL 기반)

---

---

## 🎯 기대효과 & 임팩트

### 1️⃣ 외부 시장 데이터 자산화
- 외부 쇼핑몰 URL 수집·DB화로 범농협 홈페이지를 단순 판매 채널 → "농산물 시장 분석 플랫폼"으로 확장
- 내부 판매 데이터 + 외부 시장 데이터 비교·분석 가능
- 향후 가격 전략, 상품 기획, 판촉 전략 수립에 활용 가능한 데이터 자산 확보

### 2️⃣ 농·축협 디지털 전환 가속
- 상품 사진 + 기본 정보만으로 AI가 홍보 문구, 카드뉴스, 메시지 초안 자동 생성
- 마케팅 인력 부족한 농·축협도 손쉽게 디지털 판로 진입 가능
- 콘텐츠 제작 부담 경감 → 지역 농산물 온라인 노출 기회 확대
- **농촌 디지털 격차 해소 기여**

### 3️⃣ 농촌-도시 연결 및 NH 브랜드 신뢰 강화
- 일일 WeeklyPick, 주간 Magazine, AI 추천 콘텐츠를 통해 도시 소비자가 170개 농·축협의 상품과 지역 이야기 발견
- 단순 상품 판매가 아니라 **지역의 스토리와 가치 전달**
- 지역 농산물 인지도 제고 + NH 브랜드 신뢰도 강화

### 4️⃣ 양면시장(Two-Sided Market) 기반 AI 선순환 구조
```
소비자 유입 (WeeklyPick, Magazine)
         ↓
    상품 노출 확대
         ↓
   농·축협 매출 증가
         ↓
   신규 상품 등록 증가
         ↓
 AI 콘텐츠 자동 생성 고도화
         ↓
    큐레이션 고도화
         ↓
      재방문 증가
         ↓
    선순환 형성 ✨
```

**선순환 메커니즘**
- 소비자: 더 좋은 상품 발견 → 만족도 ↑
- 농·축협: 매출 증가 + 신규 상품 등록 동기 부여
- 플랫폼: 신규 상품 ↑ → AI 데이터 풍부 → 큐레이션 고도화 ↑

---

## 📊 데이터 통합 구조

```
입력 데이터 소스
├─ 기상청 (날씨)
├─ 농력 API (24절기)
├─ 캘린더 API (이벤트)
├─ 농협 내부 DB (상품, 매출, 재고)
├─ KAMIS API (농산물 시세)
├─ 네이버 데이터랩 (검색 트렌드)
└─ 외부 쇼핑몰 수집 (가격, 상품 정보)
         ↓
    AI 분석 엔진
    (GPT + Gemini)
         ↓
출력 (소비자 & 관리자)
├─ WeeklyPick (추천 + 레시피)
├─ Magazine (분석 + 스토리)
├─ Content Studio (마케팅 콘텐츠)
└─ Insight Dashboard (시장 분석)
```

---

## 🔗 관련 파일
- `app/page.tsx` - 메인 페이지
- `app/layout.tsx` - 루트 레이아웃
- `app/components/Navbar.tsx` - 네비게이션 바
- `app/components/MenuCard.tsx` - 메뉴 카드 컴포넌트
- `app/components/ComingSoon.tsx` - Coming Soon 페이지
