# PoE Companion

<p align="center">
  <a href="https://github.com/ernestolee13/poe-companion-releases/releases/latest/download/PoE2-Companion-Setup.exe"><img alt="PoE2 Companion 받기" src="https://img.shields.io/badge/PoE2%20Companion-%EB%B0%9B%EA%B8%B0%20%28Windows%29-b8860b?style=for-the-badge&labelColor=b8860b"></a>
  <a href="https://github.com/ernestolee13/poe-companion-releases/releases/latest/download/PoE1-Companion-Setup.exe"><img alt="PoE1 Companion 받기" src="https://img.shields.io/badge/PoE1%20Companion-%EB%B0%9B%EA%B8%B0%20%28Windows%29-2f6f4f?style=for-the-badge&labelColor=2f6f4f"></a>
  <a href="https://discord.gg/cTN8FhmCjs"><img alt="디스코드에서 물어보기" src="https://img.shields.io/badge/Discord-%EC%A7%88%EB%AC%B8%ED%95%98%EB%9F%AC%20%EA%B0%80%EA%B8%B0-5865F2?style=for-the-badge&labelColor=5865F2&logo=discord&logoColor=white"></a>
  <a href="https://www.youtube.com/@backseat-ai"><img alt="유튜브에서 쓰는 모습 보기" src="https://img.shields.io/badge/YouTube-%EC%93%B0%EB%8A%94%20%EB%AA%A8%EC%8A%B5%20%EB%B3%B4%EA%B8%B0-FF0000?style=for-the-badge&labelColor=FF0000&logo=youtube&logoColor=white"></a>
</p>
<p align="center">
  <a href="guides/poe2-companion-start.ko.md"><img alt="PoE2 시작 가이드" src="https://img.shields.io/badge/PoE2%20%EC%8B%9C%EC%9E%91%20%EA%B0%80%EC%9D%B4%EB%93%9C-%ED%95%9C%EA%B5%AD%EC%96%B4-555?style=for-the-badge"></a>
  <a href="guides/poe1-companion-guide.ko.md"><img alt="PoE1 가이드" src="https://img.shields.io/badge/PoE1%20%EA%B0%80%EC%9D%B4%EB%93%9C-%ED%95%9C%EA%B5%AD%EC%96%B4-555?style=for-the-badge"></a>
  <a href="guides/poe1-companion-guide.en.md"><img alt="PoE1 Guide" src="https://img.shields.io/badge/PoE1%20Guide-English-555?style=for-the-badge"></a>
  <a href="https://github.com/ernestolee13/poe-companion-releases/releases/latest"><img alt="최신 판" src="https://img.shields.io/github/v/release/ernestolee13/poe-companion-releases?label=%EC%B5%9C%EC%8B%A0%20%ED%8C%90&style=for-the-badge&color=555"></a>
</p>

<p align="center">
  <img src="guides/img/poe-companion-in-game.jpg" alt="PoE2 플레이 화면 위에 패시브 트리 비교 오버레이, Companion 피드, 기본 톱니 캐릭터가 함께 표시된 모습" width="900">
</p>
<p align="center"><sub>PoE2 플레이 영상과 실제 Companion 화면을 합친 사용 예시 · 기본 톱니 캐릭터, 대화 피드, 패시브 비교</sub></p>

한국어 | [English](#english)

## 한국어

PoE Companion은 패스 오브 엑자일 1과 2를 하는 동안 옆에서 같이 말해 주는 윈도우용 음성 동료입니다. 게임 로그(Client.txt)를 읽어서 지금 어느 지역인지, 방금 죽었는지, 귓속말이 왔는지를 알고 있고, 말이나 글로 물으면 계산해서 대답합니다. 대답은 목소리와 말풍선으로 나옵니다. 스팀, 독립형, 카카오 클라이언트 모두 됩니다. 쓰다가 막히면 [디스코드](https://discord.gg/cTN8FhmCjs)에서 물어보세요.

게임을 대신 조작하지는 않습니다. 클릭도, 키 입력도, 자동 거래도 없고, 게임 메모리도 읽지 않습니다. 화면 위에서 알려 주고 거드는 데까지가 역할입니다.

코드는 비공개이고, 이 저장소에는 설치 파일과 안내 문서만 있습니다.

### 설치

1. 맨 위의 「PoE2 Companion 받기」나 「PoE1 Companion 받기」 버튼을 누르면 최신 설치 파일이 바로 받아집니다. 두 앱은 나란히 설치해도 설정과 기록이 섞이지 않습니다. 바뀐 내용은 [릴리스 페이지](https://github.com/ernestolee13/poe-companion-releases/releases/latest)에 있습니다.
2. 설치할 때 관리자 권한을 묻습니다. 카카오 클라이언트가 관리자 권한으로 뜨기 때문에 같은 권한이 필요합니다. 아직 서명이 없는 설치 파일이라 윈도우 SmartScreen 창이 한 번 뜰 수 있습니다. "추가 정보"를 누르고 "실행"을 고르면 됩니다.
3. 게임은 창 모드나 테두리 없는 창 모드로 두세요. 전체 화면이면 오버레이가 보이지 않습니다.

### 처음 켜면

앱을 켜면 화면에 캐릭터가 뜨고, 캐릭터를 누르면 나오는 "같이 시작하기" 체크리스트가 순서를 알려 줍니다. 꼭 필요한 것은 두 가지입니다.

1. 게임 로그 연결. 앱이 Client.txt를 먼저 찾아 보여 주고, 못 찾으면 직접 고릅니다.
2. 대화 모델(두뇌) 고르기. 설정의 모듈 탭 맨 위에서 고릅니다. 방법은 둘 중 하나입니다.
   - 무료로 쓰기: Google AI Studio(Gemini)나 Groq에서 카드 없이 무료 키를 받아 붙여 넣고 연결 테스트를 누릅니다. 돈은 안 들지만 답이 엉뚱하거나 요청 한도에 걸릴 때가 있습니다.
   - 말이 잘 통하게 쓰기(권장): [openrouter.ai/keys](https://openrouter.ai/keys)에서 키를 만들고 크레딧을 조금 충전한 뒤, 프로바이더를 openrouter로 고르고 키를 붙여 넣습니다. 0.2.86부터는 모델 칸을 비워 두면 DeepSeek이 답하고, 그 전 판은 모델 칸에 `deepseek/deepseek-v4-flash-0731`을 적습니다. 대화 천 번에 2달러 안팎입니다(개발 중 평가 8,900여 턴 평균).
   - 그 밖에 OpenAI, Anthropic, DeepSeek 키나 내 PC의 Ollama, LM Studio도 됩니다.
   - 체험 코드: [디스코드 서버](https://discord.gg/cTN8FhmCjs)에서 요청하시면 한 사람에 하나씩 드립니다. 프로바이더를 "체험 게이트웨이 (trial)"로 고르고 코드를 붙여 넣으면 두뇌, 목소리, 음성 인식이 한꺼번에 켜집니다. 금액 한도가 있는 코드라 다 쓰면 내 키로 바꾸면 됩니다.

저장하고 설정 창 위쪽의 "시작하기"를 누르면 동료가 켜집니다. 목소리와 음성 인식은 키 없이도 기본값으로 돌아갑니다. 다만 목소리는 웬만하면 [Fish Audio](https://fish.audio/app/api-keys/) 무료 키를 넣기를 권합니다. 기본 음성보다 훨씬 자연스럽습니다. 단계별 화면은 [화면으로 보는 설정 안내](guides/poe1-companion-setup-visual.ko.md)에 있습니다.

### 할 수 있는 것

- 지역 진입, 레벨업, 사망, 귓속말, 거래 수락에 반응하고 기억합니다.
- PoB 엔진으로 빌드를 계산합니다. 아이템, 젬, 패시브를 바꾸면 딜과 생존력이 얼마나 달라지는지, 오라를 켜면 예약이 얼마나 드는지, 내 빌드의 약한 곳이 어디인지 말해 줍니다. 예산에 맞춘 장비 업그레이드 계획도 짭니다.
- 시세와 거래소. 공식 거래소와 poe.ninja 자료로 시세를 답하고, 아이템에 커서를 두고 Ctrl+D를 누르면 빠른 시세 패널, Alt+D를 누르면 정밀 감정이 뜹니다.
- Wealthy Exile 연동(PoE1). 보관함 가치를 읽고, "파밍 측정 시작"과 "파밍 끝"으로 시간당 수익을 계산합니다.
- 패치노트로 물어보기. "1.0에서 뭐가 바뀌었어?"처럼 물으면 공식 패치노트를 찾아 읽고 답합니다.
- 링크 읽기. 설정의 도구 탭에서 인앱 링크 읽기를 켜면 poe.ninja 캐릭터, Mobalytics 가이드, 공개 글 링크를 앱 안 브라우저로 열어 읽습니다. 공략 사이트와 유튜브 영상에 붙은 PoB도 불러옵니다.
- 가이드 단계 메모와 패시브 트리 비교. Mobalytics 가이드를 저장하면 레벨 구간별 스킬과 패시브를 메모해 두고, 게임 중에 "41레벨인데 뭐 연결해?"처럼 물으면 그 단계로 답합니다. 가이드의 패시브 트리를 게임 화면 위에 띄워 내 트리와 비교할 수도 있습니다.
- 크래프팅. 확률 계산에 더해 초반 장비에 쓰는 에센스, 합금, 진홍 구리 같은 재료와 1.0 엔드게임 크래프팅 기본 지식이 들어 있습니다. 내 방법이 따로 있으면 플레이어 노트에 적거나 "기억해 줘"라고 말해 두세요. 그다음부터 그것까지 같이 보고 답해서, 쓸수록 나만의 팁 도우미가 됩니다.
- 캠페인 막 가이드.
- 기억과 메모. 플레이어 노트, 참고 빌드, 함께한 날수에 따라 달라지는 친밀도를 기억합니다.
- 말투와 모습. 처음 켜면 기본 캐릭터 리브가 톱니바퀴 모습으로 나오고, Live2D 약관에 한 번 동의하면 2D 캐릭터 히요리로 바뀝니다. 하루(3D), 피코, 세린도 들어 있고, 이름, 호칭, 성격, 모습은 내 취향대로 바꿀 수 있습니다. 아래 대화 예시의 세린은 그중 하나입니다.

PoE2 Companion은 같은 앱의 PoE2판입니다. 보관함 가치와 캠페인 모닥불 이야기는 PoE1에서만 됩니다.

### 대화 예시

아래는 실제 출력입니다. 개발 중 시험용 가짜 캐릭터와 가짜 거래소 데이터로 돌린 결과라서, 숫자는 실제 플레이 값이 아니고 어떤 식으로 답하는지 보여 주는 예시입니다. 일부는 줄여서 실었습니다.

예시 1. 보조 젬을 바꾸면 딜이 오르는지 물었을 때 (PoB 엔진 계산)

```
나: 보조 젬 하나 바꾸면 딜 오르는 거 있어?

세린: 지금 구성에서 바꿔서 딜이 오르는 건 못 찾았어. 두 가지를 계산해 봤는데 둘 다 손해였거든.

무자비를 빼고 번개 피해 추가를 넣으면 딜이 14퍼센트쯤 떨어져. 일촉즉발을 빼고 연속타격을 넣으면 10퍼센트쯤 떨어지고. 두 경우 모두 유효 생명력은 그대로야. 지금 구성이 낫다는 계산이 나왔어.

- 계산 기준 딜은 약 1640만이야. 무자비 교체는 1420만, 일촉즉발 교체는 1480만으로 내려가.
- 내가 확인한 건 이 두 가지뿐이야. 다른 후보까지 다 본 건 아니야.
```

예시 2. 내 빌드 수치를 물었을 때

```
나: 지금 내 빌드 DPS랑 유효 생명력 얼마야?

세린: DPS는 약 1983만이고, 유효 생명력은 약 6만 9800이야.

- 생명력 6257, 에너지 보호막 2503이고 방어도는 9932이야.
- 치명타 확률은 92.85%, 공격 속도는 초당 6.58회야.
- 저항은 화염 78, 냉기 78, 번개 81, 카오스 12야. 원소 저항은 모두 캡을 넘겼고, 카오스만 캡에 못 미쳐.
- 이 수치는 PoB에 저장된 추정값이라 실제 게임 값과 다를 수 있어.

```

예시 3. 보관함 가치 (Wealthy Exile 연동)

```
나: 보관함 몇 디바인이야?

세린: 보관함 전체 가치는 약 92.4 디바인이야. 디바인 오브가 41개로 가장 큰 비중이고, 카오스 오브는 1069개쯤 있어.

다만 이 값은 11월 24일 00시 58분 기준으로 동기화된 시점의 값이라, 지금 최신 가격은 아니야. 지금 시세로 다시 보려면 창고를 새로 동기화한 뒤 다시 물어봐.
```

모르는 것은 모른다고 하고, 계산한 것만 숫자로 말하는 쪽으로 만들었습니다. 위 예시에서도 확인하지 못한 후보는 "다 본 건 아니야"라고 밝히고, 시세가 오래됐으면 오래됐다고 말합니다.

### 개인정보

- API 키는 내 PC의 설정 파일에만 저장되고 개발자 서버로 보내지 않습니다. 새 버전 확인만 GitHub에 접속합니다.
- 대화 내용, 귓속말, 아이템 정보는 내가 고른 대화 모델 회사로 갑니다. 그 회사의 약관이 적용되고, 무료 등급은 입력이 서비스 개선에 쓰일 수 있으니 민감한 내용은 말하지 마세요.
- 체험 코드를 쓰면 질문이 개발자가 운영하는 게이트웨이를 거쳐 Anthropic으로 갑니다. 게이트웨이는 대화 내용을 저장하지 않고 코드별로 쓴 양과 금액만 남깁니다. 내 키를 넣으면 게이트웨이를 거치지 않습니다.
- 설치를 구분하고 체험 코드를 처리하기 위해, 설치하거나 업데이트한 뒤 처음 켤 때 무작위로 만든 설치 번호와 앱 버전을 체험 코드 서버로 보냅니다. 그 밖의 정보는 보내지 않습니다.
- 기본 음성 인식은 내 PC 안에서 돌아가서 마이크 소리가 밖으로 나가지 않습니다.
- 거래소 로그인은 앱 안 브라우저에서 직접 합니다. 비밀번호는 앱이 보지 않고, 로그인 쿠키만 이 PC에 암호화해 둡니다.
- 버그 신고는 자동으로 전송되지 않고, 내용을 확인한 뒤 내가 직접 붙여 넣을 때만 나갑니다. 로그에는 API 키, 체험 코드, 거래소 쿠키가 남지 않습니다.

### 안내 문서

- [소개서](guides/poe1-companion-intro.ko.md): 할 수 있는 것과 못 하는 것, 무료로 시작하는 법
- [활용 가이드](guides/poe1-companion-guide.ko.md): 설정과 문제 해결
- [화면으로 보는 설정 안내](guides/poe1-companion-setup-visual.ko.md)
- [PoE2 처음 시작하기](guides/poe2-companion-start.ko.md): PoE2 Companion 설치부터 첫 질문까지
- [소개 영상](https://youtu.be/YncdQv1nvQk): 실제로 쓰는 모습

### 문의

- 디스코드: https://discord.gg/cTN8FhmCjs (질문, 버그 제보, 업데이트 소식)
- 유튜브: [Backseat AI](https://www.youtube.com/@backseat-ai) (실제 사용 영상)

## English

PoE Companion is a Windows voice companion for Path of Exile 1 and 2. It reads the game's log (Client.txt), so it knows where you are, when you level up or die, and when a whisper arrives. Ask it by voice or text and it answers with a voice and a speech bubble. Steam, standalone and the Kakao client all work. The replies are Korean by default, and the app has an English mode.

It never plays for you. No clicks, no key presses, no automated trading, and it does not read game memory. It sits on screen, tells you things and helps.

The source code is private. This repository holds the installers and the guides.

### Install

1. The two buttons at the top download the latest installer directly: [PoE2 Companion](https://github.com/ernestolee13/poe-companion-releases/releases/latest/download/PoE2-Companion-Setup.exe) or [PoE1 Companion](https://github.com/ernestolee13/poe-companion-releases/releases/latest/download/PoE1-Companion-Setup.exe). What changed is on the [release page](https://github.com/ernestolee13/poe-companion-releases/releases/latest). The two apps install side by side and keep separate settings and history.
2. The installer asks for administrator rights because the Kakao client runs at that level. The installer is not code-signed yet, so Windows SmartScreen may show a warning once. Choose "More info", then "Run anyway".
3. Run the game in windowed or borderless mode. In full screen the overlays cannot be seen.

### First run

A character appears on screen. Click it and the "Get started" checklist walks you through the setup. Two things are required.

1. Connect the game log. The app looks for Client.txt first; pick it by hand if it is not found.
2. Choose a language model ("brain") at the top of the Modules tab in settings. Either way works.
   - Free: get a free key from Google AI Studio (Gemini) or Groq without a card, paste it and press the connection test. It costs nothing, but answers can miss and the request limit is tight.
   - Better conversation (recommended): make a key at [openrouter.ai/keys](https://openrouter.ai/keys), add a little credit, pick the provider openrouter and paste the key. From 0.2.86 an empty model field means DeepSeek; on earlier versions type `deepseek/deepseek-v4-flash-0731` into the model field. It costs about 2 dollars per thousand turns (the average of some 8,900 eval turns during development).
   - OpenAI, Anthropic and DeepSeek keys work too, and so do Ollama or LM Studio on your own PC.
   - A trial code: ask on the [Discord server](https://discord.gg/cTN8FhmCjs) and you get one code per person. Pick the provider "Trial gateway (trial)" and paste the code. It turns on the brain, voice and speech recognition at once. The code has a spending limit; when it runs out, switch to your own key.

Save, then press "Start" at the top of the settings window. Voice and speech recognition work with defaults and no keys. For the voice, a free [Fish Audio](https://fish.audio/app/api-keys/) key is recommended: it sounds much more natural than the default. Step-by-step screenshots are in the [setup guide with screens](guides/poe1-companion-setup-visual.en.md).

### What it does

- Reacts to and remembers area entries, level ups, deaths, whispers and trade accepts.
- Calculates builds with the Path of Building engine: what changing an item, gem or passive does to damage and survivability, what an aura reserves, where your build is weak, and a gear upgrade plan for a budget.
- Prices and trade, from the official trade site and poe.ninja. Hover an item and press Ctrl+D for a quick price panel or Alt+D for a detailed appraisal.
- Wealthy Exile link (PoE1): reads your stash value and, with "start farming" and "end farming", works out the profit per hour.
- Ask from the patch notes: ask "what changed in 1.0?" and it finds and reads the official patch notes before answering.
- Link reading: turn on in-app link reading in the Tools tab of the settings, and it opens poe.ninja characters, Mobalytics guides and public posts in its own browser and reads them. It also imports PoB links from guide sites and YouTube videos.
- Guide step notes and passive tree comparison: save a Mobalytics guide and it notes the skills and passives for each level range, so in game you can ask "I'm level 41, what do I link?". It can also show the guide's passive tree over the game screen next to yours.
- Crafting: on top of the odds, it knows the early-gear materials (essences, alloys, Sanguar resin and the like) and the basics of 1.0 endgame crafting. If you have your own method, write it in a player note or say "remember this"; from then on it answers with that too, so the more you use it the more it becomes your own tip helper.
- Campaign act guide steps.
- Memory and notes: player notes, reference builds, and a closeness that grows with the days you have played together.
- Voice and looks: on first start the default character, Liv, appears as a gear, and becomes the 2D character Hiyori once you agree to the Live2D terms. Haru (3D), Pico and Serin are included too; name, form of address, personality and appearance are yours to change. Serin in the examples below is one of them.

PoE2 Companion is the PoE2 edition of the same app. Stash value and the campaign campfire talk are PoE1 only.

### Example conversations

These are real outputs, shortened. They were produced during development with a test character and a fake trade backend, so the numbers are not real play values. They only show how it answers. The app replied in Korean; the English below is a translation with the numbers unchanged (gem names are left in Korean).

Example 1. Asking whether swapping a support gem raises damage (PoB engine calculation)

```
You: Is there a support gem swap that raises my damage?

Serin: I could not find a swap that raises damage in the current setup. I calculated two and both lose.

Taking out 무자비 and putting in 번개 피해 추가 drops damage by about 14 percent. Taking out 일촉즉발 and putting in 연속타격 drops it by about 10 percent. Effective life stays the same in both. The calculation says the current setup is better.

- Baseline damage is about 16.4 million. The first swap goes down to 14.2 million, the second to 14.8 million.
- These two are all I checked. I did not look at every candidate.
```

Example 2. Asking for build numbers

```
You: What are my DPS and effective life right now?

Serin: DPS is about 19.83 million and effective life is about 69,800.

- Life 6257, energy shield 2503, armour 9932.
- Crit chance 92.85%, attack speed 6.58 per second.
- Resistances: fire 78, cold 78, lightning 81, chaos 12. The elemental ones are capped, only chaos is short.
- These are the estimates saved in PoB, so they can differ from the real game values.

```

Example 3. Stash value (Wealthy Exile link)

```
You: How many divines is my stash?

Serin: The whole stash is worth about 92.4 divines. Divine Orbs are the biggest part at 41, and there are around 1069 Chaos Orbs.

But this value is from the last sync, 00:58 on November 24, so it is not the latest price. To see current prices, sync the stash again and ask once more.
```

It is built to say what it does not know and to give numbers only for what it calculated. In the examples above it says it did not check every candidate, and it says when a price is old.

### Privacy

- API keys stay in the settings file on your PC and are never sent to the developer. Only the update check connects to GitHub.
- Your chat, whispers and item data go to the model company you choose, under that company's terms. Free tiers may use inputs to improve their service, so do not say anything sensitive.
- With a trial code, questions go through a gateway run by the developer to Anthropic. The gateway stores no conversation content, only the amount used and its cost per code. With your own key the gateway is not involved.
- To tell installs apart and to handle trial codes, the app sends a randomly generated install number and the app version to the trial code server once, the first time it starts after an install or an update. Nothing else is sent.
- The default speech recognition runs on your PC, so microphone audio does not leave it.
- Trade site login happens in the app's own browser. The app never sees your password, and only the login cookie is stored, encrypted, on this PC.
- Bug reports are never sent automatically; they go out only when you review the text and paste it yourself. Logs do not contain API keys, trial codes or trade cookies.

### Guides

- [Overview](guides/poe1-companion-intro.en.md): what it can and cannot do, starting for free
- [Guide](guides/poe1-companion-guide.en.md): settings and troubleshooting
- [Setup guide with screens](guides/poe1-companion-setup-visual.en.md)
- [Video walkthrough](https://youtu.be/YncdQv1nvQk) (Korean): the app in use

### Contact

- Discord: https://discord.gg/cTN8FhmCjs (questions, bug reports, release news)
- YouTube: [Backseat AI](https://www.youtube.com/@backseat-ai) (videos of it in use)

## Third-party notices / 오픈소스 고지

Bundled third-party components and their licenses (libuiohook LGPL-3.0, sherpa-onnx and transformers.js Apache-2.0, Live2D sample model, Seed-san VRM, Path of Building, data sources) are listed in [NOTICES.md](NOTICES.md). Models the app downloads on first use (SenseVoice-Small under the FunASR Model License 1.1, Silero VAD under MIT, the Path of Building engine under MIT) are named with their licenses at the download step.

설치본에 포함된 서드파티 구성 요소와 라이선스는 [NOTICES.md](NOTICES.md)에 있습니다. 첫 사용 때 내려받는 모델(SenseVoice-Small, Silero VAD, PoB 계산 엔진)은 내려받는 화면에서 이름과 라이선스를 표시합니다.

---

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Path of Exile is a trademark of Grinding Gear Games.

이 제품은 Grinding Gear Games와 제휴 관계가 없으며 Grinding Gear Games의 보증을 받지 않았습니다. Path of Exile은 Grinding Gear Games의 상표입니다.
