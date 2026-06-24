# NHPick 스펙 강화 & 실현 가능성 검토

## 🎯 개요

이 문서는 기존 `spec.md`의 **실현 가능성을 검토**하고 **구현 블로커와 개선점**을 정리합니다.

---

## 📋 검토 결과 요약

| 항목 | 상태 | 우선순위 | 영향도 |
|------|------|---------|--------|
| **데이터 모델** | ✅ 견고함 | - | 높음 |
| **API 설계** | ❌ 미정의 | 높음 | 높음 |
| **AI 프롬프트 관리** | ⚠️ 불명확 | 높음 | 매우 높음 |
| **알고리즘 가중치** | ❌ 미정의 | 중간 | 높음 |
| **데이터 동기화 전략** | ⚠️ 부분 명시 | 높음 | 높음 |
| **에러 처리 & 검증** | ❌ 미정의 | 높음 | 중간 |
| **이미지/파일 관리** | ❌ 미정의 | 높음 | 중간 |
| **성능 & 캐싱** | ⚠️ 개념만 | 중간 | 높음 |

---

## 🔍 상세 분석

### 1️⃣ API 설계 (필수)

**현황**: 스펙에 명시된 REST/GraphQL 엔드포인트 없음

**개선 사항**:

#### A. 공개 API (로그인 불필요)

```typescript
// 1. WeeklyPick
GET /api/v1/weekly-pick              // 최신 WeeklyPick 조회
GET /api/v1/weekly-pick/:id          // 특정 WeeklyPick 상세
GET /api/v1/weekly-pick/:id/recipes  // WeeklyPick 레시피 목록

// 2. Magazine
GET /api/v1/magazines                // 최신 매거진 목록 (페이징)
GET /api/v1/magazines/:id            // 특정 매거진 상세
GET /api/v1/magazines/latest         // 최신 매거진 (리다이렉트)

// 3. Products
GET /api/v1/products                 // 상품 목록 (필터, 정렬, 페이징)
GET /api/v1/products/:id             // 상품 상세
GET /api/v1/products/:id/analytics   // 상품 시장 분석 (AnalyticsData)
GET /api/v1/products/:id/recipes     // 상품별 추천 레시피

// 4. Search & Category
GET /api/v1/search                   // 상품 검색 (q, category, sort)
GET /api/v1/categories               // 카테고리 트리
GET /api/v1/categories/:slug          // 카테고리별 상품

// 5. ShoppingMall
GET /api/v1/shopping-malls            // 농축협 목록
GET /api/v1/shopping-malls/:id        // 농축협 상세
```

**응답 포맷**:
```typescript
// Success Response
{
  success: true,
  data: T,
  metadata?: {
    pagination: { page, pageSize, total, totalPages },
    timestamp: ISO8601
  }
}

// Error Response
{
  success: false,
  error: {
    code: string,     // e.g., "PRODUCT_NOT_FOUND"
    message: string,
    details?: object
  }
}
```

#### B. 관리자 API (인증 필수)

```typescript
// 1. Content Studio
POST   /api/v1/admin/generated-content         // 콘텐츠 생성 요청
GET    /api/v1/admin/generated-content         // 생성 히스토리
GET    /api/v1/admin/generated-content/:id     // 상세
DELETE /api/v1/admin/generated-content/:id     // 삭제
PATCH  /api/v1/admin/generated-content/:id     // 메타 업데이트

// 2. Insight Dashboard
GET    /api/v1/admin/analytics                 // 시장 분석 데이터
GET    /api/v1/admin/analytics/trends          // 트렌드 분석
GET    /api/v1/admin/analytics/comparison      // 우리 vs 시장 비교

// 3. Product Management (mall_owner only)
PATCH  /api/v1/admin/products/:id              // 상품 정보 수정 (제한적)
GET    /api/v1/admin/products                  // 내 농축협 상품 목록
```

---

### 2️⃣ WeeklyPick 알고리즘 명확화 (필수)

**현황**: "상황별 필터 5가지", "추천 상품 5개" 구체적 정의 부재

**개선 사항**:

#### A. 상황별 필터 5가지 정의 (예시)

```typescript
interface SituationFilter {
  // 필터 1: 절기 기반 (24절기)
  lunarTerm: {
    label: "입추 맞춤 음식",
    description: "입추(8월 7일경)에 적합한 상품",
    criteria: lunarTermMatchesCurrentWeek
  },
  
  // 필터 2: 날씨 기반
  weather: {
    label: "비 오는 날 따뜻한 음식",
    description: "습도 높은 날씨에 어울리는 상품",
    criteria: weatherInWeekContains('rain', 'humidity > 80%')
  },
  
  // 필터 3: 지역축제/이벤트
  event: {
    label: "추석 특선",
    description: "추석(명절) 맞춤 상품",
    criteria: upcomingHolidayWithin('7days', ['Chuseok', 'Lunar New Year'])
  },
  
  // 필터 4: 영양/건강 테마
  health: {
    label: "여름 보양 음식",
    description: "무더위에 도움이 되는 상품",
    criteria: seasonalHealthTheme('summer_wellness')
  },
  
  // 필터 5: 판매 트렌드/인기
  trend: {
    label: "이번주 인기 상품",
    description: "최근 판매량 기준 상위 상품",
    criteria: topSalesByWeeklyMetrics('topSales', 'thisWeek')
  }
}
```

**선택 로직**:
- 현재 절기(24절기) + 주간 날씨 분석으로 5가지 자동 결정
- 관리자가 수정 가능 (Weekly 발행 전)

#### B. 추천 상품 5개 우선순위

```typescript
const recommendProductsPriority = [
  {
    weight: 0.3,
    criteria: "seasonalRelevance",     // 절기 연관도
    source: "seasonalBadges match"
  },
  {
    weight: 0.25,
    criteria: "salesTrend",            // 주간 판매 증감
    source: "weeklyPick.salesCount > avg"
  },
  {
    weight: 0.2,
    criteria: "inventoryAvailability", // 재고 충분
    source: "inventory > threshold"
  },
  {
    weight: 0.15,
    criteria: "regionDiversity",       // 지역 다양성
    source: "avoid same region products"
  },
  {
    weight: 0.1,
    criteria: "categoryBalance",       // 카테고리 균형
    source: "avoid category duplication"
  }
];
```

---

### 3️⃣ Magazine 순환 알고리즘 명확화 (필수)

**현황**: "구체적 가중치는 시연 단계에서 정의 예정" → 구현 불가능

**개선 사항**:

```typescript
interface MagazineRotationWeights {
  salesRankWeight: 0.35,           // 매출 하위 우대 (역순위 가중치)
  seasonalRelevanceWeight: 0.30,   // 절기 연관성
  regionDiversityWeight: 0.20,     // 지역 다양성 (주간 지역 분포)
  lastFeatureRecencyWeight: 0.15   // 마지막 피처링 이후 경과 일수
}

// 점수 계산 로직
const calculateMagazineEditionScore = (mall: ShoppingMall): number => {
  const rankingScore = (170 - mall.ranking) / 170;  // 하위 우대
  const seasonalScore = computeSeasonalRelevance(mall.products);
  const diversityScore = checkRegionDiversityInWeek();
  const recencyScore = (365 - daysSinceLastFeature) / 365;
  
  return (
    rankingScore * weights.salesRankWeight +
    seasonalScore * weights.seasonalRelevanceWeight +
    diversityScore * weights.regionDiversityWeight +
    recencyScore * weights.lastFeatureRecencyWeight
  );
};

// 결정 방식
// - 매주 정해진 요일 (예: 월요일)에 자동 계산
// - 상위 점수 농축협 1개 선택
// - 논쟁 발생 시 system_admin이 수동 개입 가능
```

---

### 4️⃣ AI 콘텐츠 생성 프롬프트 (필수)

**현황**: "AI 자동 제안", "AI가 상품 홍보 콘텐츠 초안 자동 생성" 너무 추상적

**개선 사항**:

#### A. WeeklyPick 카피라이팅 프롬프트

```
Template Prompt (Claude API 사용):
---

당신은 농산물 마케팅 전문가입니다.

[현재 상황]
- 절기: ${lunarTerm}
- 날씨: ${weather} (습도 ${humidity}%)
- 추천 상품: ${topProduct.name}

[작성 요구사항]
1. 2문장 (최대 80자)
2. 따뜻하고 신선한 톤
3. 이모지 1개 포함
4. 행동 유도 (클릭 유도)

[예시]
"이번 주는 두릅의 계절이에요! 싱싱한 두릅과 함께 여름을 시원하게 나세요 🌙"

[절대 금지]
- 광고성 과장
- 오류 정보
- 비윤리적 표현

---
Instruction: Generate Korean marketing copy for the above situation.
```

**품질 기준**:
- 자동 검증: 길이, 이모지 포함 여부, 상품명 언급 여부
- 관리자 수동 검토 (발행 전)
- 거절 재생성: 동일 프롬프트 재시도 + 프롬프트 개선

#### B. 상품 레시피 생성 프롬프트

```
Template Prompt:
---

[상품 정보]
- 상품명: ${product.name}
- 분류: ${category}
- 설명: ${product.description}

[절기 정보]
- 현재 절기: ${lunarTerm}
- 계절: ${season}

요청: 위 상품으로 만들 수 있는 창의적인 요리명 1개 생성

요구사항:
1. 한글 요리명 (최대 20자)
2. 조리 난이도 중~상 (고급스럽지만 실현 가능)
3. 상품명 포함 또는 강하게 연관
4. 절기와 어울림

예: "두릅 바지락 오이냉채"

---
```

---

### 5️⃣ 데이터 동기화 전략 상세화 (필수)

**현황**: "내부: 실시간 + 주간 배치", "외부: 수동 + 주기적 (주 1회)" → 구현 세부 미정

**개선 사항**:

#### A. 내부 데이터 동기화

```typescript
interface ProductSyncJob {
  // 실시간 동기화 (이벤트 기반)
  realtimeSync: {
    trigger: "product.created | product.updated | inventory.changed",
    target: "Product 테이블",
    latency: "< 5분",
    retryPolicy: "exponential backoff (3회)"
  },
  
  // 주간 배치 (월요일 00:00 KST)
  weeklyBatch: {
    schedule: "0 0 * * 1",
    tasks: [
      {
        name: "sync_sales_count",
        source: "internal_sales_db",
        aggregation: "SUM(quantity) for this week",
        target: "Product.salesCount"
      },
      {
        name: "sync_inventory",
        source: "internal_warehouse_db",
        aggregation: "CURRENT(available_qty)",
        target: "Product.inventory"
      }
    ]
  }
}
```

#### B. 외부 데이터 동기화

```typescript
interface ExternalProductSync {
  // 수동 업로드 (관리자)
  manualUpload: {
    endpoint: "POST /api/v1/admin/products/import",
    format: "CSV | JSON",
    validation: [
      "required fields check",
      "mallUrl format validation",
      "price range check (0 ~ 1,000,000 KRW)"
    ]
  },
  
  // 주기적 수집 (주 1회, 수요일 22:00)
  periodicCrawl: {
    schedule: "0 22 * * 3",
    sources: [
      "coupang.com",
      "11st.co.kr",
      "gmarket.co.kr",
      "... 외부 쇼핑몰"
    ],
    process: [
      "1. Web scraping (가격, 상품명, 이미지)",
      "2. Deduplication (기존 상품과 비교)",
      "3. Insert/Update Product",
      "4. Log sync history"
    ]
  }
}
```

#### C. 동기화 충돌 해결

```typescript
// Case: 내부 + 외부 동일 상품 발견
interface SyncConflictResolution {
  // 가격 차이 > 30%
  priceDivergence: {
    rule: "내부 데이터 우선 (신뢰도 높음)",
    action: "외부 가격은 참고용 AnalyticsData만 저장",
    alert: "system_admin에게 알림"
  },
  
  // 재고 불일치
  inventoryMismatch: {
    rule: "최신 데이터 우선 (타임스탐프 비교)",
    action: "이전 데이터 아카이브",
    audit: "sync_log에 기록"
  }
}
```

---

### 6️⃣ 데이터 검증 & 에러 처리 (필수)

**현황**: 필드 유효성, 에러 타입 정의 없음

**개선 사항**:

#### A. Product 필드 검증 규칙

```typescript
interface ProductValidationRules {
  id: { type: 'string', pattern: /^[a-zA-Z0-9_-]{8,}$/, required: true },
  name: { type: 'string', minLength: 2, maxLength: 100, required: true },
  description: { type: 'string', minLength: 10, maxLength: 2000, required: true },
  price: { type: 'number', min: 0, max: 1000000, required: true },
  image: { type: 'url', required: true },
  categoryId: { type: 'string', required: true, foreignKey: 'Category.id' },
  shoppingMallId: { type: 'string', required: true, foreignKey: 'ShoppingMall.id' },
  mallUrl: { type: 'url', required: true },
  inventory: { type: 'number', min: 0, max: 99999, required: true },
  salesCount: { type: 'number', min: 0, default: 0 },
  trend: { type: 'enum', enum: ['new', 'hot', 'discount', 'featured'], required: true },
  region: { type: 'string', maxLength: 50, required: true },
  source: { type: 'enum', enum: ['internal', 'external'], required: true },
  isActive: { type: 'boolean', default: true }
}
```

#### B. API 에러 코드 정의

```typescript
enum APIErrorCode {
  // 4xx Client Errors
  INVALID_REQUEST = "INVALID_REQUEST",           // 400
  UNAUTHORIZED = "UNAUTHORIZED",                  // 401
  FORBIDDEN = "FORBIDDEN",                        // 403
  PRODUCT_NOT_FOUND = "PRODUCT_NOT_FOUND",       // 404
  CATEGORY_NOT_FOUND = "CATEGORY_NOT_FOUND",     // 404
  DUPLICATE_PRODUCT = "DUPLICATE_PRODUCT",       // 409
  CONFLICT_SYNC = "CONFLICT_SYNC",               // 409
  RATE_LIMIT_EXCEEDED = "RATE_LIMIT_EXCEEDED",   // 429
  
  // 5xx Server Errors
  INTERNAL_ERROR = "INTERNAL_ERROR",             // 500
  AI_GENERATION_FAILED = "AI_GENERATION_FAILED", // 500
  SYNC_FAILED = "SYNC_FAILED",                   // 503
  
  // Custom
  INSUFFICIENT_INVENTORY = "INSUFFICIENT_INVENTORY",
  AI_CONTENT_MODERATION_FAILED = "AI_CONTENT_MODERATION_FAILED"
}
```

---

### 7️⃣ 이미지/파일 관리 (필수)

**현황**: 이미지 저장소, 업로드 프로세스 미정

**개선 사항**:

#### A. 이미지 저장소 선택

```typescript
interface ImageStorageStrategy {
  // 옵션 1: AWS S3
  s3: {
    bucket: "nhpick-images",
    regions: "ap-northeast-2",
    structure: {
      products: "s3://nhpick-images/products/{productId}/{timestamp}.jpg",
      magazines: "s3://nhpick-images/magazines/{magazineId}/feature.jpg",
      generated: "s3://nhpick-images/generated/{adminId}/{timestamp}.png"
    },
    cdn: "CloudFront (캐싱, 빠른 배포)"
  },
  
  // 옵션 2: Vercel Blob Storage
  blob: {
    pros: ["Next.js 네이티브", "자동 CDN", "간편함"],
    cons: ["비용 증가 가능", "용량 제한 확인 필요"]
  }
}

// 추천: AWS S3 + CloudFront (스케일 대비)
```

#### B. 이미지 업로드 프로세스

```typescript
interface ImageUploadProcess {
  // 1. Presigned URL 발급 (프론트엔드)
  POST /api/v1/admin/images/upload-request
  → { presignedUrl, uploadId }
  
  // 2. 클라이언트 직접 업로드 (S3)
  PUT presignedUrl with multipart/form-data
  
  // 3. 콜백 처리 (S3 → Lambda → DB)
  S3 Event → Lambda (image processing)
  - Resize (thumbnail: 200x200, display: 800x800)
  - Format conversion (WebP)
  - EXIF 제거 (개인정보 보호)
  - CDN 캐시 무효화
  
  // 4. DB 업데이트
  POST /api/v1/admin/images/confirm
  { uploadId, url } → Product.image = url
}
```

#### C. 이미지 최적화

```typescript
// 권장 사항
const imageOptimization = {
  formats: ["WebP", "JPEG fallback"],
  sizes: {
    thumbnail: { width: 200, height: 200 },
    list: { width: 400, height: 400 },
    detail: { width: 800, height: 800 },
    magazine: { width: 1200, height: 800 }
  },
  quality: {
    webp: "75%",
    jpeg: "85%"
  },
  cache: {
    ttl: "30 days",
    sMaxAge: "7 days"
  }
}
```

---

### 8️⃣ 성능 & 캐싱 전략 (중요)

**현황**: "Redis 활용 방안" 추상적

**개선 사항**:

#### A. 캐싱 레이어 설계

```typescript
interface CachingStrategy {
  // L1: 클라이언트 캐시 (브라우저)
  browser: {
    "GET /api/v1/categories": "1hour",
    "GET /api/v1/products/:id": "12hours",
    "GET /api/v1/magazines/:id": "24hours"
  },
  
  // L2: CDN 캐시 (CloudFront)
  cdn: {
    "images/*": "30days",
    "GET /api/v1/products/:id": "1hour",
    "GET /api/v1/weekly-pick": "6hours"
  },
  
  // L3: 애플리케이션 캐시 (Redis)
  redis: {
    // Hot data (자주 조회되는 데이터)
    "categories:tree": "12hours",           // 카테고리 트리 (변경 빈도 낮음)
    "magazine:latest": "6hours",            // 최신 매거진
    "weekly-pick:current": "6hours",        // 현재 WeeklyPick
    "products:trending": "2hours",          // 인기 상품 TOP 10
    
    // User-specific
    "user:{userId}:search_history": "7days",
    "user:{userId}:viewed_products": "30days"
  }
}
```

#### B. 캐시 무효화 전략

```typescript
interface CacheInvalidation {
  // Event-driven invalidation
  events: {
    "product.updated": [
      "DELETE cache:products:{productId}",
      "DELETE cache:products:trending",
      "DELETE cache:search:*"  // 검색 결과 모두 무효화
    ],
    
    "magazine.published": [
      "DELETE cache:magazine:latest",
      "DELETE cache:shopping-malls:*"  // 농축협 정보 갱신
    ],
    
    "weekly-pick.published": [
      "DELETE cache:weekly-pick:current",
      "DELETE cache:products:trending"
    ]
  }
}
```

#### C. 데이터베이스 인덱스 전략

```sql
-- Product 테이블
CREATE INDEX idx_product_shopping_mall ON Product(shoppingMallId);
CREATE INDEX idx_product_category ON Product(categoryId);
CREATE INDEX idx_product_trend ON Product(trend);
CREATE INDEX idx_product_created_at ON Product(createdAt DESC);
CREATE INDEX idx_product_is_active ON Product(isActive);
CREATE INDEX idx_product_region ON Product(region);

-- Analytics 테이블 (시계열 쿼리 최적화)
CREATE INDEX idx_analytics_date ON AnalyticsData(date DESC);
CREATE INDEX idx_analytics_product ON AnalyticsData(productId, date DESC);
CREATE INDEX idx_analytics_mall ON AnalyticsData(shoppingMallId, date DESC);

-- Magazine 테이블
CREATE INDEX idx_magazine_published_at ON Magazine(publishedAt DESC);
CREATE INDEX idx_magazine_shopping_mall ON Magazine(shoppingMallId);

-- 복합 인덱스 (자주 함께 쿼리)
CREATE INDEX idx_product_mall_active ON Product(shoppingMallId, isActive, trend);
CREATE INDEX idx_analytics_product_date ON AnalyticsData(productId, shoppingMallId, date DESC);
```

---

### 9️⃣ 검색 기능 상세화 (중요)

**현황**: "기본 검색 기능" 명시, 구체적 구현 미정

**개선 사항**:

#### A. 검색 전략 (Full-text Search vs Keyword)

```typescript
interface SearchStrategy {
  // 옵션 1: PostgreSQL Full-text Search (추천 for MVP)
  postgresql: {
    pros: ["별도 인프라 불필요", "한글 지원", "저비용"],
    cons: ["복잡한 쿼리", "성능 제한 (고용량)"],
    query: `
      SELECT * FROM Product
      WHERE to_tsvector('korean', name || ' ' || description)
      @@ plainto_tsquery('korean', $1)
      AND isActive = true
      ORDER BY ts_rank(to_tsvector('korean', name || ' ' || description), 
               plainto_tsquery('korean', $1)) DESC
      LIMIT 20
    `
  },
  
  // 옵션 2: Elasticsearch (고급)
  elasticsearch: {
    pros: ["뛰어난 성능", "다양한 분석 기능", "한글 형태소 분석"],
    cons: ["별도 인프라", "복잡성 증가", "비용"]
  }
}

// MVP 선택: PostgreSQL Full-text Search
```

#### B. 검색 필터

```typescript
interface SearchFilters {
  query: string;              // 검색어 (name, description)
  category?: string[];        // 카테고리 (다중 선택)
  region?: string[];          // 지역 (다중 선택)
  priceMin?: number;          // 최저 가격
  priceMax?: number;          // 최고 가격
  trend?: 'new' | 'hot' | 'discount' | 'featured';
  inStock?: boolean;          // 재고 있음만
  certification?: string[];   // 인증 (유기농, GAP)
  sortBy?: 'relevance' | 'price_asc' | 'price_desc' | 'popularity';
  page?: number;
  pageSize?: number;
}
```

#### C. 검색 로깅 (분석용)

```typescript
interface SearchLog {
  id: string;
  query: string;
  filters: SearchFilters;
  resultsCount: number;
  userAgent: string;
  timestamp: Date;
  
  // 분석 용도
  sessionId?: string;         // 사용자 세션 추적
  clickedProductId?: string;  // 검색 후 클릭한 상품
  
  // 이후 트렌드 분석, 검색 추천 개선 등에 사용
}
```

---

### 🔟 Admin 권한 모델 강화 (중요)

**현황**: `permissions` 필드만 있음

**개선 사항**:

```typescript
interface AdminPermissionsEnhanced {
  // 기본 역할
  role: 'mall_owner' | 'system_admin' | 'content_moderator';
  
  // 권한 (세분화)
  permissions: {
    // 콘텐츠 생성
    canCreateContent: boolean;
    canEditContent: boolean;
    canDeleteContent: boolean;
    canPublishContent: boolean;
    
    // 분석 접근
    canViewAnalytics: boolean;
    canExportAnalytics: boolean;
    
    // 상품 관리 (mall_owner만)
    canCreateProducts: boolean;
    canEditProducts: boolean;
    canDeleteProducts: boolean;
    canBulkImportProducts: boolean;
    
    // 시스템 관리 (system_admin만)
    canManageAdmins: boolean;
    canManageCategories: boolean;
    canManageMagazine: boolean;
    canManageWeeklyPick: boolean;
    canViewSystemLogs: boolean;
    canModerateAIContent: boolean;     // AI 콘텐츠 검수
    canManageSyncJobs: boolean;        // 동기화 작업 관리
  };
  
  // 리소스 제약 (할당량)
  quotas: {
    contentGenerationPerDay: number;   // 일일 콘텐츠 생성 횟수
    productsPerMonth: number;          // 월간 상품 추가 한계 (외부 동기화용)
  };
  
  // 감사 추적
  auditLog: {
    actions: string[];                 // 수행한 작업 기록
    lastActivityAt: Date;
    createdIpAddress: string;
  };
}
```

---

### 1️⃣1️⃣ 데이터베이스 선택 가이드 (중요)

**현황**: "SQL (PostgreSQL) vs NoSQL (MongoDB)?" 미결정

**권장**: **PostgreSQL (SQL)** 선택

```typescript
interface DatabaseChoiceReasoning {
  whyPostgreSQL: [
    "1. 정규화된 데이터 모델 (외래키 관계 많음)",
    "2. 트랜잭션 필수 (동기화, 콘텐츠 생성)",
    "3. 복잡한 조인 쿼리 (분석 대시보드)",
    "4. ACID 보장 (데이터 일관성)",
    "5. 한글 Full-text Search 지원",
    "6. 비용 효율성"
  ],
  
  configuration: {
    version: "PostgreSQL 15+",
    extensions: [
      "uuid-ossp (ID 생성)",
      "pgvector (벡터 임베딩, 향후)",
      "pg_trgm (Full-text Search)"
    ],
    backupStrategy: "Daily + point-in-time recovery",
    replication: "read replicas for analytics queries"
  }
}
```

---

### 1️⃣2️⃣ 배포 & 운영 고려사항 (중요)

**현황**: 기술 스택은 명시, 운영 방안 미정

**개선 사항**:

#### A. 환경 변수 관리

```bash
# .env.example
DATABASE_URL=postgresql://user:pass@host:5432/nhpick
REDIS_URL=redis://localhost:6379
AWS_S3_BUCKET=nhpick-images
AWS_REGION=ap-northeast-2

# AI 서비스
OPENAI_API_KEY=sk-...
GOOGLE_GEMINI_API_KEY=...

# 외부 API
NAVER_DATALAB_API_KEY=...
KAMIS_API_KEY=...
WEATHER_API_KEY=...

# 관리자 DB 연동
ADMIN_DB_URL=postgresql://...
ADMIN_DB_SYNC_SCHEDULE=0 0 * * * (Daily midnight)
```

#### B. 모니터링 & 로깅

```typescript
interface MonitoringStrategy {
  logging: {
    tool: "Winston + ELK Stack",
    levels: ["error", "warn", "info", "debug"],
    retention: "30 days",
    critical: [
      "AI generation failures",
      "Sync job failures",
      "Authentication errors",
      "Database connection issues"
    ]
  },
  
  monitoring: {
    tool: "DataDog / New Relic",
    metrics: [
      "API response time (p50, p95, p99)",
      "Database query performance",
      "Cache hit rate",
      "AI API latency",
      "Queue depth (job processing)"
    ],
    alerts: {
      apiLatencyP95: "> 2s",
      errorRate: "> 1%",
      aIAPIErrorRate: "> 5%",
      syncJobFailure: "any failure"
    }
  }
}
```

---

## 📋 구현 체크리스트

### Phase 0: 설계 확정 (1-2주)
- [ ] API 명세 최종 확정
- [ ] 데이터베이스 스키마 설계 (ERD)
- [ ] AI 프롬프트 템플릿 작성
- [ ] Magazine 알고리즘 가중치 결정

### Phase 1: MVP (4-6주)
- [ ] PostgreSQL 세팅 + 마이그레이션 스크립트
- [ ] 기본 CRUD API 구현
- [ ] WeeklyPick 자동 생성 배치 잡
- [ ] 상품 검색 (Full-text)
- [ ] 관리자 로그인
- [ ] Content Studio (텍스트 생성만)

### Phase 2: 고도화 (4-6주)
- [ ] Magazine 자동 생성 배치 잡
- [ ] AWS S3 + 이미지 업로드
- [ ] Redis 캐싱 적용
- [ ] Insight Dashboard (기본 차트)
- [ ] 외부 쇼핑몰 데이터 동기화

### Phase 3: 운영 (2-4주)
- [ ] 모니터링 & 로깅 구축
- [ ] 성능 최적화
- [ ] 보안 감사
- [ ] 배포 자동화 (CI/CD)

---

## 🚨 주의: 실현 불가능한 요소

| 항목 | 문제 | 해결 방안 |
|------|------|---------|
| WeeklyPick 상황 필터 5가지 | 정의되지 않음 | 위 섹션 참고하여 정의 후 구현 |
| Magazine 알고리즘 | 가중치 미정 | 위 섹션 참고하여 가중치 결정 |
| AI 생성 품질 | 기준 없음 | 프롬프트 템플릿 + 자동/수동 검증 |
| 이미지 저장소 | 미정 | S3 + CloudFront 추천 |
| 성능 목표 | 명시되지 않음 | API 응답 < 200ms, cache hit rate > 80% |

---

## 🎯 결론

**현재 스펙의 강점**:
- ✅ 데이터 모델이 잘 설계됨
- ✅ 사용자 여정 명확
- ✅ 비즈니스 로직 이해하기 쉬움

**개선 필요한 부분**:
- ❌ API 명세 부재 → **우선순위 1**
- ❌ 알고리즘 가중치 미정 → **우선순위 1**
- ❌ AI 프롬프트 미정의 → **우선순위 1**
- ⚠️ 데이터 동기화 세부사항 부재 → **우선순위 2**
- ⚠️ 에러 처리 방안 미정 → **우선순위 2**

**다음 액션**:
1. 이 문서를 팀 리뷰
2. "우선순위 1" 항목 먼저 확정
3. 기술 설계 문서(TDD) 작성
4. 구현 시작

---

**작성일**: 2026-06-24  
**버전**: 1.0
