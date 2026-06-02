# MBR GPT
## MBR (Master Boot Record)
### 개요
MBR은 디스크 첫 번째(LBA 0번) 섹터에 존재하는 데이터 영역으로, 부트 코드와 파티션 테이블이 존재한다. 컴퓨터 전원을 켜 운영체제가 부팅될 때, BIOS에 의해 POST(Power On Self-Test) 과정 이후 MBR 영역에 존재하는 부트 코더가 실행된다. 
- 최대 2.2TB 디스크 크기 지원
- 최대 4개 파티션 지원
### 구조
이미지 추가  
- Boot Code
- 파티션 테이블
- 시그니처 (0xAA55)
#### 파티션 테이블 구조
- 1byte 사용 가능
- 3
## GPT
