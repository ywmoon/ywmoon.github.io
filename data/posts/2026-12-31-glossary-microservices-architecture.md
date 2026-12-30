---
id: 2026-12-31-glossary-microservices-architecture
title: "[인프라 용어사전] 마이크로서비스 아키텍처 (Microservices Architecture) - 대규모 공공·클라우드 시스템을 분해하고 격리하는 설계 표준"
date: 2026-12-31
time: "06:49"
category: Terminology
status: published
summary: "TODAY'S INFRA GLOSSARY · CLOUD 하나의 거대한 단일 애플리케이션을 비즈니스 기능 단위의 독립된 소형 서비스로 분할하여 개발, 배포, 확장, 장애 격리를 개별 수행하는 클라우드 네이티브 소프트웨어 설계 패턴입니다. 기존의 모놀리식(Monolithic) 아키텍처 는 모든 기능이 하나의 거대한 건물 안에 벽 없이 들어선 형태와 같습니다. "
labels:
  - 인프라용어사전
  - IT백과사전
  - 마이크로서비스아키텍처
  - 클라우드네이티브
  - 데이터센터
---

<div style='font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif; line-height: 1.8; color: #1E293B; max-width: 820px; margin: 0 auto;'>

<div style='background: #F8FAFC; border: 1px solid #E2E8F0; border-left: 5px solid #2563EB; border-radius: 10px; padding: 18px 22px; margin-bottom: 24px;'>
  <div style='font-size: 13px; font-weight: 700; color: #2563EB; letter-spacing: 0.04em; margin-bottom: 6px;'>TODAY'S INFRA GLOSSARY · CLOUD</div>
  <h2 style='margin: 0 0 8px 0; font-size: 22px; color: #0F172A;'>마이크로서비스 아키텍처 (Microservices Architecture)</h2>
  <p style='margin: 0; font-size: 15px; color: #475569;'>하나의 거대한 단일 애플리케이션을 비즈니스 기능 단위의 독립된 소형 서비스로 분할하여 개발, 배포, 확장, 장애 격리를 개별 수행하는 클라우드 네이티브 소프트웨어 설계 패턴입니다.</p>
</div>

<h3 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 19px; margin-top: 28px;'>📌 1. 30초 핵심 요약 &amp; 개념 정의</h3>
<p>기존의 <strong>모놀리식(Monolithic) 아키텍처</strong>는 모든 기능이 하나의 거대한 건물 안에 벽 없이 들어선 형태와 같습니다. 배관 하나를 고치거나 전기 용량을 늘리려면 건물 전체 운영을 멈춰야 하고, 작은 화재가 발생해도 전체로 번지기 쉽습니다.</p>
<p>반면 <strong>마이크로서비스 아키텍처(MSA)</strong>는 도시를 기능별 독립 건물(우체국, 소방서, 은행, 시청)로 나누고 도로망(API)으로 연결한 구조에 가깝습니다. 각 서비스는 <strong>자체 실행 프로세스, 전용 데이터 저장소, 독립적인 배포 파이프라인</strong>을 가지며, 경량 네트워크 프로토콜(HTTP/REST, gRPC, 메시지 큐)을 통해 상호 통신합니다.</p>

<blockquote style='background: #EFF6FF; border-left: 4px solid #3B82F6; margin: 18px 0; padding: 14px 18px; border-radius: 6px; color: #1E3A8A; font-size: 14.5px;'>
  <strong>공학적 정의:</strong> 단일 시스템의 결합도(Coupling)를 낮추고 응집도(Cohesion)를 높여, 특정 도메인 단위의 수평 확장(Scale-out)과 부분 장애 격리(Fault Isolation)를 가능하게 하는 분산 시스템 아키텍처입니다.
</blockquote>

<h3 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 19px; margin-top: 32px;'>⚙️ 2. 작동 원리 &amp; 메커니즘</h3>
<p>마이크로서비스 환경이 안정적으로 동작하기 위해서는 개별 서비스 코드 외에 이를 연결하고 통제하는 인프라 계층이 함께 구성됩니다.</p>
<ul style='padding-left: 20px; margin: 12px 0;'>
  <li style='margin-bottom: 8px;'><strong>API 게이트웨이(API Gateway):</strong> 외부 클라이언트 요청을 단일 진입점으로 받아 인증, 속도 제한(Rate Limiting), 라우팅을 수행한 뒤 적절한 내부 서비스로 전달합니다.</li>
  <li style='margin-bottom: 8px;'><strong>서비스 디스커버리(Service Discovery):</strong> 컨테이너가 수시로 생성·종료되며 IP 주소가 바뀌는 환경에서, 각 서비스가 논리적 이름만으로 상대 서비스의 현재 위치를 조회해 통신하도록 돕습니다.</li>
  <li style='margin-bottom: 8px;'><strong>데이터베이스 분리(Database per Service):</strong> 모든 서비스가 단일 DB를 공유하면 스키마 변경 시 연쇄 장애가 발생합니다. 서비스별로 독립된 DB를 운영하고, 정합성이 필요한 작업은 이벤트 기반 비동기 메시징으로 동기화합니다.</li>
  <li style='margin-bottom: 8px;'><strong>회복탄력성 패턴(Resilience Pattern):</strong> 특정 하위 서비스 응답이 지연될 때 호출이 누적되어 전체가 마비되는 것을 막기 위해 타임아웃, 재시도, 서킷 브레이커(Circuit Breaker)를 적용합니다.</li>
</ul>

<div style='overflow-x: auto; margin: 22px 0;'>
  <table style='width: 100%; border-collapse: collapse; font-size: 14px; border: 1px solid #CBD5E1;'>
    <thead>
      <tr style='background: #0F172A; color: #FFFFFF;'>
        <th style='padding: 12px; text-align: left; border: 1px solid #334155;'>비교 항목</th>
        <th style='padding: 12px; text-align: left; border: 1px solid #334155;'>모놀리식 (Monolithic)</th>
        <th style='padding: 12px; text-align: left; border: 1px solid #334155;'>마이크로서비스 (Microservices)</th>
      </tr>
    </thead>
    <tbody>
      <tr style='background: #FFFFFF;'>
        <td style='padding: 11px 12px; font-weight: 700; border: 1px solid #CBD5E1;'>배포 및 변경 단위</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>전체 애플리케이션 일괄 빌드·배포</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>개별 서비스 단위 독립 배포 (CI/CD)</td>
      </tr>
      <tr style='background: #F8FAFC;'>
        <td style='padding: 11px 12px; font-weight: 700; border: 1px solid #CBD5E1;'>확장 방식</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>트래픽 몰림 시 시스템 전체 복제</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>부하가 집중된 특정 서비스만 선택적 확장</td>
      </tr>
      <tr style='background: #FFFFFF;'>
        <td style='padding: 11px 12px; font-weight: 700; border: 1px solid #CBD5E1;'>장애 전파 범위</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>단일 모듈 오류로 전체 프로세스 중단 가능</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>서킷 브레이커 등으로 해당 기능만 격리</td>
      </tr>
      <tr style='background: #F8FAFC;'>
        <td style='padding: 11px 12px; font-weight: 700; border: 1px solid #CBD5E1;'>내부 통신 지연</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>프로세스 내 메모리 호출 (초저지연)</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>네트워크 직렬화·전송 오버헤드 발생</td>
      </tr>
      <tr style='background: #FFFFFF;'>
        <td style='padding: 11px 12px; font-weight: 700; border: 1px solid #CBD5E1;'>관측성·운영 난이도</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>단일 로그·디버깅 구조로 상대적 단순</td>
        <td style='padding: 11px 12px; border: 1px solid #CBD5E1;'>분산 추적(Tracing), 통합 로그, 오케스트레이션 필수</td>
      </tr>
    </tbody>
  </table>
</div>

<h3 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 19px; margin-top: 32px;'>🏢 3. 오늘자 실제 적용 사례 (오늘 뉴스 연계)</h3>
<p>오늘 인프라 동향에서 가장 직접적인 사례는 <strong>공공 행정망의 대규모 구조 전환</strong>입니다. 행정안전부는 1,527억 원을 투입해 243개 지자체 시스템을 16개 광역시·도 기반의 클라우드 네이티브와 마이크로서비스 구조로 통합하는 사업에 착수했습니다. 기존에는 지자체마다 개별 구축된 레거시 시스템이 노후화와 장애 대응 한계를 안고 있었으나, 민원·복지·세무 등 핵심 기능을 독립 서비스로 표준화하면 트래픽 급증 구간만 유연하게 증설하고 시스템 교체 주기를 단축할 수 있습니다.</p>
<p>동시에 클라우드 보안 및 장애 책임 기준도 강화되고 있습니다. 오늘 국내외 주요 클라우드 사업자들이 정보 유출·장애 면책 약관을 수정하기로 하고, 대형 클라우드 보안 사고 이슈가 이어지는 상황에서는 단일 장애가 전체 서비스 중단으로 번지지 않도록 서비스 경계별 권한 통제와 격리 구조를 갖추는 일이 운영 리스크 관리의 기본 요건으로 자리 잡고 있습니다. 또한 부산 명지녹산 국가산단에 구축된 엣지 AI 데이터센터처럼 H200 32장과 국산 NPU 144장을 혼합 운용하는 분산 환경에서도, 추론·전처리·과금 기능을 마이크로서비스로 분리해야 이종 가속기 자원을 효율적으로 배분할 수 있습니다.</p>

<h3 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 19px; margin-top: 32px;'>⚖️ 4. 기술적 장단점 및 도입 시 고려사항</h3>
<ul style='padding-left: 20px; margin: 12px 0;'>
  <li style='margin-bottom: 8px;'><strong>장점 (자원 효율과 민첩성):</strong> GPU나 고성능 메모리가 필요한 AI 추론 서비스만 고사양 노드에 배치하고, 일반 API 계층은 저사양 노드에 배치해 클라우드 과금 효율을 높일 수 있습니다. 또한 장애 발생 시 전체 시스템 재시작 없이 문제가 된 서비스만 롤백할 수 있습니다.</li>
  <li style='margin-bottom: 8px;'><strong>단점 (네트워크·운영 복잡도 증가):</strong> 서비스가 세분화될수록 호출 구간이 늘어나 네트워크 지연(Latency)과 직렬화 비용이 누적됩니다. 분산 트랜잭션 처리가 까다로워지고, 컨테이너 오케스트레이션(Kubernetes 등), API 보안, 분산 추적 스택 구축에 초기 엔지니어링 비용이 큽니다.</li>
  <li style='margin-bottom: 8px;'><strong>TCO 및 도입 판단 기준:</strong> 소규모 조직이나 트래픽 패턴이 단순한 초기 서비스에 무리하게 MSA를 적용하면 인프라 고정비와 장애 분석 시간이 오히려 증가합니다. 먼저 모듈러 모놀리식(Modular Monolith)으로 도메인 경계를 검증한 뒤, 배포 충돌이나 확장 병목이 명확해진 기능부터 단계적으로 분리하는 전략이 비용 대비 효율적입니다.</li>
</ul>

<div style='background: #F0FDF4; border: 1px solid #BBF7D0; border-left: 5px solid #16A34A; border-radius: 8px; padding: 16px 20px; margin: 28px 0;'>
  <div style='font-weight: 700; color: #166534; margin-bottom: 6px;'>💡 5. 엔지니어/실무자를 위한 1줄 인사이트</div>
  <p style='margin: 0; color: #14532D; font-size: 15px;'>마이크로서비스의 핵심 가치는 코드를 잘게 쪼개는 데 있지 않고, <strong>장애 범위와 변경 비용을 비즈니스 도메인 단위로 엄격히 격리</strong>하는 데 있습니다.</p>
</div>

<h3 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 19px; margin-top: 30px;'>🔗 6. 오늘자 관련 뉴스 원문 링크</h3>
<ul style='padding-left: 20px; margin: 12px 0; font-size: 14.5px;'>
  <li style='margin-bottom: 8px;'><a href='https://n.news.naver.com/mnews/article/138/0002253827' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>엘리스그룹, 부산에 전국 첫 산단 엣지 AI 데이터센터 구축…국산 NPU 144장 투입</a> - 디지털데일리</li>
  <li style='margin-bottom: 8px;'><a href='https://news.google.com/rss/articles/CBMiYkFVX3lxTE9fck1TYzVmMF8xUzVnSkd2UDVVOGVpWURiYjRBS0VBRHY1bEpJeGRHRGdCWWJFZG5XTENyTndUWDNoaFZtVm1oQWpUZWFBVEdjaDFNd0xhSzZ4MVlGclBCaGdB?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>네이버·카카오·구글, ‘정보 유출·장애 면책’ 약관 고친다...환불 제한도 시정</a> - CWN</li>
  <li style='margin-bottom: 8px;'><a href='https://news.google.com/rss/articles/CBMiZEFVX3lxTE1SRGRwejR0VmxUbkxJMkVWLUlJem04UkVuWWYtejBaVmVPeDAyWEdvc0Z3TG82a1ZGOVBvdVR6Y00yUW1TZlE0NFlzVW5LQmlrRTlfeU1yR3Fud2JlRi14Xy01VlY?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>[이슈플러스] 구글마저 뚫렸다…국내외 클라우드 보안 비상</a> - 서울경제TV</li>
</ul>


<div class='infraops-series-crosslinks' style='margin-top: 44px; padding: 20px 24px; background-color: #F8FAFC; border: 1px solid #CBD5E1; border-top: 3px solid #0284C7; border-radius: 8px; font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif;'><div style='font-size: 13.5px; font-weight: 800; color: #0F172A; letter-spacing: 0.2px; margin-bottom: 12px;'>📚 오늘 함께 발행된 InfraOps 인텔리전스 시리즈 (2026.12.31)</div><table border='0' cellpadding='0' cellspacing='0' width='100%' style='background-color: #FFFFFF; border: 1px solid #E2E8F0; border-collapse: collapse;'><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #FCE7F3; color: #BE185D; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📊 MONTHLY RECAP</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-31-monthly-recap-grid-shortage-capex-divergence-cloud-security' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>북미 전력망 16.3GW 부족과 1.4조 달러 CapEx 양극화, K-클라우드 보안 비상 <span style='color: #BE185D; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #EDE9FE; color: #6D28D9; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🎧 PODCAST</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-31-10min-tech-podcast' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>$1.2T AI CapEx, Grid Directives, Cloud Breach Fallout, and Transformer Risks <span style='color: #6D28D9; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #E0F2FE; color: #0369A1; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📰 BRIEFING</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-31-daily-infraops-briefing' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>글로벌 인프라 브리핑: 국내 80MW급 AIDC·산단 엣지 가동 &amp; 빅테크 CapEx 1.2조 달러의 재무·전력 시험대 <span style='color: #0369A1; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #CCFBF1; color: #0F766E; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🔬 DEEP DIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-31-deepdive-edge-aidc-heterogeneous-gpu-npu-architecture' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>GPU·국산 NPU 이종 탑재 산단 엣지 AIDC 아키텍처와 퍼블릭 클라우드 GPU 단가 경직성 분석 <span style='color: #0F766E; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px;  white-space: nowrap;'><span style='background-color: #F1F5F9; color: #334155; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📧 FULL ARCHIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px;  font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-31-dc-infraops-trends-report' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>DC InfraOps Trends (2026년 12월 31일) — 국내외 전체 기사 아카이브 <span style='color: #334155; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr></table></div>
</div>