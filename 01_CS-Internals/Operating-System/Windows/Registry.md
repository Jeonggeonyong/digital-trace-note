# Registry
## 레지스트리
### 레지스트리란
`레지스트리(Registry)란, Windows 운영체제에서 사용자, 시스템, 프로그램 실행과 관련된 수많은 핵심 설정들을 저장하는 계층형 데이터베이스`다. 레지스트리에는 시스템 시간이나 버전과 같은 시스템 정보부터, 사용자 계정, 환경 변수 등 많은 정보가 들어있다.  
> **계층형 데이터베이스란?**  
데이터가 트리 형태의 구조로 조직되어 부모-자식 관계를 가지는 데이터베이스를 말한다.  
### 레지스트리 구조 
레지스트리에는 `5개의 Root Key`가 존재한다. 루트 키는 윈도우 레지스트리 중 가장 상위 레벨에 있는 레지스트리 키를 의미한다.  
![](/ "Registry Root Key")

| Root Key | 약어 | 설명 |
| --- | --- | --- |
| HKEY_CLASSES_ROOT | HKCR | 파일 확장자 연결 정보, COM 객체 등록 정보 |
| HKEY_CURRENT_USER | HKCU | 현재 시스템에 로그인된 사용자의 프로필 정보 |
| HKEY_LOCAL_MACHINE | HKLM | 시스템의 하드웨어/소프트웨어 설정 및 기타 환경 정보 |
| HKEY_USERS | HKU | 시스템의 모든 사용자 및 그룹에 관한 프로필 정보 |
| HKEY_CURRENT_CONFIG | HKCC | 시스템이 시작될 때 사용되는 하드웨어 프로필 정보 |


### 주요 하이브 파일 경로
- `%SystemRoot%\System32\config\SYSTEM`
- `%SystemRoot%\System32\config\SOFTWARE`
- **데이터 포맷**: Windows Registry Binary (하이브 파일)
- **기초 이론 연결**: `01_CS-Internals/OS/Registry-Structure.md`

## 3. 핵심 메타데이터 파싱 (Key Parsing Points)
### A. OS 및 설치 정보 (`SOFTWARE` 하이브)
#### 경로: `Microsoft\Windows NT\CurrentVersion`  
| 수집 정보 | 주요 키 |
| --- | --- |
| 운영체제 버전 (예: Windows 10 Pro) | `ProductName` |
| 빌드 번호 | `CurrentBuild` |
| OS 설치 시각 (Unix Epoch Time - Little Endian) | `InstallDate` |
| 등록된 사용자 이름 | `RegisteredOwner` |
| 시스템 루트 | `SystemRoot` |
### B. 시스템 이름 및 시간대 설정 (`SYSTEM` 하이브)
#### 경로: `SYSTEM\CurrentControlSet\Control`
| 수집 정보 | 주요 키 |
| --- | --- |
| 컴퓨터 이름 | `ComputerName\ComputerName` -> `ComputerName` |
| 표준 시간대 | `TimeZoneInformation` |
| 마지막 종료 시간 | `Windows\ShutdownTime` |
| 설정된 시간대 이름 | `TimeZoneKeyName` |
| UTC와의 시차 (분 단위, 한국은 -540) | `ActiveTimeBias` |