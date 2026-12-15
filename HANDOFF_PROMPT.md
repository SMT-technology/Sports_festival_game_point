# 체육대회 점수 관리 시스템 — 인수인계 프롬프트

이 문서는 새로 작업에 투입되는 선생님이 **Claude Code(또는 claude.ai의 코딩 세션)를 열고 이 문서를 첫 메시지로 붙여넣으면**, Claude가 이 프로젝트의 구조와 지금까지의 설계 결정을 빠르게 파악해서 바로 이어서 작업할 수 있도록 만든 브리핑입니다. 아래 내용을 그대로 Claude에게 전달하세요.

---

## 1. 이 프로젝트가 뭔가요

학교 체육대회(운동회)의 반별 점수를 입력·집계·공개하는 웹 시스템입니다. 원래는 신도중학교 한 학교 전용이었다가, **여러 학교가 하나의 시스템을 같이 쓸 수 있는 멀티 테넌트 구조**로 전환되었습니다. 지금은 서민택 선생님이 "총괄자(super_admin)"로서 여러 학교(현재 신도중/진관중 등)를 등록·관리하고, 각 학교의 체육부장 선생님이 "관리자(admin)"로 자기 학교 화면에서 반/종목/점수를 운영합니다.

**역할 3단계**
- **총괄자 (super_admin)**: 특정 학교에 속하지 않음(`school_id = null`). 학교를 새로 만들고, 각 학교 관리자 계정을 발급/수정하고, 학교별 현황을 읽기 전용으로 보거나 필요하면 그 학교 관리자로 직접 로그인해서 들어갈 수 있음.
- **관리자 (admin)**: 학교별 체육부장. 반/종목 관리, 점수 관리, 교사 계정 발급, 사이트 설정(로고/제목/날씨 위치 등), 순위·응원상 공개 여부를 담당.
- **교사 (teacher)**: 이름 + 4자리 숫자 비밀번호로 로그인(진짜 이메일 계정이 아니라 학교별로 합성된 이메일을 내부적으로 씀). 담당 종목 점수 입력, 응원점수 지급, 결과 보기만 가능.

## 2. 기술 스택 & 배포

- **Next.js 16 (App Router, Turbopack)**, React 19, TypeScript, Tailwind CSS 4.
- **Supabase** (Postgres + Auth + Realtime) — `@supabase/ssr` + `@supabase/supabase-js` v2를 그대로 씀. **중요**: 클라이언트 생성 시 `Database` 제네릭을 의도적으로 안 붙였습니다(타입 추론 버그 회피 목적, `src/lib/supabase/client.ts`·`server.ts`의 주석 참고). 그 말은 `tsc`가 컬럼명 오타를 못 잡아준다는 뜻이라, Supabase 쪽 코드는 특히 꼼꼼히 봐야 합니다.
- **Vercel**에 배포. `claude/sports-day-scoring-app-5sjbcp` 브랜치에 푸시하면 자동 배포됩니다.
- DB 마이그레이션은 **자동 실행되는 시스템이 없습니다.** `supabase/migrations/000N_*.sql` 파일을 새로 만들면, 사용자가 Supabase 대시보드의 **SQL Editor**에 직접 붙여넣어 실행해야 적용됩니다. 그래서 마이그레이션을 만들 때마다:
  1. `supabase/migrations/00NN_설명.sql` 새 파일 생성 (번호는 마지막 파일 +1).
  2. `supabase/full_schema.sql`(새 프로젝트를 한 번에 세팅할 때 쓰는 통합본)도 **같이** 최신 상태로 갱신 — 헤더 주석의 "0001~00NN" 범위 숫자도 같이 바꿔야 함.
  3. 사용자에게 새 마이그레이션 파일을 전달하고(`SendUserFile` 또는 채팅 코드블록), SQL Editor에서 실행해달라고 안내.
  4. **마이그레이션 파일에 절대 진짜 비밀값을 하드코딩하지 말 것** — 저장소가 깃허브에 올라가 있어서, 비밀값이 필요하면 `encode(gen_random_bytes(n), 'hex')`처럼 DB가 실행 시점에 직접 생성하게 할 것 (`app_secrets.public_results_token`, `provisioning_secret.secret` 참고).

## 3. 핵심 설계: 멀티 테넌시

하나의 Supabase 프로젝트 + Postgres RLS로 학교별 데이터를 분리합니다(학교마다 별도 프로젝트를 쓰는 게 아님 — 계정 생성 문턱을 낮추려는 의도적 선택).

- `schools` 테이블: `id, slug, name, created_at`. RLS로 공개 조회 허용(로그인 전 화면이 학교 이름을 보여줘야 해서).
- `profiles.school_id`: teacher/admin은 필수, super_admin은 `null`.
- 거의 모든 데이터 테이블(`classes, events, event_locations, scores, cheer_awards, score_audit_log, app_settings, app_secrets, school_archives`)에 `school_id` 컬럼이 있고, RLS 정책이 `school_id = current_school_id() or is_super_admin()` 패턴으로 되어 있습니다.
- 헬퍼 함수: `current_school_id()`(로그인한 사람의 학교), `is_admin()`, `is_super_admin()` — 전부 `security definer stable`.
- **중요한 이득**: 로그인된 사용자가 school_id 필터 없이 `.from("classes").select("*")`만 호출해도 RLS가 알아서 자기 학교 것만 돌려줍니다. 그래서 교사/관리자 화면 대부분의 쿼리 코드에는 명시적 school_id 필터가 없습니다 — **이건 버그가 아니라 의도입니다.**
- **서비스 롤 키(createAdminClient)를 쓰는 곳**(RLS를 우회하므로 반드시 직접 school_id를 검증/필터해야 함): `/api/super/*` 전체, `/api/admin/teachers/*`, `/api/logo-proxy`, `/api/cron/keepalive`, `src/lib/publicResults.ts`, `src/lib/settings.ts`의 `getPublicBranding()`.
- **보안 하드닝 이력** (`0028`, `0031` 마이그레이션 참고): `profiles.school_id`를 본인이 못 바꾸게 막는 트리거, `scores/cheer_awards`의 class_id·event_id가 진짜 같은 학교 소속인지 검증하는 트리거, 회원가입 메타데이터(role/school_id)를 발급 비밀값 없이는 못 믿게 만든 `handle_new_user()`, `app_settings` 전체공개 조회를 "내 학교 것만"으로 좁힌 것 등. **새 기능을 짤 때 이 가드들을 우회하는 코드를 쓰지 않도록 주의.**

## 4. 로그인 플로우

- `/login/<slug>` — 학교별 로그인 화면(교사/관리자 탭). `src/app/login/[slug]/page.tsx`가 slug로 학교를 찾고 `getPublicBranding()`(서비스 롤, RLS 우회)으로 로고/제목을 가져와서 `LoginForm`에 넘김.
- 루트 `/login` — **총괄자 전용** 로그인(이메일+비밀번호만, 학교 탭 없음).
- `src/proxy.ts`(미들웨어)가 역할별 접근을 가드: super_admin은 `/super`, `/api/super`만, 그 외 역할은 `/admin`을 admin만, 등등. 새 공개(비로그인) API 라우트를 만들면 `PUBLIC_PATHS` 배열에 꼭 추가해야 함(안 그러면 로그인 화면으로 리다이렉트되어 API가 아예 안 돌아감).
- 교사 이메일은 `nameToTeacherEmail(schoolId, name)`로 합성(학교ID를 해시에 포함해서 다른 학교 동명 교사와 충돌 안 나게 함).

## 5. 지금까지 구현된 주요 기능

**총괄자 화면 (`/super/schools`)**
- 학교 목록(로고 썸네일 클릭으로 로고 변경, 로그인 주소, 관리자 계정, 최근 활동 실시간 표시, 생성일).
- 학교 추가(이름/slug/로고 + 첫 관리자 계정 자동 생성 + 기본 반/장소 시딩).
- 관리자 계정 이름/이메일/비밀번호 수정.
- **"🛠️ 관리자로 로그인"**: 총괄자가 특정 학교 관리자 세션으로 실제 로그인되는 기능(Supabase `generateLink` 매직링크 + `verifyOtp`로 세션을 통째로 바꿔치기 — RLS를 우회하는 게 아니라 "진짜 그 관리자가 로그인한 것"과 똑같이 동작해서 안전함). **주의**: 브라우저 쿠키는 탭 간에 공유되므로, 같은 브라우저에서 두 학교를 동시에 "관리자로 로그인"하면 세션이 서로 덮어씀 — 동시에 두 학교를 보려면 시크릿 창을 따로 써야 함. 이 상태에서는 NavBar에 실제 관리자 이름 대신 "총괄자 서민택"이 표시되고 이메일 등 개인정보는 숨김.
- 학교별 읽기 전용 현황 화면(`/super/schools/[id]`) + CSV 내보내기 + "보관 후 초기화"(연도별 리셋, 원자적 DB 함수 `archive_and_reset_school`) + 학교 삭제(위험 구역).

**관리자 화면 (`/admin/*`)**
- 반 관리: 학년별 반 추가/삭제/모두삭제 + **"학년 관리" 탭**(학교가 일부 학년만 운영할 수도 있어서, 1/2/3학년을 켜고 끌 수 있음 — `app_settings.active_grades`. 반이 있는 학년은 못 끔, 최소 1개 학년은 항상 켜져 있어야 함).
- 종목 관리: 순위/통과실패/직접입력/단계별 채점 방식, 대상 학년(활성 학년 기준), 장소별 그룹핑·드래그 순서 변경.
- 점수 관리, 교사 계정 발급/승격/강등.
- 결과 관리: 순위 공개/응원상 공개 토글(기본은 비공개 — 발표 때 수동으로 공개하는 설계. 버그 아님), 종목별 제출 현황.
- 설정: 대회 이름/부제, 로고·시간표 이미지(구글 드라이브 공유링크 → `driveShareLinkToDirectUrl()`로 썸네일 API 주소 변환), 날씨 위치, 공개 결과 링크 토큰.

**학생/교사 화면**: 입력(`/input`), 응원점수(`/cheer`), 결과(`/results`) — 전부 학년 선택은 **실제 존재하는 반의 학년만** 자동으로 보여줌(하드코딩 아님).

**공개 결과 링크** (`/public-results/[token]`): 로그인 없이 보는 화면. 토큰으로 학교를 찾아서(`app_secrets.public_results_token`) 서비스 롤로 직접 조회. 순위/응원상이 비공개면 해당 데이터를 아예 비워서 내려보냄(네트워크 탭을 봐도 안 새어나감).

**로고 기반 배경색**: 로그인 화면·NavBar가 학교 로고 색을 뽑아 그라디언트를 입힘(`useAccentColor`). 구글 드라이브 이미지는 CORS 때문에 브라우저가 직접 픽셀을 못 읽어서, `/api/logo-proxy`(서버가 대신 받아와 같은 출처로 돌려줌)를 거침.

**Supabase 자동 일시정지 방지**: 무료 프로젝트가 장기간 비활동 시 멈추는 문제 때문에, `vercel.json`의 Cron Job이 3일에 한 번 `/api/cron/keepalive`를 호출해서 가벼운 쿼리를 날림(`CRON_SECRET` 환경변수로 인증).

## 6. 코딩 컨벤션 / 지켜야 할 패턴

- **항상 `npx eslint .` 와 `rm -rf .next && npm run build`를 돌려서 클린한지 확인** 후에 커밋. 이 저장소는 `tsc`가 Supabase 쿼리의 타입 오류를 못 잡아주므로 더 중요함.
- 커밋 메시지는 한글, "무엇을 왜 바꿨는지" 위주로 간결하게. 커밋 전 `git status --porcelain`으로 의도한 파일만 바뀌었는지 확인.
- UI 변경을 눈으로 확인해야 할 때: `src/app/preview-*/page.tsx`에 가짜 데이터로 렌더하는 임시 라우트를 만들고, `src/proxy.ts`의 `PUBLIC_PATHS`에 그 경로를 임시로 추가하고, 더미 `.env.local`(placeholder 값)을 만들어서 `npm run dev` 띄운 뒤 Playwright로 스크린샷 → **확인 끝나면 반드시 전부 원복**(프리뷰 라우트 폴더, proxy.ts 수정, `.env.local` 전부 삭제하고 `git status --porcelain`으로 의도한 파일만 남았는지 재확인). 이 세션 내내 실제로 이 패턴을 반복 사용했음.
- 마이그레이션은 **파괴적 변경(테이블 truncate 등)이면 특히 사용자에게 명확히 경고**하고 SQL Editor에서 직접 실행하게 할 것 — 절대 내가 직접 Supabase에 접속해서 실행할 방법이 없음(서비스 롤 키 등 실제 자격증명이 이 작업 세션에는 없음).
- 서비스 롤 키(`createAdminClient()`)를 쓰는 모든 API 라우트는 반드시 호출자 권한을 먼저 검증(`requireAdminApi()` / `requireSuperAdminApi()`, `src/lib/adminGuard.ts`)하고, school_id를 명시적으로 필터링할 것.

## 7. 알아두면 좋은 과거 이슈들

- Supabase 무료 프로젝트가 가끔 자동 일시정지됨 → 대시보드에서 "Restore project" 누르면 됨(이제 Cron keepalive로 완화됨).
- 구글 드라이브 "공유" 링크를 그대로 `<img src>`에 넣으면 안 뜸 — 반드시 `driveShareLinkToDirectUrl()`로 변환(`thumbnail?id=...&sz=w...` 형식).
- Vercel Runtime Logs가 `/api/super/*` 라우트 302/307 리다이렉트 버그를 찾는 데 결정적이었음(프록시의 `/super` prefix 체크가 `/api/super`를 못 잡던 버그, 이미 수정됨).

## 8. 시작하기 전에 확인할 것

- 이 저장소를 clone하고, Supabase 프로젝트 URL/키(`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`)는 **총괄자(서민택 선생님)에게 직접 요청**하세요 — 이 문서에는 일부러 안 적었습니다.
- 작업 시작 전에 `supabase/full_schema.sql` 맨 위 주석에서 지금 몇 번 마이그레이션까지 적용된 통합본인지 확인하고, 실제 운영 DB도 그 번호까지 적용돼 있는지 총괄자에게 확인하세요(수동 실행 구조라 어긋날 수 있음).
- 작업은 `claude/sports-day-scoring-app-5sjbcp` 브랜치에서 계속하고 있습니다. 새 브랜치로 작업하고 싶으면 총괄자와 먼저 상의하세요.

---

*이 문서는 2026년 기준 작업 이력을 바탕으로 작성되었습니다. 실제 코드와 다른 부분이 있으면 코드가 우선입니다 — 특히 `supabase/full_schema.sql`과 `src/proxy.ts`, `src/lib/auth.ts`를 먼저 읽어서 최신 상태를 확인하세요.*
