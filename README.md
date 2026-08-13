
### 2026.08.05
* 디지털 포렌식
* https://code.google.com/archive/p/triage-ir/downloads
* Evidence 항목의 경우 별도 뷰어 필요/
0DGA 도메인 동적 할당


sysinternals suite

드라이브 부팅 순서를 통해 먼저 백신 프로그램 방해
-> 백신 프로그램 드라이버 형태로 구성


# Windows 부팅 과정

| 순서 | 구성 요소 | 역할 |
|---|---|---|
| 1 | BIOS/UEFI | 하드웨어 초기화 및 부팅 장치 검색 |
| 2 | Windows Boot Manager | Windows 부팅 시작 |
| 3 | BCD | 부팅 설정 정보 로딩 |
| 4 | winload.exe | 커널 및 드라이버 로딩 |
| 5 | ntoskrnl.exe | Windows 커널 실행 |
| 6 | smss.exe | 세션 관리자 실행 |
| 7 | services.exe | Windows 서비스 시작 |
| 8 | winlogon.exe | 로그인 처리 |
| 9 | explorer.exe | 바탕화면 실행 |

# Linux 부팅 과정

| 순서 | 구성 요소 | 역할 |
|---|---|---|
| 1 | BIOS/UEFI | 하드웨어 초기화 및 부팅 장치 검색 |
| 2 | GRUB | 부팅 메뉴 및 커널 선택 |
| 3 | Linux Kernel | 커널 로딩 및 하드웨어 제어 |
| 4 | initramfs | 초기 드라이버 및 파일 시스템 준비 |
| 5 | systemd | 시스템 초기화 (PID 1) |
| 6 | Service | 네트워크, SSH 등 서비스 시작 |
| 7 | Display Manager | 로그인 화면 실행 |
| 8 | Desktop/Shell | 사용자 환경 실행 |





https://launcher.nirsoft.net/downloads/index.html
-> 웹 분석 도구

이벤트 뷰어 대신 -> 이벤트 로그 익스플로러


컴퓨터\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet
https://forliq.tistory.com/entry/%EB%94%94%EC%A7%80%ED%84%B8-%ED%8F%AC%EB%A0%8C%EC%8B%9D-Registry-%EC%93%B0%EA%B8%B0-%EB%B0%A9%EC%A7%80-%EC%84%A4%EC%A0%95

윈도우 프로의 경우 로컬 그룹 정책 편집기 활요 가능

ftx 경우 기본 복구 지원
r-studio recovery 복구 지원 소프트웨

윈도우 mmc 활용
https://www.microsoft.com/ko-kr/download/details.aspx?id=26999



RandomAccessFile disk =
        new RandomAccessFile("\\\\.\\PhysicalDrive0", "r");


미미카츠 윈도우 로그인 탈취 도구


Created By AccessData® FTK® Imager 3.4.2.6 

Case Information: 
Acquired using: ADI3.4.2.6
Case Number:  
Evidence Number:  
Unique Description: 
Examiner:  
Notes:  

--------------------------------------------------------------

Information for C:\Users\Admin\Documents\usb:

Physical Evidentiary Item (Source) Information:
[Device Info]
 Source Type: Physical
[Drive Geometry]
 Cylinders: 3,892
 Tracks per Cylinder: 255
 Sectors per Track: 63
 Bytes per Sector: 512
 Sector Count: 62,530,624
[Physical Drive Information]
 Drive Model: SanDisk Cruzer Blade USB Device
 Drive Serial Number: 4C530599910205111325
 Drive Interface Type: USB
 Removable drive: True
 Source data size: 30532 MB
 Sector count:    62530624
[Computed Hashes]
 MD5 checksum:    8ffa854fc283930cf0db4af1aee02482
 SHA1 checksum:   d56a6614e7198d33d27a0e18a8f25695d4944c9c

Image Information:
 Acquisition started:   Thu Aug 06 12:45:58 2026
 Acquisition finished:  Thu Aug 06 13:09:21 2026
 Segment list:
  C:\Users\Admin\Documents\usb.001

Image Verification Results:
 Verification started:  Thu Aug 06 13:09:22 2026
 Verification finished: Thu Aug 06 13:10:43 2026
 MD5 checksum:    8ffa854fc283930cf0db4af1aee02482 : verified
 SHA1 checksum:   d56a6614e7198d33d27a0e18a8f25695d4944c9c : verified

dod 데이터 완전 삭제 기준


https://dfrc.korea.ac.kr/infra_dfrc_tools/?bmode=view&idx=14616120
rega -> 레지스터리 분석 도구

AI Forensic Agent

MCP Server

1. disk-mcp
   - RAW 이미지 읽기
   - sector 분석
   - hash

2. ntfs-mcp
   - Boot Sector
   - MFT
   - 삭제 파일

3. carving-mcp
   - JPG/PDF/ZIP 복구

4. report-mcp
   - 사건 보고서 생성



   sysmon
   - 구성 파일 설치
   - miter altomic red team (https://github.com/redcanaryco/atomic-red-team/tree/master/atomics)
5가지
   PPT -> 목적, 수행 내용 증적, 프로젝트 기대효과, 향후 발전 계획


환경 설정
윈도우10 윈도우 바이러스 및 실시간 보호 종료
파워셀 스크립트 실행 설정

https://learn.microsoft.com/ko-kr/windows/security/operating-system-security/sysmon/how-to-enable-sysmon
Olaf Hartong Sysmon Modular
SwiftOnSecurity Sysmon Config



### 요구사항
* 윈도우10 환경
* sysmon 로그 구성
* atomic red team 도구를 활용해 mitre attack 대응 시나리오
* PPT 산출물
    * 목적
    * 수행 내용 증적
    * 프로젝트 기대효과
    * 향후 발전 게획
    * 완화책


kape github
trigger-ir google
ELK


악성코드 분석
RAT 악성코드 분석

802.1x 접근제어 가능


메모리 분석 도구
Volatility Framework 2.6

메모리 덤프 도구 사용
winpmem_mini_x64_rc2.exe

MFT -> csv
MFTECmd 공식 GitHub Releases
ntfs log traker

timelien explore

# 윈동우 상세 모니터링
SysinternalsSuite


어떤 작업을 하다가 감염되었는지
악성 파일 (최초 감염 파일) - 백신 종료
