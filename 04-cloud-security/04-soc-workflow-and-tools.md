---
title: "9주차 — 보안관제(SOC)의 업무 절차와 실무 도구 총정리"
date: 2026-12-21
updated: 2026-12-21
category: "클라우드 보안"
tags: []
original: https://velog.io/@xjoker7272/9%EC%A3%BC%EC%B0%A8-%EB%B3%B4%EC%95%88%EA%B4%80%EC%A0%9CSOC%EC%9D%98-%EC%97%85%EB%AC%B4-%EC%A0%88%EC%B0%A8%EC%99%80-%EC%8B%A4%EB%AC%B4-%EB%8F%84%EA%B5%AC-%EC%B4%9D%EC%A0%95%EB%A6%AC
---

# [Security] 9주차 — 보안관제(SOC)의 업무 절차와 실무 도구 총정리

## 들어가며

보안관제(SOC, Security Operations Center)는 조직의 서버, 네트워크, 단말, 클라우드에서 발생하는 보안 이벤트를 지속적으로 확인하고 **위협을 탐지·분석·대응 조정**하는 활동이다. 단순히 모니터만 보는 업무가 아니라, 경보가 실제 공격인지 판단하고 그 근거를 기록하는 일이 핵심이다.

## 1. 보안관제의 정의와 직무

관제 담당자는 방화벽, WAF, IDS/IPS, EDR, 서버 로그 및 클라우드 로그를 분석하여 이상 징후를 탐지한다. L1은 초기 경보 분류와 티켓 생성, L2는 상관분석과 영향 조사, 심층 분석·사고대응 담당자는 포렌식과 개선을 수행하는 식으로 역할을 나눌 수 있다. 실제 구분은 조직에 따라 다르다.

### 보안관제의 3원칙

공개된 일부 기관 자료에서 **무중단, 전문성, 정보 공유**를 보안관제 수행 원칙으로 제시한다.

- **무중단:** 경보 공백을 줄이고 교대 인수인계를 철저히 수행한다.
- **전문성:** 근거 중심의 로그 분석과 정확한 우선순위 판단을 수행한다.
- **정보 공유:** 공격 지표와 대응 내용을 필요한 담당자에게 전달한다.

이는 특정 기관의 수행 원칙 사례로, 모든 곳에 일률적으로 적용하는 표준 3원칙이라고 단정할 수 없다. 또한 **기밀성·무결성·가용성(CIA)**은 정보보호 목표의 3요소이므로 구분해야 한다.

## 2. 보안관제 업무 절차

```text
로그 및 이벤트 수집 → 탐지 규칙·상관분석 → 경보 생성
    → 초기 분석(Triage) → 심층 조사·영향 평가
    → 보고·승인 → 격리/차단·복구 → 기록·사후 개선
```

1. **로그 수집:** 방화벽, 인증, EDR, DNS, VPN 및 클라우드에서 기록을 수집한다.
2. **탐지:** SIEM이나 보안 제품에서 비정상적인 행동을 발견한다.
3. **초기 분류:** 오탐 여부와 긴급도를 점검한다.
4. **조사:** IP, 계정, 호스트, 파일 해시와 시간 정보를 교차 분석한다.
5. **영향 평가:** 공격 성공 여부, 확산 범위 및 업무 영향을 확인한다.
6. **보고:** 티켓을 등록하고 승인권자와 관련 부서에 전달한다.
7. **대응:** 권한과 사전 승인된 절차에 따라 계정 제한, 호스트 격리 등 조치를 수행한다.
8. **개선:** 경보 정확도, 탐지 규칙, 운영 절차를 업데이트한다.

최신 NIST SP 800-61 Rev.3(2025)은 위험 관리를 바탕으로 **Govern, Identify, Protect, Detect, Respond, Recover**를 유기적으로 연결한다. 현장 절차는 조직별 플레이북에 따라 달라질 수 있다.

### 실무 예시: SSH 로그인 실패 급증

가상의 외부 IP `203.0.113.25`가 서버의 TCP 22번 포트에 반복 접속했다고 가정한다.

- SIEM에서 실패 횟수, 시간대, 대상 서버를 확인한다.
- 서버의 인증 로그에서 로그인 성공 여부를 교차 검증한다.
- WHOIS/RDAP에서 IP 할당 정보, AbuseIPDB에서 공개 신고 내역을 조회한다.
- 관리자 정상 작업 가능성을 확인하고 우선순위를 정한다.
- 침해 징후가 확인되면 정해진 보고·승인 절차에 따라 대응한다.

**중요:** 공개 IP 평판만으로 공격 여부를 확정하거나 독단적으로 차단하면 안 된다.

## 3. 보안관제의 유형과 특징

| 유형 | 특징 | 장점 | 주의할 점 |
|---|---|---|---|
| 자체 관제 | 내부 직원이 직접 운영 | 자산·업무 이해도와 통제력 | 인력·비용 부담 |
| 원격 관제(MSSP) | 외부 전문 업체가 원격 모니터링 | 전문 인력·확장성 | 내부 맥락 및 조치 권한 협의 |
| 파견 관제 | 외부 인력이 현장 상주 | 협조·현장 대응 | 운영 인력 의존 |
| 하이브리드 관제 | 내부와 외부 역할 분담 | 유연성과 전문성 조합 | 보고 체계와 책임 경계 명확화 |

24시간 운영 여부, 보안 정보의 외부 반출 제한, 장애 대응 SLA, 실제 차단 권한 등을 기준으로 결정한다.

## 4. 관제 업무에서 활용하는 웹사이트와 도구

| 서비스/도구 | 용도 | 확인 가능한 내용 |
|---|---|---|
| [KISA WHOIS](https://whois.kr/main.do) | 도메인/IP 등록·할당 정보 조회 | 관리기관, 네트워크 블록 등 |
| [VirusTotal](https://www.virustotal.com/) | 파일 해시·URL·IP·도메인 위협 정보 | 다양한 엔진의 탐지 정보 |
| [AbuseIPDB](https://www.abuseipdb.com/) | IP 악용 신고·평판 조회 | 신고 이력 및 분류 |
| [MITRE ATT&CK](https://attack.mitre.org/) | 공격 기술 분류 | TTP와 방어 측면 맥락 |
| [NVD](https://nvd.nist.gov/) | 취약점 정보 조사 | CVE 및 상세 취약점 정보 |
| [urlscan.io](https://urlscan.io/) | 웹사이트 분석 | 요청·연결·페이지 관련 정보 |
| `ipconfig /all` | Windows 로컬 명령어 | IP, DNS, 기본 게이트웨이 |
| `nslookup example.com` | DNS 진단 명령어 | DNS 조회 결과 |
| `ping`, `tracert` | 연결·경로 점검 | 응답 및 중간 경로 단서 |

**주의:** WHOIS는 실제 공격자의 신원을 보증하지 않으며 AbuseIPDB의 신고는 오탐일 수도 있다. VirusTotal이나 urlscan.io 같은 공개 분석 서비스에는 내부 문서, 고객 정보, 인증 토큰, 비공개 URL 등을 제출하지 않아야 한다.

### SIEM, SOAR, EDR은 무엇이 다를까?

- **SIEM:** 로그를 모아 검색하고 상관분석하며 경보를 발생시킨다. (예: Microsoft Sentinel, Splunk)
- **SOAR:** 알림, 티켓 생성, 여러 도구의 대응 작업 등 반복 업무를 자동화한다.
- **EDR:** PC·서버에서 실행된 프로세스, 파일 및 단말 행위를 조사한다.
- **티켓 시스템:** 조사 근거와 조치·승인·인수인계 기록을 남긴다.

## 5. AWS 클라우드 관제와 연결

| AWS 서비스 | 관제에서의 역할 |
|---|---|
| Amazon GuardDuty | 위협 징후 분석 및 보안 Finding 생성 |
| AWS CloudTrail | AWS API 사용과 계정 활동의 조사 단서 |
| Amazon VPC Flow Logs | VPC 네트워크 흐름의 기록 |
| AWS Security Hub | 여러 보안 발견 결과를 통합·우선순위화 |
| Amazon EventBridge | 이벤트 알림과 대응 자동화 연계 |

예를 들어 GuardDuty에서 의심스러운 API 활동을 탐지했다면, CloudTrail에서 해당 작업의 주체와 시각을 확인하고 다른 로그와 연관 지어 조사한다. GuardDuty는 탐지 도구이지 전통적인 인라인 IPS와 동일한 것은 아니다.

## 6. 보안관제 보고서에 포함할 내용

사건 ID, 탐지 시각과 시간대, 대상 자산, 출발지/목적지, 경보 근거, 관련 로그, 실제 공격 여부 판단, 영향 범위, 보고 대상, 조치 승인, 실행 결과, 후속 개선 사항을 기록한다.

## 7. 이번 학습을 통해 느낀 점

보안관제는 여러 보안 장비에서 발생하는 경고를 확인하는 것에서 끝나는 일이 아니라는 점을 알게 되었다. 같은 IP나 경보라도 자산의 중요도와 실제 로그인 성공 여부에 따라 판단이 달라지므로, **한 가지 도구의 결과보다 여러 로그를 교차 검증하는 분석 능력**이 중요하다고 느꼈다. 또한 판단 근거를 정확하게 기록하고 관련 담당자에게 전달하는 과정이 사고 대응에서 큰 비중을 차지한다는 점을 이해했다.

## 핵심 3줄 요약

1. **보안관제는 네트워크·서버·클라우드의 로그와 경보를 지속 관찰하여 위협을 탐지·분석하고 대응하는 업무다.**
2. **업무는 데이터 수집 → 탐지 → 초기 분석 → 조사 → 보고 → 대응 → 기록·개선의 절차로 진행되며, 자체·원격·파견·하이브리드 방식으로 운영할 수 있다.**
3. **SIEM·EDR은 중심 분석 도구이며 WHOIS·VirusTotal·AbuseIPDB·ipconfig 등은 사건을 조사할 때 보조 근거 또는 네트워크 정보를 제공한다.**

## 참고 자료

- NIST SP 800-61 Rev.3 (2025): https://csrc.nist.gov/pubs/sp/800/61/r3/final
- 행정안전부 사이버보안지침: https://www.law.go.kr/LSW/admRulLsInfoP.do?admRulId=68855&efYd=0
- 보안관제 3원칙 사례(건강보험심사평가원 공개자료): https://www.hira.or.kr/ebooksc/2025/12/BZ202512232703963.pdf
- KISA WHOIS: https://whois.kr/main.do
- VirusTotal 검색: https://docs.virustotal.com/docs/searching
- VirusTotal Private Scanning: https://docs.virustotal.com/docs/private-scanning
- AbuseIPDB: https://www.abuseipdb.com/
- Microsoft ipconfig: https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig
- MITRE ATT&CK: https://attack.mitre.org/
- NVD: https://nvd.nist.gov/
- urlscan: https://urlscan.io/
- AWS GuardDuty: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html

**태그:** #보안관제 #SOC #SIEM #SOAR #EDR #Whois #VirusTotal #AWS #클라우드보안 #정보보안
