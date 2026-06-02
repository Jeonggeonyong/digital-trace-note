# 제목: 윈도우 시스템 정보 분석
## 1. 분석 목적 및 수사 시나리오
-  **분석 목적**: 수사 대상 시스템의 OS 정보, 설치 시점, 컴퓨터 이름, 표준 시간대(Timezone)를 파악하여 전체 수사 타임라인의 기준점(Baseline)을 설정한다.
- **수사 시나리오**: 증거 기기 확보 후 가장 먼저 수행해야 할 단계로, 시스템 시간이 실제 표준시와 얼마나 차이가 나는지 확인하여 추후 분석할 아티팩트들의 시간 정보를 보정해야 할 때 사용한다.

## 2. 원본 증거 파일 위치
### 주요 하이브 파일 경로
- **SYSTEM 하이브**: `%SystemRoot%\System32\config\SYSTEM`
- **SOFTWARE 하이브**: `%SystemRoot%\System32\config\SOFTWARE`
- **데이터 포맷**: Windows Registry Binary (하이브 파일)
- **기초 이론 연결**: `01_CS-Internals/OS/Registry-Structure.md`

## 3. 분석 가이드
### A. OS 및 설치 정보 (`SOFTWARE` 하이브)
> **경로**: Microsoft\Windows NT\CurrentVersion  

#### Autopsy 활용법
- 왼쪽 데이터 소스 트리에서 Data Artifacts -> Operating System Information을 클릭하면 Autopsy가 자동으로 파싱한 OS 이름, 컴파일 시간, 설치 경로 등을 한눈에 확인할 수 있다.
- 수동 검증이 필요할 경우, C:\Windows\System32\config\SOFTWARE 파일을 찾아 하단의 Application 탭(또는 Registry View)을 통해 위 수집 경로로 직접 이동한다.
#### REGA 활용법
- SOFTWARE 하이브 파일을 REGA에 로드한다.
- 윈도우 설치 정보 확인
    - 윈도우 설치 정보(우측 도구상자) 클릭
    - Product Name: 운영체제 버전 (예: Windows 10 Pro)
    - Owner: 주요 사용자
    - Organization: 조직
    - Product ID: 제품 아이디
    - Product Version: 제품 버전
    - Install Date: OS가 실제 설치된 시간 (REGA가 Unix Timestamp를 자동으로 사람이 읽을 수 있는 시간으로 변환)
    - System Root: 
### B. 시스템 이름 및 시간대 설정 (`SYSTEM` 하이브)
> **경로**: SYSTEM\CurrentControlSet\Control  

#### Autopsy 활용법
- Autopsy는 대시보드나 Operating System Information에서 기본적인 컴퓨터 이름을 자동으로 보여준다.
- 시간대(Timezone) 확인을 위해 SYSTEM 하이브 파일을 선택하고, 내부 뷰어에서 Control\TimeZoneInformation 경로를 추적한다.
#### REGA 활용법
- SYSTEM 하이브 파일을 REGA에 로드한다.
- 컴퓨터 이름 확인 (Control\ComputerName\ComputerName):
    - 키워드 검색(우측 도구상자) 클릭
    - 찾을 대상: KEY
    - 찾을 내용: computername
    - 검색
- 시간대 설정 확인 (Control\TimeZoneInformation):
    - TimeZoneKeyName: 설정된 타임존 이름 확인 (예: Korea Standard Time).
    - ActiveTimeBias: 현재 시스템이 적용 중인 UTC 시차를 분(Minute) 단위로 확인 (한국 표준시 KST의 경우 -540 분으로 표시됨, $ -540 / 60 = -9 $이므로 UTC에서 9시간을 더해야 함을 의미).  

## 4. 체크리스트
1. [ ] 시간대 보정 완료 여부: ActiveTimeBias 값을 확인하고, Autopsy나 다른 포렌식 분석 도구의 시간대 설정(Global Timezone)을 해당 시스템에 맞게(예: Asia/Seoul) 일치시켰는가?
2. [ ] OS 설치 시점 검증: InstallDate를 확인하여 범죄 발생 시점 이전에 OS가 재설치되었거나 초기화된 정황이 있는지 파악했는가?
3. [ ] 사용자 및 기기 식별: RegisteredOwner와 ComputerName이 피의자의 인적 사항이나 닉네임, 회사 자산 번호 등과 일치하는지 대조했는가?
4. [ ] 제어셋(ControlSet) 일치 여부: SYSTEM 하이브 분석 시 Select\Current 키가 가리키는 올바른 ControlSet(보통 ControlSet001) 내부의 데이터를 분석했는가? 

## 5. 주의사항 및 예외 처리
### 시간 정보의 불일치
레지스트리 파일 자체의 수정 시간(MAC Time)은 해당 하이브 파일 내의 어떤 키라도 수정되면 갱신된다. 따라서 파일 시간보다는 키 내부의 데이터 값을 더 신뢰해야 한다.
### CurrentControlSet 유의
SYSTEM 하이브 분석 시 ControlSet001 등이 존재할 수 있다. 현재 활성화된 설정은 Select 키의 Current 값을 통해 확인해야 한다.
### Autopsy와 REGA의 시간 표현 차이
Autopsy는 도구 자체 설정에 따라 모든 시간을 UTC 또는 KST로 일괄 변환하여 보여주지만, REGA는 하이브 내부의 원시 타임스탬프를 기반으로 변환하므로 두 도구에서 보이는 시간이 일치하는지 타임존 기준을 반드시 교차 확인해야 한다.
