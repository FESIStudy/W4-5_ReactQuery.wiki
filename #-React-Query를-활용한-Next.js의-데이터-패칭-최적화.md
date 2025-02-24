# React Query를 활용한 Next.js의 데이터 패칭 최적화

## 1. 기존 코드 분석
### 1.1 `useEffect`와 `useState`를 사용한 데이터 패칭
위 코드에서는 `useEffect`와 `useState`를 이용하여 데이터 패칭을 수행하고 있습니다. 하지만 이 방식에는 여러 가지 문제가 있습니다.

#### 문제점:
1. **불필요한 상태 관리**: `meeting`, `loading`, `error` 상태를 직접 관리해야 합니다.
2. **반복적인 로직**: `fetchMeetingById`를 호출한 후, 데이터의 유효성을 확인하고, 상태를 설정하는 과정이 반복됩니다.
3. **캐싱 기능 부족**: 동일한 `meetingId`에 대한 데이터를 다시 요청하면 네트워크 요청이 중복됩니다.
4. **자동 리프레시 부족**: 데이터가 변경되어도 자동으로 갱신되지 않습니다.

## 2. React Query 적용하기
이제 React Query를 적용하여 위의 문제를 해결해보겠습니다.

### 2.1 React Query의 장점
- **자동 캐싱**: 동일한 데이터를 다시 요청할 때 기존 캐시를 사용하여 불필요한 네트워크 요청을 방지합니다.
- **자동 리프레시**: 데이터 변경 시 자동으로 갱신됩니다.
- **로딩 및 에러 상태 자동 관리**: `isLoading`, `isError`, `data` 등의 상태를 React Query가 자동으로 관리합니다.
- **리트라이 기능**: 네트워크 에러 발생 시 자동으로 재시도할 수 있습니다.
- **데이터 패칭 최적화**: 백그라운드에서 데이터를 새로 가져오면서 UI 성능을 향상시킵니다.

### 2.2 React Query를 적용한 코드
```tsx
'use client';

import { useParams } from 'next/navigation';
import { useQuery } from '@tanstack/react-query';

import fetchMeetingById from '@/api/meeting/fetchMeetingById';
import MeetingDetailClient from '@/app/meeting/detail/components/MeetingDetailClient';
import {
  MeetingDetailSkeleton,
  MeetingDetailError,
} from '@/app/meeting/detail/components/skeleton/MeetingDetailSkeleton';
import { MeetingDetail } from '@/types/meeting';

export default function DetailPage() {
  const params = useParams();
  const meetingId = params.id as string;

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

  if (!meetingId) return <p>⚠️ 이벤트 ID가 필요합니다.</p>;
  if (isLoading) return <MeetingDetailSkeleton />;
  if (isError) return <MeetingDetailError onRetry={refetch} />;
  if (!meeting) return <p>⚠️ 유효한 이벤트 데이터가 없습니다.</p>;

  return <MeetingDetailClient meeting={meeting} />;
}
```

## 3. 개선된 점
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

