<div align="center">

# 📚 Let's Study Now

**지금 바로, 함께 공부하는 실시간 스터디 그룹 매칭 웹 서비스**

[![Demo](https://img.shields.io/badge/Demo-let--s--study--now--web.vercel.app-4CAF50?style=flat-square&logo=vercel&logoColor=white)](https://let-s-study-now-web.vercel.app)

<sub>※ 발표 기간 뒤 백엔드(Render) 서버를 내려 지금은 화면만 열리고 로그인·스터디룸은 동작하지 않습니다. 아래 시연 화면을 참고해 주세요.</sub><br/>
<sub>영남대학교 컴퓨터공학과 「소프트웨어공학」 팀 프로젝트 · 2025년 2학기</sub>

</div>

---

## 프로젝트 소개

혼자 공부하면 집중이 잘 안 되고 금방 지칩니다. **Let's Study Now**는 로그인만 하면 바로 들어갈 수 있는 **오픈 스터디룸**과, 그룹·초대 링크로 만드는 **그룹 스터디룸**에서 다른 사람과 함께 공부하는 환경을 제공합니다. 스터디룸 안에서는 실시간 채팅과 질문·답변, 공부/휴식 상태, 뽀모도로 타이머, 공부 시간에 따른 레벨업으로 꾸준히 공부할 동기를 만듭니다.

## 핵심 기능

| 기능 | 설명 |
|:----:|------|
| 오픈 스터디 | 공부 분야별 공용 방 목록·생성·입장, 빈 방 자동 정리 |
| 그룹 스터디 | 그룹 생성, **초대 링크**로 멤버 초대, 그룹 전용 스터디룸 |
| 실시간 스터디룸 | STOMP 채팅, **질문·답변·채택**, 이미지 전송, 참여자 목록 |
| 타이머 · 레벨 | 공부/휴식 전환, 뽀모도로, 집중 사운드, 공부 시간 = 경험치 → 레벨업 |
| 체크리스트 | 날짜별 할 일 관리, 월별 달성 현황 |
| 회원 · 프로필 | JWT 로그인, 프로필 사진(S3), 비밀번호 변경, 탈퇴 |

## 시스템 구조

![시스템 아키텍처](./architecture.png)

| 구분 | 기술 |
|:----:|------|
| 프론트엔드 | React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui · STOMP(SockJS) |
| 백엔드 | Spring Boot 3.2 · Java 17 · Spring Security + JWT · Spring Data JPA · WebSocket(STOMP) · Swagger |
| 데이터 · 인프라 | Azure Database for MySQL · AWS S3 · Docker |
| 협업 | GitHub Actions(PR 자동 라벨·리뷰어 지정·댓글), PR·이슈 템플릿 |

## 화면 (배포 사이트 시연, 2025.12)

**두 사용자가 같은 스터디룸에서 질문 → 답변 → 채택** — 왼쪽이 질문한 사람, 오른쪽이 답변한 사람. 채택이 양쪽에 바로 반영됩니다.

<img src="./demo_qna.jpg" width="860"/>

**그룹 초대 링크** — 멤버 목록에서 초대 링크를 복사해(왼쪽) 다른 사용자에게 보내면, 로그인 뒤 그룹에 바로 가입됩니다(오른쪽).

<img src="./demo_invite.jpg" width="860"/>

<details>
<summary>기획 단계 UI 프로토타입</summary>

| 메인 | 그룹 스터디룸 |
|:---:|:---:|
| <img src="./ui_main.png" width="420"/> | <img src="./ui_studyroom.png" width="420"/> |

</details>

## 레포지토리

| 레포 | 설명 |
|:----:|------|
| [Let-s-Study-Now_web](https://github.com/Let-s-Study-Now/Let-s-Study-Now_web) | 프론트엔드 |
| [Let-s-Study-Now_was](https://github.com/Let-s-Study-Now/Let-s-Study-Now_was) | 백엔드 (최종 코드는 `develop` 브랜치) |
| [Let-s-Study-Now_doc](https://github.com/Let-s-Study-Now/Let-s-Study-Now_doc) | 요구사항 명세(SRS) · 설계 명세(SDS) |

## 팀

| 이름 | 역할 |
|:---:|------|
| 이성진 [@FAITRUEE](https://github.com/FAITRUEE) | 팀장 · 프론트엔드 · GitHub 협업 자동화 · 문서 취합 |
| 김연웅 [@dusdnd301](https://github.com/dusdnd301) | 프론트엔드 |
| 류다영 [@ryudayeong](https://github.com/ryudayeong) | 프론트엔드 |
| 류승래 [@ryu2293](https://github.com/ryu2293) | 백엔드 |
| 김주영 [@kimjuyoung126](https://github.com/kimjuyoung126) | 백엔드 |
| [@damins0406](https://github.com/damins0406) | 백엔드 |

---

<div align="center"><sub>Let's Study Now · 영남대학교 컴퓨터공학과 · 2025</sub></div>
