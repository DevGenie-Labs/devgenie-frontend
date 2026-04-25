# devgenie-web CLAUDE.md

## 이 레포가 하는 일

DevGenie의 **React/Next.js 프론트엔드**다.
`devgenie-server` (Spring Boot :8080) 와 HTTPS REST + SSE로 통신한다.
JWT는 Authorization 헤더 Bearer 방식으로 전송한다.

---

## 기술 스택

- React / Next.js + TypeScript
- 상태관리: (미정 — Zustand 또는 React Query 우선 검토)
- SSE: `EventSource` API로 Job/Workspace 상태 실시간 수신
- 인증: JWT → `localStorage` 또는 `httpOnly cookie` (결정 후 통일)
- 폰트: Pretendard (기본), Inter (영문), IBM Plex Mono (코드/로그)

---

## 브랜드 & 디자인 시스템

### 컬러
```
Primary Blue     #2563EB
Primary Hover    #1D4ED8
Secondary Purple #7C3AED
Accent Cyan      #0EA5E9

Background       #F8FAFC
Surface          #FFFFFF
Border           #E2E8F0
Text Primary     #0F172A
Text Secondary   #475569

Dark Background  #0F172A
Dark Surface     #1E293B
```

### Workspace 상태 컬러 (배지/카드에 반드시 이 값 사용)
```
REQUESTED    #3B82F6
PROVISIONING #2563EB
CONFIGURING  #7C3AED
RUNNING      #22C55E
STOPPED      #64748B
FAILED       #EF4444
DELETING     #F59E0B
DELETED      #94A3B8
```

### Job 상태 컬러
```
PENDING   #3B82F6
RUNNING   #2563EB
SUCCESS   #22C55E
FAILED    #EF4444
CANCELED  #64748B
```

### 컴포넌트 규칙
```
Button radius:  10~12px
Card radius:    12~16px / padding: 16~24px / border: #E2E8F0
Badge radius:   999px / padding: 4px 10px / font: 12px
Input height:   40~44px / focus border: #2563EB
Gradient:       #2563EB → #7C3AED (로고, 히어로 영역만)
```

### 타이포그래피
| 타입 | 크기 | Weight |
|------|------|--------|
| H1 | 32px | Bold |
| H2 | 24px | SemiBold |
| H3 | 20px | SemiBold |
| Body Large | 16px | Medium |
| Body | 14px | Regular |
| Caption | 12px | Regular |
| Code | 13~14px | Mono |

---

## 레이아웃 구조

```
Sidebar (240px) + Main Content

Sidebar 메뉴:
- Dashboard
- Workspaces
- Jobs
- Templates
- Admin (ADMIN 권한만 노출)
- Settings
```

---

## 페이지 목록 (MVP)

| 페이지 | 경로 | 설명 |
|--------|------|------|
| 회원가입 | `/register` | 이메일/ID + 비밀번호 폼 |
| 로그인 | `/login` | JWT 발급 |
| 메인 대시보드 | `/dashboard` | 요약 카드 + 최근 Workspace |
| 템플릿 선택 | `/templates` | 카드 리스트, category 필터 |
| Workspace 생성 | `/workspaces/new` | 폼 + 확인 모달 |
| Workspace 목록 | `/workspaces` | 상태 필터, 테이블 |
| Workspace 상세 | `/workspaces/[id]` | 상태, 접속 URL, Job 연결 |
| 생성 현황 | `/workspaces/[id]/status` | SSE로 실시간 상태 표시 |
| 실패 화면 | `/workspaces/[id]/failed` | 에러 메시지 + 재시도 버튼 |
| Job 상세 | `/jobs/[id]` | 상태, Step, 로그 |
| 관리자 대시보드 | `/admin/dashboard` | 전체 현황 (Phase 2) |
| 단체 생성 | `/admin/workspaces/bulk` | CSV 업로드 (Phase 2) |

---

## 핵심 UI 구현 규칙

### SSE 상태 스트리밍
```typescript
// Workspace 생성 후 반드시 SSE로 실시간 상태 반영
const eventSource = new EventSource(
  `/api/v1/workspaces/${workspaceId}/stream`,
  { headers: { Authorization: `Bearer ${token}` } }
);

eventSource.onmessage = (e) => {
  const data = JSON.parse(e.data);
  // status: REQUESTED → PROVISIONING → CONFIGURING → RUNNING
  updateWorkspaceStatus(data);
};
```

### 비동기 요청 처리 패턴
- Workspace 생성/삭제는 202 응답 → jobId 받음 → SSE로 추적
- 202 받으면 "작업 접수됨" UI 즉시 표시, 완료 기다리지 않음

### 에러 처리
```
401 → 로그인 페이지 리다이렉트
403 → 권한 없음 페이지
WORKSPACE-409 (상태 충돌) → 토스트 메시지로 안내
FAILED 상태 → 재시도 버튼 노출
```

### 상태별 UI 필수 구현
모든 페이지는 다음 4가지 상태를 반드시 처리:
- `Loading` — 스켈레톤 또는 스피너
- `Empty` — 빈 상태 안내 문구
- `Error` — 에러 메시지 + 재시도
- `Success` — 실제 데이터 렌더링

---

## API 호출 규칙

```typescript
// 모든 인증 요청에 Bearer 토큰 포함
headers: {
  'Authorization': `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'Accept': 'application/json',
}

// Base URL
const API_BASE = process.env.NEXT_PUBLIC_API_URL; // ex: https://api.devgenie.io
```

---

## 코딩 규칙

- 컴포넌트: PascalCase (`WorkspaceCard.tsx`)
- 훅: camelCase + use prefix (`useWorkspaceStatus.ts`)
- 상수: UPPER_SNAKE_CASE (`WORKSPACE_STATUS_COLOR`)
- 8px Grid 시스템 준수 (margin/padding은 8의 배수)
- 최소 터치 영역: 44px 이상
- 애니메이션: 200~500ms

---

## 빌드 & 실행

```bash
npm install
npm run dev        # 개발 서버
npm run build      # 프로덕션 빌드
npm run lint       # ESLint
```

---

## 연관 레포

- `devgenie-server` — 호출 대상 Spring Boot API 서버 (:8080)
