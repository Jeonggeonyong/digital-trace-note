# 제목: 
## 1. 분석 목적 및 시나리오
-  **분석 목적**: 수사 대상 시스템의 OS 정보, 설치 시점, 컴퓨터 이름, 표준 시간대(Timezone)를 파악하여 전체 수사 타임라인의 기준점(Baseline)을 설정합니다.
- **수사 시나리오**: 증거 기기 확보 후 가장 먼저 수행해야 할 단계로, 시스템 시간이 실제 표준시와 얼마나 차이가 나는지 확인하여 추후 분석할 아티팩트들의 시간 정보를 보정해야 할 때 사용합니다.

## 2. 아티팩트 명세 (Specification)
### 주요 하이브 파일 경로
- `%SystemRoot%\System32\config\SYSTEM`
- `%SystemRoot%\System32\config\SOFTWARE`
- **데이터 포맷**: Windows Registry Binary (하이브 파일)
- **기초 이론 연결**: `01_CS-Internals/OS/Registry-Structure.md`

## 3. 핵심 메타데이터 파싱 (Key Parsing Points)
### A. OS 및 설치 정보 (`SOFTWARE` 하이브)
- **경로**: `Microsoft\Windows NT\CurrentVersion`
- **주요 키**:
- `ProductName`: 운영체제 버전 (예: Windows 10 Pro)
- `InstallDate`: OS 설치 시각 (Unix Epoch Time - Little Endian)
- `RegisteredOwner`: 등록된 사용자 이름
### B. 시스템 이름 및 시간대 설정 (`SYSTEM` 하이브)
- **컴퓨터 이름**: `CurrentControlSet\Control\ComputerName\ComputerName` -> `ComputerName`
- **시간대 정보**: `CurrentControlSet\Control\TimeZoneInformation`
- `TimeZoneKeyName`: 설정된 시간대 이름 (예: Korea Standard Time)
 `ActiveTimeBias`: UTC와의 시차 (분 단위, 한국은 -540)

## 4. 수사 체크리스트 (Investigation Checklist)
1. [ ] **시간 보정**: `ActiveTimeBias`를 확인하여 분석 도구에 적용할 타임존 설정이 올바른가?
2. [ ] **설치 시점**: `InstallDate`가 범죄 발생 시점보다 이전인가? (재설치 여부 확인)
3. [ ] **일치성 검증**: 컴퓨터 이름이 피의자가 평소 사용하던 별칭이나 ID와 관련이 있는가?

## 5. 주의사항 및 대응 (Caveats)
- **시간 정보의 불일치**: 레지스트리 파일 자체의 수정 시간(MAC Time)은 해당 하이브 파일 내의 어떤 키라도 수정되면 갱신됩니다. 따라서 파일 시간보다는 **키 내부의 데이터 값**을 더 신뢰해야 합니다.
- **CurrentControlSet 유의**: `SYSTEM` 하이브 분석 시 `ControlSet001` 등이 존재할 수 있습니다. 현재 활성화된 설정은 `Select` 키의 `Current` 값을 통해 확인해야 합니다.


