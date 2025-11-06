Welcome to the dev-letter wiki!

  - 개요
    Dev Letter는 AI가 생성하는 개발자 뉴스레터를 중심으로, 면접 질문 데모와 국내 테크 블로그 모음까지 제공하는 Next.js 15 기반 서비스입니다. 구독자는 관심사를
    선택해 맞춤형 콘텐츠를 이메일로 받아보고, AI가 생성한 질문 데모와 테크 블로그 링크도 활용할 수 있습니다.
  - 아키텍처
      - Next.js 15 (App Router) + React 19 + TypeScript
      - Tailwind CSS로 스타일링, @headlessui/react로 애니메이션/전환 구성
      - Prisma + PostgreSQL로 구독자/뉴스레터/발송 로그 관리
      - Resend로 확인 및 뉴스레터 이메일 발송, React Email로 템플릿 랜더링
      - Google Generative AI SDK를 통해 Gemini 2.0 Flash 모델에 질문 생성 요청 (현재 일부 데모는 샘플 데이터 제공)
  - 핵심 기능
      - 뉴스레터 구독: /api/subscribe가 구독자 정보를 저장하고 확인 메일을 발송
      - AI 질문 생성 데모: /demo 페이지에서 주제를 입력하면 면접 질문을 생성 (실배포 대비 샘플 데이터 반환 중)
      - 테크 블로그 큐레이션: /tech-blogs에서 국내 주요 IT 기업 기술 블로그를 모아 제공
      - Tech Carousel: 사용 스택 아이콘을 무한 캐러셀로 노출하여 시각적 소개
  - 데이터 모델
      - Subscriber: 이메일, 관심사 배열, 최근 발송 시점(lastSentAt), 선호 발송 시간(preferredSendTime)
      - NewsletterIssue: 카테고리, 제목, 질문 배열, 발행/예약/발송 시점, 상태(DRAFT|SCHEDULED|SENT)
      - IssueDelivery: 구독자별 발송 로그, 상태(PENDING|SENT|FAILED), 실패 사유
      - Prisma 마이그레이션 20250801120000_phase1_newsletter가 새 모델과 enum을 정의하며, npm run seed:newsletter로 카테고리별 샘플 이슈를 생성할 수 있음
  - 개발 환경
      - .prettierrc.json, .editorconfig, .vscode/settings.json으로 2칸 스페이스, 더블 쿼트, 세미콜론, LF 줄바꿈 등 포맷 규칙을 고정
      - VS Code 권장 확장: ESLint, Prettier
      - 주요 스크립트
          - npm run dev / npm run build / npm run start
          - npm run seed:newsletter, npm run analyze:subs, npm run lint, npm run lint:svg
  - 추가 문서
      - docs/phase-*.md: Phase별 설계 노트와 실행 방법
      - docs/editor-setup.md: 로컬 포맷팅/에디터 가이드
      - .gemini/styleguide.md: 자동 코드 리뷰 시 준수할 리뷰 가이드
      - README: 프로젝트 소개, 설정 방법, API/페이지 요약, 포맷팅 안내 등 종합 문서
      - TODO.md: Phase별 작업 체크리스트 및 진행 상황