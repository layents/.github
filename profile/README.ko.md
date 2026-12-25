<p align="center">
  <a href="https://layent-architecture.clickaround8.workers.dev"><img src="assets/banner.png" alt="LAYENT — AI agents for architectural design" width="100%"></a>
</p>

<h3 align="center">필지 번호에서 평면, 입면, 제안서까지.</h3>

<p align="center">
  <a href="https://layent-architecture.clickaround8.workers.dev"><img src="https://img.shields.io/badge/홈페이지-1c1b19?style=for-the-badge" alt="Website"></a>
  <a href="https://layent-architecture.clickaround8.workers.dev/works"><img src="https://img.shields.io/badge/기술_블로그-7048a8?style=for-the-badge" alt="Tech blog"></a>
  <a href="mailto:layentlabs@gmail.com"><img src="https://img.shields.io/badge/문의-3f78b5?style=for-the-badge" alt="Contact"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b></p>

<br>

Layent는 건축 초기 설계를 맡는 AI 에이전트 팀을 만듭니다. 대지 조사, 법규 검토, 주차 배치, 평면 작성처럼 에이전트마다 한 가지 일을 맡고, 결과를 다음 에이전트에 넘깁니다.

**AI가 제안하고, 프로그램이 재고 검사합니다.** 치수, 면적, 법규 한도는 프로그램이 계산합니다. 확인하지 못한 내용은 미확인으로 표시합니다.

<table>
<tr>
<td width="50%"><img src="assets/scene.gif" alt="Scene Agent" width="100%"></td>
<td width="50%"><img src="assets/elevation.gif" alt="Elevation Agent" width="100%"></td>
</tr>
</table>

## 에이전트

<table>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/reading-land"><img src="assets/site.gif" alt="Site Context Agent" width="100%"></a>
<b>Site Context Agent</b><br>
<sub>필지 번호를 넣으면 경계, 도로, 지형, 용도지역을 모아 정리합니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/law-as-graph"><img src="assets/law.gif" alt="Law Agent" width="100%"></a>
<b>Law Agent</b><br>
<sub>대지에 적용되는 법규를 찾아 건폐율, 용적률, 층수를 계산하고 근거 조문을 함께 보여줍니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/parking-first"><img src="assets/masterplan.gif" alt="Master Plan Agent" width="100%"></a>
<b>Master Plan Agent</b><br>
<sub>건물 위치, 차량 진입로, 지상·지하 주차, 램프를 함께 배치합니다.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/not-an-image"><img src="assets/mass.gif" alt="Mass Agent" width="100%"></a>
<b>Mass Agent</b><br>
<sub>대지에 맞는 건물 덩어리(매스)를 여러 개 만들고 비교합니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/floor-plans"><img src="assets/plan.gif" alt="Plan Agent" width="100%"></a>
<b>Plan Agent</b><br>
<sub>건물 매스를 받아 층마다 코어, 복도, 업무공간을 배치한 평면도를 만듭니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/unit-partition"><img src="assets/kmass.gif" alt="KMass Agent" width="100%"></a>
<b>KMass Agent</b><br>
<sub>한 층의 바닥을 원하는 면적의 세대로 나눕니다.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/one-column"><img src="assets/structure.gif" alt="Structure Agent" width="100%"></a>
<b>Structure Agent</b><br>
<sub>건축가의 요청에 맞춰 기둥과 보를 배치하고, 차로와 겹치는 곳을 찾아 고칩니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/one-mass-seven-faces"><img src="assets/elevation-still.jpg" alt="Elevation Agent" width="100%"></a>
<b>Elevation Agent</b><br>
<sub>건물 형태는 바꾸지 않고 창, 루버, 외장재가 다른 입면을 여러 개 만듭니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/one-scene"><img src="assets/scene-still.jpg" alt="Scene Agent" width="100%"></a>
<b>Scene Agent</b><br>
<sub>대지 주변 300 m의 건물과 도로, 설계안을 하나의 3D 모델로 만듭니다.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/proposal-deck"><img src="assets/deck.gif" alt="Pascal Agent" width="100%"></a>
<b>Pascal Agent</b><br>
<sub>설계 결과를 모아 바로 수정할 수 있는 PPTX 제안서를 만듭니다.</sub>
</td>
<td width="33%" valign="top">
<a href="https://layent-architecture.clickaround8.workers.dev/works/agents-that-stop"><img src="assets/orchestrator.gif" alt="Orchestrator Agent" width="100%"></a>
<b>Orchestrator Agent</b><br>
<sub>사용자의 요청을 받아 필요한 에이전트를 순서대로 부르고, 결과를 확인해 전달합니다.</sub>
</td>
<td width="33%" valign="top" align="center">
<br><br><a href="https://layent-architecture.clickaround8.workers.dev/works"><b>글 11편 모두 보기 →</b></a>
</td>
</tr>
</table>

## 결과

| | 측정 결과 | 글 |
| --- | --- | --- |
| **Law** | 법령 74개를 **조문 38,129개**의 그래프로 연결 | [읽기](https://layent-architecture.clickaround8.workers.dev/works/law-as-graph) |
| **Plan** | 검사를 통과한 건물 10동 중 **6동 → 9동**, 전체 실행 시간 **234분 → 109분** | [읽기](https://layent-architecture.clickaround8.workers.dev/works/floor-plans) |
| **Structure** | 차로를 비워 달라는 요구에 따라 기둥 **62개 → 34개** | [읽기](https://layent-architecture.clickaround8.workers.dev/works/one-column) |
| **Master Plan** | 주차 50대를 넣은 **배치안 7개** 비교 | [읽기](https://layent-architecture.clickaround8.workers.dev/works/parking-first) |
| **Pascal** | 설계 데이터로 만든 수정 가능한 **37쪽** PPTX | [읽기](https://layent-architecture.clickaround8.workers.dev/works/proposal-deck) |

Plan 수치는 같은 건물 10동을 세 번 시험한 결과입니다. 중간에 일부 검사 항목을 경고로 바꾼 영향도 있습니다. 글마다 실패한 것과 아직 시험하지 않은 것도 함께 적었습니다.

## 에이전트가 함께 일하는 방식

<p align="center"><img src="assets/system.png" alt="전체 시스템 구성" width="100%"></p>

Orchestrator가 각 에이전트에 일을 보내고, 답변을 검사한 뒤 버전과 함께 저장합니다. 검사에서 떨어지면 담당 에이전트가 다시 작업합니다. 마지막 선택은 사람이 합니다.

## 문의

에이전트는 개발 중이며 소스 코드는 비공개입니다. 데모나 협업은 **[layentlabs@gmail.com](mailto:layentlabs@gmail.com)** 으로 연락해 주세요.
