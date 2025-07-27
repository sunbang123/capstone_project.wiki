> 파이어베이스로 회원가입 로직구현

<img width="715" alt="image" src="https://github.com/user-attachments/assets/05559c7b-328c-446f-a552-16d12a7b1aed" />

<img width="563" alt="image" src="https://github.com/user-attachments/assets/4f1c2f25-fa0f-4b9d-a5b6-9f39bd2b5b3c" />

Firebase vs Supabase 비용 비교:

- Firebase는 초기에 무료지만 사용자 증가 시 종량제로 비용이 급증할 수 있으며, Supabase는 예측 가능한 고정 요금제를 제공
- Firebase는 게임 특화 기능(Analytics, Crashlytics)이 강점이고, Supabase는 PostgreSQL 기반의 강력한 관계형 DB 기능이 장점.
- 중소규모 게임에서는 두 서비스 모두 무료 플랜으로 시작 가능하지만, 대규모 게임에서는 Firebase는 월 $100+ 이상, Supabase는 월 $25+부터 비용이 발생함.

```
 // 집계 예외에서 내부 예외 확인
foreach (Exception innerException in task.Exception.InnerExceptions)
{
   Firebase.FirebaseException firebaseEx = innerException as Firebase.FirebaseException;
   if (firebaseEx != null)
   {
      // Firebase 에러 코드와 메시지 출력
      Debug.LogError($"회원가입 실패: 에러코드 {firebaseEx.ErrorCode}, 메시지: {firebaseEx.Message}");
   }
   else
   {
      // 일반 예외 메시지 출력
      Debug.LogError($"회원가입 실패: {innerException.Message}");
   }
}
```

예외 트리 탐색:

- task.Exception으로 AggregateException 접근 (여러 예외를 묶은 예외 객체)
- task.Exception.InnerExceptions로 내부 예외 목록 접근
- foreach 루프로 모든 내부 예외 순회


Firebase 예외 타입 체크:

- as 연산자로 Firebase.FirebaseException 타입 확인
- firebaseEx.ErrorCode로 Firebase 특정 에러 코드 확인
- firebaseEx.Message로 에러 메시지 확인