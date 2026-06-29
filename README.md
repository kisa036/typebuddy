# MBTI 시너지 영어 학습 에이전트

당신의 MBTI 성향에 맞춰 AI 에이전트가 맞춤형 영어 학습을 제공하는 모바일 웹 MVP입니다.

## 실행 방법

### 1. 의존성 설치
```bash
npm install
```

### 2. 개발 서버 실행
```bash
npm run dev
```
브라우저에서 http://localhost:3000 접속

### 3. 빌드 (배포용)
```bash
npm run build
npm start
```

---

## 사용 방법

### 화면 1 – 온보딩
- 닉네임, 직업, 관심사 태그 최대 5개 선택
- 3가지 밸런스 게임으로 MBTI(E/I, F/T, J/P) 성향 스캔

### 화면 2 – 에이전트 매칭
- 성향 분석 후 AI 에이전트 "아서(Arthur)" 매칭
- 궁합도 카드 확인 후 채팅 시작

### 화면 3 – 1:1 채팅
- 상단 ⚡ 버튼으로 **OpenAI API 키 입력** (sk-...)
- 아서가 제시한 주제에 **영어로 답변** 입력
- AI가 [원문 → 교정 포인트 → 업그레이드 문장] 구조로 피드백 제공

> **API 키**: 브라우저 세션에만 저장, 서버 미전송

---

## 폴더 구조

```
mbti-english-agent/
├── app/
│   ├── layout.tsx          # 루트 레이아웃
│   ├── page.tsx            # 화면 오케스트레이터
│   └── globals.css         # 전역 스타일
├── components/
│   ├── OnboardingScreen.tsx # 화면 1: 온보딩
│   ├── MatchingScreen.tsx   # 화면 2: 에이전트 매칭
│   └── ChatScreen.tsx       # 화면 3: 채팅
└── lib/
    ├── types.ts             # 타입 및 공유 데이터
    └── openai.ts            # OpenAI API 유틸
```

---

## 기술 스택
- **Next.js 14** (App Router)
- **Tailwind CSS** (다크 모드 커스텀 팔레트)
- **Lucide React** (아이콘)
- **OpenAI GPT-4o-mini** (프론트엔드 직접 호출)
