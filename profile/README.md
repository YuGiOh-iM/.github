<p align="center">
  <img src="./assets/banner_v6_christmas_2x.png" alt="유희왕 — 축제가 없었다면? 카드 매출로 보는 경기도 축제 효과" width="100%">
</p>

<h1 align="center">축제가 없었다면?</h1>

<p align="center">
  <b>경기도 지역축제의 카드 매출 순증을 추정해 예산과 기획 결정을 돕는 서비스</b><br>
  iM Digital Banker Academy의 5인 팀 유희왕(YuGiOh-iM)이 만듭니다.
</p>

<p align="center">
  <a href="https://yugiohfe.vercel.app"><img src="./assets/btn_service.svg" alt="서비스 열기" height="40"></a>
  &nbsp;
  <a href="https://yugiohbe.vercel.app/docs"><img src="./assets/btn_api.svg" alt="API 문서" height="40"></a>
  &nbsp;
  <a href="https://github.com/YuGiOh-iM/.github/blob/main/CONTRIBUTING.md"><img src="./assets/btn_convention.svg" alt="컨벤션" height="40"></a>
</p>

<p align="center">
  <img src="./assets/concept.svg" alt="개념도. 축제 기간의 실제 카드 매출과, 축제가 없었다면 나왔을 매출의 차이가 순증액이다" width="100%">
</p>

축제 기간의 실제 카드 매출을 "축제가 없었다면 나왔을 매출"과 비교해, 축제가 지역에 더한 매출을 추정합니다.

<table>
  <tr>
    <td align="center" width="33%"><b>10개 시</b><br>광명 · 부천 · 수원 · 시흥 · 안산 · 안양 · 용인 · 포천 · 하남 · 화성</td>
    <td align="center" width="33%"><b>3년 10개월</b><br>2022.01.01 –<br>2025.10.31<br><sub>부천은 2024.12.31까지</sub></td>
    <td align="center" width="33%"><b>축제 80건</b><br>개최 기간 10일 이하 축제<br><sub>같은 축제도 해마다 따로 셈</sub></td>
  </tr>
</table>

**누가 쓰나** 시 예산 담당자 · 시의원, 축제 기획자

> [!NOTE]
> **진행 상태 (2026.12.30 기준)** 분석과 서비스 배포를 마치고 보고서와 발표를 준비하고 있습니다.

## 무엇을 알아냈나

축제 80건 가운데 자료가 충분한 79건을 계산했습니다.

<table>
  <tr>
    <td align="center" width="33%"><b>증가 추정 17건</b><br>나머지 62건은 효과 불분명,<br>감소 추정은 없음</td>
    <td align="center" width="33%"><b>평균 +5.7%</b><br>주말에 짧게 열린 축제 68건<br><sub>90% 구간 +1.7 ~ +10.0%</sub></td>
    <td align="center" width="33%"><b>7.4%p 차이</b><br>직전 7일과 비교하면<br>효과를 보통 이만큼 크게 봄</td>
  </tr>
</table>

효과 불분명은 효과가 없다는 뜻이 아니라, 평소의 매출 변동과 구분되지 않는다는 뜻입니다. 음식업 매출만 보면 27건이 증가 추정입니다.

## 왜 만드나

<table>
  <tr>
    <th width="50%">흔한 발표 방식</th>
    <th width="50%">우리 방식</th>
  </tr>
  <tr>
    <td valign="top">축제 전과 후의 매출을 비교합니다. 주말, 연휴, 계절 때문에 늘어난 매출까지 축제 효과로 셉니다.</td>
    <td valign="top">전후 비교와 "축제가 없었을 때와 비교"를 나란히 보여 주고, 여러 축제를 같은 기준으로 비교합니다.</td>
  </tr>
</table>

## 어떻게 계산하나

<table>
  <tr>
    <th width="100" nowrap>1. 예측</th>
    <td>축제가 열린 동의 축제 앞뒤 1년 매출과, 같은 날 다른 시의 축제 없는 동 매출로 평소 매출을 예측합니다.</td>
  </tr>
  <tr>
    <th width="100" nowrap>2. 비교</th>
    <td>실제 매출과 예측 매출의 차이로 순증률을 구합니다. 누구나 볼 수 있는 사이트라 카드 매출액은 보여 주지 않습니다.</td>
  </tr>
  <tr>
    <th width="100" nowrap>3. 검증</th>
    <td>축제가 없던 날을 가짜 축제일로 삼아 같은 계산을 반복하고, 우연히 생길 수 있는 차이의 범위를 확인합니다.</td>
  </tr>
  <tr>
    <th width="100" nowrap>4. 판정</th>
    <td>기준을 통과한 축제만 증가 추정이나 감소 추정으로 적고, 나머지는 효과 불분명이나 자료 부족으로 표시합니다. 효과 크기로 순위를 매기지 않습니다.</td>
  </tr>
</table>

예측 모델은 Ridge를 고쳐 만든 Adaptive Ridge입니다. 가짜 축제에서 처음 쓰던 Ridge와 공개된 시계열 AI 모델 Chronos보다 오차가 작았습니다. 비교 결과는 [서비스의 모델 비교 화면](https://yugiohfe.vercel.app/models)과 [YuGiOhAI](https://github.com/YuGiOh-iM/YuGiOhAI#모델과-실험)에 있습니다.

다녀온 사람들의 후기 892건도 읽어 좋았던 점과 아쉬웠던 점을 셉니다. 매출 계산에는 쓰지 않습니다.

<details>
<summary><b>데이터 흐름 보기</b></summary>

```mermaid
flowchart LR
    A[카드 매출] --> D[축제가 없었을 때의<br/>매출 예측]
    B[날씨 · 공휴일 · 정책] --> D
    C[축제 일정 · 행정동 경계] --> D
    D --> E[가짜 축제일로 검증]
    E --> F[결과 JSON]
    R[다녀온 후기] --> K[후기 키워드 집계]
    K --> F
    F --> G[API]
    G --> H[축제 트리 · 예산 검토 · 축제 기획 화면]
```

</details>

## 저장소

<table>
  <tr>
    <td align="center" valign="top" width="33%"><b><a href="https://github.com/YuGiOh-iM/YuGiOhAI">YuGiOhAI</a></b><br>데이터 집계 · 매출 예측 · 검증 · 결과 JSON</td>
    <td align="center" valign="top" width="33%"><b><a href="https://github.com/YuGiOh-iM/YuGiOhBE">YuGiOhBE</a></b><br>결과 저장, 축제 목록 · 상세 · 모델 비교 API</td>
    <td align="center" valign="top" width="33%"><b><a href="https://github.com/YuGiOh-iM/YuGiOhFE">YuGiOhFE</a></b><br>축제 트리(3D) · 예산 검토 · 시의회 예상 질문 · 축제 기획 화면</td>
  </tr>
</table>

## 팀원

<table>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/Egoist-Yun"><img src="https://github.com/Egoist-Yun.png?size=160" alt="윤동재 프로필 사진" width="80"><br><b>윤동재</b><br><sub>@Egoist-Yun</sub></a></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/FAITRUEE"><img src="https://github.com/FAITRUEE.png?size=160" alt="이성진 프로필 사진" width="80"><br><b>이성진</b><br><sub>@FAITRUEE</sub></a></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/whtjddnjs0324-afk"><img src="https://github.com/whtjddnjs0324-afk.png?size=160" alt="조성원 프로필 사진" width="80"><br><b>조성원</b><br><sub>@whtjddnjs0324-afk</sub></a></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/hkyuhyun"><img src="https://github.com/hkyuhyun.png?size=160" alt="황규현 프로필 사진" width="80"><br><b>황규현</b><br><sub>@hkyuhyun</sub></a></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/hwangjj3510"><img src="https://github.com/hwangjj3510.png?size=160" alt="황재준 프로필 사진" width="80"><br><b>황재준</b><br><sub>@hwangjj3510</sub></a></td>
  </tr>
</table>

> [!IMPORTANT]
> **결과를 읽을 때**
> - 결과는 "지역 내 카드 매출 순증 추정"이며, 효과를 증명하는 값이 아닙니다.
> - 방문객이 어디서 왔는지는 알 수 없습니다.
> - 현금 매출, 지역 이미지, 주민 만족은 포함하지 않습니다.

<details>
<summary><b>협업 규칙 보기</b></summary>

- `main`에는 PR로만 병합합니다.
- PR 제목은 `feat:` · `fix:` · `docs:` 같은 말머리로 시작합니다. 자세한 규칙은 [컨벤션](https://github.com/YuGiOh-iM/.github/blob/main/CONTRIBUTING.md)에 있습니다.
- 원본 데이터, 집계 파일, `.env`는 커밋하지 않습니다.

</details>

<p align="center"><sub>프로젝트 기간 2026.12.21 – 2027.01.04</sub></p>
