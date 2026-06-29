# Coding Convention

> 팀 프로젝트의 코드 스타일, 파일 구조, 네이밍, 리뷰 기준을 통일하기 위한 합의 문서입니다.
> 프로젝트 주제가 확정되면 도메인 예시와 폴더 구조는 해당 프로젝트에 맞게 업데이트합니다.

---

## 1. Naming Convention

### 1.1 종합 표

| 대상 | 규칙 | 예시 | 금지 예시 |
| --- | --- | --- | --- |
| 변수 | camelCase | `userList`, `activeIndex` | `user_list`, `UserList` |
| 함수 | camelCase, 동사로 시작 | `calculateTotal`, `fetchUser` | `CalculateTotal`, `totalCalculation` |
| 불리언 변수 | `is` / `has` / `can` / `should` 접두사 | `isOpen`, `hasToken`, `canSubmit` | `open`, `token` |
| 상수: 환경변수, 매직넘버 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_TIMEOUT_MS` | `maxRetryCount` |
| 상수: 객체, 배열, 맵 | camelCase | `statusMap`, `defaultOptions` | `STATUS_MAP` |
| 타입 / 인터페이스 | PascalCase | `UserProfile`, `ApiResponse` | `userProfile`, `IUserProfile` |
| 제네릭 타입 파라미터 | 단일 대문자 또는 PascalCase | `T`, `TData`, `TResult` | `t`, `data` |
| React 컴포넌트 | PascalCase | `UserCard`, `LoginForm` | `userCard`, `user-card` |
| 커스텀 훅 | camelCase + `use` 접두사 | `useAuth`, `useModalState` | `AuthHook`, `modalState` |
| 이벤트 핸들러 | `handle` 접두사 + 동사 | `handleSubmit`, `handleClose` | `submitClick`, `onClickSubmit` |
| 이벤트 핸들러 props | `on` 접두사 + 동사 | `onSubmit`, `onClose` | `handleSubmit` |
| 파일명: 컴포넌트 | PascalCase + `.tsx` | `UserCard.tsx` | `user-card.tsx` |
| 파일명: 유틸, 훅, 타입 | kebab-case + `.ts` | `use-auth.ts`, `date-format.ts` | `useAuth.ts` |
| 파일명: 테스트 | 원본명 + `.spec.ts(x)` | `date-format.spec.ts`, `UserCard.spec.tsx` | `date-format.test.ts` |
| 폴더명 | kebab-case | `user-profile`, `auth-flow` | `userProfile`, `AuthFlow` |
| URL 경로 | kebab-case | `/user-profile` | `/userProfile` |

### 1.2 네이밍 원칙

- 약어는 피합니다. `btn` 대신 `button`, `msg` 대신 `message`, `idx` 대신 `index`를 사용합니다.
- 배열은 복수형, 단일 엔티티는 단수형을 사용합니다.
- 함수는 동사로 시작합니다.
- 불리언 반환 함수는 `is`, `has`, `can`, `should` 중 하나로 시작합니다.

---

## 2. Directory Structure

프로젝트가 Next.js + React + TypeScript 기반일 경우 기본 구조는 다음을 권장합니다.

```txt
src/
├── app/                    # Next.js App Router, 라우팅 전용
│   ├── layout.tsx
│   └── page.tsx
├── domain/                 # 비즈니스 로직, React 의존 금지
├── stores/                 # 전역 상태 관리
├── features/               # 기능별 UI 모듈
├── components/             # 공용 UI 컴포넌트
├── infra/                  # 외부 API, storage, adapter
├── lib/                    # 범용 유틸리티
├── data/                   # 정적 데이터
└── test/                   # 테스트
```

### 구조 원칙

- `domain/`은 React를 import하지 않습니다.
- `features/`는 도메인 또는 기능 단위로 묶습니다.
- `components/`에는 2개 이상의 feature에서 재사용되는 공용 컴포넌트만 둡니다.
- `app/`의 `page.tsx`는 라우팅과 최상위 렌더링만 담당합니다.
- 한 파일에는 가능한 한 하나의 주요 export만 둡니다. 타입 파일은 예외입니다.

---

## 3. TypeScript Convention

### 3.1 타입 선언

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';

interface UserProfile {
  id: string;
  name: string;
  email: string;
}
```

- 합집합, 교차 타입, 유틸리티 타입에는 `type`을 사용합니다.
- 객체 구조를 확장해야 하는 경우 `interface`를 사용합니다.
- `IUser`, `TUser` 같은 접두사는 사용하지 않습니다.

### 3.2 enum 대신 as const 객체

```ts
const USER_ROLE = {
  Admin: 'admin',
  Member: 'member',
  Guest: 'guest',
} as const;

type UserRole = (typeof USER_ROLE)[keyof typeof USER_ROLE];
```

### 3.3 타입 단언

- `any` 사용을 금지합니다. 필요한 경우 `unknown`으로 받고 타입 가드로 좁힙니다.
- 외부 데이터는 Zod 등 런타임 검증 도구로 검증합니다.
- non-null assertion은 `invariant` 같은 명시적 검증 이후에만 사용합니다.

### 3.4 함수 시그니처

```ts
export function formatDate(value: Date): string {
  return value.toISOString().slice(0, 10);
}
```

- export 함수는 반환 타입을 명시합니다.
- 내부 헬퍼 함수는 타입 추론을 허용합니다.
- 함수가 길어지면 역할별 헬퍼 함수로 분리합니다.

---

## 4. React / Next.js Convention

### 4.1 컴포넌트 선언

```tsx
interface UserCardProps {
  name: string;
  onSelect?: () => void;
}

export default function UserCard({ name, onSelect }: UserCardProps) {
  return <button onClick={onSelect}>{name}</button>;
}
```

- `React.FC`는 사용하지 않습니다.
- Props 타입은 컴포넌트 바로 위에 선언합니다.
- 컴포넌트명과 파일명은 일치시킵니다.

### 4.2 Server Component / Client Component

- 기본은 Server Component로 둡니다.
- `'use client'`는 상태, 이벤트, 브라우저 API가 필요한 가장 깊은 컴포넌트에만 선언합니다.
- `domain/`에는 `'use client'`를 선언하지 않습니다.

### 4.3 Hook 규칙

- 커스텀 훅 파일명은 kebab-case로 작성합니다.
- 훅은 조건문 안에서 호출하지 않습니다.
- `useEffect`에서 timer, subscription, event listener를 만들면 cleanup을 반드시 작성합니다.

### 4.4 이벤트 핸들러

```tsx
function handleSubmit() {
  // ...
}

interface FormProps {
  onSubmit: () => void;
}
```

- 컴포넌트 내부 함수는 `handle` 접두사를 사용합니다.
- props로 받는 콜백은 `on` 접두사를 사용합니다.
- 인라인 핸들러는 한 줄 이내로 제한합니다.

### 4.5 조건부 렌더링

- 짧은 조건은 `&&`를 사용합니다.
- 두 가지 분기는 삼항 연산자를 사용합니다.
- 복잡한 분기는 early return으로 분리합니다.
- 중첩 삼항은 사용하지 않습니다.

---

## 5. Tailwind CSS Convention

### 5.1 클래스 순서

```txt
레이아웃 -> 크기 -> 간격 -> 타이포그래피 -> 색상 -> 효과 -> 상태
```

예시:

```tsx
<button className="flex h-10 items-center gap-2 rounded-md bg-blue-600 px-4 text-sm font-medium text-white hover:bg-blue-700" />
```

### 5.2 반응형

- 모바일 퍼스트로 작성합니다.
- 기본값은 모바일 기준, `sm`, `md`, `lg`, `xl` 순서로 확장합니다.

### 5.3 커스텀 클래스

- 유틸리티 클래스로 해결 가능한 경우 커스텀 클래스를 만들지 않습니다.
- 반복되는 조합은 CSS 클래스보다 컴포넌트로 추출합니다.
- Tailwind 동적 클래스는 문자열 템플릿 대신 매핑 객체로 관리합니다.

---

## 6. Import Convention

### 6.1 Import 순서

```ts
// 1. React / Next.js
import { useState } from 'react';
import Image from 'next/image';

// 2. 외부 라이브러리
import { z } from 'zod';

// 3. 내부 절대경로
import { cn } from '@/lib/cn';

// 4. 타입 전용 import
import type { UserProfile } from '@/domain/user/types';

// 5. 같은 feature 내부 상대경로
import { UserAvatar } from './UserAvatar';
```

### 6.2 경로 규칙

- 다른 레이어를 참조할 때는 `@/` 절대경로를 사용합니다.
- 같은 feature 내부에서는 상대경로를 허용합니다.
- 타입만 가져올 때는 `import type`을 사용합니다.

---

## 7. Comment Convention

### 원칙

코드가 "무엇을 하는지"는 코드로 드러내고, 주석은 "왜 그렇게 했는지"를 설명합니다.

```ts
// 나쁜 예: count를 1 증가시킨다.
count += 1;

// 좋은 예: 첫 페이지는 서버에서 이미 렌더링되므로 클라이언트 요청에서는 제외한다.
const nextPage = page + 1;
```

### TODO / FIXME

```ts
// TODO(담당자): 설명
// FIXME(담당자): 설명
```

---

## 8. Error Handling Convention

- 빈 `catch`는 금지합니다.
- 복구할 수 없는 에러는 다시 throw합니다.
- 도메인 에러는 커스텀 에러 클래스로 분리합니다.
- 사용자에게 보여줄 메시지와 개발자 로그를 구분합니다.

```ts
try {
  await submitForm();
} catch (error) {
  console.error('[SubmitForm]', error);
  throw error;
}
```

---

## 9. 기타 합의사항

### console

- `console.log`는 커밋하지 않습니다.
- 임시 디버깅 로그는 커밋 전에 제거합니다.
- 필요한 로그는 `console.debug`, `console.error` 또는 별도 logger를 사용합니다.

### 매직 넘버

```ts
const MAX_RETRY_COUNT = 3;
const API_TIMEOUT_MS = 5000;
```

반복 사용되거나 의미가 있는 숫자는 상수로 추출합니다.

### Early Return

```ts
function submit(value: string) {
  if (!value) return;
  if (value.length < 2) return;

  // main logic
}
```

### 함수 길이 가이드

| 유형 | 권장 상한 | 초과 시 |
| --- | --- | --- |
| 순수 함수 | 30줄 | 헬퍼 함수로 분할 |
| React 컴포넌트 | 80줄 | 하위 컴포넌트 추출 |
| 커스텀 훅 | 40줄 | 헬퍼 훅으로 분리 |
| 테스트 케이스 1개 | 20줄 | fixture 또는 factory 추출 |

---

## 10. Tooling

| 도구 | 역할 | 설정 파일 |
| --- | --- | --- |
| ESLint | 코드 품질, import 순서, no-console | `eslint.config.js` |
| Prettier | 코드 포맷팅 | `.prettierrc` |
| prettier-plugin-tailwindcss | Tailwind 클래스 자동 정렬 | `.prettierrc` |
| Husky + lint-staged | 커밋 전 검증 | `.husky/`, `package.json` |
| TypeScript strict | 타입 안전성 | `tsconfig.json` |

### Prettier 기본 설정

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "arrowParens": "always",
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

---

> 이 문서는 프로젝트 진행 중 팀 합의를 거쳐 업데이트할 수 있습니다.
> 변경 시 `docs: 컨벤션 문서 수정 (#이슈번호)` 형식으로 기록합니다.

