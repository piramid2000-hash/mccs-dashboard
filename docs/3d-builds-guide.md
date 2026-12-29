# 그림을 입체 설계도로 — seion-3d-builds 사용법

스킬 위치: `.claude/skills/seion-3d-builds/SKILL.md`

유튜브 쇼츠 「클로드 3D 빌드 사용법｜공책 그림 한 장이 입체 설계도와 조립 순서로」(그래서 그게 뭐야?)를 계기로 만들었다.
영상 본편과 자막은 열지 못해 **제목과 공개 썸네일 장면**으로 주제를 확인하고, 기능 내용은 Anthropic 공식 도움말과 3D Builds 배포 지침을 근거로 썼다.

## 준비

- Pro·Max·Ultra 요금제 (베타 기능).
- 설정 > Capabilities 에서 코드 실행·파일 생성을 켠다.
- 설계 한 번은 일반 대화보다 사용량을 많이 쓴다.

## 이렇게 말하면 된다

그림이나 사진을 올리고 **용도 · 맞아야 하는 치수 · 만드는 방법** 세 가지를 적는다.

- "이 공책 그림대로 시편 홀더 만들어줘. 시편은 25×100×3 mm, SLS로 찍을 거야. 조립 순서도."
- "사진 속 센서를 벽에 다는 브래킷. 센서 폭 42 mm, M4 볼트 2개."
- "지름 50 mm 원판 성형 몰드. 건조 수축 5 %, 소성 수축 8 %."

사진만 올리면 실제 크기를 알 수 없다. 자를 옆에 놓고 찍거나 치수 하나를 적는다.

## 주의

- **출원 전 핵심 형상은 먼저 말한다.** 링크가 생기는 3D Builds 대신 파일로만 받는 방법을 권한다.
- 응력·동작 시험은 추정이다. 힘·열·압력을 받는 부품은 자격 있는 사람의 검토와 실물 시험을 거친다.
- 격자(자이로이드·TPMS)는 `seion-lattice-design` 을 쓴다.

## 출처

- [Claude 3D Builds 도움말](https://support.claude.com/en/articles/19151300)
- [Claude 3D Builds 소개](https://claude.com/ko/resources/articles/claude-3d-builds)
- [원본 쇼츠](https://youtube.com/shorts/-RJ_PwYCgXQ)
