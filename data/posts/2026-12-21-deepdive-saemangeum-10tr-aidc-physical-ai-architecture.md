---
id: 2026-12-21-deepdive-saemangeum-10tr-aidc-physical-ai-architecture
title: "[테크 딥다이브] 10조 원 새만금 AIDC와 당진 300MW 착공으로 본 비수도권 메가 클러스터의 SPC·GPUaaS 이원화 및 피지컬 AI 인프라 아키텍처"
date: 2026-12-21
time: "05:44"
category: Tech Deep Dive
status: published
summary: "핵심 요약: 현대차그룹이 새만금 AI 데이터센터(AIDC) 투자 규모를 5조 8,000억 원에서 10조 원으로 확대하고 세부 투자협약을 체결했으며, 충남 당진에서도 3조 3,150억 원·300MW급 AIDC가 착공에 돌입했다. 이번 프로젝트들은 단순한 비수도권 분산을 넘어 시설 특수목적법인(SPC)과 GPUaaS 운영 법인의 이원화 , 피지컬 AI 전용 연"
labels:
  - 테크딥다이브
  - 피지컬AI
  - 새만금AIDC
  - GPUaaS
  - 데이터센터
---

<div style='font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif; line-height: 1.85; color: #1E293B; max-width: 860px; margin: 0 auto;'>

<div style='background: #F8FAFC; border: 1px solid #E2E8F0; border-left: 5px solid #2563EB; border-radius: 8px; padding: 20px 24px; margin-bottom: 32px;'>
  <p style='margin: 0; font-size: 15.5px; color: #334155;'><strong>핵심 요약:</strong> 현대차그룹이 새만금 AI 데이터센터(AIDC) 투자 규모를 5조 8,000억 원에서 10조 원으로 확대하고 세부 투자협약을 체결했으며, 충남 당진에서도 3조 3,150억 원·300MW급 AIDC가 착공에 돌입했다. 이번 프로젝트들은 단순한 비수도권 분산을 넘어 <strong>시설 특수목적법인(SPC)과 GPUaaS 운영 법인의 이원화</strong>, <strong>피지컬 AI 전용 연산 파이프라인 구축</strong>, 그리고 <strong>재생에너지·제조 클러스터 결합</strong>이라는 차세대 인프라 거버넌스 모델을 제시하고 있다.</p>
</div>

<h2 style='font-size: 22px; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 14px; margin: 36px 0 16px;'>🚀 서론: 구상에서 10조 원 실물 착공으로, 비수도권 메가 AIDC의 구조적 전환</h2>

<p style='margin-bottom: 16px;'>지난 수년간 국내 AI 데이터센터(AIDC) 시장은 수도권 전력 계통 포화와 인허가 지연, 그리고 조 단위 자본적 지출(CapEx) 부담이라는 삼중 제약 속에서 상당수 프로젝트가 양해각서(MOU) 단계에 머물러 왔다. 특히 수백 메가와트(MW)급 연산 인프라를 수도권 내에 신규 확보하는 것이 물리적·제도적으로 한계에 다다르면서, 대규모 연산 거점의 입지 전략과 자본 조달 구조를 근본적으로 재설계해야 한다는 요구가 커져 왔다.</p>

<p style='margin-bottom: 16px;'>2026년 12월 중순을 기점으로 국내 인프라 생태계는 구상 단계를 넘어 조 단위 실물 착공 국면으로 진입했다. 현대차그룹은 지난 2월 체결한 MOU의 후속 조치로 국민성장펀드 지원 결정과 글로벌 투자 유치에 힘입어 새만금 AIDC 투자 규모를 기존 5조 8,000억 원에서 10조 원으로 대폭 증액하는 세부 투자협약을 체결했다. 같은 시기 충남 당진 송산2산업단지에서도 환경단체 반발을 딛고 3조 3,150억 원이 투입되는 100MW급(2028년까지 300MW 확대) AI 데이터센터가 실제 착공에 들어갔다.</p>

<p style='margin-bottom: 24px;'>이 일련의 움직임은 단순히 부지가 넓은 지방으로 서버를 옮기는 지리적 분산에 그치지 않는다. 핵심은 <strong>대규모 제조·모빌리티 기업이 주도하는 피지컬 AI(Physical AI) 워크로드의 특성</strong>, <strong>부동산·기반설비와 GPU 연산 자산을 분리하는 이원화 거버넌스</strong>, 그리고 <strong>자체 재생에너지 및 산업 단지를 하나의 시스템으로 통합하는 아키텍처 전환</strong>에 있다. 본 칼럼에서는 새만금 10조 원 AIDC와 당진 300MW 클러스터 사례를 중심으로 차세대 비수도권 메가 AIDC의 기술적·경제적 구조와 현실적 과제를 심층 분석한다.</p>

<h2 style='font-size: 22px; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 14px; margin: 40px 0 16px;'>⚙️ 1장: 기술 아키텍처 및 메커니즘 심층 해설</h2>

<h3 style='font-size: 18px; color: #1E3A8A; margin: 24px 0 12px;'>1) 시설 SPC와 GPUaaS 법인의 이원화 거버넌스</h3>

<p style='margin-bottom: 16px;'>새만금 10조 원 프로젝트에서 공학적·재무적으로 가장 주목해야 할 지점은 인프라 소유·운영 주체를 두 개의 독립된 법인 계층으로 분리한 구조다. 현대차그룹은 특수목적법인(SPC)인 <strong>‘HMG AI 데이터센터’</strong>가 새만금 국가산업단지 내 하이퍼스케일 물리 시설의 건립과 운영을 전담하고, 별도 조직인 <strong>‘HMG AI 팩토리’</strong>가 고성능 GPU 기반 연산 서비스(GPUaaS)를 제공하는 이원화 체계를 채택했다.</p>

<p style='margin-bottom: 16px;'>이러한 계층 분리는 데이터센터 자산의 극심한 감가상각 불일치(Mismatch) 문제를 해결하기 위한 구조적 해법이다. 토지, 건물 껍데기(Powered Shell), 수전 설비, 기반 공조 인프라 등 물리적 시설은 통상 20~30년의 장기 생애주기를 가지며 안정적인 인프라 펀드 및 정책 자금의 투자 대상이 된다. 반면 GPU 클러스터와 고속 인터커넥트 등 AI 연산 장비는 아키텍처 세대교체 주기가 빨라 3~5년 내에 기술적 진부화가 발생한다. 시설 SPC와 GPUaaS 운영 주체를 분리함으로써, 물리 인프라는 국민성장펀드 및 글로벌 인프라 자본을 유치해 조달 비용을 낮추고, 연산 계층은 기술 변화에 맞춰 GPU 자원을 유연하게 교체·증설하며 외부 고객 대상 GPUaaS 수익화까지 병행할 수 있는 기반을 마련한 것이다.</p>

<h3 style='font-size: 18px; color: #1E3A8A; margin: 24px 0 12px;'>2) 피지컬 AI 전용 연산 파이프라인의 워크로드 특성</h3>

<p style='margin-bottom: 16px;'>새만금 AIDC가 겨냥하는 피지컬 AI 인프라는 기존 범용 클라우드나 텍스트 중심의 대규모 언어모델(LLM) 학습 센터와는 워크로드 성격과 데이터 파이프라인 구조가 다르다. 현대차그룹이 명시한 핵심 활용처는 크게 네 가지 연산 루프로 구성된다.</p>

<ul style='margin: 0 0 20px 20px; padding: 0; color: #334155;'>
  <li style='margin-bottom: 8px;'><strong>레벨 4 이상 자율주행 학습:</strong> 실제 도로 주행 영상과 라이다·레이더 센서 데이터뿐만 아니라, 희귀 사고 시나리오를 보강하기 위한 대규모 합성 데이터(Synthetic Data) 생성 및 멀티모달 모델 학습을 수행한다.</li>
  <li style='margin-bottom: 8px;'><strong>디지털 트윈 기반 로봇 행동 모델 훈련:</strong> 물리 법칙이 반영된 가상 공간(디지털 트윈)에서 수만 개의 로봇 에이전트가 강화학습과 모방학습을 병렬 수행하며 제어 정책을 최적화한다.</li>
  <li style='margin-bottom: 8px;'><strong>전 주기 차량 R&amp;D 시뮬레이션(CAE):</strong> 차량 디자인 생성부터 가상 충돌 시험, 공기역학(CFD) 유동 해석, 배터리 열관리 시뮬레이션까지 기존 고성능컴퓨팅(HPC) 영역을 AI 대리 모델(Surrogate Model)로 가속한다.</li>
  <li style='margin-bottom: 8px;'><strong>제조·현장 피드백 루프:</strong> 학습된 모델을 실제 로봇 제조 클러스터와 양산 차량에 배포하고, 현장에서 수집된 엣지 데이터를 다시 데이터센터로 환류해 재학습하는 폐쇄 루프(Closed-loop)를 형성한다.</li>
</ul>

<p style='margin-bottom: 20px;'>이 같은 피지컬 AI 워크로드는 일반 소비자 대상 웹 서비스나 금융 트랜잭션과 달리 수도권 최종 사용자와의 밀리초(ms) 단위 초저지연 통신에 절대적으로 종속되지 않는다. 대신 페타바이트(PB)급 시뮬레이션 데이터셋을 처리할 수 있는 대규모 부지, 안정적인 대용량 전력 확장성, 그리고 실제 로봇 제조 및 테스트베드와의 물리적 인접성이 핵심 경쟁력으로 작용한다. 새만금과 당진 같은 서해안 대규모 산업단지가 메가 AIDC 입지로 선택된 공학적 배경이 바로 여기에 있다.</p>

<div style='overflow-x: auto; margin: 28px 0;'>
  <table style='width: 100%; border-collapse: collapse; font-size: 14px; text-align: left; border: 1px solid #CBD5E1;'>
    <thead>
      <tr style='background: #1E293B; color: #FFFFFF;'>
        <th style='padding: 12px 14px; border: 1px solid #334155; width: 18%;'>비교 항목</th>
        <th style='padding: 12px 14px; border: 1px solid #334155; width: 26%;'>기존 수도권 범용 클라우드 DC</th>
        <th style='padding: 12px 14px; border: 1px solid #334155; width: 26%;'>단일 기업 직영 LLM 학습 DC</th>
        <th style='padding: 12px 14px; border: 1px solid #334155; width: 30%;'>새만금형 피지컬 AI 이원화 AIDC</th>
      </tr>
    </thead>
    <tbody>
      <tr style='background: #FFFFFF;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>소유·운영 거버넌스</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>통신사·CSP 단독 소유 또는 리츠(REITs) 임차</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>빅테크 단독 CapEx 투입 및 내부 전용 운영</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; background: #F0F9FF;'><strong>시설 SPC(HMG AI DC) + 연산 운영(HMG AI 팩토리) 이원화</strong></td>
      </tr>
      <tr style='background: #F8FAFC;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>핵심 워크로드</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>웹 서비스, ERP, 저지연 추론 및 기업 IT</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>텍스트·멀티모달 파운데이션 모델 사전학습</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; background: #F0F9FF;'><strong>자율주행 합성데이터, 로봇 디지털 트윈, 가상 충돌·공기역학·배터리 CAE</strong></td>
      </tr>
      <tr style='background: #FFFFFF;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>입지 및 지연 요건</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>수도권·도심 밀집, 초저지연 네트워크 필수</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>대규모 전력·부지 우선, 지연시간 허용도 높음</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; background: #F0F9FF;'><strong>비수도권 국가산단(새만금·당진), 제조·에너지 클러스터 인접성 중시</strong></td>
      </tr>
      <tr style='background: #F8FAFC;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>자산 생애주기 관리</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>시설·서버 혼재 또는 코로케이션 단순 임대</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>단기 GPU 감가상각 부담이 모기업 재무에 직결</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; background: #F0F9FF;'><strong>장기 시설 자산과 단기 GPU 연산 자산의 리스크·자본 분리</strong></td>
      </tr>
      <tr style='background: #FFFFFF;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>에너지·산업 연계</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>공공 배전망 100% 의존, 단독 건물 형태</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>PPA 계약 또는 전용 발전원 연계 중심</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; background: #F0F9FF;'><strong>200MW 태양광(GW급 확장) + 수전해·로봇 제조·AI 수소시티 통합</strong></td>
      </tr>
      <tr style='background: #F8FAFC;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>가동률·수익화 모델</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>멀티테넌트 상면·클라우드 종량제</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>자사 AI 서비스 및 API 매출로 간접 회수</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; background: #F0F9FF;'><strong>그룹 내부 R&amp;D 앵커 수요 확보 + 외부 GPUaaS 병행 운영</strong></td>
      </tr>
    </tbody>
  </table>
</div>

<h2 style='font-size: 22px; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 14px; margin: 40px 0 16px;'>🏢 2장: 주요 기업의 실제 투자·도입 전략 및 생태계 재편</h2>

<p style='margin-bottom: 16px;'>국내 AI 인프라 투자는 이제 30~50MW급 중소형 코로케이션 센터 시대를 지나, 100MW~300MW 이상 및 수조 원 단위의 하이퍼스케일 캠퍼스 경쟁으로 재편되고 있다. 이번 주 확정된 주요 기업과 지자체의 실행 계획은 구체적인 착공 일정과 자금 조달 구조를 동반한다는 점에서 이전의 선언적 발표들과 궤를 달리한다.</p>

<p style='margin-bottom: 16px;'><strong>현대차그룹의 새만금 AI 밸리 구축 전략</strong>은 민·관·학 복합 컨소시엄 형태를 띤다. 현대차그룹은 12월 18일 정부세종청사에서 새만금개발청, 전북특별자치도, 군산시, 한국농어촌공사 등과 세부 투자협약을 맺고 당초 5조 8,000억 원이던 AIDC 투자 규모를 10조 원으로 늘렸다. 정책 금융인 국민성장펀드의 지원 결정과 글로벌 투자 유치가 투자 확대의 직접적 동력이 됐다. 일정상으로는 2027년 3월 착공해 2029년 완공 및 정식 서비스 개시를 목표로 한다. 여기에 더해 3,442억 원을 투입해 200MW 규모 태양광 발전시설을 2027년 12월 착공, 2029년 말 완공하며 장기적으로는 기가와트(GW)급으로 확장할 계획이다. 또한 수전해 플랜트, 로봇 제조 클러스터, AI 수소시티를 단계적으로 연계하고 전북대학교와 AI·로봇·수소에너지 계약학과를 신설해 지역 내 인력 수급 파이프라인까지 설계했다.</p>

<p style='margin-bottom: 16px;'><strong>충남 당진의 300MW급 AI 데이터센터 착공</strong>은 비수도권 메가 클러스터 확산의 또 다른 분기점이다. 당진 송산2산업단지에 들어서는 이 시설은 총사업비 3조 3,150억 원 규모로, 1단계 100MW급으로 착공해 2028년까지 300MW로 증설하는 로드맵을 확정했다. 착공 이전 일부 환경단체의 반발이 있었으나 인허가와 실착공 단계로 진입함으로써, 서해안 산업벨트를 따라 대규모 연산 거점이 실제 물리적 형태로 구현되기 시작했음을 보여준다.</p>

<p style='margin-bottom: 24px;'>통신 및 클라우드 진영의 자본 결집도 가속화되고 있다. <strong>SK텔레콤</strong>은 3조 800억 원 규모의 투자 유치와 함께 조직 및 인력 재편을 단행하며 AI 데이터센터 사업 확장에 속도를 내고 있다. 이처럼 제조 대기업(현대차그룹), 통신사(SK텔레콤), 지역 특화 대형 개발 프로젝트(당진 300MW)가 동시다발적으로 조 단위 자본을 집행하면서, 국내 데이터센터 산업은 단순 IT 부동산 임대업에서 국가 전략 산업과 결합된 대규모 자본집약형 인프라 산업으로 성격이 완전히 전환되고 있다.</p>

<h2 style='font-size: 22px; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 14px; margin: 40px 0 16px;'>⚖️ 3장: 경제성(TCO/CapEx), 운영·공급망 연계, 규제 및 현실적 과제</h2>

<p style='margin-bottom: 16px;'>10조 원 규모의 단일 거점 투자와 비수도권 메가 클러스터 구축은 산업적 파급력이 큰 만큼, 실제 착공(2027년)부터 상용 가동(2029년) 및 투자금 회수에 이르기까지 냉정하게 점검해야 할 공학적·재무적 리스크도 뚜렷하다.</p>

<blockquote style='background: #FFF7ED; border-left: 4px solid #EA580C; padding: 16px 20px; margin: 24px 0; color: #7C2D12; border-radius: 0 6px 6px 0;'>
  <strong>현실적 제약의 핵심:</strong> 2027~2029년 완공 시점의 GPU 세대교체 속도와 외부 GPUaaS 수요 확보 여부, 그리고 태양광 발전의 간헐성을 보완할 24시간 기저 전력망 연계 비용이 전체 프로젝트의 총소유비용(TCO)과 수익성을 좌우한다.
</blockquote>

<p style='margin-bottom: 16px;'><strong>첫째, 자본 회수와 GPUaaS 가동률 리스크다.</strong> 10조 원에 달하는 자본이 투입되는 하이퍼스케일 AIDC는 현대차그룹 내부의 자율주행·로봇·차량 CAE 연산 수요만으로는 단기간 내 투자금을 회수하기 어렵다. HMG AI 팩토리가 외부 고객 대상 GPUaaS 사업을 명시한 이유도 유휴 연산 자원을 수익화해 전체 인프라 가동률을 끌어올리기 위함이다. 그러나 2029년 가동 시점에는 글로벌 빅테크의 자체 ASIC 및 차세대 GPU 클러스터와의 단가 경쟁이 한층 치열해질 가능성이 높다. 시설 SPC와 연산 법인을 분리했더라도, GPUaaS의 외부 테넌트 확보가 지연될 경우 3~5년 단위의 장비 감가상각 부담이 운영 법인의 현금흐름을 압박하는 구조적 위험이 존재한다.</p>

<p style='margin-bottom: 16px;'><strong>둘째, 재생에너지 간헐성과 전력 공급 동기화 과제다.</strong> 현대차그룹이 새만금에 3,442억 원을 들여 구축하는 200MW 태양광 발전시설은 탄소중립과 장기 에너지 자립 측면에서 의미가 크다. 다만 국내 태양광 설비의 평균 이용률이 15% 안팎에 불과하다는 물리적 한계를 고려하면, 24시간 365일 일정한 고밀도 전력을 요구하는 하이퍼스케일 AIDC의 기저 부하를 태양광만으로 감당할 수 없다. 결국 대규모 에너지저장장치(ESS), 수전해·연료전지 연계, 그리고 안정적인 외부 초고압 계통 수전이 필수적으로 병행되어야 하며, 이 과정에서 추가적인 계통 보강 비용과 설비 투자(BoP CapEx)가 발생한다. 또한 AIDC의 2029년 서비스 개시 시점과 2029년 말 태양광 완공 시점 사이의 전력 조달 공백을 정교하게 관리해야 한다.</p>

<p style='margin-bottom: 24px;'><strong>셋째, 공급망 병목과 지역 거버넌스·인력 확보 문제다.</strong> 2027년 착공을 앞두고 글로벌 시장에서는 최선단 AI 가속기뿐만 아니라 초고압 변압기, 배전반, 대형 열교환 설비의 납기가 장기화되는 공급망 병목이 지속되고 있다. 아울러 당진 300MW 프로젝트가 착공 전 환경단체 반발을 겪었듯, 비수도권 대규모 시설 역시 용수 확보, 열방출, 송전선로 경과지 등 지역 수용성 이슈에서 자유롭지 않다. 전북대 계약학과 신설 같은 중장기 인재 양성 계획과 별개로, 2029년 초기 가동 단계에서 대규모 AI 클러스터와 고전압 설비를 안정적으로 운영할 숙련 엔지니어를 비수도권 현장에 상주시키는 인력 정주 여건 확보도 현실적인 운영 과제로 남는다.</p>

<h2 style='font-size: 22px; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 14px; margin: 40px 0 16px;'>🔮 4장: 결론 및 핵심 시사점</h2>

<div style='background: #F1F5F9; border: 1px solid #CBD5E1; border-radius: 10px; padding: 22px 26px; margin: 20px 0 32px;'>
  <h3 style='margin-top: 0; font-size: 17px; color: #0F172A; margin-bottom: 14px;'>💡 인프라 경제학 관점의 전략 분석 및 향후 전망</h3>
  <ol style='margin: 0; padding-left: 20px; color: #334155;'>
    <li style='margin-bottom: 12px;'><strong>인프라 금융과 연산 운영의 구조적 분리 가속:</strong> 새만금의 시설 SPC와 GPUaaS 법인 이원화 모델은 향후 국내외 수조 원대 AI 데이터센터의 표준 거버넌스로 자리 잡을 가능성이 높다. 장기 부동산·전력 인프라 자본과 단기 반도체 연산 리스크를 분리해야만 정책 펀드와 글로벌 기관 자본의 대규모 유입이 가능하기 때문이다.</li>
    <li style='margin-bottom: 12px;'><strong>워크로드 성격에 따른 국토 인프라 토폴로지 이원화:</strong> 저지연 응답이 필수적인 대고객 추론 서비스는 수도권 및 도심 엣지 거점에 잔류하는 반면, 자율주행 합성데이터·디지털 트윈·CAE 시뮬레이션 같은 피지컬 AI 학습 워크로드는 새만금과 당진처럼 대규모 부지·전력·제조 생태계가 결합된 비수도권 메가 클러스터로 이동하는 구조적 분화가 뚜렷해지고 있다.</li>
    <li style='margin-bottom: 0;'><strong>2029년 상용화 성패는 ‘기저전력·가동률·공급망’ 3박자 동기화에 달려:</strong> 조 단위 투자 협약과 착공은 출발선일 뿐이다. 태양광 간헐성을 보완할 안정적 계통·수소 연계 설계, 핵심 전력·가속기 장비의 적기 조달, 그리고 내부 R&amp;D 앵커 수요를 넘어 외부 GPUaaS 시장을 개척할 수 있는 소프트웨어 스택 경쟁력이 2029년 이후 프로젝트의 실질적 수익성과 지속 가능성을 결정짓게 될 것이다.</li>
  </ol>
</div>

<h2 style='font-size: 20px; color: #0F172A; border-left: 4px solid #64748B; padding-left: 14px; margin: 36px 0 14px;'>🔗 참고 기사 및 원문 출처</h2>

<ul style='margin: 0; padding-left: 20px; color: #475569; font-size: 14.5px; line-height: 1.9;'>
  <li><a href='https://www.aitimes.kr/news/articleView.html?idxno=43308' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>현대차그룹, 새만금 AI 데이터센터 투자 10조원으로 확대…피지컬 AI 거점 구축 본격화</a> - 인공지능신문</li>
  <li><a href='https://news.google.com/rss/articles/CBMiV0FVX3lxTE9VQ1RhU0ZzUExLYjRkWE1hSmROUS13TVZEbWF4RWQteFA4eldESkpVNV9rSXFiUXNDbExoUnE0WlRIYTdmengwTnoxcjR3TjhveHdNMjBFZw?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>Hyundai signs deal for W10tr Saemangeum AI data center</a> - The Korea Herald</li>
  <li><a href='https://news.google.com/rss/articles/CBMiW0FVX3lxTE0teXJTZHVzMzU1WU5zRUdVcWlsSmlpTjVxdXhhTHhVNS05cDFSZ2NPWmx5YXVPZzVEdWJpaFF0RjJtQVZ6VVdCNlAzTC1SbzFiUGlGWlJzZUZjQjTSAWBBVV95cUxOZG9HMmptLXhxUldWazBTOGlyUVZmcVFfOUc5YUsxZnpXRTIwaGlQQmQ1N09IWXdGYnVyeUstUHQ0REhDb1BsVExQT1VYRDZTRFFjQm4tblhBTXljQUduMEg?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>당진 100㎿급 AI 데이터센터 착공…2028년까지 300㎿로 확대</a> - 연합뉴스</li>
</ul>


<div class='infraops-series-crosslinks' style='margin-top: 44px; padding: 20px 24px; background-color: #F8FAFC; border: 1px solid #CBD5E1; border-top: 3px solid #0284C7; border-radius: 8px; font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif;'><div style='font-size: 13.5px; font-weight: 800; color: #0F172A; letter-spacing: 0.2px; margin-bottom: 12px;'>📚 오늘 함께 발행된 InfraOps 인텔리전스 시리즈 (2026.12.21)</div><table border='0' cellpadding='0' cellspacing='0' width='100%' style='background-color: #FFFFFF; border: 1px solid #E2E8F0; border-collapse: collapse;'><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #EDE9FE; color: #6D28D9; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🎧 PODCAST</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-21-10min-tech-podcast' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>Hyundai&#x27;s W10T AI Hub, Amazon&#x27;s Nuclear-Gas Push, Nvidia Lease Rules, and Samsung&#x27;s $14.5B Cooling Deal <span style='color: #6D28D9; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #E0F2FE; color: #0369A1; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📰 BRIEFING</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-21-daily-infraops-briefing' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>글로벌 인프라 브리핑: 새만금 10조·당진 300MW 착공과 직류 전력망 확산 &amp; 엔비디아 GPU 임대 과금 전환 <span style='color: #0369A1; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #FEF3C7; color: #B45309; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>💡 GLOSSARY</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-21-glossary-solid-state-transformer-sst' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>반도체 변압기 (Solid-State Transformer, SST) - AI 데이터센터 직류 배전 전환의 핵심 전력 변환 장치 <span style='color: #B45309; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px;  white-space: nowrap;'><span style='background-color: #F1F5F9; color: #334155; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📧 FULL ARCHIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px;  font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-21-dc-infraops-trends-report' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>DC InfraOps Trends (2026년 12월 21일) — 국내외 전체 기사 아카이브 <span style='color: #334155; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr></table></div>
</div>