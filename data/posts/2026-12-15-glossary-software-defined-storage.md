---
id: 2026-12-15-glossary-software-defined-storage
title: "[인프라 용어사전] 소프트웨어 정의 스토리지 (Software-Defined Storage, SDS) - 클라우드 장애의 심장부를 관통하는 추상화 계층"
date: 2026-12-15
time: "05:43"
category: Terminology
status: published
summary: "한눈에 보는 핵심 키워드: 스토리지 추상화, 컨트롤 플레인(Control Plane), 데이터 플레인(Data Plane), 스케일아웃 아키텍처, 범용 x86 서버 소프트웨어 정의 스토리지(Software-Defined Storage, SDS) 는 데이터 저장을 담당하는 물리적 디스크 하드웨어(HDD, NVMe SSD)와 이를 관리·제어하는 스토리지 소프트"
labels:
  - 인프라용어사전
  - IT백과사전
  - 소프트웨어정의스토리지
  - SDS
  - AWS
  - 데이터센터
---

<div style='font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif; line-height: 1.8; color: #1E293B; max-width: 820px; margin: 0 auto;'>
  <div style='background-color: #F8FAFC; border: 1px solid #E2E8F0; border-radius: 12px; padding: 20px 24px; margin-bottom: 28px;'>
    <p style='margin: 0; font-size: 15px; color: #475569;'><strong style='color: #0F172A;'>한눈에 보는 핵심 키워드:</strong> 스토리지 추상화, 컨트롤 플레인(Control Plane), 데이터 플레인(Data Plane), 스케일아웃 아키텍처, 범용 x86 서버</p>
  </div>

  <h2 style='font-size: 20px; font-weight: 700; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 12px; margin: 32px 0 16px;'>📌 1. 30초 핵심 요약 &amp; 개념 정의</h2>
  <p style='margin: 0 0 16px;'><strong>소프트웨어 정의 스토리지(Software-Defined Storage, SDS)</strong>는 데이터 저장을 담당하는 물리적 디스크 하드웨어(HDD, NVMe SSD)와 이를 관리·제어하는 스토리지 소프트웨어를 완전히 분리(Decoupling)하는 아키텍처다.</p>
  <p style='margin: 0 0 16px;'>쉽게 비유하자면, 과거의 전용 스토리지 장비가 특정 제조사의 레시피로만 움직이는 일체형 주방이었다면, SDS는 표준 규격의 범용 화구와 냉장고(x86 서버와 디스크)를 사내 곳곳에 배치한 뒤 중앙 주방장(소프트웨어 컨트롤러)이 주문에 맞춰 자원을 배분하는 시스템이다. 특정 벤더의 고가 전용 어플라이언스에 종속되지 않고, 범용 서버에 탑재된 디스크들을 네트워크로 묶어 하나의 거대한 논리적 저장소 풀(Pool)로 통합 관리한다.</p>

  <h2 style='font-size: 20px; font-weight: 700; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 12px; margin: 32px 0 16px;'>⚙️ 2. 작동 원리 &amp; 메커니즘</h2>
  <p style='margin: 0 0 16px;'>SDS 아키텍처는 크게 <strong>추상화 계층(Abstraction)</strong>, <strong>데이터 플레인(Data Plane)</strong>, <strong>컨트롤 플레인(Control Plane)</strong>의 세 축으로 작동한다.</p>
  <ul style='margin: 0 0 20px; padding-left: 22px;'>
    <li style='margin-bottom: 8px;'><strong>하드웨어 추상화 및 풀링:</strong> 여러 대의 물리 서버에 흩어진 NVMe SSD나 HDD의 개별 용량과 IOPS 성능을 소프트웨어 계층이 추상화하여 단일 논리 풀로 병합한다.</li>
    <li style='margin-bottom: 8px;'><strong>데이터 플레인(Data Plane):</strong> 실제 블록·파일·오브젝트 데이터를 읽고 쓰며, 데이터 중복 제거, 압축, 복제(Replication), 이레이저 코딩(Erasure Coding)을 수행하는 고속 I/O 경로다.</li>
    <li style='margin-bottom: 8px;'><strong>컨트롤 플레인(Control Plane):</strong> API와 정책 엔진을 통해 어느 노드에 데이터를 배치할지, 장애 발생 시 어떻게 재구축(Rebalancing)할지, 호스트 에이전트 상태를 어떻게 감시할지 결정하는 두뇌 역할을 한다.</li>
  </ul>

  <table style='width: 100%; border-collapse: collapse; margin: 24px 0; font-size: 14px; border: 1px solid #CBD5E1;'>
    <thead>
      <tr style='background-color: #1E293B; color: #FFFFFF; text-align: left;'>
        <th style='padding: 12px 14px; border: 1px solid #334155;'>구분</th>
        <th style='padding: 12px 14px; border: 1px solid #334155;'>전통적 하드웨어 종속 스토리지 (SAN/NAS)</th>
        <th style='padding: 12px 14px; border: 1px solid #334155;'>소프트웨어 정의 스토리지 (SDS)</th>
      </tr>
    </thead>
    <tbody>
      <tr style='background-color: #FFFFFF;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600;'>하드웨어 결합도</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>전용 컨트롤러와 디스크가 일체화된 폐쇄형 구조</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>범용 x86 서버 및 표준 디스크와 소프트웨어 완전 분리</td>
      </tr>
      <tr style='background-color: #F8FAFC;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600;'>확장 방식</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>컨트롤러 상한에 묶인 수직 확장(Scale-Up) 중심</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>노드 추가만으로 용량과 성능을 선형 증설하는 수평 확장(Scale-Out)</td>
      </tr>
      <tr style='background-color: #FFFFFF;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600;'>자동화 및 API</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>수동 LUN 할당 및 벤더 전용 CLI 의존</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>REST API 기반 정책 자동화 및 오케스트레이션 연동</td>
      </tr>
      <tr style='background-color: #F8FAFC;'>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1; font-weight: 600;'>주요 장애 지점</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>이중화 컨트롤러 또는 SAN 스위치 물리 고장</td>
        <td style='padding: 12px 14px; border: 1px solid #CBD5E1;'>호스트 에이전트·메타데이터 제어 소프트웨어 버그 및 네트워크 지연</td>
      </tr>
    </tbody>
  </table>

  <h2 style='font-size: 20px; font-weight: 700; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 12px; margin: 32px 0 16px;'>🏢 3. 오늘자 실제 적용 사례 (오늘 뉴스 연계)</h2>
  <p style='margin: 0 0 16px;'>글로벌 하이퍼스케일러의 클라우드 인프라에서 SDS는 가상머신(VM)과 분산 데이터베이스를 지탱하는 핵심 기반이다. 오늘 보도된 <strong>마이크로소프트 애저(Azure)의 글로벌 37개 리전 동시 장애 사례</strong>는 SDS 계층의 중요성과 파급력을 극명하게 보여준다.</p>
  <p style='margin: 0 0 16px;'>보도에 따르면 이번 장애는 서버 관리 소프트웨어인 <strong>호스트 에이전트의 비정상 종료로 인해 스토리지 인프라 장애</strong>가 촉발되면서 시작됐다. 물리적 디스크 자체가 파손된 것이 아니라, 스토리지를 제어하고 관리하는 소프트웨어 계층에 이상이 생기면서 이에 의존하던 VM과 애저 데이터베이스, 코스모스 DB, 암호키 관리 서비스까지 연쇄적으로 마비됐다. 서울과 부산 리전에도 경고가 발생했으며, 인도 최대 항공사 인디고에서는 항공기 900여 편 이상의 운항 차질이 빚어진 뒤 약 11시간 만에 VM의 99.99% 이상이 복구됐다. 한편 AWS가 싱가포르 경제개발청(EDB)과 100MW급 신규 데이터센터 용량 확보를 위한 MOU를 체결하는 등 대규모 클라우드 확장이 이어지는 가운데, 거대한 물리 자원을 단일 소프트웨어 패브릭으로 제어하는 SDS의 안정성은 그 어느 때보다 중요해지고 있다.</p>

  <h2 style='font-size: 20px; font-weight: 700; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 12px; margin: 32px 0 16px;'>⚖️ 4. 기술적 장단점 및 도입 시 고려사항</h2>
  <p style='margin: 0 0 16px;'><strong>장점:</strong> 고가의 전용 SAN 장비 대비 초기 도입 비용(CAPEX)을 절감할 수 있으며, 이기종 디스크와 서버를 조합해 총소유비용(TCO)을 최적화할 수 있다. 또한 워크로드 요구에 따라 블록, 파일, 오브젝트 인터페이스를 유연하게 프로비저닝할 수 있다.</p>
  <p style='margin: 0 0 16px;'><strong>단점 및 도입 고려사항:</strong></p>
  <ul style='margin: 0 0 20px; padding-left: 22px;'>
    <li style='margin-bottom: 8px;'><strong>소프트웨어 장애 전파 범위:</strong> 오늘 애저 사례처럼 호스트 에이전트나 메타데이터 제어 계층에 결함이 발생하면, 정상적인 물리 디스크를 보유하고도 대규모 서비스가 동시에 마비될 수 있다. 제어 플레인의 장애 격리(Fault Isolation) 설계가 필수적이다.</li>
    <li style='margin-bottom: 8px;'><strong>네트워크 및 CPU 오버헤드:</strong> 분산 노드 간 데이터 복제와 이레이저 코딩 연산이 서버 CPU와 이더넷 백본 대역폭을 소모하므로, RDMA 지원 NIC나 25GbE~100GbE 이상의 저지연 네트워크 인프라가 뒷받침되어야 한다.</li>
  </ul>

  <blockquote style='background-color: #EFF6FF; border-left: 4px solid #1D4ED8; padding: 16px 20px; margin: 28px 0; border-radius: 0 8px 8px 0;'>
    <strong style='color: #1E3A8A; display: block; margin-bottom: 6px;'>💡 5. 엔지니어/실무자를 위한 1줄 인사이트</strong>
    <span style='color: #1E293B;'>클라우드 시대의 스토리지 가용성은 디스크의 수명이 아니라 호스트 에이전트와 컨트롤 플레인의 장애 격리 수준이 결정하므로, 멀티 리전 아키텍처에서도 제어 계층의 단일 장애점 여부를 반드시 검증해야 한다.</span>
  </blockquote>

  <h2 style='font-size: 20px; font-weight: 700; color: #0F172A; border-left: 4px solid #2563EB; padding-left: 12px; margin: 32px 0 16px;'>🔗 6. 오늘자 관련 뉴스 원문 링크</h2>
  <ul style='margin: 0; padding-left: 20px; list-style-type: disc;'>
    <li style='margin-bottom: 8px;'><a href='https://n.news.naver.com/mnews/article/277/0005856148' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>MS 클라우드 '애저' 장애 발생 11시간만에 복구</a> - 아시아경제</li>
    <li style='margin-bottom: 8px;'><a href='https://www.mk.co.kr/news/it/12234020' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>비행기 멈춰 세운 MS 클라우드…인도서 항공기 900여편 운항 차질</a> - 매일경제</li>
    <li style='margin-bottom: 8px;'><a href='https://news.google.com/rss/articles/CBMi6AFBVV95cUxOTlA0VjJmOXktRUpmVEFKb245YWZ3RzdOWUY5dDVLblNEWml2VEM4NHd1U0RBYnVKUXRMcWN3LTFhOGp6SGhodjViZ2ZnZU1La3NIMWl0am9mT3h0VE43Nldlc2VQaFdtdzEyQkI5ODM3ZDZ5TGV1blZlOGFROFRLai1JQXdSUDJKcjdQMTJSRi1QSm1WcWFOMzl4NFhSZzhBQVlKUzYxaUlOMFhOS01LTVdGQm5ZWDdNMVJ2bFhiY25JVDlfU3RJOFc4S19zLTZpaEdnd1hkZVE4b0pVdmw4N2Z1UnVZQlBW?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>AWS and EDB sign Memorandum of Understanding on proposed 100MW of new data centre capacity in Singapore</a> - PR Newswire Asia</li>
  </ul>

<div class='infraops-series-crosslinks' style='margin-top: 44px; padding: 20px 24px; background-color: #F8FAFC; border: 1px solid #CBD5E1; border-top: 3px solid #0284C7; border-radius: 8px; font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif;'><div style='font-size: 13.5px; font-weight: 800; color: #0F172A; letter-spacing: 0.2px; margin-bottom: 12px;'>📚 오늘 함께 발행된 InfraOps 인텔리전스 시리즈 (2026.12.15)</div><table border='0' cellpadding='0' cellspacing='0' width='100%' style='background-color: #FFFFFF; border: 1px solid #E2E8F0; border-collapse: collapse;'><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #EDE9FE; color: #6D28D9; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🎧 PODCAST</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-15-10min-tech-podcast' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>Cloud Concentration Risk, $198B US Grid Gridlock, and AI CapEx Divergence <span style='color: #6D28D9; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #E0F2FE; color: #0369A1; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📰 BRIEFING</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-15-daily-infraops-briefing' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>글로벌 인프라 브리핑: MS 애저 37개 리전 장애로 드러난 클라우드 집중 리스크 &amp; AI CapEx 자금 경색과 국내 인프라 병목 <span style='color: #0369A1; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #CCFBF1; color: #0F766E; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🔬 DEEP DIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-15-deepdive-azure-storage-host-agent-blast-radius' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>애저 37개 리전 스토리지 마비로 본 클라우드 호스트 에이전트 장애 전파 메커니즘과 분산 복원력 아키텍처 <span style='color: #0F766E; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px;  white-space: nowrap;'><span style='background-color: #F1F5F9; color: #334155; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📧 FULL ARCHIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px;  font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-15-dc-infraops-trends-report' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>DC InfraOps Trends (2026년 12월 15일) — 국내외 전체 기사 아카이브 <span style='color: #334155; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr></table></div>
</div>