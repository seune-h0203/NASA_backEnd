# TAMMY FE ↔ BE API 매핑 검증 최종 보고서

## 1. 검증 환경

- **Backend:** `NASA_backEnd-main` — TSOA + Express + Prisma(MariaDB adapter)
  - `npm install --ignore-scripts`
  - `tsoa spec-and-routes` 수동 생성
  - `.env` 작성 (`JWT_SECRET`, `USE_MOCK=true`)
  - `tsx src/app.ts`로 실제 기동
  - `http://localhost:3000` 응답 확인
- **Frontend:** Vite dev server — `http://localhost:5173`
  - CORS whitelist와 일치하는 포트로 정정 구동
- **DB:** MariaDB/MySQL 서버 및 Docker가 검증 환경에 설치되어 있지 않아 실제 DB 연결 불가
  - `127.0.0.1:3306 ECONNREFUSED`
  - pool timeout 약 10초
  - DB를 사용하는 모든 endpoint는 `⏸`로 분류
  - 연결 시도 자체는 실제 수행하여 DB 단계에서 막히는 것을 확인
- **AI 서버:** 별도 `tammy-ai-server` 미기동
  - `USE_MOCK=true`로 `MockAiService` / `MockAuthService` 주입
  - AI/소셜 인증 의존 로직은 우회
  - Chat/Food 서비스는 메시지 저장 및 사용자 조회에 DB를 직접 사용하므로 최종적으로 DB 단계에서 동일하게 차단

---

## 2. 핵심 발견 — 구조적 문제

### 2.1 `/api/v1` prefix 누락 및 포트 불일치

`client.ts`의 `BASE_URL` 기본값이 `http://localhost:8080`이었으나 실제 Backend는 `PORT=3000`이며, `config.api.prefix="/api/v1"` 하에서 라우팅된다.

따라서 별도 환경 설정 없이 두 프로젝트를 실행하면 실 API 호출이 처음부터 Backend에 연결되지 않는 구조였다.

**수정:**

```text
http://localhost:3000/api/v1
```

로 `BASE_URL` 기본값 수정.

### 2.2 JWT Authorization 헤더 누락

`client.ts`의 `http()`는 `localStorage['accessToken']`을 읽어 Bearer Token으로 전송하도록 되어 있으나, 실제 앱에서 사용하는 로그인 흐름(`useAuth → api/auth.ts`)은 로컬 mock 방식이라 해당 키가 채워지지 않는다.

그 결과 실제로 실행되는 3개 API 호출:

- `chat/message`
- `food-vision/scan`
- `dashboard/summary`

은 실제 Backend 호출 시 인증 헤더 없이 `401`을 받는 구조였다.

`localStorage`에 mock token을 주입해 재현한 결과 인증 게이트를 통과하고 이후 DB 단계에서 `500(pool timeout)`이 발생하는 것을 확인했다.

**판단:** URL 매핑은 수정 가능했으나, 실제 로그인/인증 아키텍처를 `mock auth → real backend auth`로 전환하는 것은 별도 범위이므로 이번 검증에서는 미해결 상태로 남김.

### 2.3 Response 구조 불일치

`POST /food-vision/scan`의 실제 Backend response:

```json
{
  "scanEngine": "...",
  "detectedFoods": [
    {
      "foodName": "...",
      "calories": 0,
      "carbs": 0,
      "protein": 0,
      "fat": 0
    }
  ]
}
```

기존 FE는 최상위에 다음 구조가 있다고 가정하고 있었다.

```text
food
calories
carbohydrate
protein
fat
```

따라서 실제 Backend response가 정상적으로 반환되더라도 FE에서 값이 `undefined`가 될 구조적 문제가 있었다.

**수정:** `FoodVisionScanResponse.detectedFoods[]`를 합산하여 기존 `NutritionData`로 변환하도록 수정.

### 2.4 FE가 존재하지 않는 메서드 호출

`Exercise.tsx`에서 `api.getExercisePlan(...)`을 호출했으나 `client.ts`에 해당 메서드가 없었고, Backend에도 운동 추천 Controller가 존재하지 않았다.

**수정:** 존재하지 않는 API 호출을 제거하고 현재 화면의 로컬 mock plan을 사용하도록 수정.

---

## 3. 적용한 수정

| 파일 | 수정 내용 |
|---|---|
| `src/api/client.ts` | `BASE_URL` 기본값을 `http://localhost:3000/api/v1`로 수정 |
| `src/api/client.ts` | `analyzeFood()`가 실제 `FoodVisionScanResponse.detectedFoods[]`를 합산해 `NutritionData`로 매핑하도록 수정 |
| `src/api/client.ts` | `login()` / `getMe()` 응답 타입을 잘못된 `UserProfile`에서 `AuthUserProfile` / `MeProfile`로 수정 |
| `src/types.ts` | `AuthUserProfile`, `MeProfile`, `FoodVisionScanResponse`, `DetectedFoodItem` 타입 추가 |
| `src/screens/Exercise.tsx` | 존재하지 않는 `api.getExercisePlan()` 호출 제거 및 로컬 mock plan 사용 |

### 수정 후 검증

- `tsc -b --noEmit` → **0 errors**
- 수정 전 3개 pre-existing TypeScript 오류도 모두 해소
- 실브라우저 Network 탭에서 3개 API 호출 재검증
- 모두 `http://localhost:3000/api/v1/...`로 정확히 도달
- Authorization 헤더가 없을 경우 `401` 확인
- mock token 주입 후 인증 게이트 통과
- 이후 DB 연결 단계에서 `500(pool timeout)` 확인

**결론:** URL/endpoint 매핑 자체는 수정 후 정상이며, 최종 DB 성공 여부는 MariaDB 미구성 환경 때문에 확인할 수 없었다.

---

## 4. 전체 API 매핑표

| Endpoint | Method | Backend | Frontend 호출 위치 | Request | Response | 인증 | 실제 테스트 | 결과 | 문제 | 수정 |
|---|---|---|---|---|---|---|---|---|---|---|
| `/auth/signup` | POST | `AuthController.ts:28` | 없음 | `{email,password,nickname,gender?,age?}` | `ApiResponse<UserLoginResponse>` | 불필요 | 필드 누락 → 400 정상 / 정상 body → 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/auth/login` | POST | `AuthController.ts:37` | `client.ts` (미사용) | `{email,password}` | `{user,accessToken,refreshToken}` | 불필요 | 500 DB | ⭕/⏸ | UI에서 미호출, 응답 타입 오류 | 타입 수정 |
| `/auth/social-login` | POST | `AuthController.ts:46` | 없음 | `{provider,token,nickname?}` | 동일 | 불필요 | 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/auth/refresh` | POST | `AuthController.ts:55` | 없음 | `{refreshToken}` | `{accessToken,refreshToken}` | 불필요 | 가짜 token → 401 정상 | ⭕ | FE 호출 코드 없음 | - |
| `/auth/withdraw` | POST | `AuthController.ts:64` | 없음 | `{reason?}` | `{success,message}` | JWT | mock JWT → 500 DB / 무인증 → 401 정상 | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/auth/withdraw` | DELETE | `AuthController.ts:74` | 없음 | 동일 | 동일 | JWT | 동일 로직, 코드상 확인 | ⭕ | FE 호출 코드 없음 | - |
| `/chat/message` | POST | `ChatController.ts:19` | `useChat.ts:35` | `{messageText}` | `{reply,motionTag,gainedFuel,currentFuel,emotion?}` | JWT | prefix 오류 → 수정 / 무헤더 401 / mock header → 500 DB | ⚠️→⏸ | URL prefix/port, JWT 헤더 | URL 수정 |
| `/chat/messages/{id}` | DELETE | `ChatController.ts:32` | 없음 | path: `messageId` | `ApiResponse<null>` | JWT | mock header → 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/chat/messages/{id}/undo` | POST | `ChatController.ts:45` | 없음 | path: `messageId` | `ApiResponse<null>` | JWT | 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/food-vision/scan` | POST | `FoodController.ts:20` | `Food.tsx:42` | multipart: `file, mealType` | `{scanEngine,detectedFoods[]}` | JWT | prefix 오류 → 수정 / 무헤더 401 / mock → 500 DB | ❌→⏸ | URL 및 response 구조 불일치 | 수정 |
| `/food-log/confirm` | POST | `FoodController.ts:33` | 없음 | `{mealType,foods?,foodName?,intakeGram?,...}` | `{mealId,earnedFuel,totalCalories}` | JWT | mock → 500 DB | ⭕/⏸ | FE 버튼은 local state만 갱신 | - |
| `/notifications/push-token` | POST | `NotificationController.ts:22` | 없음 | `{deviceToken,deviceType?}` | `{userId,deviceToken,success,message}` | JWT | mock → 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/quick-log` | POST | `QuickLogController.ts:18` | 없음 | `{category,amount?,emotionType?,journalContent?,exerciseName?,durationMinutes?}` | `{logId,category,earnedFuel,totalFuel}` | JWT | 정상값 → 500 DB / amount:-1 → 400 정상 | ⭕/⏸ | FE quick button은 local hook 사용 | - |
| `/planet-travel/start` | POST | `TravelController.ts:27` | 없음 | `{planetType,fuelSpent}` | `{travelId,travelResultId,remainingFuel,status}` | JWT | mock → 500 DB | ⭕/⏸ | FE Travel은 local GSAP 연출 | - |
| `/planet-travel/state` | GET | `TravelController.ts:41` | 없음 | - | `TravelStateInfoResponse` | JWT | mock → 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/travel-results/{id}` | GET | `TravelController.ts:52` | 없음 | path: `travelResultId` | `TravelResultDetailInfo` | JWT | mock → 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| `/dashboard/summary` | GET | `TravelController.ts:67` | `useReportService.ts:49` | - | `{calorieTrends,nutritionBalance,weeklyWorkoutCompletedDays}` | JWT | prefix 오류 → 수정 / 401 / mock → 500 DB | ❌→⏸ | URL 누락 | URL 수정 |
| `/reports/sse/{jobId}` | GET (SSE) | `TravelController.ts:80` | 없음 | path: `jobId` | `text/event-stream` | 없음 | `curl --no-buffer` → 200, CONNECTED 이벤트 수신 | ✅/⭕ | FE 호출 코드 없음 | - |
| `/users/me` | GET | `UserController.ts:22` | `client.ts` (미사용) | - | `{userId,nickname,gender?,age?,currentFuel?,tammyStatus?}` | JWT | mock → 500 DB | ⭕/⏸ | UI 미호출, 응답 타입 오류 | 타입 수정 |
| `/users/tammy/history` | GET | `UserController.ts:33` | 없음 | - | `{logs:[...]}` | JWT | mock → 500 DB | ⭕/⏸ | FE 호출 코드 없음 | - |
| **FE 전용 `getExercisePlan`** | - | Backend에 없음 | `Exercise.tsx:27` | - | - | - | 컴파일/런타임 실패 구조 | ⭕ | 존재하지 않는 메서드/endpoint 호출 | 제거 |

---

## 5. 부가 인프라 동작 검증

표에 포함되지 않은 항목도 다음과 같이 실측 확인했다.

- `GET /status` → **200 정상**
- CORS:
  - whitelist 밖 origin(`5173`) → 차단
  - whitelist 허용 origin → 정상
- 404 route handler → 정상
- 잘못된 JWT → `401` 정상
- TSOA request validation → `400`, 필드별 오류 메시지 정상
- `/reports/sse/{jobId}` → `200`, `CONNECTED` 이벤트 정상 수신

---

## 6. 최종 집계

### Backend API

- **총 엔드포인트:** 20개
- **정상 매핑 + 실제 호출 성공:** 1개
  - `/reports/sse/{jobId}`
- **매핑되어 있으나 DB 때문에 최종 성공 미확인:** 3개
  - `/chat/message`
  - `/food-vision/scan`
  - `/dashboard/summary`
- **FE/BE 매핑 오류:** 4건 발견 → **4건 모두 수정**
  - URL prefix/port 누락 3건
  - response 구조 불일치 1건
- **수정 후 잔존 매핑 오류:** 0건
- **Backend 자체 오류:** 0건
- **FE 자체 오류:** 1건 발견 → 수정 완료
- **DB 때문에 테스트 불가:** 19개
- **Backend에는 있으나 FE에서 사용하지 않는 API:** 16개
- **FE에서 호출하지만 Backend에 없는 API:** 1건 발견 → 수정 완료

### 핵심 결론

현재 Backend API는 총 20개이며, 실제 Frontend 코드에서 호출되는 API는 3개로 확인되었다.

3개 API 모두 초기에는 URL/port/prefix 매핑 오류가 있었으며, 이를 수정하여 현재는 Backend endpoint까지 정확히 도달한다.

다만 검증 환경에 MariaDB/MySQL 및 Docker가 없어 DB 의존 API는 최종 비즈니스 성공 응답까지 확인할 수 없었다.

수정 후 mock JWT를 주입했을 때 인증 게이트를 정상적으로 통과하고 DB 단계에서 `pool timeout`으로 실패하는 것을 확인했으므로, **현재 확인 가능한 범위에서는 FE ↔ BE endpoint 매핑 자체는 정상적으로 수정되었다.**

또한 Backend 자체의 라우팅, 인증, validation, error handling에서 별도의 로직 오류는 발견되지 않았다.

---

## 7. 미해결 사항 및 후속 작업

### 7.1 실제 DB 환경에서 재검증 필요

MariaDB/MySQL이 정상 연결되는 환경에서 다음 API를 다시 실제 데이터 기준으로 검증해야 한다.

- 회원가입 / 로그인
- 사용자 조회
- Chat
- Food Vision
- Food Log
- Quick Log
- Travel
- Dashboard
- Notification
- Tammy History
- 기타 DB 의존 API

### 7.2 실제 JWT 인증 연동 필요

현재 Frontend 로그인 흐름은 local mock 방식이다.

실서비스 연동을 위해서는:

```text
Frontend login
→ POST /api/v1/auth/login
→ accessToken 발급
→ localStorage / auth state 저장
→ 이후 API Authorization: Bearer <token>
```

구조로 전환해야 한다.

### 7.3 FE에서 미사용 Backend API 연동 범위 결정 필요

Backend에는 존재하지만 현재 FE에서 호출하지 않는 API가 16개 확인되었다.

향후 기능 개발 범위에 따라 실제 UI와 연결 여부를 결정해야 한다.

---

## 8. 최종 검증 상태

| 항목 | 상태 |
|---|---|
| Backend 실행 | ✅ |
| Frontend 실행 | ✅ |
| API endpoint 분석 | ✅ |
| FE API 호출 분석 | ✅ |
| FE ↔ BE URL 매핑 | ✅ 수정 완료 |
| HTTP Method 검증 | ✅ |
| Request 구조 검증 | ✅ |
| Response 구조 검증 | ✅ |
| JWT 인증 구조 검증 | ⚠️ Mock Auth 상태 |
| CORS 검증 | ✅ |
| 실제 API 호출 | ⚠️ DB 환경 제한 |
| DB 연동 | ⏸ MariaDB 미구성 |
| FE 전용 존재하지 않는 API | ✅ 제거 |
| 최종 매핑 오류 | **0건** |

> **최종 판단:** 현재 검증 환경에서 확인 가능한 범위 내 FE ↔ BE API endpoint 매핑 오류는 모두 수정되었으며, 실제 DB가 연결되는 환경에서 최종 통합 테스트가 필요하다.
