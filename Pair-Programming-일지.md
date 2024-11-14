## 10/30 19:00-21:00 강의실

Driver: 김규빈, Navigator: 쉬슈잔
 
구현한 기능: [F-002] 그리드 형태 맵 구현, [F-003] 플레이어 이동(State Machine)

PP 세션 후 정리:
- Tile Mapping: 각자 Tilemap의 기본 사용법과 맵 구성 방법을 연구하고, 프로젝트에 맞는 최적화 방안을 검토했습니다.
- State Machine: State Machine을 통해 캐릭터의 다양한 상태를 구현할 수 있는 방법을 조사하고, 필요한 스크립트 구조를 설계했습니다.

<img src="https://github.com/user-attachments/assets/161866f0-e7de-48f5-bcf0-bcc80732a38d" alt="IMG_8624" width="400"/>

## 11/11 19:00-22:30 강의실

Driver: 김규빈, Navigator: 쉬슈잔

구현한 기능: [F-022] F-004 + F-005 통합 및 오브젝트 경로저장

PP 세션 후 정리:
- 레버 작동 시 턴 업데이트 구현
- 플레이어가 레버를 감지하는 방식으로 코드 수정
- 발판 토글이 턴 사이클 내의 특정 타이밍 때 일어나도록 구현 (플레이어 동작 바로 다음)
- 박스 버그 수정 (낙하 안 되는 거), 박스 밀거나 위로 점프하는 중에 턴 업데이트 되도록 수정
- 플레이어가 박스 위에 올라타 같이 움직이는 구현 방식 수정 (Parent-Child → RayCastHit)


<img src="https://github.com/user-attachments/assets/a9e4f348-ced6-464e-8a4a-559877d0b5a7" width="400">



