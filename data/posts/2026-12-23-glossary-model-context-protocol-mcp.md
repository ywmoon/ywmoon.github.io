---
id: 2026-12-23-glossary-model-context-protocol-mcp
title: "[인프라 용어사전] 모델 컨텍스트 프로토콜 (MCP) - AI 에이전트를 위한 표준 통신 규격"
date: 2026-12-23
time: "05:43"
category: Terminology
status: published
summary: "IT 인프라 용어사전 · 네트워킹 서로 다른 AI 에이전트와 외부 서비스가 하나의 공통 언어로 검색, 데이터 조회, 도구 호출을 수행하는 오픈 표준 통신 프로토콜 컴퓨터 주변기기가 USB-C 규격으로 통일되기 전에는 제조사마다 서로 다른 전용 케이블과 드라이버를 설치해야 했다. AI 인프라 영역도 마찬가지다. 그동안 특정 AI 모델이나 에이전트를 외부 데이"
labels:
  - 인프라용어사전
  - IT백과사전
  - 모델컨텍스트프로토콜
  - MCP
  - AI에이전트
  - AWS
  - 데이터센터
---

<div style='font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif; line-height: 1.8; color: #1E293B; max-width: 820px; margin: 0 auto;'>
  <div style='background: #F8FAFC; border: 1px solid #E2E8F0; border-left: 5px solid #2563EB; border-radius: 8px; padding: 18px 22px; margin-bottom: 26px;'>
    <p style='margin: 0; font-size: 14px; color: #475569; font-weight: 600;'>IT 인프라 용어사전 · 네트워킹</p>
    <p style='margin: 6px 0 0 0; font-size: 17px; color: #0F172A; font-weight: 700;'>서로 다른 AI 에이전트와 외부 서비스가 하나의 공통 언어로 검색, 데이터 조회, 도구 호출을 수행하는 오픈 표준 통신 프로토콜</p>
  </div>

  <h2 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 20px; margin-top: 28px; margin-bottom: 12px;'>📌 1. 30초 핵심 요약 &amp; 개념 정의</h2>
  <p style='margin: 0 0 14px 0;'>컴퓨터 주변기기가 USB-C 규격으로 통일되기 전에는 제조사마다 서로 다른 전용 케이블과 드라이버를 설치해야 했다. AI 인프라 영역도 마찬가지다. 그동안 특정 AI 모델이나 에이전트를 외부 데이터베이스, 검색 엔진, 커머스 플랫폼과 연동하려면 대상마다 별도의 API 어댑터와 인증 코드를 개별 구현해야 했다. 모델 컨텍스트 프로토콜(MCP, Model Context Protocol)은 이 문제를 해결하기 위해 등장한 <strong>에이전트-도구 간 표준 통신 규격</strong>이다.</p>
  <blockquote style='background: #EFF6FF; border-left: 4px solid #3B82F6; margin: 14px 0 18px 0; padding: 14px 18px; color: #1E3A8A; border-radius: 0 6px 6px 0;'>
    <strong>공식 정의:</strong> 대규모 언어 모델(LLM) 및 AI 에이전트 애플리케이션이 외부 데이터 소스, 실행 도구, 업무 워크플로우와 일관된 인터페이스로 컨텍스트를 교환할 수 있도록 JSON-RPC 2.0 기반으로 정의된 클라이언트-서버 구조의 오픈 표준 프로토콜이다.
  </blockquote>
  <p style='margin: 0 0 14px 0;'>핵심 목표는 연동 복잡도의 완화다. 모델의 수와 외부 시스템의 수가 각각 늘어날 때 모든 조합마다 커스텀 커넥터를 개발하는 구조에서 벗어나, 에이전트 측은 MCP 클라이언트 규격만 구현하고 서비스 제공자는 MCP 서버 엔드포인트만 공개하면 즉시 상호운용이 가능해진다.</p>

  <h2 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 20px; margin-top: 32px; margin-bottom: 12px;'>⚙️ 2. 작동 원리 &amp; 메커니즘</h2>
  <p style='margin: 0 0 14px 0;'>MCP 아키텍처는 크게 세 계층으로 동작한다. 사용자가 직접 대화하는 AI 애플리케이션인 <strong>호스트(Host)</strong>, 호스트 내부에서 외부 연결 세션을 1:1로 유지하는 <strong>클라이언트(Client)</strong>, 그리고 실제 데이터와 기능을 노출하는 <strong>서버(Server)</strong>다. 클라이언트와 서버는 모든 요청·응답·알림 메시지를 JSON-RPC 2.0 형식으로 직렬화해 주고받는다.</p>
  <p style='margin: 0 0 14px 0;'>전송 계층(Transport Layer)은 배포 위치에 따라 이원화된다. 같은 머신 안의 로컬 도구를 호출할 때는 표준 입출력(stdio)을 사용해 네트워크 오버헤드를 없애고, 데이터센터 간 또는 외부 클라우드 서비스와 연동할 때는 HTTP 요청과 서버 전송 이벤트(SSE) 스트리밍을 결합한 <strong>Streamable HTTP</strong>를 사용한다. 이를 통해 보안 게이트웨이, TLS 암호화, OAuth 2.1 기반 토큰 인증 등 기존 웹 인프라 체계를 그대로 활용할 수 있다.</p>
  <p style='margin: 0 0 16px 0;'>MCP 서버가 클라이언트에 공개하는 기능은 세 가지 프리미티브로 구분된다. 첫째, 읽기 전용 컨텍스트를 제공하는 <strong>리소스(Resources)</strong>, 둘째, 검색·예약·상태 조회처럼 외부 시스템에서 실제 작업을 수행하는 <strong>툴(Tools)</strong>, 셋째, 특정 업무 절차에 맞춰 사전 정의된 지시문 템플릿인 <strong>프롬프트(Prompts)</strong>다. 클라이언트는 세션 초기화 직후 서버의 기능 목록(Capability)을 동적으로 탐색(Discovery)하고, 권한이 허용된 범위 내에서만 호출을 실행한다.</p>

  <div style='overflow-x: auto; margin: 18px 0 24px 0;'>
    <table style='width: 100%; border-collapse: collapse; font-size: 14px; background: #FFFFFF; border: 1px solid #CBD5E1;'>
      <thead>
        <tr style='background: #0F172A; color: #FFFFFF; text-align: left;'>
          <th style='padding: 11px 14px; border: 1px solid #334155;'>구분 항목</th>
          <th style='padding: 11px 14px; border: 1px solid #334155;'>개별 REST API 통합</th>
          <th style='padding: 11px 14px; border: 1px solid #334155;'>모델 전용 Function Calling</th>
          <th style='padding: 11px 14px; border: 1px solid #334155;'>MCP (Model Context Protocol)</th>
        </tr>
      </thead>
      <tbody>
        <tr style='background: #FFFFFF;'>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>메시지 및 통신 규격</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>서비스별 상이한 HTTP/JSON 스키마</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>모델 벤더별 독자 파라미터 포맷</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>JSON-RPC 2.0 단일 표준 규격</td>
        </tr>
        <tr style='background: #F8FAFC;'>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>기능 탐색 방식</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>사전 문서(OpenAPI) 기반 정적 구현</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>앱 코드에 스키마 수동 하드코딩</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>연결 시점 동적 Capability 탐색</td>
        </tr>
        <tr style='background: #FFFFFF;'>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>전송 계층</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>HTTP/HTTPS 단방향 요청 중심</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>모델 추론 API 페이로드 내 종속</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>로컬 stdio 및 원격 Streamable HTTP</td>
        </tr>
        <tr style='background: #F8FAFC;'>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>벤더 종속성</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>낮음(단, 개별 어댑터 유지비 증가)</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>높음(모델 교체 시 스키마 재작성)</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>낮음(클라이언트·서버 독립 교체)</td>
        </tr>
        <tr style='background: #FFFFFF;'>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1; font-weight: 600; color: #0F172A;'>권한 및 경계 설계</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>엔드포인트별 개별 설계</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>호출 앱 내부 로직에 의존</td>
          <td style='padding: 10px 14px; border: 1px solid #CBD5E1;'>리소스·툴 단위 분리 및 표준 인가 연계</td>
        </tr>
      </tbody>
    </table>
  </div>

  <h2 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 20px; margin-top: 32px; margin-bottom: 12px;'>🏢 3. 오늘자 실제 적용 사례 (오늘 뉴스 연계)</h2>
  <p style='margin: 0 0 14px 0;'>오늘 보도된 아마존과 개인용 AI 비서 '인스팅트(Instinct)'의 첫 제휴는 대규모 상용 인프라에서 MCP가 어떤 경계 설계 도구로 쓰이는지를 보여준다. 외부 AI 에이전트의 플랫폼 접근을 차단해 왔던 아마존은 <strong>쇼핑용 모델 컨텍스트 프로토콜(MCP)</strong>을 개방해, 인스팅트가 별도의 아마존 계정 연동 없이도 수억 개 상품의 검색·추천 데이터를 호출할 수 있게 허용했다.</p>
  <p style='margin: 0 0 14px 0;'>주목할 지점은 권한의 절단선이다. 아마존은 MCP를 통해 상품 검색과 추천(읽기·탐색 영역)만 외부 에이전트에 개방하고, 실제 구매와 결제(상태 변경·트랜잭션 영역)는 자사 앱·웹사이트로 이동해 '알렉사 포 쇼핑(Alexa for Shopping)'과 이어서 진행하도록 설계했다. 이는 데이터센터 연산 자원과 외부 요청의 접근 경계를 엄격히 분리하는 최근 글로벌 보안 기조와도 맞닿아 있다. 미국 의회와 행정부가 자국 AI 데이터센터에 대한 중국 기업의 원격 접근 차단을 추진하는 환경에서, 향후 엔터프라이즈 인프라 역시 외부 에이전트가 어떤 프로토콜과 인증 토큰을 거쳐 내부 도구에 닿는지를 표준 게이트웨이 단에서 검증하는 구조가 필수가 된다.</p>

  <h2 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 20px; margin-top: 32px; margin-bottom: 12px;'>⚖️ 4. 기술적 장단점 및 도입 시 고려사항</h2>
  <div style='display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin: 16px 0;'>
    <div style='background: #F0FDF4; border: 1px solid #BBF7D0; border-radius: 8px; padding: 14px 16px;'>
      <h3 style='margin: 0 0 8px 0; font-size: 15px; color: #166534;'>도입 이점 (Strengths)</h3>
      <ul style='margin: 0; padding-left: 18px; font-size: 14px; color: #1E293B;'>
        <li style='margin-bottom: 6px;'><strong>유지보수 비용(TCO) 절감:</strong> 외부 연동 대상마다 커스텀 커넥터를 반복 개발하지 않고 단일 서버 규격으로 재사용한다.</li>
        <li style='margin-bottom: 6px;'><strong>모델 교체 유연성:</strong> 백엔드 LLM을 변경해도 기존 MCP 서버와 내부 데이터 파이프라인을 수정할 필요가 없다.</li>
        <li><strong>명확한 기능 격리:</strong> 조회 전용 리소스와 실행용 툴을 분리해 외부 공개 범위를 세밀하게 제어할 수 있다.</li>
      </ul>
    </div>
    <div style='background: #FEF2F2; border: 1px solid #FECACA; border-radius: 8px; padding: 14px 16px;'>
      <h3 style='margin: 0 0 8px 0; font-size: 15px; color: #991B1B;'>운영 제약 및 리스크 (Trade-offs)</h3>
      <ul style='margin: 0; padding-left: 18px; font-size: 14px; color: #1E293B;'>
        <li style='margin-bottom: 6px;'><strong>컨텍스트 토큰 점유:</strong> 다수의 툴 스키마를 한 세션에 주입하면 입력 토큰 소비가 늘어나고 추론 지연이 발생한다.</li>
        <li style='margin-bottom: 6px;'><strong>세션·지연 관리 부담:</strong> 원격 HTTP 스트리밍 환경에서 상태 유지(Statefulness)와 로드밸런싱 설계가 복잡해진다.</li>
        <li><strong>보안 표면 확대:</strong> 외부 입력에 의한 프롬프트 인젝션이나 과도한 권한 위임이 내부 도구 오작동으로 이어질 수 있다.</li>
      </ul>
    </div>
  </div>
  <p style='margin: 12px 0 0 0; font-size: 14px; color: #334155;'><strong>실무 적용 체크리스트:</strong> 상용 배포 시에는 아마존의 사례처럼 탐색(Read)과 변경·결제(Write) 도구를 별도 서버 경계로 분리하고, API 게이트웨이 앞단에 최소 권한(Least Privilege) 기반 OAuth 인가, 호출 빈도 제한(Rate Limit), 그리고 모든 JSON-RPC 호출 페이로드에 대한 감사 로깅(Audit Logging)을 반드시 배치해야 한다.</p>

  <h2 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 20px; margin-top: 32px; margin-bottom: 12px;'>💡 5. 엔지니어/실무자를 위한 1줄 인사이트</h2>
  <div style='background: #0F172A; color: #F8FAFC; border-radius: 8px; padding: 16px 20px; margin: 14px 0 24px 0; font-size: 15px; font-weight: 600;'>
    MCP의 핵심 가치는 AI 모델에 더 많은 도구를 붙이는 것이 아니라, 어떤 데이터까지 외부 에이전트에 개방하고 어느 트랜잭션부터 자사 플랫폼 경계 안에서 통제할지를 프로토콜 수준에서 명확히 가르는 데 있다.
  </div>

  <h2 style='border-left: 4px solid #2563EB; padding-left: 12px; color: #0F172A; font-size: 20px; margin-top: 28px; margin-bottom: 12px;'>🔗 6. 오늘자 관련 뉴스 원문 링크</h2>
  <ul style='margin: 0; padding-left: 20px; font-size: 14px;'>
    <li style='margin-bottom: 8px;'><a href='https://www.aitimes.com/news/articleView.html?idxno=218748' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>아마존, 외부 AI 에이전트에 상품 검색 첫 허용...결제는 자사 플랫폼에서</a> - AI타임스</li>
    <li style='margin-bottom: 8px;'><a href='https://www.segye.com/newsView/20261222516426' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>中 AI 옥죄는 美, 반도체 통제 이어 데이터센터 접근 차단 추진</a> - 세계일보</li>
    <li style='margin-bottom: 8px;'><a href='https://news.google.com/rss/articles/CBMitAFBVV95cUxQRE1JczlZY20zT1UxWlFkUVdwZDBHWGo4YldWdjBRS2VxejdYdjZubS0zRHFfSFpVeFA1VXBGWllKZ3lLbTVqNnBQZ21zRUtRejJfTTd1NHl4aW53ajJHbGZ1UVVxeUFybW9Ha0Z5N19IT3p1WVQ4NVJxWG5BcDZ2anRWUndzSEdwMlgtVWZSYjJLRVM1czhwcVF6MHRwaXhGWE9NVmxhdUdwOFA0czVwQ1RqTmM?oc=5' target='_blank' style='color: #2563EB; text-decoration: none; font-weight: 600;'>US Prepares to Block Chinese Firms From Accessing Its AI Data Centers</a> - Bloomberg</li>
  </ul>

<div class='infraops-series-crosslinks' style='margin-top: 44px; padding: 20px 24px; background-color: #F8FAFC; border: 1px solid #CBD5E1; border-top: 3px solid #0284C7; border-radius: 8px; font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif;'><div style='font-size: 13.5px; font-weight: 800; color: #0F172A; letter-spacing: 0.2px; margin-bottom: 12px;'>📚 오늘 함께 발행된 InfraOps 인텔리전스 시리즈 (2026.12.23)</div><table border='0' cellpadding='0' cellspacing='0' width='100%' style='background-color: #FFFFFF; border: 1px solid #E2E8F0; border-collapse: collapse;'><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #EDE9FE; color: #6D28D9; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🎧 PODCAST</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-23-10min-tech-podcast' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>PJM 6.5GW Grid Warning, Cross-Border Compute Curbs, and $1.3T CapEx Strain <span style='color: #6D28D9; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #E0F2FE; color: #0369A1; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📰 BRIEFING</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-23-daily-infraops-briefing' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>글로벌 인프라 브리핑: 북미 전력망 6,500MW 부족 경고 &amp; 미·일 대중국 데이터센터 원격접속 차단 <span style='color: #0369A1; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #FFFFFF;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px; border-bottom: 1px solid #F1F5F9; white-space: nowrap;'><span style='background-color: #CCFBF1; color: #0F766E; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>🔬 DEEP DIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px; border-bottom: 1px solid #F1F5F9; font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-23-deepdive-nuclear-colocation-ppa-bigtech-energy-trading' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>PJM 6.5GW 공급 부족 경고와 빅테크의 원전 직결(Co-location)·자체 전력 트레이딩 내재화 아키텍처 <span style='color: #0F766E; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr><tr style='background-color: #F8FAFC;'><td width='120' valign='middle' style='padding: 9px 8px 9px 12px;  white-space: nowrap;'><span style='background-color: #F1F5F9; color: #334155; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 4px; display: inline-block;'>📧 FULL ARCHIVE</span></td><td valign='middle' style='padding: 9px 12px 9px 4px;  font-size: 13.5px; line-height: 1.45;'><a href='https://ywmoon.github.io/#article/2026-12-23-dc-infraops-trends-report' target='_blank' style='color: #0F172A; font-weight: 700; text-decoration: none;'>DC InfraOps Trends (2026년 12월 23일) — 국내외 전체 기사 아카이브 <span style='color: #334155; font-size: 11.5px; font-weight: 700;'>➔</span></a></td></tr></table></div>
</div>