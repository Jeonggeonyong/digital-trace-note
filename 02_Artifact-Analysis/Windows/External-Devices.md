# 제목: 외부 장치 분석
## 1. 분석 목적 및 시나리오
-  **분석 목적**: 수사 대상 시스템에 연결된 외부 장치의 제품명, 시리얼 번호, 최초 접근 시간, 마지막 접근 시간을 파악한다.
- **수사 시나리오**: 
## 2. 원본 증거 파일 위치
### 주요 아티팩트 경로
- `HKEY_LOCAL_MACHINE/SYSTEM/ControlSet001/Enum/USBSTOR`
- **데이터 포맷**: Windows Registry Binary (하이브 파일)
- **기초 이론 연결**: `01_CS-Internals/OS/Registry-Structure.md`
### 아티팩트 추출 데이터
- USB 제조사(벤더사)
- 제품명
- 시리얼번호
- 할당한 디스크 드라이브명
- USB 최초 접근시간, 마지막 접근시간
## 3. 분석 가이드
### Autopsy
- Data Artifacts(좌측 트리)
- USB Device Attached
    - Device Make: 제조사
    - Device ID: 시리얼번호
#### HKEY_LOCAL_MACHIN/SYSTEM/ControlSet001/Enum/USBSTOR
- USBSTOR\Disk&Ven_ <VendorName>&Prod_<ProductName>&Rev_
#### HKEY_LOCAL_MACHIN/SYSTEM/SYSTEM/MountedDeivces
- 디스크 드라이브명
#### 최초 접근시간
- 특정 파일 분석(파일 우클릭 -> Open in External Viewer)
- 메모장에서 단어 찾기: USBSTOR
    - 
- Section start: 특정 작업이나 이벤트의 시작
- 일반적으로 레지스트리 최종 수정시간 정보가 저장된다.
    - HKEY_LOCAL_MACHIN/SYSTEM/ControlSet001/Enum/USB
    - HKEY_LOCAL_MACHIN/SYSTEM/ControlSet001/Enum/USBSTOR
## 4. 체크리스트
1. [ ] **내용**: ~하는가?

## 5. 주의사항 및 예외 처리



