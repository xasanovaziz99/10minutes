# 10분 인생 · 10-Minute Life

외국인 유학생의 한국 1년을 카드 20장, 약 2분으로 겪어 보는 픽셀 아트 브라우저 게임.
A pixel-art browser game: one year of an international student in Korea, in 20 cards and about 2 minutes.
Пиксельная браузерная игра: год иностранного студента в Корее за 20 карточек и примерно 2 минуты.

- **실행 / Run / Запуск**: `index.html` 을 더블클릭. 설치·빌드 없음.
- **언어 / Language / Язык**: 타이틀 화면 오른쪽 위 **EN** ↔ **한국어** 버튼, 또는 `index.html?lang=en` / `?lang=ko`.

---

## 🇰🇷 왜 만들었나요

**이 게임은 실제 이야기로 만들었습니다.**
게임에 나오는 사건은 지어낸 것이 아니라, 한국에서 공부하는 외국인 유학생들이 실제로 겪는 일입니다. 유학생 친구들과 대학원 선배에게 게임을 보여 주고 피드백을 받아, 그 이야기들을 사건 카드로 계속 추가했습니다. (인물과 대사는 각색했고, 금액과 기간은 게임에 맞게 단순하게 줄였습니다.)

**전하고 싶은 것은 하나입니다: 서류와 기한은 가볍게 보면 안 됩니다.**
유학 생활은 공부만 잘하면 되는 것이 아닙니다. 서류 한 장, 날짜 하루 때문에 1년이 끝날 수 있습니다.

| 가볍게 넘기기 쉬운 것 | 실제로 생기는 일 |
|---|---|
| 비자(D-2) 연장을 "나중에" | 하루만 넘겨도 불법 체류 → 범칙금, 강제 출국 |
| 시간제취업허가 없이 알바 | 단속되면 학생은 강제 출국·입국 금지, 사장은 벌금 |
| 건강보험료 연체 | 병원비 혜택 제한, 비자 연장에 불이익 |
| 등록금 납부 독촉 무시 | 제적 → 유학 비자도 유지할 수 없음 |
| 임대차 계약서·월세 | 월세 2번 연체하면 계약 해지, 보증금 분쟁 |
| 이사 후 체류지 변경 신고 | 14일을 넘기면 과태료 |
| "서류 해결해 준다"는 브로커 | 위조 서류는 강제 출국. 책임은 학생에게 남음 |

게임에서는 이런 실수를 **미리, 안전하게** 해 볼 수 있습니다. 그래서 현실에서는 하지 않게 되는 것이 목표입니다.
모든 엔딩에는 "이건 게임이지만, 현실입니다"와 "이럴 땐 이렇게"가 나옵니다.

**모든 엔딩 화면에 "☎ 혼자 해결하지 마세요" 칸이 있습니다.** 그 엔딩에 맞는 실제 번호 3개가 항상 나옵니다 (예: 퇴거 → 법률구조공단·생활관·다산콜센터, 지루해서 사망 → 국제교류처·학생상담센터·서울글로벌센터). 번호는 2026년 12월에 각 기관 공식 홈페이지에서 확인했습니다.

| 전화 | 어디 | 언제 |
|---|---|---|
| ☎1345 | 외국인종합안내센터 (20개 언어, 평일 9~22시) | 비자·체류·시간제취업허가 |
| ☎1350 | 고용노동부 상담센터 | 임금 체불, 폭언 |
| ☎132 | 대한법률구조공단 | 월세·보증금·빚·계약 무료 법률 상담 |
| ☎1577-1000 | 국민건강보험공단 (외국어 7번, ☎033-811-2000) | 보험료, 분할 납부 |
| ☎109 | 자살예방상담전화 (24시간) | 마음이 힘들 때 |
| ☎1577-1366 | 다누리콜센터 (13개 언어, 24시간) | 모국어로 생활 상담 |
| ☎02-120 | 서울 다산콜센터 (외국어 9번) | 서울 생활 민원 |
| ☎02-2075-4180 | 서울글로벌센터 | 외국인 생활 상담, 한국어 수업 |
| ☎112 · ☎119 | 경찰 · 응급 (통역 지원) | 시비·범죄, 응급 상황 |

**서울과학기술대학교 (SeoulTech)**

| 전화 | 어디 | 언제 |
|---|---|---|
| ☎02-970-9206 | 국제교류처 유학생지원팀 | 비자 연장, 시간제취업허가, 학업·등록금 상담, 유학생회 |
| ☎02-970-9340 | 학생상담센터 (제2학생회관 3층) | 개인 상담 (무료, 비밀 보장) |
| ☎02-970-7119 | 보건진료소 (제2학생회관 2층, 평일 9~18시) | 교내 진료, 건강 상담 |
| ☎02-970-9145 | 생활관 행정실 | 기숙사 입사 문의 |

번호가 바뀌면 `index.html` 의 `const TELS=` (번호와 기관 이름)와 `const HELP=` (엔딩별 3개)만 고치면 됩니다. 영어 문구는 `tools/i18n/extra.tsv`.

**누구를 위한 게임인가요**
- 한국에 오려고 하거나 막 온 유학생: 무엇을 언제 챙겨야 하는지 2분 안에 알 수 있습니다.
- 유학생과 함께 공부하는 한국인 학생과 교직원: 옆자리 유학생이 무엇을 견디고 있는지 볼 수 있습니다.
- 해외에서 공부하는 한국인 학생도 비슷한 일을 겪는다는 이야기를 많이 들어서, 영어 버전을 추가했습니다.

> 이 게임은 법률 자문이 아닙니다. 규정은 바뀔 수 있으니, 실제 절차는 학교 국제교류본부, 하이코리아(hikorea.go.kr), ☎1345 에서 꼭 확인하세요.

---

## 🇬🇧 Why this game exists

**It is made from real stories.** The events in the game are not invented: they are things international students in Korea really go through. I showed the game to international friends and a senior in graduate school, and kept adding their stories and feedback as event cards. (Characters and lines are adapted; amounts and periods are simplified to fit a game.)

**One message: paperwork and deadlines are serious.** Studying abroad is not only about grades. One document or one missed day can end the whole year: a late visa extension becomes illegal stay; a part-time job without a work permit means deportation; unpaid health insurance blocks your visa extension; ignored tuition notices lead to expulsion, and without enrollment there is no student visa; forged documents from a "broker" end in deportation, and the responsibility stays with the student.

The game lets you make these mistakes **early and safely**, so you don't make them in real life. Every ending shows what happens in reality, what to do, and a "You don't have to handle this alone" box with **three real phone numbers** chosen for that ending: national lines (☎1345 immigration, ☎1350 labor, ☎132 legal aid, ☎109 crisis line, ☎1577-1366 Danuri, ☎112, ☎119) and SeoulTech offices (International Affairs ☎02-970-9206, Counseling Center ☎02-970-9340, Health Clinic ☎02-970-7119, Housing ☎02-970-9145). Numbers were checked on the official sites in December 2026.

The English version was added because many people said Korean students abroad face very similar situations. The English text has not been proofread by a native speaker yet.

> This game is not legal advice. Rules change: check with your school's international office, HiKorea (hikorea.go.kr) or ☎1345.

---

## 🇷🇺 Зачем эта игра

**Игра сделана на реальных событиях.** События в игре не выдуманы: это то, что на самом деле происходит с иностранными студентами в Корее. Я показывал игру друзьям-иностранцам и старшему товарищу из магистратуры и по их отзывам добавлял новые карточки. (Персонажи и реплики собирательные, суммы и сроки упрощены под игру.)

**Главная мысль: к документам и срокам надо относиться серьёзно.** Учёба за границей — это не только оценки. Из-за одной бумаги или одного пропущенного дня может закончиться весь год: не продлил визу вовремя — нелегальное пребывание; работа без разрешения — депортация; долг по медстраховке — отказ в продлении визы; проигнорировал счёт за учёбу — отчисление, а без учёбы нет и студенческой визы; поддельные документы от «брокера» — депортация, а отвечает студент.

В игре эти ошибки можно совершить **заранее и безопасно**, чтобы не совершать их в жизни. В каждой концовке написано, как это бывает в реальности и что делать, а ниже всегда есть блок «☎ 혼자 해결하지 마세요» с **тремя настоящими телефонами**, подобранными под эту концовку: общекорейские линии (☎1345, ☎1350, ☎132, ☎109, ☎1577-1366, ☎112, ☎119) и службы SeoulTech (международный отдел ☎02-970-9206, психологический центр ☎02-970-9340, медпункт ☎02-970-7119, общежитие ☎02-970-9145). Номера сверены с официальными сайтами в декабре 2026 года.

> Игра не заменяет юридическую консультацию. Правила меняются: проверяйте в международном отделе вуза, на HiKorea (hikorea.go.kr) или по ☎1345.

---

## 게임 방법

### 조작
- 버튼만 누르면 됩니다. 키보드: `1` `2` `3` 선택, `Space` 계속.
- 화면 위 버튼: **?** 도움말(목표 다시 보기) · **II** 일시정지 · 🔊 소리 · ⛶ 전체 화면 · **EN/한국어** (타이틀 화면에서만).
- **자동으로 눌리는 버튼은 없습니다.** 20초 넘게 망설이면 기분만 -3. 결과 화면은 **계속** 을 누를 때까지 남습니다.

### 화면 읽는 법 (PC)
- 왼쪽 위: **"3 / 12개월 · 5월 · 낮"** (한국에서 보낸 달, 달력, 시간대)과 통장 잔액. 빚은 빨간색.
- 오른쪽: 내 상태(건강 · 학점 · 기분 · 친구 · 지루함) → 생활 체크(보험 · 비자 · 근로허가) → 졸업 조건 4개 → 사건 카드.
- 큰돈이 들어오거나 나가면 왼쪽 위에 은행 알림이 뜹니다.

### 🎓 졸업 조건 (전부 ✓ 여야 졸업)
학점 **3.0 이상** · **TOPIK 4급** (시험은 6월, 9월 두 번뿐) · **졸업작품** (10월 제출 → 1월 심사) · **등록금 완납**. 그리고 빚 없이, 버틸 힘(기분)이 남아 있어야 합니다.
하나라도 모자라면 엔딩은 **졸업 유예**이고, 무엇이 모자랐는지 알려 줍니다.

### ⚠️ 이러면 게임 끝
빚 50만 원 초과 → 귀국 · 건강이나 기분 0 → 쓰러짐, 번아웃 · 월세 2번 밀림 → 퇴거 · 싸움, 위조 서류 → 즉시 강제 출국.
대부분은 처음 한 번 ⚠️ 경고 사건이 먼저 옵니다. 선택에 운은 없습니다: 함정 버튼은 항상 함정, 안전한 버튼은 항상 안전합니다.

### 엔딩 10개
졸업 · 졸업 유예 · 운 좋은 미등록 체류자 · 강제 출국 · 제적 · 퇴거 · 쓰러짐 · 죽음 · 지루해서 사망 · 번아웃.
본 엔딩은 타이틀의 🃏 엔딩 도감에 모이고, 10개를 모두 모으면 🏆 히든 엔딩이 열립니다. 엔딩 화면의 📸 카드 저장으로 결과를 이미지로 남길 수 있습니다.
두 번째 판부터는 학생이 지난 엔딩을 기억합니다 ("…또 나야?").

---

## 만드는 사람을 위한 메모

- **구조**: 파일 하나(`index.html`). 캔버스 320×180 픽셀 아트 위에 HTML 인터페이스. 그림은 사각형으로 직접 그리고, 소리는 WebAudio. 글꼴(Galmuri, Press Start 2P)은 인터넷에서 불러오고, 오프라인이면 기본 글꼴로 나옵니다.
- **사건 추가**: `index.html` 에서 `const EVENTS=[` 를 찾아 아래 형식으로 넣습니다.

```js
{id:'my1', w:1.5, loc:'cafe', title:'제목', text:'상황 설명', tip:'현실 정보 한 줄', opts:[
  {t:'버튼 1', fx:{money:-10000, mood:5}, act:'happy', res:'결과 문장'},
  {t:'버튼 2', fx:{mood:-3}, act:'sad', res:'결과 문장'}]},
```

| 필드 | 뜻 |
|---|---|
| `w` | 등장 가중치 (보통 1~2) |
| `loc` | 장소 (`home campus lecture library cafe street subway bank hospital` 등) |
| `once` / `if:S=>…` / `when:['night']` | 한 번만 / 조건 / 시간대 |
| `fx` | `money health grades mood friends bored` 변화량 |
| `act` | 행동 애니메이션 (`study work eat sleep pay earn party cry scold happy sad` 등) |
| `tip` | 결과 화면에 나오는 **📌 현실** 정보 |

- **밸런스 확인**: `node tools/sim.js`. 현재 사건 141개, 신중하게 고르면 졸업 약 70~73%, 아무거나 누르면 약 1%.
- **영어 번역**: 표는 `tools/i18n/en-*.tsv` (`번호<TAB>영어`), 새 문장은 `tools/i18n/extra.tsv` (`한국어<TAB>영어`). 고친 뒤 `python3 tools/i18n/build.py` 를 실행하면 `index.html` 에 다시 들어갑니다. 게임 규칙 코드는 건드리지 않습니다.
- **스크린샷용 주소**: `index.html?shot=city` · `?shot=brief` · `?shot=secret` · `?season=winter` (표지 계절). 저장된 그림은 `screenshots/` 에 있습니다.
