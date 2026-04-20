# 팀모노리스 랜딩페이지 디자인 가이드

## 🎨 전체 디자인 시스템

### 컬러 팔레트
- **Primary**: #2563eb (신뢰감 있는 블루)
- **Secondary**: #f97316 (에너지틱한 오렌지)  
- **Accent**: #8b5cf6 (혁신적인 바이올렛)
- **Gray Scale**: #f8fafc → #0f172a
- **Success**: #22c55e
- **Warning**: #eab308

### 타이포그래피
- **헤드라인**: Pretendard Bold, 36-48px
- **서브헤드**: Pretendard SemiBold, 24-32px
- **본문**: Pretendard Regular, 16px
- **캡션**: Pretendard Regular, 14px

### 아이콘 시스템
- **스타일**: Heroicons 기반 커스터마이징
- **크기**: 16px, 20px, 24px, 32px
- **용도별 컬러**: Primary, Secondary, Gray

### 애니메이션
- **페이드인**: 0.3s ease-out
- **슬라이드**: 0.4s ease-in-out  
- **호버**: 0.2s ease
- **카운팅**: 2s ease-out (숫자)

---

## 📱 반응형 디자인

### 브레이크포인트
- **모바일**: < 768px
- **태블릿**: 768px - 1024px
- **데스크톱**: > 1024px
- **와이드**: > 1440px

### 모바일 최적화
- **햄버거 메뉴**: 3단계 계층 구조
- **스와이프**: 솔루션 카드, 성과 지표
- **세로형 레이아웃**: 2열→1열 변환
- **터치 최적화**: CTA 버튼 48px 이상
- **빠른 로딩**: 이미지 lazy loading

---

## 🏠 메인 페이지 디자인

### 1. Hero Section

#### 레이아웃 구조
```
Desktop (1200px+):
┌─────────────────────┬─────────────────────┐
│ 텍스트 콘텐츠        │ 제품 프리뷰/영상     │
│ - H1 메인 카피      │ - Interactive Demo │
│ - 서브 카피         │ - 또는 Hero Image  │
│ - 듀얼 CTA 버튼     │                   │
└─────────────────────┴─────────────────────┘

Mobile (<768px):
┌─────────────────────┐
│ 제품 프리뷰/영상     │
├─────────────────────┤
│ 텍스트 콘텐츠        │
│ - H1 메인 카피      │
│ - 서브 카피         │
│ - 스택형 CTA 버튼   │
└─────────────────────┘
```

#### 시각적 요소
- **배경**: 미묘한 그라디언트 (블루→바이올렛 5% opacity)
- **비주얼**: 학습 데이터 플로우 애니메이션
  - 점(개인) → 선(연결) → 면(성장) 형태
  - SVG 기반 애니메이션, 3초 순환
- **CTA 버튼**: 
  - codle.io: Primary Blue, 둥근 모서리
  - 해커톤 플랫폼: Secondary Orange, 똑같은 스타일

#### CSS 구현 예시
```css
.hero-section {
  min-height: 80vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  padding: 2rem 4rem;
}

.hero-animation {
  position: relative;
  width: 100%;
  height: 400px;
  background: radial-gradient(circle, rgba(37,99,235,0.1) 0%, transparent 70%);
}

@keyframes data-flow {
  0% { transform: translateX(-100px); opacity: 0; }
  50% { transform: translateX(0); opacity: 1; }
  100% { transform: translateX(100px); opacity: 0; }
}

@media (max-width: 768px) {
  .hero-section {
    grid-template-columns: 1fr;
    text-align: center;
  }
}
```

---

### 2. Vision & Mission

#### 레이아웃 구조
```
┌─────────────────────────────────────────────┐
│                센터 정렬                     │
├─────────────────────────────────────────────┤
│ [교실] → [대학] → [기업] → [채용]            │
│   ↓        ↓        ↓        ↓              │
│ 상세정보  상세정보  상세정보  상세정보         │
└─────────────────────────────────────────────┘
```

#### 인터랙션 디자인
- **4단계 프로세스**: 호버 시 상세 정보 표시
- **연결선**: CSS 기반 애니메이션으로 단계 간 연결 표현
- **아이콘**: 각 단계별 심볼릭 아이콘 (교실=🎓, 대학=🏛️, 기업=🏢, 채용=🎯)

#### CSS 구현
```css
.vision-timeline {
  display: flex;
  justify-content: space-between;
  position: relative;
  margin: 4rem 0;
}

.vision-timeline::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, #2563eb, #8b5cf6);
  z-index: 1;
}

.timeline-item {
  background: white;
  border: 2px solid #2563eb;
  border-radius: 50%;
  width: 80px;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  z-index: 2;
  transition: transform 0.3s ease;
}

.timeline-item:hover {
  transform: scale(1.1);
  box-shadow: 0 8px 24px rgba(37,99,235,0.3);
}

.timeline-detail {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.timeline-item:hover .timeline-detail {
  opacity: 1;
}
```

---

### 3. Solutions Portfolio

#### 카드 레이아웃
```
Desktop:
┌─────────────────┬─────────────────┐
│ codle.io Card  │ 해커톤 플랫폼     │
│ ┌─────────────┐ │ ┌─────────────┐ │
│ │ 스크린샷    │ │ │ 목업 이미지  │ │
│ └─────────────┘ │ └─────────────┘ │
│ 제품 설명       │ 제품 설명       │
│ 주요 지표       │ 핵심 가치       │
│ [체험하기]      │ [베타 신청]     │
└─────────────────┴─────────────────┘
```

#### 상태 표시
- **운영 중 배지**: 녹색 점 + "운영 중" 텍스트
- **Coming Soon 배지**: 주황색 점 + "출시 예정" 텍스트

#### 호버 효과
```css
.solution-card {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.solution-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 32px rgba(0,0,0,0.15);
}

.solution-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #2563eb, #8b5cf6);
}

.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.25rem 0.75rem;
  border-radius: 16px;
  font-size: 0.875rem;
  font-weight: 500;
  margin-bottom: 1rem;
}

.status-live {
  background: rgba(34,197,94,0.1);
  color: #22c55e;
}

.status-coming {
  background: rgba(249,115,22,0.1);
  color: #f97316;
}
```

---

### 4. Market Impact

#### 통계 카드 레이아웃
```
┌─────────┬─────────┬─────────┐
│ 교육혁신 │ 글로벌   │ 비즈니스 │
│ 800개   │ 11개    │ 400%   │
│ 학교    │ 국제학교  │ 성장률   │
└─────────┴─────────┴─────────┘
```

#### 숫자 카운팅 애니메이션
```javascript
// Intersection Observer로 스크롤 진입 감지
const observerOptions = {
  threshold: 0.5,
  rootMargin: '0px 0px -100px 0px'
};

const countUp = (element, target, duration = 2000) => {
  let start = 0;
  const increment = target / (duration / 16);
  
  const animate = () => {
    start += increment;
    if (start < target) {
      element.textContent = Math.floor(start);
      requestAnimationFrame(animate);
    } else {
      element.textContent = target;
    }
  };
  
  animate();
};

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const number = entry.target.dataset.count;
      countUp(entry.target, parseInt(number));
      observer.unobserve(entry.target);
    }
  });
}, observerOptions);
```

#### CSS 스타일
```css
.impact-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin: 4rem 0;
}

.impact-card {
  text-align: center;
  padding: 3rem 2rem;
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  border-radius: 16px;
  position: relative;
}

.impact-number {
  font-size: 3rem;
  font-weight: bold;
  color: #2563eb;
  margin-bottom: 0.5rem;
  font-variant-numeric: tabular-nums;
}

.impact-label {
  font-size: 1.125rem;
  color: #64748b;
  margin-bottom: 1rem;
}

.impact-detail {
  font-size: 0.875rem;
  color: #475569;
  line-height: 1.5;
}
```

---

## 📄 서브 페이지 디자인

### `/about` 페이지

#### 팀 프로필 그리드
```css
.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
  margin: 3rem 0;
}

.team-member {
  text-align: center;
  padding: 2rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  transition: transform 0.3s ease;
}

.team-member:hover {
  transform: translateY(-4px);
}

.member-photo {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  margin: 0 auto 1rem;
  object-fit: cover;
  border: 4px solid #e2e8f0;
}

.member-name {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1e293b;
  margin-bottom: 0.5rem;
}

.member-role {
  font-size: 1rem;
  color: #2563eb;
  margin-bottom: 1rem;
}

.member-bio {
  font-size: 0.875rem;
  color: #64748b;
  line-height: 1.5;
}
```

#### 회사 문화 일러스트레이션
- **근무 방식**: 시계 아이콘 + 13-17시 하이라이트
- **자율성**: 집/오피스 토글 형태 비주얼
- **성장**: 계단 형태 진행 차트

---

### `/solutions` 페이지

#### 제품 데모 섹션
```css
.product-demo {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  margin: 4rem 0;
}

.demo-screen {
  position: relative;
  background: #1e293b;
  border-radius: 8px;
  padding: 2rem;
  overflow: hidden;
}

.demo-screen::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 40px;
  background: #374151;
  border-bottom: 1px solid #4b5563;
}

.demo-content {
  background: white;
  border-radius: 4px;
  height: 300px;
  margin-top: 1rem;
  background-image: url('screenshot.png');
  background-size: cover;
  background-position: center;
}

.feature-tabs {
  display: flex;
  border-bottom: 2px solid #e2e8f0;
  margin-bottom: 2rem;
}

.tab-button {
  padding: 1rem 2rem;
  background: none;
  border: none;
  cursor: pointer;
  font-weight: 500;
  color: #64748b;
  position: relative;
  transition: color 0.3s ease;
}

.tab-button.active {
  color: #2563eb;
}

.tab-button.active::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  right: 0;
  height: 2px;
  background: #2563eb;
}
```

---

### `/careers` 페이지

#### 혜택 아이콘 그리드
```css
.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  margin: 3rem 0;
}

.benefit-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 2rem;
  background: white;
  border-radius: 12px;
  border-left: 4px solid #2563eb;
}

.benefit-icon {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #2563eb, #8b5cf6);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.benefit-content h3 {
  font-size: 1.125rem;
  font-weight: 600;
  color: #1e293b;
  margin-bottom: 0.5rem;
}

.benefit-content p {
  color: #64748b;
  line-height: 1.5;
}
```

---

## 🛠️ 기술적 구현

### 성능 최적화

#### Core Web Vitals
```javascript
// LCP 최적화
const preloadHeroImage = () => {
  const link = document.createElement('link');
  link.rel = 'preload';
  link.as = 'image';
  link.href = '/hero-image.webp';
  document.head.appendChild(link);
};

// CLS 방지
const reserveImageSpace = () => {
  document.querySelectorAll('img').forEach(img => {
    if (!img.width || !img.height) {
      img.style.aspectRatio = '16/9'; // 기본값
    }
  });
};

// FID 개선
const deferNonCriticalJS = () => {
  const scripts = document.querySelectorAll('script[data-defer]');
  window.addEventListener('load', () => {
    scripts.forEach(script => {
      const newScript = document.createElement('script');
      newScript.src = script.dataset.src;
      document.head.appendChild(newScript);
    });
  });
};
```

#### 이미지 최적화
```html
<!-- WebP with fallback -->
<picture>
  <source srcset="hero-image.webp" type="image/webp">
  <source srcset="hero-image.jpg" type="image/jpeg">
  <img src="hero-image.jpg" alt="팀모노리스 Hero Image" loading="lazy">
</picture>

<!-- Responsive images -->
<img 
  srcset="
    product-demo-320.webp 320w,
    product-demo-640.webp 640w,
    product-demo-1024.webp 1024w
  "
  sizes="
    (max-width: 320px) 320px,
    (max-width: 640px) 640px,
    1024px
  "
  src="product-demo-640.webp"
  alt="codle.io 제품 데모"
  loading="lazy"
>
```

### 접근성 (A11y)

#### 키보드 내비게이션
```css
.focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}

.skip-link {
  position: absolute;
  top: -40px;
  left: 6px;
  background: #2563eb;
  color: white;
  padding: 8px;
  text-decoration: none;
  border-radius: 4px;
  transition: top 0.3s;
}

.skip-link:focus {
  top: 6px;
}
```

#### 스크린 리더 지원
```html
<!-- Semantic HTML -->
<main role="main" aria-label="메인 콘텐츠">
  <section aria-labelledby="hero-heading">
    <h1 id="hero-heading">모든 재능이 발견되고 쓰이는 세상을 만듭니다</h1>
  </section>
  
  <section aria-labelledby="solutions-heading">
    <h2 id="solutions-heading">우리의 솔루션</h2>
    <div role="tablist">
      <button role="tab" aria-selected="true" aria-controls="codle-panel">
        codle.io
      </button>
    </div>
  </section>
</main>

<!-- Alt text for complex images -->
<img 
  src="data-visualization.png" 
  alt="800개 학교 도입 현황을 보여주는 막대 그래프. 2023년 200개에서 2024년 800개로 증가"
>
```

### 다크모드 지원

```css
:root {
  --bg-primary: #ffffff;
  --text-primary: #1e293b;
  --border-color: #e2e8f0;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #0f172a;
    --text-primary: #f8fafc;
    --border-color: #334155;
  }
}

.theme-toggle {
  background: none;
  border: 2px solid var(--border-color);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  cursor: pointer;
  transition: all 0.3s ease;
}

body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  transition: background-color 0.3s ease, color 0.3s ease;
}
```

### 애니메이션 라이브러리 통합

#### Framer Motion (React)
```jsx
import { motion, useInView } from 'framer-motion';

const FadeInSection = ({ children }) => {
  const ref = useRef(null);
  const isInView = useInView(ref, { once: true });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, y: 50 }}
      animate={isInView ? { opacity: 1, y: 0 } : { opacity: 0, y: 50 }}
      transition={{ duration: 0.6, ease: "easeOut" }}
    >
      {children}
    </motion.div>
  );
};

const CounterAnimation = ({ target }) => {
  return (
    <motion.span
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      transition={{ duration: 0.5 }}
    >
      <motion.span
        initial={{ scale: 0.8 }}
        animate={{ scale: 1 }}
        transition={{
          type: "spring",
          stiffness: 100,
          damping: 15
        }}
      >
        {target}
      </motion.span>
    </motion.span>
  );
};
```

#### Intersection Observer 기반 애니메이션
```javascript
class ScrollAnimations {
  constructor() {
    this.observerOptions = {
      threshold: 0.1,
      rootMargin: '0px 0px -50px 0px'
    };
    
    this.observer = new IntersectionObserver(
      this.handleIntersection.bind(this),
      this.observerOptions
    );
    
    this.init();
  }
  
  init() {
    const elements = document.querySelectorAll('[data-animate]');
    elements.forEach(el => this.observer.observe(el));
  }
  
  handleIntersection(entries) {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const animationType = entry.target.dataset.animate;
        this.triggerAnimation(entry.target, animationType);
        this.observer.unobserve(entry.target);
      }
    });
  }
  
  triggerAnimation(element, type) {
    switch (type) {
      case 'fadeIn':
        element.classList.add('animate-fade-in');
        break;
      case 'slideUp':
        element.classList.add('animate-slide-up');
        break;
      case 'counter':
        this.animateCounter(element);
        break;
    }
  }
  
  animateCounter(element) {
    const target = parseInt(element.dataset.count);
    const duration = 2000;
    const start = performance.now();
    
    const animate = (currentTime) => {
      const elapsed = currentTime - start;
      const progress = Math.min(elapsed / duration, 1);
      const current = Math.floor(target * this.easeOutCubic(progress));
      
      element.textContent = current.toLocaleString();
      
      if (progress < 1) {
        requestAnimationFrame(animate);
      } else {
        element.textContent = target.toLocaleString();
      }
    };
    
    requestAnimationFrame(animate);
  }
  
  easeOutCubic(t) {
    return 1 - Math.pow(1 - t, 3);
  }
}

// 초기화
document.addEventListener('DOMContentLoaded', () => {
  new ScrollAnimations();
});
```

---

## 📐 구현 체크리스트

### 필수 구현 사항
- [ ] 반응형 레이아웃 (모바일 퍼스트)
- [ ] Core Web Vitals 목표 달성
- [ ] 접근성 AA 등급 준수
- [ ] SEO 메타태그 및 구조화 데이터
- [ ] 이미지 최적화 (WebP, lazy loading)
- [ ] 애니메이션 성능 최적화

### 선택 구현 사항
- [ ] 다크모드 지원
- [ ] PWA 기능
- [ ] 멀티 언어 지원
- [ ] 고급 애니메이션 (Lottie, GSAP)
- [ ] A/B 테스트 준비

### 테스트 항목
- [ ] 크로스 브라우저 테스트
- [ ] 모바일 디바이스 테스트  
- [ ] 스크린 리더 테스트
- [ ] 성능 측정 (Lighthouse)
- [ ] 사용자 테스트 (히트맵, 클릭 추적)