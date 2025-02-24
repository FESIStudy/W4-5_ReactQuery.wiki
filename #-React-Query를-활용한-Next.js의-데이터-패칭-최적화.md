# React Query를 활용한 Next.js의 데이터 패칭 최적화

## 1. 기존 코드 분석
### 1.1 `useEffect`와 `useState`를 사용한 데이터 패칭 문제점 해결
위 코드에서는 `useEffect`와 `useState`를 제거하고 React Query를 사용하여 데이터를 가져오도록 최적화했습니다. 

## 2. 코드 상세 설명
### 2.1 `useParams`를 이용한 URL 파라미터 추출
```tsx
const params = useParams();
const meetingId = params.id as string;
```
- `useParams`는 Next.js의 `next/navigation`에서 제공하는 훅으로, URL에서 동적으로 전달된 파라미터 값을 추출하는 데 사용됩니다.
- `params.id`를 문자열로 변환하여 `meetingId`로 저장합니다.

### 2.2 React Query를 활용한 데이터 패칭
```tsx
const { data: meeting, isLoading, isError, error, refetch } = useQuery<MeetingDetail>(
  ['meeting', meetingId], // 캐싱 키
  () => fetchMeetingById(meetingId),
  {
    enabled: !!meetingId, // meetingId가 존재할 때만 실행
    retry: 3, // 실패 시 최대 3번 재시도
    staleTime: 1000 * 60 * 5, // 5분 동안 데이터가 신선한 상태로 유지됨
    cacheTime: 1000 * 60 * 10, // 10분 동안 캐시에 유지
  }
);
```
- `useQuery`를 활용하여 API 호출을 수행합니다.
- `["meeting", meetingId]`라는 키를 사용하여 캐시를 관리합니다.
- `enabled: !!meetingId`를 설정하여 `meetingId`가 존재할 때만 API 요청을 실행하도록 제한합니다.
- `retry: 3` 설정을 통해 네트워크 오류 발생 시 최대 3회까지 재시도합니다.
- `staleTime: 1000 * 60 * 5` 설정을 통해 5분 동안 데이터를 신선한 상태로 유지합니다. (이 동안은 네트워크 요청을 보내지 않음)
- `cacheTime: 1000 * 60 * 10`을 설정하여 10분 동안 캐시된 데이터를 보관합니다.

### 2.3 조건별 UI 렌더링 처리
```tsx
if (!meetingId) return <p>⚠️ 이벤트 ID가 필요합니다.</p>;
if (isLoading) return <MeetingDetailSkeleton />;
if (isError) return <MeetingDetailError onRetry={refetch} />;
if (!meeting) return <p>⚠️ 유효한 이벤트 데이터가 없습니다.</p>;
```
- `!meetingId`: `meetingId`가 없는 경우, 이벤트 ID가 필요하다는 메시지를 표시합니다.
- `isLoading`: 데이터가 로딩 중이면 `MeetingDetailSkeleton`을 표시합니다.
- `isError`: 오류 발생 시 `MeetingDetailError`를 표시하며, `onRetry` 속성을 활용해 재요청 기능을 추가했습니다.
- `!meeting`: 유효한 데이터를 받지 못한 경우, 경고 메시지를 출력합니다.

### 2.4 최종 UI 렌더링
```tsx
return <MeetingDetailClient meeting={meeting} />;
```
- 데이터가 정상적으로 로드된 경우, `MeetingDetailClient` 컴포넌트에 `meeting` 데이터를 전달하여 UI를 렌더링합니다.

## 3. React Query 적용 후 개선점
### 3.1 `useEffect`와 `useState` 제거
- `useEffect` 없이 `useQuery`를 사용하여 데이터 패칭을 수행합니다.
- `useState`를 제거하고 React Query가 제공하는 상태(`isLoading`, `isError`, `data`)를 사용합니다.

### 3.2 네트워크 요청 최적화
- **자동 캐싱**: 동일한 `meetingId`에 대한 요청이 중복되지 않습니다.
- **staleTime**과 **cacheTime** 설정을 통해 네트워크 요청을 줄입니다.
- **백그라운드에서 데이터 업데이트**: 사용자가 페이지를 다시 방문하면 최신 데이터로 자동 갱신됩니다.

### 3.3 에러 핸들링 개선
- `retry: 3` 설정으로 네트워크 요청이 실패하면 최대 3번 재시도합니다.
- `refetch`를 `onRetry`에 전달하여 사용자가 수동으로 재시도할 수 있도록 개선했습니다.

## 4. 결론
React Query를 사용하면 Next.js 프로젝트에서 데이터 패칭을 보다 효율적으로 관리할 수 있습니다. 
- **상태 관리를 단순화**하고,
- **불필요한 네트워크 요청을 줄이며,**
- **자동 갱신 및 캐싱을 활용**하여 성능을 최적화할 수 있습니다.

Next.js에서 데이터를 패칭할 때, `useEffect`와 `useState`를 사용하는 대신 React Query를 적극적으로 활용하는 것을 추천합니다.

