## 1) Server Authoritative가 완전 기본값
>2.7.0에서도 이동·스폰·데미지·인벤토리 등은 전부 서버 권한 모델을 기본으로 함
>Client가 Transform을 직접 조작하는 것은 금지
>NetworkTransform은 여전히 "서버가 값을 OWNING"하는 구조가 기본

- MovementSnapshot → ServerRpc → 서버 검증 → NetworkTransform으로 브로드캐스트  
이 패턴이 정석.

## 2) NetworkTransform 업그레이드됨 (2.6 ~ 2.7 핵심 변화)
> NGO 2.6에서 NetworkTransform가 개선되었고 2.7에서도 동일 원칙 유지
- 클라이언트 예측(Prediction) 기능은 기본 제공 X  
- 서버 권한일 때만 안전하게 작동  
- Ownership Transfer가 빈번한 오브젝트에는 비권장  
- Rigidbody/CharacterController를 직접 NetworkTransform으로 묶으면 부정합 위험 큼  
- NavMeshAgent와 NetworkTransform 혼용 시 반드시 서버에 NavMeshAgent 위치를 유지해야 함  

**결론:**  
Player = 서버 권한 + Prediction 직접 구현
NPC = 서버만 NavMeshAgent 사용

## 3) NetworkAnimator는 "정말 최소한만" 사용
- NGO 2.7에서도 NetworkAnimator는 이벤트 기반 트리거 전달만 안정적  
- 애니메이션 상태 전체를 동기화하면 성능 문제 + 지터 발생  
- Trigger/Bool 정도만 Sync  
- 애니메이션 재생 타이밍 = 반드시 서버 이벤트 기준  
- Hit 타이밍 = 서버가 DamageEvent를 직접 호출해야 함

## 4) 모든 전투는 서버 절대 권한

- NGO 구조상 전부 서버에서만 처리해야 함
  - Damage 계산  
  - 스킬 쿨타임  
  - 히트 판정  
  - Target 변경  
  - Status/Buff 적용  
- 클라에서 Damage.Apply() 등을 호출할 수 없고, NGO도 이를 막는 구조를 권장

## 5) Spawn/Respawn은 서버만 NetworkObject.Spawn() 실행 가능
> 2.7.0 기준

- 클라이언트가 Spawn()을 호출하면 즉시 오류  
- SpawnContext/RespawnPolicy 등은 서버에서만 관리  
- Respawn Delay 타이머도 서버에서만 관리  

## 6) Inventory는 서버 데이터만 신뢰
> NGO에서 데이터 스푸핑 위험이 가장 큰 파트

- 인벤토리는 NetworkVariable 기반으로 서버에서 소유  
- 클라이언트는 단순히 UI에 표시하는 "복제본"만 가짐  
- ServerRpc로 수정 요청 → 서버 검증 → 실제 반영 → ClientRpc로 업데이트  

## 7) NPC/AI는 전부 서버에서 Tick
> NGO는 AI 동기화 기능을 제공하지 않기 때문에

- 이동/행동/전투 결정은 모두 서버  
- NPC Transform도 NetworkTransform 서버 전용  
- 클라이언트에서 AI 계산하면 desync 100%  

## 8) Save/Load는 NGO 밖에서 수행해야 함
> NGO 2.7.0은 저장 시스템을 제공하지 않음

- Account Server(Node.js 등) 필요  
- Profile/Inventory/Progress는 서버에서 Load  
- NGO 서버가 초기 값 Set  
- 클라이언트는 UI 렌더링만 수행  

## 9) ServerRpc / ClientRpc 사용 시 유의점 (2.7.0 문서 기준)
- ServerRpc는 반드시 RequireOwnership = false 설정 필요 (플레이어 입력 처리)  
- ClientRpc는 Targeted 접근 사용 가능하지만 비용 증가  
- RpcQueue 등장 → 프레임 단위 중복 호출 성능 문제 크게 감소  
- NetcodeMessagingSystem의 GC 비용 감소했지만 대량 RPC 스팸은 여전히 금지  

## 10) NGO 2.7.0에서 절대 하면 안 되는 것

### 클라이언트 주도 게임 로직
- 클라이언트가 NavMeshAgent 직접 제어
- 클라이언트가 Transform.position 직접 변경
- 스킬 데미지를 클라이언트에서 계산
- Spawn / Despawn을 클라이언트가 호출
- 인벤토리를 클라이언트 로컬에서 변경
- NetworkVariable을 클라이언트가 직접 수정
- Physics 충돌 판정을 클라이언트에서 수행
- Animation Event 기반으로 클라이언트에서 데미지 적용

### 네트워크 / 흐름 제어
- 클라이언트에서 async / await로 서버 흐름 제어
- async void RPC 사용
- 승인(ConnectionApproval) 중 GameObject 조작
- ClientRpc로 상태 변경 수행

### 신뢰 위반 / 검증 누락
- 클라이언트가 넘긴 NetworkObject 참조를 그대로 신뢰
- 클라이언트 기준 쿨타임 / 시간 계산(Time.time, deltaTime)
- 클라이언트 Health / State 캐싱 및 판정

### 잘못된 동기화 사용
- NetworkVariable OnValueChanged 안에서 게임 로직 실행
- 서버 오브젝트를 클라이언트에서 Enable / Disable
- NavMeshAgent와 Rigidbody를 클라이언트 기준으로 혼용 제어

### 서버 전용 규칙 위반
- IsServer 체크 없는 Update / Coroutine / AnimationEvent
- 서버 결정 로직을 클라이언트에서 분기 처리