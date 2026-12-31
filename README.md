# SALVAGE DOME

60초 동안 가라앉은 배에서 전리품을 끌어내고, 25초 동안 돔에서 상어 떼를 막는 1인칭 심해 게임입니다.

**[플레이하기](https://leebyungwook1016-pixel.github.io/salvage-dome/)** · PC와 마우스가 필요합니다.

![돔에 붙은 리바이어던을 방전으로 떼어 내는 순간](docs/img/00-cover.jpg)

| | |
|---|---|
| 상태 | 잠수 3번을 버티면 끝나는 한 판이 처음부터 끝까지 돌아감. 계속 다듬는 중 |
| 만든 때 | 2026년 12월 30일 ~ |
| 기술 | TypeScript, Three.js, Vite. 모양, 재질, 소리를 모두 코드로 만듦 |
| 방식 | AI 코딩 도구와 함께 제작. 방향과 채택은 직접 해 보고 결정 |

## 어떻게 노나

1. **계약:** 위험과 대가가 짝지어진 계약 셋 중 하나를 고릅니다.
2. **인양:** 전리품을 절단기로 떼어 줄로 끕니다. 무거울수록 느려지고, 해치가 닫힐 때 밖에 있는 것은 전부 잃습니다.
3. **방어:** 돔 포탑으로 상어 떼를 막습니다. 인양할 때 낸 소음이 클수록 많이 몰려옵니다.
4. **정비:** 번 돈으로 장비를 강화하고 깨진 유리를 고칩니다.

조작: WASD 이동, Shift 추진기, 좌클릭 절단과 포탑, 우클릭 윈치와 돔 방전, E 줄 걸기와 뒤지기, F 줄 끊고 도망, M 소리 끄기, Esc 멈춤

## 제작 과정

### 1. 첫 시험판

돔 키퍼류의 "캐기와 막기"를 1인칭으로 옮겼습니다. 규칙이 돌아가는지 보는 것이 먼저라 화면 글자도 임시 영어였습니다.

![첫 버전](docs/img/01-first-version.jpg)

자동으로 플레이하는 봇을 만들어 짐이 벽에 끼는 시간, 해치 정산, 다시 하기를 시험했습니다. 문간에서 최대 314초 끼던 짐을 최대 2.4초로 줄였습니다.

### 2. 보스와 상어

보스 리바이어던은 눈 11개가 따로 플레이어를 따라봅니다. 배 안에서는 부서진 벽으로 들이닥치고, 마지막 방어전에서는 돔에 달라붙습니다.

![배 안으로 들어온 리바이어던](docs/img/13-leviathan-inside.jpg)
![통로 끝의 리바이어던](docs/img/19-leviathan-corridor.jpg)
![돔을 덮친 리바이어던](docs/img/16-leviathan-dome.jpg)

보스를 하나 더 만들었지만 생김새가 기대에 못 미쳐 게임에서 뺐습니다.

### 3. 화면 시안

게임에 넣기 전에 눌러 볼 수 있는 시안을 따로 만들어 고쳤습니다. 아래는 시안이며 지금 게임과 문구가 조금 다릅니다.

![시작화면 시안](docs/img/02-title-draft.jpg)
![불이 나간 순간](docs/img/03-title-lights-out.jpg)
![계약 시안](docs/img/04-contract-draft.jpg)
![정비 요구서 시안](docs/img/05-repair-draft.jpg)
![내려가는 화면 시안](docs/img/06-descent.jpg)
![멈춤 시안](docs/img/07-pause-draft.jpg)
![결과 화면 시안](docs/img/08-endings-draft.jpg)

### 4. 지금 게임

![시작화면](docs/img/10-title.jpg)
![에너지 코어 절단](docs/img/11-cutting-core.jpg)
![닫혀 가는 해치](docs/img/12-hatch.jpg)
![에어록](docs/img/14-airlock.jpg)
![돔 방어](docs/img/15-defense.jpg)
![정비 요구서](docs/img/17-shop.jpg)
![인양 성공](docs/img/18-ending.jpg)

## 남은 일

- 느린 컴퓨터에서 얼마나 잘 돌아가는지 확인하지 못했습니다.
- 휴대폰은 지원하지 않습니다.

## 출처

- [Three.js](https://threejs.org) (MIT, [전문](docs/licenses/three-MIT.txt))
- IBM Plex Sans KR, IBM Plex Mono, SIL Open Font License 1.1 ([전문](docs/licenses/IBM-Plex-OFL.txt))

게임의 권리는 제작자에게 있습니다. 위 라이선스는 적힌 글꼴, 소리, 라이브러리에만 적용됩니다.
