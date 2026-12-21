# Blind Billiards

**상대 공의 위치를 추론하며 조작 방향과 세기를 결정하는 시각 차단형 턴제 당구 게임**

![조이스틱 조준 및 발사 방향 표시](portfolio/screenshots/aiming.webp)

## 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2023.08.29 ~ 2023.09.18 (최종 발표·제출 기준) |
| 개발 인원 | 4인 팀 |
| 담당 | 김대현 — 게임플레이 프로그래밍 및 네트워크 모듈 연동 |
| 개발 환경 | Unity 2022.3.4f1, C#, Visual Studio 2022 |
| 주요 기술 | Rigidbody, Raycast, LineRenderer, Coroutine, TCP 기반 게임 시스템, Git |
| 원본 저장소 | [rasedole/Blind_Billiards](https://github.com/rasedole/Blind_Billiards) |

대한상공회의소 Unity 기반 게임 개발 교육 과정에서 진행한 팀 프로젝트입니다. 이 문서는 원본 프로젝트를 바탕으로 본인의 개발 기여와 기술적 문제 해결 경험을 정리한 개인 포트폴리오용 README입니다.

### 게임 규칙

- 조이스틱을 드래그하여 공의 발사 방향과 세기를 결정합니다.
- 상대의 공은 평소에는 보이지 않으며, 충돌 시 일시적으로 위치가 드러납니다.
- 상대 공과 충돌하면 점수를 획득하고, 모든 공의 이동이 끝나면 다음 플레이어에게 턴이 넘어갑니다.
- 싱글플레이와 서버·클라이언트 기반 멀티플레이를 지원합니다.

## 본인 담당 업무

- 조이스틱 입력 처리, 공 발사 및 조준선 표시
- 공의 충돌, 감속, 정지 판정 및 점수 처리
- 플레이어 데이터와 턴·라운드 관리
- 서버의 공 이동 데이터 기록, 팀원이 구현한 TCP 통신 및 리플레이 모듈과 게임플레이 로직 연동
- 멀티플레이 통합 테스트 및 이동 데이터 인덱스 오류 수정
- 게임플레이 스크립트의 기능별 클래스 분리

TCP 송수신 모듈과 클라이언트 리플레이의 최초 구현, 랭킹 UI 및 데이터 저장은 팀원이 담당했습니다. 본인은 게임 진행에 필요한 통신 연동과 리플레이 관련 후속 수정에 참여했습니다.

## 핵심 구현

### 1. 조준과 발사

드래그를 놓는 순간 입력값이 0으로 초기화되는 문제를 해결하기 위해 마지막 유효 조이스틱 입력을 필드에 저장했습니다. 입력과 반대 방향으로 발사하며, 입력 세기에 따라 조준선 길이가 달라집니다.

Raycast의 LayerMask를 벽으로 제한하여 조준선이 숨겨진 상대 공의 위치를 노출하지 않도록 했습니다.

| 조준 방향 표시 | 충돌 시 상대 공 표시 |
| :---: | :---: |
| ![조준](portfolio/screenshots/aiming.webp) | ![충돌](portfolio/screenshots/collision.webp) |

### 2. 물리 처리와 턴 진행

싱글플레이 및 서버에서는 Rigidbody 기반 물리 연산과 FixedUpdate를 활용합니다. 일정 속력 이하에서 Drag를 높여 느린 공이 지나치게 오래 움직이지 않도록 조정하고, 속력이 0.01 미만이면 논리적으로 정지했다고 판단합니다.

모든 공의 이동 상태를 확인한 뒤 다음 플레이어에게 턴을 넘깁니다. 플레이어 순서와 라운드 진행을 구분하고 점수 정보를 UI와 연동했습니다.

| 발사 전: 베이지 플레이어 0점 | 턴 종료 후: 베이지 2점, 빨간 플레이어 차례 |
| :---: | :---: |
| ![발사 전](portfolio/screenshots/before-turn.webp) | ![턴 종료 후](portfolio/screenshots/after-turn.webp) |

### 3. 서버 중심 물리 연산과 클라이언트 재현

각 클라이언트가 동일한 물리 연산을 따로 수행할 경우 결과에 차이가 생길 수 있어 서버가 물리 결과를 계산하고 클라이언트가 이동 데이터를 재생하는 구조를 사용했습니다.

```mermaid
flowchart LR
    A["발사 요청"] --> B["서버 물리 연산"]
    B --> C["MoveData 기록"]
    C --> D["TCP 송수신"]
    D --> E["공별 데이터 분류 및 보간"]
    E --> F["리플레이 완료"]
```

`MoveData`에는 기록 식별 인덱스, 공 번호, 시작 위치, 발사 이후 경과 시간이 포함됩니다. 클라이언트는 공별 데이터를 분류하고 연속된 위치와 시간으로 재생 구간을 구성하여 `Vector3.Lerp`로 이동을 재현합니다. 리플레이 완료 여부를 고려하여 다음 턴 진행을 연동했습니다.

| 서버 (Unity Editor) | 클라이언트 (빌드) |
| :---: | :---: |
| ![서버 실행](portfolio/screenshots/server.webp) | ![클라이언트 실행](portfolio/screenshots/client.webp) |

> 동일한 턴과 점수 목록을 확인한 실행 화면입니다. 각 플레이어에게 보이는 공은 게임 규칙에 따라 다릅니다. 물리 결과의 프레임 단위 일치나 네트워크 성능을 정량 측정한 것은 아닙니다.

## 기술적 문제 해결

### MoveData 인덱스 오류 수정

**문제:** 수신한 이동 데이터의 원래 인덱스를 로컬 저장 순서로 덮어쓰면 실제로 누락된 데이터와 요청 대상이 달라질 수 있었습니다.

**해결:** 신규 이동 데이터의 인덱스를 -1로 초기화하고, 인덱스가 아직 없는 데이터에만 새 번호를 부여하도록 수정했습니다. 이미 서버 인덱스를 가진 수신 데이터는 기존 번호를 유지하도록 했습니다.

| 서버 기록 인덱스 | 오류 발생 시 저장 인덱스 | 수정 후 유지 인덱스 |
| --- | --- | --- |
| 0 | 0 | 0 |
| 2 | 1 | 2 |
| 3 | 2 | 3 |
| 4 | 3 | 4 |

위 표는 1번 데이터가 누락된 경우를 설명하기 위한 예시입니다. 실제 로그 수치나 성능 측정값은 아닙니다.

팀원과 기록 및 로그를 비교해 문제를 분석하고 수정 결과를 확인했습니다. 이후 최종 코드에서는 Dictionary 기반 데이터 저장 방식이 적용되었습니다.

- 관련 커밋: [1f47b7e — 2023.09.15 이동 데이터 오류 수정](https://github.com/rasedole/Blind_Billiards/commit/1f47b7e)
- 관련 스크립트: [BallHit.cs](Assets/_Scripts/GamePlay/BallHit.cs), [GameManager.cs](Assets/_Scripts/GamePlay/GameManager.cs)

### 게임플레이 스크립트 세분화

초기 GameManager 및 BallMove에 집중된 역할을 입력, 발사, 조준선 표시, 충돌, 이동, 점수 및 턴 관리 등으로 나눴습니다. 각 기능을 독립적으로 파악하고 수정하기 쉬운 구조를 목표로 했습니다.

- 관련 커밋: [d50707f — 2023.09.07 GamePlay 스크립트 세분화](https://github.com/rasedole/Blind_Billiards/commit/d50707f)
- 관련 커밋: [119c9ea — 2023.09.05 속력에 따른 Drag 조정](https://github.com/rasedole/Blind_Billiards/commit/119c9ea)

## 주요 스크립트

| 스크립트 | 역할 |
| --- | --- |
| [BallShoot](Assets/_Scripts/GamePlay/BallShoot.cs) | 조이스틱 입력 보존, 발사 방향 및 물리 적용 |
| [BallLineRender](Assets/_Scripts/GamePlay/BallLineRender.cs) | 조준선 길이 조절 및 벽 감지 |
| [BallHit](Assets/_Scripts/GamePlay/BallHit.cs) | 충돌 판정, 점수 및 이동 기록 연동 |
| [BallMove](Assets/_Scripts/GamePlay/BallMove.cs) | 속력에 따른 감속, 정지 판정 |
| [ScoreManager](Assets/_Scripts/GamePlay/ScoreManager.cs) | 점수 증가 및 갱신 |
| [TurnManager](Assets/_Scripts/GamePlay/TurnManager.cs) | 플레이어 턴, 라운드 전환 및 리플레이 연동 |
| [GameManager](Assets/_Scripts/GamePlay/GameManager.cs) | 플레이어·공·이동 데이터 및 게임 진행 관리 |
| [MoveData](Assets/_Scripts/GuestSide/MoveData.cs) | 공 이동 기록 구조체 (연동 대상) |
| [GuestReplayer](Assets/_Scripts/GuestSide/GuestReplayer.cs) | 공 이동 재생 (팀원 최초 구현, 연동 및 후속 수정 참여) |

## 실행 방법

1. 저장소를 클론합니다.
2. Unity Hub에서 프로젝트 폴더를 추가하고 Unity 2022.3.4f1으로 엽니다.
3. 게임 메인 화면을 실행한 뒤 `Play Solo` 또는 `Multyplayer` 메뉴를 선택합니다.
4. 멀티플레이 테스트 시 별도 실행 인스턴스를 준비합니다. 하나는 Server, 다른 하나는 Client로 설정하고 서버의 IP와 포트를 입력합니다.

| 메인 메뉴 | 멀티플레이 연결 설정 |
| :---: | :---: |
| ![메인 메뉴](portfolio/screenshots/menu.webp) | ![접속 설정](portfolio/screenshots/connection.webp) |

## 개발 결과 및 회고

2023년 9월 18일 최종 발표·제출 이후, 2026년 12월 21일 프로젝트를 다시 실행하여 싱글플레이, 서버·클라이언트 접속, 턴 전환과 점수 갱신, 랭킹 화면을 확인했습니다. 본 문서의 스크린샷은 재실행 당시 촬영한 것입니다.

![게임 종료 후 랭킹 화면](portfolio/screenshots/ranking.webp)

### 현재 확인된 한계와 개선 방향

아래는 기존 코드 분석을 통해 도출한 향후 개선안이며 아직 적용하지 않았습니다.

- GameManager의 과도한 책임을 플레이어 관리, 이동 데이터 관리 등으로 분리
- Singleton 직접 참조를 줄이고 상태 변경 이벤트와 명확한 게임 상태 관리 도입
- 기존 Dictionary 기반 이동 데이터의 누락 검증 및 Queue 기반 순차 재생 검토
- 선형 보간과 실제 감속 간 시각적 차이 완화
- 중도 종료 및 재접속 관련 상태 초기화 문제 개선
- 점수, 턴 진행, 이동 데이터 검증 로직에 대한 자동화 테스트 추가

이 프로젝트를 통해 물리 기반 게임플레이 구현뿐만 아니라, 팀원이 개발한 모듈과의 연동, 데이터 오류 분석, 코드 책임 분리 및 협업의 중요성을 배웠습니다.

## 기존 프로젝트 자료

- [원본 팀 프로젝트 저장소](https://github.com/rasedole/Blind_Billiards)
- [2023년 프로젝트 기획서 및 베타 발표 자료](README_Original.md)