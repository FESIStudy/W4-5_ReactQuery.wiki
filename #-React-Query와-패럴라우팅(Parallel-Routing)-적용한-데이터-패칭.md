# React Query와 패럴라우팅(Parallel Routing) 적용한 데이터 패칭

## 1. `DescriptionPage`와 `ReviewList`의 역할
`DescriptionPage`와 `ReviewList`는 각각 이벤트 상세 설명과 리뷰 목록을 패럴라우팅을 통해 분리하여 렌더링하는 페이지입니다.

### 1.1 패럴라우팅이란?
Next.js의 패럴라우팅(Parallel Routing)은 여러 개의 UI 영역을 독립적으로 렌더링할 수 있도록 지원하는 기능입니다. 이를 활용하면 페이지 내 특정 컴포넌트들이 개별적으로 데이터를 패칭하고, 로딩 상태를 관리할 수 있습니다.

## 2. React Query를 사용한 데이터 패칭

### 2.1 `DescriptionPage`
```tsx
const {
  data: meeting,
  isLoading,
  error,
  refetch,
} = useQuery<MeetingDetail>({
  queryKey: ['event', meetingId],
  queryFn: () => fetchMeetingById(meetingId),
  enabled: !!meetingId,
  staleTime: 1000 * 60 * 5,
  retry: 2,
});
```
#### 주요 기능
- `queryKey`: `["event", meetingId]`를 키로 설정하여 특정 이벤트 데이터를 캐싱 및 최적화.
- `queryFn`: `fetchMeetingById(meetingId)`를 호출하여 API에서 데이터를 가져옴.
- `enabled`: `meetingId`가 존재할 때만 API 요청을 수행하도록 제한.
- `retry: 2`: 네트워크 오류 발생 시 최대 2번 재시도.
- `staleTime: 1000 * 60 * 5`: 5분 동안 데이터를 신선하게 유지하여 불필요한 네트워크 요청을 방지.

### 2.2 `ReviewList`
```tsx
const {
  data: meeting,
  isLoading,
  error,
  refetch,
} = useQuery<MeetingDetail>({
  queryKey: ['event', meetingId],
  queryFn: () => fetchMeetingById(meetingId),
  enabled: !!meetingId,
  staleTime: 1000 * 60 * 5,
  retry: 2,
});
```
- `ReviewList` 역시 동일한 방식으로 데이터를 패칭합니다.
- `meeting.reviews`를 활용하여 리뷰 데이터를 로드하며, `Pagination`을 통해 페이지네이션을 적용.

## 3. 패럴라우팅을 활용한 UI 분리
### 3.1 독립적인 데이터 로딩
- `DescriptionPage`와 `ReviewList`는 서로 독립적으로 데이터를 로딩하며, 한쪽이 로딩되거나 오류가 발생해도 다른 쪽에는 영향을 주지 않음.
- `DescriptionPage`는 이벤트의 상세 설명을, `ReviewList`는 이벤트에 대한 리뷰를 관리.

### 3.2 병렬 요청을 통한 성능 최적화
- 두 개의 데이터 요청이 동시에 이루어져, 사용자가 보다 빠르게 정보를 확인할 수 있음.
- 패럴라우팅을 적용함으로써 컴포넌트별로 상태를 관리하고, 더 부드러운 사용자 경험을 제공.

## 4. UI 렌더링 흐름

### 4.1 `DescriptionPage`에서의 렌더링
```tsx
if (!meetingId) return <p>⚠️ 이벤트 ID가 필요합니다.</p>;
if (isLoading) return <DescriptionSkeleton />;
if (error || !meeting) return <DescriptionError onRetry={refetch} />;
if (!meeting?.details?.description)
  return <p className="flex h-[200px] items-center justify-center text-gray-500">아직 상세 설명이 없습니다.</p>;
```

### 4.2 `ReviewList`에서의 렌더링
```tsx
if (!meetingId) return <p>⚠️ 이벤트 ID가 필요합니다.</p>;
if (isLoading) return <ReviewListSkeleton />;
if (error || !meeting) return <ReviewListError onRetry={refetch} />;
if (!meeting?.reviews?.length)
  return <p className="flex h-[200px] items-center justify-center text-gray-500">아직 리뷰가 없습니다.</p>;
```

### 4.3 리뷰 목록 및 페이지네이션 적용
```tsx
const totalReviews = meeting.reviews.length;
const totalPages = Math.ceil(totalReviews / reviewsPerPage);
const startIndex = (currentPage - 1) * reviewsPerPage;
const selectedReviews = meeting.reviews.slice(startIndex, startIndex + reviewsPerPage);
```

## 5. React Query 적용 후 개선점
- 패럴라우팅을 통해 페이지 내 여러 컴포넌트를 독립적으로 관리하여 **더 나은 사용자 경험** 제공.
- `useQuery`를 활용하여 **자동 캐싱 및 데이터 최적화**.
- **로딩 및 오류 처리를 개별적으로 수행**, 한 컴포넌트의 로딩 상태가 다른 컴포넌트에 영향을 주지 않음.
- `Pagination`을 활용하여 **리뷰 데이터의 효율적인 페이지네이션** 구현.

## 6. 결론
패럴라우팅을 적용하여 `DescriptionPage`와 `ReviewList`를 독립적으로 관리함으로써 **더 빠르고 최적화된 데이터 로딩을 구현**할 수 있습니다. Next.js의 패럴라우팅과 React Query를 함께 사용하면 성능을 극대화하면서 유연한 UI 설계를 할 수 있습니다.

