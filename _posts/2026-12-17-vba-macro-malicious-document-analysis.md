---
layout: post
title: "VBA 매크로 기반 악성 문서 분석 실습 — Office 자동 실행과 행위 관찰"
date: 2026-12-17
permalink: /posts/vba-macro-malicious-document-analysis/
categories: ["cyber-security", "OS", "Network"]
tags: ["VBA", "Office", "Macro", "Malware Analysis", "Detection"]
notion_source: "https://app.notion.com/p/439aa16a5aa481c78fb9f33028faff08"
---

# VBA 매크로 기반 악성 문서 분석 실습

> 격리된 Windows 분석 VM과 Kali Linux 환경에서 Office 매크로 문서의 구조, 자동 실행 이벤트, 프로세스 변화 및 보안 경고를 관찰한 실습 기록이다. 공개 문서에서는 실행 가능한 페이로드, 다운로더, 원격 제어, 키 입력 수집 코드를 제외하고 방어·분석 관점의 증거와 해석을 정리한다.

## 1. 실습 목적

Office 문서는 VBA 프로젝트를 포함할 수 있으며, 특정 문서 이벤트가 발생할 때 매크로 코드가 실행될 수 있다. 공격자는 이 기능을 악용해 사용자 실행을 유도하거나 스크립트 실행, 외부 통신, 추가 파일 생성 등으로 이어지는 행위를 시도할 수 있다.

이번 실습에서 확인한 주요 항목은 다음과 같다.

- 매크로 사용 Office 문서의 형식과 VBA 프로젝트 구조
- 문서 열기 이벤트와 자동 실행 코드의 관계
- Office 보안 경고 및 매크로 차단 상태
- 문서 실행 전후의 프로세스 및 GUI 변화
- macro_pack으로 생성된 문서 산출물의 확인
- 세션·프로세스·네트워크 화면을 증거로 해석할 때의 한계
- 조직 환경에서 적용할 수 있는 탐지 및 대응 항목

## 2. 실습 환경

| 구분 | 구성 |
| --- | --- |
| 가상화 | VMware |
| 분석 대상 | Windows 7, Windows XP |
| 도구 VM | Kali Linux |
| 대상 애플리케이션 | Microsoft Office |
| 네트워크 | 격리된 Internal / Host-only 실습망 |
| 관찰 도구 | Process Explorer, Process Monitor, 이벤트 로그, Wireshark 등 |

Windows XP와 Windows 7은 지원이 종료된 운영체제다. 실습 VM은 운영망과 분리하고, 외부 인터넷 및 호스트의 중요 데이터에 접근할 수 없도록 구성한다.

![Windows 7 분석 VM](/assets/images/vba-macro-analysis/001.png)

*Windows 7 가상머신의 분석 도구와 샘플 보관 디렉터리 구성.*

![Windows XP 비교 VM](/assets/images/vba-macro-analysis/002.png)

*레거시 Windows XP 분석 환경. 지원 종료 OS이므로 격리된 실습망에서만 사용.*

![Kali Linux 실습 VM](/assets/images/vba-macro-analysis/003.png)

*도구 실행 및 관찰용 Kali Linux 환경.*

## 3. VBA 매크로 문서의 구조

매크로가 포함된 Office 파일은 일반 문서와 구분되는 확장자를 사용한다.

| 문서 유형 | 확장자 | 특징 |
| --- | --- | --- |
| Word 매크로 사용 문서 | `.docm` | VBA 프로젝트 포함 가능 |
| Excel 매크로 사용 통합 문서 | `.xlsm` | VBA 프로젝트 포함 가능 |
| 일반 Word 문서 | `.docx` | 일반적으로 VBA 매크로를 포함하지 않음 |
| 일반 Excel 통합 문서 | `.xlsx` | 일반적으로 VBA 매크로를 포함하지 않음 |

분석 시에는 확장자만으로 판단하지 않고 실제 파일 컨테이너에 VBA 프로젝트가 포함되어 있는지 확인한다. VBA 프로젝트 내부에서는 표준 모듈, 문서 객체 모듈, 이벤트 프로시저 및 외부 API 선언 등을 살펴본다.

### 3.1 자동 실행 이벤트

Word와 Excel은 문서가 열리거나 통합 문서가 활성화될 때 실행될 수 있는 이벤트를 제공한다. 분석 과정에서는 다음 항목을 확인한다.

- 문서 열기 이벤트의 존재 여부
- 자동 실행 이벤트에서 호출하는 함수
- 이벤트와 연결된 모듈 및 프로시저
- 외부 API 선언과 메모리 관련 함수 참조
- 난독화된 문자열, 인코딩 데이터 및 외부 주소 문자열

자동 실행 이벤트가 존재한다는 사실만으로 악성 실행이 입증되는 것은 아니다. 이벤트 호출 여부, 프로세스 생성, 파일 접근, 네트워크 연결은 각각 별도의 증거로 확인해야 한다.

![Excel 매크로 메뉴](/assets/images/vba-macro-analysis/004.png)

*Excel의 매크로 관련 메뉴 화면. 문서 형식과 매크로 프로젝트 여부를 구분해 기록한다.*

## 4. 매크로 문서 저장 및 보안 경고 관찰

매크로를 포함할 수 있는 문서는 해당 기능을 보존하는 파일 형식으로 저장된다. 저장 형식과 Office 보안 정책은 별도로 확인해야 한다.

![XLSM 저장 형식](/assets/images/vba-macro-analysis/006.png)

*매크로를 보존하는 Excel 통합 문서 형식을 선택한 화면.*

Office는 매크로 실행 정책에 따라 보안 경고를 표시하거나 매크로를 차단할 수 있다. 출처가 불분명한 문서에서 보안 경고가 표시되면 실행을 허용하지 않고 문서 출처와 서명을 확인해야 한다.

![Office 매크로 보안 경고](/assets/images/vba-macro-analysis/007.png)

*Office가 매크로 실행을 제한하거나 경고하는 보안 UI.*

## 5. 무해한 애플리케이션 실행 관찰

실습에서는 문서 실행 전후의 GUI 변화를 기록하기 위해 그림판(`mspaint.exe`) 화면을 확인했다. GUI 화면은 실행 정황을 보여주는 보조 자료이며, 매크로가 프로세스를 생성했다는 사실을 단독으로 입증하지는 않는다.

프로세스 생성의 인과관계를 확인하려면 Process Monitor 또는 Process Explorer에서 다음 정보를 함께 확인해야 한다.

- 프로세스 이름과 PID
- 부모 프로세스(PPID)
- 실행 파일의 전체 경로와 명령행
- 프로세스 생성 시각
- 실행 계정 및 무결성 수준

![mspaint 실행 관찰](/assets/images/vba-macro-analysis/008.png)

*문서 실습에서 무해한 GUI 프로세스 실행 여부를 확인한 화면.*

## 6. macro_pack 산출물 확인

macro_pack은 Office 매크로 관련 문서와 VBA 프로젝트를 다루는 도구다. 본 실습에서는 도구의 처리 과정과 문서 산출물 확인 화면을 기록했다. 도구가 문서를 생성했다는 사실과 문서 내부 코드가 실행되었다는 사실은 서로 다른 결과다.

아래 화면은 문서 생성 처리 과정과 완료 상태를 보여준다. 공개 문서에서는 실행 가능한 VBA 페이로드나 자동 실행·원격 제어 코드를 재현하지 않는다.

![macro_pack 처리 시작](/assets/images/vba-macro-analysis/009.png)

*macro_pack이 Word 문서 산출물을 준비하는 진행 화면.*

![macro_pack 처리 완료](/assets/images/vba-macro-analysis/010.png)

*문서 저장 및 처리 완료 상태를 보여주는 화면.*

![경고 메시지](/assets/images/vba-macro-analysis/011.png)

*실습 중 표시된 경고 대화상자. 문서 실행 결과와 보안 경고를 구분한다.*

![문서 실행 후 GUI 화면](/assets/images/vba-macro-analysis/012.png)

*문서 실행 관찰 과정에서 확인한 GUI 화면.*

별도 입력 파일을 이용한 두 번째 문서 처리 과정도 확인했다.

![두 번째 문서 처리 시작](/assets/images/vba-macro-analysis/013.png)

*별도 입력 파일에 대한 문서 생성 처리 진행 화면.*

![두 번째 문서 처리 완료](/assets/images/vba-macro-analysis/014.png)

*두 번째 문서 산출물의 생성 완료 상태.*

## 7. DOCM 문서 열기와 Office 보안 정책

Word 매크로 사용 문서(`.docm`)를 열 때 Office 보안 경고가 표시되는지 확인했다. 경고가 표시되었다는 사실은 보안 정책이 사용자에게 위험 가능성을 알렸다는 증거다. 사용자가 매크로를 허용했는지, 실제 코드가 실행되었는지는 별도 로그로 검증해야 한다.

![Word 매크로 보안 경고](/assets/images/vba-macro-analysis/015.png)

*Word 문서 열기 과정에서 표시된 매크로 보안 경고.*

![DOCM 저장 대화상자](/assets/images/vba-macro-analysis/016.png)

*매크로 사용 Word 문서 형식으로 저장하는 화면.*

![DOCM 매크로 보안 경고](/assets/images/vba-macro-analysis/017.png)

*생성된 DOCM 문서를 열 때 표시된 Office 보안 경고.*

## 8. 다운로더·백도어 유형 행위의 분석 관점

문서 매크로가 외부 리소스에 접근하거나 후속 프로세스를 실행하는 경우에는 코드 문자열만으로 실행 성공을 판단하지 않는다. 다음과 같은 독립적인 증거를 연결해 행위를 분석한다.

| 분석 대상 | 확인할 증거 | 주의할 점 |
| --- | --- | --- |
| 외부 통신 | DNS, 프록시, 방화벽, 패킷 캡처 | URL 문자열 존재와 실제 통신 성공은 다름 |
| 파일 생성 | 파일 시스템 이벤트, 파일 크기, SHA-256 | 파일명만으로 동일 파일 여부를 판단하지 않음 |
| 프로세스 실행 | PID, PPID, 이미지 경로, 명령행 | 화면에 창이 보이는 것만으로 부모 프로세스를 알 수 없음 |
| 원격 세션 | 연결 양 끝점, 세션 ID, 세션 로그 | 세션 등록과 내부 명령 실행은 다른 단계 |
| 사용자 입력 접근 | 관련 프로세스·이벤트·보안 로그 | 실제 입력값이나 개인정보는 수집·공개하지 않음 |

### 8.1 Meterpreter 세션 화면 해석 시 주의점

Metasploit 콘솔과 Meterpreter 상호작용 프롬프트는 서로 다른 명령 환경이다. 화면에 활성 세션이 표시되더라도 현재 프롬프트가 Metasploit 콘솔이라면 Meterpreter 전용 명령을 바로 실행할 수 없다.

따라서 다음 사항을 구분해 기록한다.

1. 세션 목록에 세션이 등록되어 있는가?
2. 세션 내부 상호작용으로 전환되었는가?
3. 명령이 실제 대상 시스템에서 실행되었는가?
4. 출력 결과가 별도 로그나 화면으로 확인되는가?

세션 목록, 연결 정보, 명령 실행 결과는 각각 독립된 증거로 취급한다. 공개 보고서에서는 내부 IP, 계정명, 호스트명 등 식별 정보를 마스킹한다.

## 9. 탐지 및 대응 관점

조직 환경에서는 Office 프로세스에서 시작되는 비정상적인 프로세스 계보를 우선 관찰한다.

- Word 또는 Excel이 스크립트 인터프리터나 시스템 도구를 자식 프로세스로 생성하는지 확인한다.
- 문서 실행 직후 임시 디렉터리 등에 실행 파일이 생성되는지 모니터링한다.
- Office 프로세스에서 비정상적인 DNS 질의나 외부 연결이 발생하는지 확인한다.
- 매크로 자동 실행 이벤트와 외부 API 선언을 정적 분석 지표로 활용한다.
- EDR, Sysmon, 프록시, DNS, 방화벽 로그를 시간 기준으로 상관분석한다.
- 의심 문서는 원본 해시를 보존하고 격리된 분석 환경에서 조사한다.

### 9.1 MITRE ATT&CK 매핑 시 유의사항

ATT&CK 기법은 실제 관찰된 행위에 근거해 매핑한다. 코드에 관련 문자열이 있다는 이유만으로 기법을 확정하지 않는다.

| 관찰 행위 | 검토할 ATT&CK 영역 | 필요한 증거 |
| --- | --- | --- |
| 악성 문서 전달 | Initial Access | 메일·파일 전달 경로 |
| VBA 자동 실행 | Execution | VBA 이벤트와 프로세스 로그 |
| 외부 리소스 접근 | Command and Control 또는 관련 전송 기법 | DNS·프록시·패킷 로그 |
| 후속 파일 생성 | 관련 파일 전송·실행 기법 | 파일 생성 이벤트와 해시 |
| 원격 명령 실행 정황 | Execution | 프로세스 계보 및 이벤트 로그 |

## 10. 실습 결과와 한계

### 확인한 항목

- Windows 7, Windows XP 및 Kali Linux 실습 VM 구성
- Office 매크로 메뉴와 매크로 사용 문서 저장 화면
- Office 매크로 보안 경고 화면
- 그림판 GUI 실행 관찰 화면
- macro_pack 문서 산출물 처리 과정

### 추가 검증이 필요한 항목

- 문서 프로세스와 후속 프로세스 사이의 실제 부모·자식 관계
- 외부 네트워크 요청의 성공 여부
- 다운로드 파일 생성 및 후속 실행 여부
- 세션 내부 명령 실행 결과와 대상 시스템 로그의 일치 여부

스크린샷은 특정 시점의 화면을 보여주는 자료다. 프로세스·네트워크·파일 이벤트와 시간대를 맞춰 교차 검증해야 분석 결론의 신뢰도를 높일 수 있다.

## 11. 증거 보존 체크리스트

- [ ] 원본 문서 파일명, 크기, SHA-256 기록
- [ ] 분석 VM의 OS 및 Office 버전 기록
- [ ] 문서 열기 시각과 매크로 경고 여부 기록
- [ ] VBA 프로젝트 및 자동 실행 이벤트 존재 여부 기록
- [ ] 프로세스 PID·PPID·경로·명령행 기록
- [ ] DNS·프록시·방화벽 로그 보존
- [ ] 생성 파일의 경로·크기·해시 기록
- [ ] 스크린샷에서 계정명·IP·개인정보 마스킹
- [ ] 실습 종료 후 VM 스냅샷 복원

## 12. 참고 자료

- [Microsoft Learn — Office VBA 개요](https://learn.microsoft.com/office/vba/api/overview/)
- [Microsoft Learn — 인터넷 매크로 차단 정책](https://learn.microsoft.com/deployoffice/security/internet-macros-blocked)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [macro_pack 프로젝트](https://github.com/sevagas/macro_pack)
- [Metasploit 공식 문서](https://docs.metasploit.com/)
- [Notion 원본 실습 기록](https://app.notion.com/p/439aa16a5aa481c78fb9f33028faff08)

---

*공개 범위: 분석 환경, Office UI, 도구 처리 결과 및 방어 관점. 실행 가능한 악성 VBA, 다운로더, 원격 제어, 지속성 및 키 입력 수집 코드는 포함하지 않는다.*
