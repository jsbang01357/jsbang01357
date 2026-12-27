<p align="center">
  <a href="https://jisong.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark-ko.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light-ko.svg" />
      <img alt="방지송 — 공간의 도면에서, 진료의 구조로." src="./assets/header-light-ko.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <b>한국어</b> · <a href="https://github.com/jsbang01357">English</a>
</p>

<p align="center">
  <a href="https://jisong.dev/"><b>jisong.dev</b></a> ·
  <a href="https://medicalframe.ai/">MedicalFrame</a> ·
  <a href="https://orcid.org/0009-0001-5671-3814">ORCID</a> ·
  <a href="https://www.linkedin.com/in/jisongbang/">LinkedIn</a> ·
  <a href="https://www.threads.com/@jisongbang">Threads</a> ·
  <a href="https://brunch.co.kr/@jsbang">브런치</a> ·
  <a href="mailto:me@jisong.dev">me@jisong.dev</a>
</p>

> **공간의 도면에서, 진료의 구조로.**  
> [**MedicalFrame**](https://medicalframe.ai/) 창업자 겸 대표 · 건국대학교 의학 과정(2027년 2월 졸업 예정) · 고려대학교 건축사회환경공학부 졸업(2022).

공대생 때는 피난안내도를 들여다봤고, 이제는 병원 화면 사이를 오가는 진료 메모 한 줄의 동선을 따라갑니다. 의료진이 같은 내용을 두 번 적거나, 두 번의 혈액검사 사이를 짐작해야 하는 지점에서부터 만들기 시작합니다.

---

### 대표 엔지니어링 · 연구 사례

| 번호 | 시스템 | 해결하는 문제와 검증 근거 | 링크 |
| :--- | :--- | :--- | :--- |
| `01` | **MedicalFrame · HyperFrame** | 기존 EMR을 갈아엎지 않는 OpenEMR 비파괴 사이드카(`append-only`), 결정론적 파서 + HyperSOAP 검토 게이트(합성 벤치마크 `200/200`), Passkey·AES 모바일 Companion 워크플로우 | [케이스 스터디](https://jisong.dev/work/medicalframe/) · [공개 데모](https://hyperframe.medicalframe.ai/) |
| `02` | **EstroFrame v2.0** | 5개 에스트라디올 투약 경로 1-구획 Bateman 약동학 + Newton-Raphson 역산. `120명 · 297건` 합성 코호트 타당성 프리프린트(`MAE 105.7 → 102.3 pg/mL`, `r = 0.745`); React + FastAPI(`5` Golden Cases); **AsiaPATH 2026** 전자 포스터 채택 | [DOI](https://doi.org/10.5281/zenodo.25673703) · [논문·연구](https://jisong.dev/research/estroframe/) · [앱](https://estroframe.jisong.dev/) · [코드](https://github.com/jsbang01357/EstroFrame) |
| `03` | **CleanText v3.0** | 브라우저 `CSP: connect-src 'none'`으로 외부 전송을 원천 차단한 Zero-Backend EMR 검사표 파서·비식별화 도구(`1,569 LOC` TS, 4-Way 결정론적 분류, `.xlsx`) | [케이스 스터디](https://jisong.dev/work/cleantext/) · [앱](https://cleantext.jisong.dev/) |
| `04` | **jisong.dev** | 프레임워크 없는 3개 국어(`KO/EN/JA`) 정적 포트폴리오 + Cloudflare Workers · SQLite Durable Object CMS + SHA-256 중복제거 일일 R2 백업 + Python SEO CI 13종 | [아키텍처](https://jisong.dev/work/jisong-dev/) · [코드](https://github.com/jsbang01357/jisong.dev) |

---

### 실시간 활동 · Threads

<p align="center">
  <a href="https://www.threads.com/@jisongbang">
    <img src="https://threads.jisong.dev/activity/1/2516ceb6-20de-40da-9c14-f6b57b3061b3.svg" alt="Threads 최근 1년 활동 잔디 그래프 (@jisongbang)" width="100%" />
  </a>
</p>

<p align="center">
  <sub>
    직접 만든 오픈소스 <a href="https://github.com/jsbang01357/threads-10k"><b>threads-10k</b></a>로 Cloudflare Workers 무료 요금제(<code>$0/월</code>)에서 자동 동기화 ·
    <a href="https://www.threads.com/@jisongbang">@jisongbang</a> ·
    <a href="https://threads.jisong.dev/grass">쓰레드 잔디 만들기</a>
  </sub>
</p>

---

### 오픈소스 & 작업실

- **[threads-10k](https://github.com/jsbang01357/threads-10k)** — 위 실시간 잔디 그래프를 구동하는 셀프호스팅 Threads MCP 서버 & 성장 분석 도구 (`$0/월`, [데모](https://threads.jisong.dev/demo)).
- **[jisong-toolbox](https://github.com/jsbang01357/jisong-toolbox)** — 문서, PDF, 이미지, 텍스트, 데이터를 기기 안에서만 처리하는 로컬 도구 모음(웹 · macOS 앱 · CLI, [앱](https://toolbox.jisong.dev/)).
- **[BibleFrame](https://github.com/jsbang01357/BibleFrame)** — 서버 없이 브라우저에서 바로 검색하고 이어 듣는 성경 앱 및 포터블 RAG 코퍼스([앱](https://bibleframe.jisong.dev/)).
- **[RIHP_RAG](https://github.com/jsbang01357/RIHP_RAG)** — 출처 링크가 연결되는 보건의료 정책 정적 검색 엔진([앱](https://rihp.jisong.dev/)).
- **[bookframe](https://github.com/jsbang01357/bookframe)** — 마크다운 원고와 삽화를 넘기면 책 PDF가 나오는 공통 조판기.
- **임상 · 약동학 시제품** — [VoiceGrape](https://github.com/jsbang01357/VoiceGrape)(이비인후과 음성 분석) · [AndroFrame](https://github.com/jsbang01357/AndroFrame)(트랜스남성 GAHT 약동학) · [NeuroFrame](https://github.com/jsbang01357/NeuroFrame)(교대근무 인지 플래너) · [MalariaFrame](https://github.com/jsbang01357/MalariaFrame)(질병청 지침 기반 CDSS) · [CareFrame](https://github.com/jsbang01357/CareFrame) · [PharmaFrame](https://github.com/jsbang01357/PharmaFrame).
- **[지송 오락실](https://games.jisong.dev/)** — 병원을 무대로 한 시스템·병목 게임 4편 (*백만 외래 보기*, *점심을 지켜라!*, *항생제 키우기*, *불 켜진 의원*).

전체 **39개 프로젝트** 모아보기 → [jisong.dev/projects](https://jisong.dev/projects/)

---

### 건축물 개요 & 코드 너머의 작업

| 구분 | 내용 |
| :--- | :--- |
| **기초 (Foundation)** | `2022` · 고려대학교 건축사회환경공학부 졸업(ABEEK · 우등 · 조기졸업 · 2년 전액장학금) · 조지워싱턴대학교 방문학생(`2019`) |
| **상부 (Superstructure)** | `2027.02 졸업 예정` · 건국대학교 의학 과정(수석 입학) |
| **증축 (Extension)** | `2026.06–현재` · **MedicalFrame** 창업자 겸 대표 · AsiaPATH 2026 전자 포스터 채택(방콕) |
| **집필 (`6권`)** | [지송 책방](https://jisong.dev/books/) — *가능성의 부채*, *어떻게 딸깍할 것인가*, [*의세계에 전생한 공학자는 자꾸 모델을 만든다*](https://github.com/jsbang01357/mes.jisong.dev), [*나는 딴 돈의 절반만 가져가*](https://github.com/jsbang01357/mhm.jisong.dev), [*Codex, 니 이름은 이제부터 춘식이야*](https://github.com/jsbang01357/codex.jisong.dev), *KMLE 정리본* |
| **사진** | [Quiet Structure](https://photo.jisong.dev/) — 빛, 공간, 건축의 선이 잠시 맞물리는 순간들 ([코드](https://github.com/jsbang01357/Photo_jisong)) |

<details>
<summary><b>기록실 · 기술 스택, 어학 & 자격</b></summary>

- **개발 스택**: Python, TypeScript, JavaScript, React, FastAPI, Cloudflare Workers · Durable Objects · R2, SQLite, Docker, Google Cloud, Flutter/Dart, Streamlit
- **관심 분야**: Healthcare AX, 임상정보학, 약동학 모델링, 결정론적 EMR 파이프라인, Zero-Framework 엣지 아키텍처, Obsidian PKM
- **어학**: 한국어(모국어), 영어(TOEFL iBT 110 · New TEPS 550), 일본어(JLPT N1)
- **자격 · 회원**: KALS Provider · 멘사 코리아 정회원 · 전체 이력서 및 PDF는 [jisong.dev/cv](https://jisong.dev/cv/)

</details>

---

<sub>
  <b>안내:</b> 이곳의 의료·약동학 도구는 연구·교육·합성 검증용 시제품이며, 검증되지 않은 독립적 임상 의사결정에 사용할 수 없습니다.<br/>
  프로필 아바타는 <a href="https://jisong.dev/choonsik/">춘식이</a>입니다—책을 조판하고 소프트웨어를 만들며 AI 작업 파트너에게 붙여 준 이름입니다. 행사 소개 자료와 명함은 <a href="https://jisong.dev/card/">jisong.dev/card</a>에서 보실 수 있습니다.
</sub>
