# 웹 디자인 도구 (세이온연구소)

유튜브 쇼츠 「클로드 웹 디자인」(홍익인간 채널)이 소개한 5가지 도구를 검토하고, 필요한 2가지만 설치했다.
영상 본편은 열지 못해 **공개 썸네일에 찍힌 도구 이름**과 각 도구의 원본 저장소를 근거로 판단했다.

| 도구 | 하는 일 | 판단 | 이유 |
|---|---|---|---|
| **Unslop** (heydamir/unslop, CC BY 4.0) | 이미 있는 화면에서 'AI가 만든 티'를 걷어내고 다시 디자인 | ✅ 설치 | 순수 HTML·CSS 지원, 한글 화면 규칙 포함 |
| **Hallmark** (nutlope/hallmark, MIT) | 새 페이지 디자인, 기존 화면 점검(audit) | ✅ 설치 | 홈페이지·기술 소개 페이지용. 자동 검사기 포함 |
| **Hairline** (lucasmarkes/hairline, MIT) | 마우스에 반응하는 선화 그림 제작 | 보류 | 장식 그림용. 지금 꼭 필요한 곳이 없음 |
| **Astryx** (facebook/astryx, MIT) | Meta 의 React 디자인 시스템 | ❌ 제외 | React 전용. 우리 화면은 Streamlit·순수 HTML |
| **21st.dev** | React 부품을 찾아 넣는 외부 서비스 | ❌ 제외 | React 위주이고 별도 가입·API 키 필요 |

## 쓰는 법

이 저장소로 Claude Code 세션을 열면 바로 쓸 수 있다.

- 기존 화면 고치기: `/unslop exec_dashboard/pwa/index.html` → 점검 목록과 방향을 먼저 보여 주고, 승인하면 고친다.
- 점검만 받기: `/hallmark audit exec_dashboard/pwa/index.html`
- 새 페이지 만들기: `/hallmark 세이온연구소 홈페이지. 방문자는 공동연구를 찾는 기업, 목표는 문의`

사진·실제 수치·로고를 함께 주면 결과가 좋아진다. 연구 수치·인증·고객사는 준 것만 쓰도록 해 두었다.

## 주의

- **미공개 특허·시험 데이터는 공개 페이지 요청에 넣지 않는다.** 출원 전 공개는 신규성에 영향을 줄 수 있다.
- Hallmark 는 `TOGETHER_API_KEY` 가 있을 때만 그림 설명을 외부(together.xyz)로 보낸다. 키를 넣지 않았으므로 꺼져 있다.
- Hallmark 가 넣는 사진(Wikimedia)과 웹 글꼴은 외부 주소를 쓴다. 공개 전에 실제 사진으로 바꾼다.
- PPT 는 이 도구가 아니라 `seion-presentation` 스킬을 쓴다.

## Hallmark 화면 렌더 검사 (선택)

코드 검사는 설치 없이 된다. 실제 화면까지 띄워 검사하려면 아래를 실행한다. 클라우드 세션은 매번 새로 만들어지므로 그때마다 다시 필요하다.

```bash
npm i --prefix ~/.seion-design --ignore-scripts puppeteer-core
export HALLMARK_PUPPETEER=~/.seion-design

# 아래는 클라우드 세션(root 계정)에서만 필요. PC 는 설치된 크롬을 알아서 찾는다
printf '#!/bin/sh\nexec /opt/pw-browsers/chromium --no-sandbox "$@"\n' > ~/.seion-design/chrome.sh
chmod +x ~/.seion-design/chrome.sh
export CHROME_PATH=~/.seion-design/chrome.sh
```

## 버전

| 스킬 | 원본 커밋 | 바꾼 점 |
|---|---|---|
| `.claude/skills/unslop` | `7b01aa91a3f0074dadc00d6d4b3d098ab12dcbfd` | 없음 (LICENSE 만 함께 복사) |
| `.claude/skills/hallmark` | `04977e15f3dfd6ee4b74c887dac3eb52665d6c92` | `SKILL.md` 에 한국어·연구 수치 안내 한 문단 추가, 시험용 파일 제외 |

원본이 바뀌어도 자동으로 갱신되지 않는다. 올릴 때는 내용을 다시 확인하고 폴더를 교체한다.
