---
id: 2026-11-30-deepdive-gw-scale-aidc-grid-seawater-architecture
title: "[테크 딥다이브] GS 동해 2.4GW AI 데이터센터와 도쿄전력 86조 투자로 본 발전원 인접형 기가와트 전력망 및 해수 열교환 아키텍처"
date: 2026-11-30
time: "05:45"
category: Tech Deep Dive
status: published
summary: "인공지능 모델의 파라미터 확장과 추론 트래픽의 상시화가 맞물리면서 데이터센터의 용량 단위가 메가와트(MW)에서 기가와트(GW)로 전환되고 있다. 최근 GS그룹이 강원도 동해시 북평제2일반산업단지에서 총 2.4GW(1단계 1.2GW, 2029년 준공 목표) 규모의 인공지능 데이터센터(AIDC) 착공에 돌입한 것과 일본 도쿄전력(TEPCO)이 하이퍼스케일 AI"
labels:
  - 테크딥다이브
  - 기가와트데이터센터
  - 초고압수전계통
  - 해수열교환
  - 데이터센터
---

<div style='font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif; line-height: 1.8; color: #1E293B; max-width: 920px; margin: 0 auto;'>

<h2 style='border-left: 5px solid #2563EB; padding-left: 14px; color: #0F172A; font-size: 1.55em; margin-top: 28px; margin-bottom: 16px;'>🚀 서론: 기술 패러다임의 전환과 문제 제기</h2>
<p style='margin-bottom: 16px;'>인공지능 모델의 파라미터 확장과 추론 트래픽의 상시화가 맞물리면서 데이터센터의 용량 단위가 메가와트(MW)에서 기가와트(GW)로 전환되고 있다. 최근 GS그룹이 강원도 동해시 북평제2일반산업단지에서 총 2.4GW(1단계 1.2GW, 2029년 준공 목표) 규모의 인공지능 데이터센터(AIDC) 착공에 돌입한 것과 일본 도쿄전력(TEPCO)이 하이퍼스케일 AI 인프라 유치를 위해 향후 9년간 86조 원 규모의 송배전 및 변전 설비 투자를 단행하기로 한 결정은 동일한 공학적 병목을 지목하고 있다. 바로 장거리 송전망의 포화와 대규모 수전 용량 확보의 물리적 한계다.</p>
<p style='margin-bottom: 16px;'>단일 캠퍼스에서 1.2GW에서 2.4GW의 전력을 소비한다는 것은 표준 원전 1~2기 또는 대형 화력발전 단지 전체의 출력을 단일 부지에서 전량 흡수함을 의미한다. 기존처럼 전력 수요가 집중된 수도권이나 대도시 권역으로 초고압 송전선로를 신설해 전력을 끌어오는 방식은 주민 수용성 저하, 송전탑 건설 인허가 지연, 장거리 송전에 따른 무효전력 손실 및 전압 강하 문제로 인해 사실상 한계에 도달했다. 이에 따라 발전소가 밀집한 해안 산업단지에 데이터센터를 직접 배치하는 '발전원 인접형(Generation-Adjacent) 기가와트 아키텍처'가 동북아 하이퍼스케일 인프라의 핵심 설계 표준으로 부상하고 있다. 본 고에서는 1.2GW~2.4GW급 메가 캠퍼스를 구현하기 위한 초고압 전력 계통 설계와 해수(Seawater)를 최종 열침(Heat Sink)으로 활용하는 대용량 열교환 아키텍처, 그리고 총사업비 120조 원 규모의 자본 배분 및 공급망 과제를 심층 분석한다.</p>

<h2 style='border-left: 5px solid #2563EB; padding-left: 14px; color: #0F172A; font-size: 1.55em; margin-top: 36px; margin-bottom: 16px;'>⚙️ 1장: 기술 아키텍처 및 메커니즘 심층 해설</h2>

<h3 style='border-left: 3px solid #64748B; padding-left: 10px; color: #1E293B; font-size: 1.25em; margin-top: 24px; margin-bottom: 12px;'>1.1 초고압(345kV/154kV) 직결 수전 계통과 구내 변전 아키텍처</h3>
<p style='margin-bottom: 16px;'>기존 20MW~40MW급 상업용 데이터센터는 통상 22.9kV 배전망이나 단일 154kV 송전선로를 통해 전력을 공급받는다. 그러나 1.2GW(1,200MW) 규모의 단일 캠퍼스는 154kV 선로만으로는 전류 용량과 단락 용량 한계를 초과하므로, 345kV 초고압 송전망 직결 또는 다중 154kV 환상망(Ring Bus) 구내 변전소 구축이 필수적이다. 강원 동해안 권역은 대형 기저발전소가 밀집해 있으나 수도권으로 향하는 동해안-신가평 500kV HVDC(초고압 직류송전) 선로 등의 건설 지연으로 대규모 발전 제약(Curtailment)을 겪어왔다. 발전원 인접 부지에 기가와트급 데이터센터를 배치하면 장거리 송전망을 거치지 않고 발전단지 인근 변전소에서 짧은 지중 관로를 통해 대규모 전력을 직접 수전할 수 있다.</p>
<p style='margin-bottom: 16px;'>공학적 난제는 AI 워크로드 특유의 부하 변동성(Load Transient) 제어다. 수만 개의 차세대 GPU가 동기화 단계(All-Reduce 통신 직후 연산 재개 등)에서 수 밀리초(ms) 단위로 수백 메가와트의 전력 소비를 동시에 증감시킬 때, 구내 초고압 변압기와 발전기 계통에는 심각한 주파수 흔들림과 고조파 왜곡, 전압 플리커(Flicker)가 발생한다. 이를 방어하기 위해 기가와트급 캠퍼스 변전 설비에는 정지형 무효전력 보상장치(STATCOM)와 그리드 포밍(Grid-Forming) 인버터 기반의 대용량 에너지저장장치(BESS), 그리고 슈퍼커패시터 뱅크를 결합한 다단계 전력 품질 완충 계층이 요구된다.</p>

<h3 style='border-left: 3px solid #64748B; padding-left: 10px; color: #1E293B; font-size: 1.25em; margin-top: 24px; margin-bottom: 12px;'>1.2 해수 열교환(Seawater Heat Rejection)과 2차 루프 부식 방지 설계</h3>
<p style='margin-bottom: 16px;'>1.2GW의 전력이 서버와 네트워크 장비에서 소비되면 열역학 제1법칙에 따라 동일한 1.2GW의 열에너지가 발생한다. 이를 기존의 냉각탑(Cooling Tower) 기반 증발식 수랭 시스템으로 처리할 경우, 하루 수만 톤의 공업용수가 증발로 소모되어 지역 수자원 고갈을 유발하며 백연 현상과 냉각수 확보 문제가 발생한다. 동해 북평산단과 같은 해안 입지가 갖는 핵심 엔지니어링 이점은 연중 비교적 일정한 저온을 유지하는 심층 해수 또는 연안 해수를 무한한 열침(Heat Sink)으로 활용할 수 있다는 점이다.</p>
<p style='margin-bottom: 16px;'>다만 해수를 데이터센터 내부의 서버 냉각 배관(CDU 및 매니폴드)에 직접 유입시키는 직결 방식은 염분에 의한 금속 부식과 해양 생물 부착(Bio-fouling)으로 인해 사용할 수 없다. 따라서 해안 취수구에서 끌어올린 해수는 티타늄(Titanium) 합금 판형 열교환기가 설치된 1차 해수 열교환 스테이션까지만 순환시키고, 데이터센터 내부의 냉수(Chilled Water) 루프와 완벽히 물리적으로 분리하는 간접 열교환 아키텍처를 채택해야 한다. 티타늄 판형 열교환기를 거친 해수는 내부 순환수의 열을 흡수한 뒤 온배수 확산 저감 설계가 적용된 방류구를 통해 바다로 배출되며, 이 과정에서 냉동기(Chiller) 압축기 가동 시간을 대폭 줄이는 프리쿨링(Free-cooling) 효율을 극대화할 수 있다.</p>

<div style='overflow-x: auto; margin: 24px 0;'>
<table style='width: 100%; border-collapse: collapse; font-size: 0.92em; background-color: #FFFFFF; box-shadow: 0 1px 3px rgba(0,0,0,0.08);'>
  <thead>
    <tr style='background-color: #1E293B; color: #FFFFFF; text-align: left;'>
      <th style='padding: 12px 14px; border: 1px solid #334155;'>비교 항목</th>
      <th style='padding: 12px 14px; border: 1px solid #334155;'>수도권·도심형 데이터센터 (기존 표준)</th>
      <th style='padding: 12px 14px; border: 1px solid #334155;'>내륙 산업단지형 하이퍼스케일 캠퍼스</th>
      <th style='padding: 12px 14px; border: 1px solid #334155;'>해안 발전원 인접형 GW급 캠퍼스 (동해 모델)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; background-color: #F8FAFC;'>표준 설계 용량</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>10MW ~ 40MW</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>100MW ~ 300MW</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; color: #1D4ED8;'>1.2GW ~ 2.4GW (단계별 모듈 확장)</td>
    </tr>
    <tr>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; background-color: #F8FAFC;'>수전 계통 및 전압</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>22.9kV 배전망 또는 단일 154kV 수전</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>154kV 복수 회선 수전</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; color: #1D4ED8;'>345kV/154kV 발전단지 인접 초고압 직결</td>
    </tr>
    <tr>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; background-color: #F8FAFC;'>최종 열방출(Heat Sink)</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>옥상 냉각탑 및 공랭식 칠러 (상수도 의존)</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>대형 냉각탑 (공업용수 대량 증발 소모)</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; color: #1D4ED8;'>티타늄 판형 열교환기 기반 해수 열교환 병행</td>
    </tr>
    <tr>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; background-color: #F8FAFC;'>네트워크 지연시간(Latency)</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>수도권 IX 대비 1~2ms 이내 (초저지연)</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>수도권 대비 3~5ms 수준</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>수도권 대비 4~7ms (장거리 파이버 및 해저케이블 연계)</td>
    </tr>
    <tr>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0; font-weight: 600; background-color: #F8FAFC;'>핵심 병목 및 리스크</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>계통영향평가 불허, 부지 비용, 민원</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>송전선로 인입 지연, 공업용수 확보 한계</td>
      <td style='padding: 12px 14px; border: 1px solid #E2E8F0;'>해수 온배수 환경 규제, 초고압 중전기기 조달 리드타임</td>
    </tr>
  </tbody>
</table>
</div>

<h2 style='border-left: 5px solid #2563EB; padding-left: 14px; color: #0F172A; font-size: 1.55em; margin-top: 36px; margin-bottom: 16px;'>🏢 2장: 빅테크 및 주요 기업의 실제 투자·도입 전략</h2>
<p style='margin-bottom: 16px;'>이번 동해 AI 데이터센터 프로젝트와 해외 전력 유틸리티 기업들의 행보는 데이터센터 개발의 주도권이 부동산 디벨로퍼에서 '발전·그리드·EPC 역량을 내재화한 에너지 인프라 그룹'으로 이동하고 있음을 보여준다.</p>

<blockquote style='border-left: 4px solid #3B82F6; background-color: #F8FAFC; padding: 14px 18px; margin: 20px 0; color: #334155;'>
  <strong>핵심 투자 지표 요약:</strong> GS그룹은 전담 법인 'GS AI 인프라'를 통해 동해 북평제2산단 약 8만 평 부지에 1단계 1.2GW(700MW+500MW 구역 분할, 15조 원 투자)를 2029년까지 구축하고, 최종 2.4GW까지 확장한다. 건물·설비 인프라에 30조 원, 내부 탑재될 GPU 및 메모리 반도체에 최대 90조 원이 소요되어 전체 생태계 투입 자본은 120조 원에 달한다.
</blockquote>

<p style='margin-bottom: 16px;'>첫째, <strong>GS그룹의 수직 계열화 기반 패스트트랙(Fast-Track) 전략</strong>이다. 통상 100MW 이상 데이터센터는 부지 확보와 전력계통영향평가, 인허가에만 3~4년이 소요된다. 반면 GS는 그룹 내에 민자발전(GS동해전력, GS EPS 등)과 플랜트 설계·시공(GS건설) 역량을 동시에 보유하고 있어, 사업 구상 공개 후 불과 5개월 만에 부지 선정과 인허가를 완료하고 착공에 진입했다. 특히 북평제2산단 내 약 8만 평을 3개 구역으로 분할하여 700MW급 캠퍼스를 우선 조성하고 인접 추가 부지에 500MW를 증설하는 모듈형 페이징(Phasing) 설계를 적용해 초기 유휴 설비 리스크를 낮췄다. 또한 착공 현장에서 초고압 변압기 설비 점검과 액체냉각 가상 시뮬레이션을 병행하며 MEP(기계·전기·배관) 설비의 국산화 공급망 연계를 추진하고 있다.</p>
<p style='margin-bottom: 16px;'>둘째, <strong>일본 도쿄전력(TEPCO)의 86조 원 규모 그리드 선제 투자 전략</strong>이다. 도쿄전력은 아마존웹서비스(AWS)와 마이크로소프트 등 글로벌 하이퍼스케일러의 AI 데이터센터를 유치하기 위해 향후 9년간 약 86조 원을 투입해 송배전망과 변전 설비를 대폭 확충하기로 했다. 이는 데이터센터 사업자가 개별적으로 전력 인입을 신청하고 수년을 대기하던 수동적 모델에서 벗어나, 전력 유틸리티 기업이 직접 초고압 변전소와 전용 전력 회랑(Power Corridor)을 선제 구축하여 클라우드 리전을 유인하는 '그리드 주도형 인프라 유치' 전략으로 볼 수 있다.</p>
<p style='margin-bottom: 16px;'>셋째, <strong>정부 규제 완화와 인허가 패스트트랙의 결합</strong>이다. 유럽에서는 구글이 벨기에 데이터센터 건설 과정에서 환경 및 인허가 분쟁으로 공사를 중단하는 등 규제 병목이 심화되고 있다. 반면 한국 정부는 2027년 3월 시행 예정인 'AI 데이터센터 산업 진흥에 관한 특별법' 하위법령을 통해 인허가 일괄처리 체계를 도입하고, 비수도권 AIDC의 전력계통영향평가 면제 범위를 50MW까지 지정하며 특구 지정 근거를 마련했다. 이는 잉여 전력이 존재하는 지방 발전 거점으로 하이퍼스케일 워크로드를 유도하려는 정책적 설계다.</p>

<h2 style='border-left: 5px solid #2563EB; padding-left: 14px; color: #0F172A; font-size: 1.55em; margin-top: 36px; margin-bottom: 16px;'>⚖️ 3장: 경제성(TCO/CapEx), 운영·공급망 연계, 규제 및 현실적 과제</h2>

<h3 style='border-left: 3px solid #64748B; padding-left: 10px; color: #1E293B; font-size: 1.25em; margin-top: 24px; margin-bottom: 12px;'>3.1 120조 원 CapEx의 생애주기 불일치와 앵커 테넌트(Anchor Tenant) 확보</h3>
<p style='margin-bottom: 16px;'>동해 2.4GW 프로젝트의 총사업비 120조 원 구조를 분해하면, 토지·건축·초고압 변전·냉각 플랜트 등 물리적 기반 시설(Core & Shell 및 MEP)에 약 30조 원(GW당 12.5조 원)이 투입되고, 나머지 90조 원은 내부에 장착될 AI 가속기(GPU/NPU)와 고대역폭 메모리(HBM), 광네트워크 스위치 등 IT 하드웨어에 투입된다. 여기서 가장 큰 재무적·공학적 과제는 자산의 감가상각 주기 불일치다. 건물과 초고압 변전 설비의 수명은 20~30년인 반면, 90조 원에 달하는 AI 반도체의 기술적 경제 수명은 3~5년에 불과하다.</p>
<p style='margin-bottom: 16px;'>따라서 단일 기업이 120조 원 전체를 자기자본과 단순 차입(PF)으로 조달하는 것은 불가능하며, 기반 인프라(30조 원)는 장기 인프라 펀드와 전력 구매 계약(PPA) 기반으로 조달하고, IT 설비(90조 원)는 글로벌 하이퍼스케일러나 소버린 AI 클라우드 컨소시엄이 코로케이션(Colocation) 또는 빌드투수트(Build-to-Suit) 형태로 직접 투입하거나 장기 임차 확약(Take-or-Pay)을 맺는 구조가 선행되어야 한다. 만약 2029년 1단계 1.2GW 준공 시점까지 수백 메가와트 단위의 전력을 일괄 소비할 글로벌 빅테크 앵커 테넌트를 확정하지 못할 경우, 막대한 고정비 부담이 발생할 수 있다.</p>

<h3 style='border-left: 3px solid #64748B; padding-left: 10px; color: #1E293B; font-size: 1.25em; margin-top: 24px; margin-bottom: 12px;'>3.2 초고압 중전기기(K-MEP) 공급망 병목과 환경·통신 제약</h3>
<p style='margin-bottom: 16px;'>공급망 측면에서는 345kV/154kV 초고압 변압기, 가스절연개폐장치(GIS), 대용량 비상발전기(가스터빈 및 디젤 발전기), 액체냉각용 CDU의 조달 리드타임이 핵심 변수다. 현재 북미와 유럽, 일본(도쿄전력 86조 원 투자 등)의 그리드 확충 수요가 동시에 폭증하면서 글로벌 초고압 변압기 발주 후 납기까지 평균 3~4년이 소요되고 있다. 2028년 순차 완공 및 2029년 전면 가동 일정을 맞추기 위해서는 국내 중전기기 제조사 및 공조 설비 업체와의 선발주 물량 고정(Lock-in)이 필수적이다.</p>
<p style='margin-bottom: 16px;'>또한 해수 냉각 시스템 도입 시 해양 생태계 보호를 위한 온배수 배출 규제와 어민 보상 문제를 해결해야 한다. 발전소 온배수와 달리 데이터센터는 연중 24시간 일정한 열량을 배출하므로, 계절별 표층수 온도 변화에 맞춘 심층 방류 설계와 환경영향평가 통과가 요구된다. 아울러 동해안에서 수도권 기업 고객 및 글로벌 해저케이블 육양지(부산·거제 등)를 연결하는 다중 루트 다크 파이버(Dark Fiber) 백본망을 확충하여, 물리적 거리로 인한 4~7ms의 왕복 지연시간(RTT)이 실시간 추론 워크로드의 서비스 품질(SLA)을 저해하지 않도록 장거리 광전송(DWDM) 계층을 이중화해야 한다.</p>

<div style='background-color: #F1F5F9; border-radius: 8px; padding: 22px 24px; margin-top: 36px; margin-bottom: 28px; border: 1px solid #CBD5E1;'>
  <h2 style='color: #0F172A; font-size: 1.35em; margin-top: 0; margin-bottom: 14px;'>💡 시스템 아키텍처 &amp; TCO 시사점</h2>
  <ul style='margin: 0; padding-left: 20px; color: #1E293B;'>
    <li style='margin-bottom: 10px;'><strong>송전망에서 데이터 전송망으로의 패러다임 전환 (Bit over Watt):</strong> 기가와트급 전력을 수도권으로 송전하는 데 드는 수조 원의 HVDC 건설 비용과 5~10년의 인허가 지연을 고려할 때, 발전소 인근 해안에 데이터센터를 짓고 광케이블로 데이터를 전송하는 것이 국가 전체의 인프라 TCO를 낮추는 유일한 해법이다.</li>
    <li style='margin-bottom: 10px;'><strong>해수 프리쿨링과 액체냉각(DLC)의 결합을 통한 PUE 한계 돌파:</strong> 랙당 100kW 이상의 고밀도 AI 클러스터에서 칩 직접 냉각(DLC) 루프의 2차측 열교환을 해수 열교환 스테이션과 연동할 경우, 기계식 칠러 가동을 최소화하여 연간 평균 PUE를 1.10 이하로 억제하고 수자원 소모량(WUE)을 제로에 가깝게 설계할 수 있다.</li>
    <li style='margin-bottom: 0;'><strong>모듈형 수전·배전 설계와 단계별 자본 집행(Phased CapEx):</strong> 1.2GW 캠퍼스를 단일 구조물로 짓지 않고 100MW~200MW 단위의 독립된 전력·냉각 블록으로 모듈화해야 한다. 이를 통해 초고압 변전소 등 기반 인프라만 선행 구축한 뒤, 실제 GPU 클러스터 테넌트 계약 시점에 맞춰 냉각 설비와 내부 배전을 순차 투입함으로써 초기 좌초 자산 리스크를 방어해야 한다.</li>
  </ul>
</div>

<h2 style='border-left: 5px solid #64748B; padding-left: 14px; color: #0F172A; font-size: 1.3em; margin-top: 36px; margin-bottom: 14px;'>🔗 참고 기사 및 원문 출처</h2>
<ul style='padding-left: 20px; color: #334155;'>
  <li style='margin-bottom: 8px;'><a href='https://n.news.naver.com/mnews/article/005/0001888136' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>亞 최대 AI 데이터센터 동해 첫 삽… GS, 120조 승부수</a> - 국민일보</li>
  <li style='margin-bottom: 8px;'><a href='https://www.aitimes.kr/news/articleView.html?idxno=42936' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>GS, 동해에 1.2기가와트급 AI 데이터센터 착공…대한민국 초대형 AI 인프라 시대 개막</a> - 인공지능신문</li>
  <li style='margin-bottom: 8px;'><a href='https://news.google.com/rss/articles/CBMiU0FVX3lxTE04dTVKNVUzU3dWMEE4OS1GcWh5bXZCdmx1Q1U5OEdKODNhMFp5enVFWGlWMjduTERhdHptdUpFYWV0cVIxM0YxMGxvbW9JM2dPUkFB0gFYQVVfeXFMT090Nkw0X3NNbmlta1JkeG5ITjhUR0NPZlM5VXZ4UzRKU3FZSElyVnVwcTRLRG55Wk9hbWJxdGQ5Z0FaanZJZ3V4RmctWFdDOGJWMTIwa2ZMZA?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>'아마존 와라' 日도쿄전력, AI인프라에 9년간 86조원 투자</a> - SBS Biz</li>
  <li style='margin-bottom: 8px;'><a href='https://news.google.com/rss/articles/CBMinwFBVV95cUxOUDQ4X0pmOGRVQXg1cGxQMTc3NlVVVVo4aDJGQ1VXVzEzandjb25kV3BFNjNZa3IyWEZuYlItTEllRDhEM0lreXdma2ZGWVA4SlNvbjNXX1p1Qm5lSmkzZmpEd0dnZkJfNm5GbzdNYkMyUndfVnF4WFNYc2hTdWFyYXN5SzdsT0hIb1prNHNWbUxVNG91UzhvZG5vREo2MGs?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>Google halts Belgian data center construction amid permit dispute</a> - POLITICO.eu</li>
</ul>


<div class='infraops-series-crosslinks' style='margin-top: 44px; padding: 20px 24px; background-color: #F8FAFC; border: 1px solid #CBD5E1; border-top: 3px solid #0284C7; border-radius: 8px; font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif;'><div style='font-size: 13.5px; font-weight: 800; color: #0F172A; letter-spacing: 0.2px; margin-bottom: 12px;'>📚 오늘 함께 발행된 InfraOps 인텔리전스 시리즈 (2026.11.30)</div><table border='0' cellpadding='0' cellspacing='0' width='100%' style='background-color: #FFFFFF; border: 1px solid #E2E8F0; border-collapse: collapse;'><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #FCE7F3; color: #BE185D; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📊 MONTHLY RECAP</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-11-30-monthly-recap-hyperscale-capex-geopolitics-gw-grid-recap' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>분기 279조 CapEx 총력전과 미·중 AI 공급망 봉쇄, K-인프라 2.4GW 착공 및 우주·방산 데이터센터 대전환 <span style='color: #BE185D; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #EDE9FE; color: #6D28D9; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🎧 PODCAST</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-11-30-10min-tech-podcast' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>Donghae 2.4GW Groundbreaking, $208.7B CapEx Cash Burn, and AWS re:Invent 2026 <span style='color: #6D28D9; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #E0F2FE; color: #0369A1; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📰 BRIEFING</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-11-30-daily-infraops-briefing' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>글로벌 인프라 브리핑: 동해 2.4GW AI 데이터센터 착공 &amp; 빅테크 279조 투자와 전력·보안 변수 <span style='color: #0369A1; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #FEF3C7; color: #B45309; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>💡 GLOSSARY</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-11-30-glossary-seawater-cooling' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>해수 냉각 (Seawater Cooling) - 기가와트급 AI 데이터센터의 열관리 해법 <span style='color: #B45309; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px;  white-space: nowrap;'><span style='background-color: #F1F5F9; color: #334155; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📧 FULL ARCHIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px;  font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-11-30-dc-infraops-trends-report' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>DC InfraOps Trends (2026년 11월 30일) — 국내외 전체 기사 아카이브 <span style='color: #334155; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr></table></div>
</div>