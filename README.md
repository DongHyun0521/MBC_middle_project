# 🏥 서울에스병원 종합 시스템

> KDT 선도기업형 훈련과정 **[에스트래픽] 스마트 모빌리티 DX Academy** 중간 프로젝트 (2026.01 ~ 2026.02, 4인 팀) · **임동현 (팀장)**

OCR 기반 차량 번호판 자동 판독으로 입·출차를 처리하고, 진료 예약과 민원(VOC)을 권한별로 관리하는 스마트 병원 웹 시스템입니다. (Spring Boot + Vue)

- 번호판 OCR 전처리 8가지 조합을 비교해, 완벽 + 부분 일치가 가장 높은 조합(**90.3%**, 완벽 일치 69.8%)을 골랐습니다.
- 이 프로젝트의 확장 계획은 [최종 프로젝트](https://github.com/DongHyun0521/MBC_final_project_back_end)에서 YOLO 번호판 인식, 주차 수요 예측, EV 충전 연동으로 이어졌습니다.

---

## 목차
1. [폴더 설명](#1-폴더-설명)
2. [팀원 역할](#2-팀원-역할)
3. [프로젝트 개요](#3-프로젝트-개요)
4. [프로젝트 주요 기능](#4-프로젝트-주요-기능)
5. [개발 스택](#5-개발-스택)
6. [ERD](#6-erd)
7. [사용자 권한별 핵심 기능](#7-사용자-권한별-핵심-기능)
8. [OCR 프로세스](#8-ocr-프로세스)
9. [실행 방법](#9-실행-방법)
10. [서비스 확장 계획](#10-서비스-확장-계획)

---

### 1. 폴더 설명
- 프론트엔드: 260126-project
- 백엔드: middleProject
- 자료: etc

---

### 2. 팀원 역할
- 임동현 (팀장)
1. DB 및 ERD 설계
2. 시스템 통합 백 엔드 구축
3. OCR 연동 번호판 판독 로직 개발
4. 발표 대본 작성 및 발표

- 임소리
1. 사용자 접점 서비스(Web/Kiosk) 통합 프론트 엔드 개발 및 UI 설계
2. 발표 자료 작성

- 오종석
1. 주차장 시스템 백 엔드 구축
2. 진료 연동 정산 로직 구축

- 하재영
1. 실시간 주차 현황판 UI 설계
2. 차량 위치·이용 요금 정보 UI 설계

---

### 3. 프로젝트 개요
1. 서비스  
OCR 기반 입·출차 시스템 운영 및 예약·민원 통합 관리를 지원하는 스마트 병원 솔루션
2. 기획 배경  
웹 통합 병원 시스템 고도화 및 차량 번호판 인식 프로세스 선행 연구를 통한 병원 솔루션 구현
3. 기획 목적  
환자 중심 서비스 접근성·편의성 강화 및 고도화된 보안 기반 행정 최적화

➔ 번호판 인식 기반 주차 최적화 및 체계적인 보안 권한이 조화된 통합 스마트 병원 시스템

---

### 4. 프로젝트 주요 기능
1. OCR 엔진 기반 차량 번호 자동 판독  
2. 동선 최적화형 주차 구역 자동 매핑  
3. 진료 데이터 연동 기반 통합 예약 시스템  
4. 권한별 접근 제어 기반 VOC 통합 관리

---

### 5. 개발 스택
| Frontend             | Backend                    | Database    | OCR                        | OCR Test                   | ERD       |
|----------------------|----------------------------|-------------|----------------------------|----------------------------|-----------|
| *Visual Studio Code* | *Spring Tools for Eclipse* | *pgAdmin 4* | *Spring Tools for Eclipse* | *Spring Tools for Eclipse* | *draw.io* |
| Vue.js               | Java                       | PostgreSQL  | Tesseract OCR              | JUnit 5                    |           |
| JavaScript           | Spring Boot                | HikariCP    | Tess4J                     | Mockito                    |           |
| HTML5                | Spring                     | MyBatis     | Java 2D API                |                            |           |
| CSS3                 | Lombok                     | RegEx       |                            |                            |           |
| Vite                 | Maven                      |             |                            |                            |           |
| Axios                | Tomcat                     |             |                            |                            |           |
| Node.js              |                            |             |                            |                            |           |

---

### 6. ERD
**ERD - 전체**  
![MBC_middle_ERD_v6_1](./etc/ERD/MBC_middle_ERD_v6_1.png)  

**ERD - 회원 및 차량**  
![MBC_middle_ERD_v6_2](./etc/ERD/MBC_middle_ERD_v6_2.png)  

**ERD - 회원 및 의료진**  
![MBC_middle_ERD_v6_3](./etc/ERD/MBC_middle_ERD_v6_3.png)  

**ERD - 회원 및 행정직**  
![MBC_middle_ERD_v6_4](./etc/ERD/MBC_middle_ERD_v6_4.png)  

---

### 7. 사용자 권한별 핵심 기능
|                 | 일반회원 | 의료진 | 행정-원무 | 행정-홍보 |
|-----------------|---|---|---|---|
| *차량 CRUD*       | O | O | O | O |
| *진료예약 CRUD*     | O | O | O | O |
| *진료예약 강제삭제*     | X | O | X | X |
| *VOC 작성*        | O | X | X | X |
| *VOC 답변/강제삭제*   | X | X | O | X |
| *공지사항/FAQ CRUD* | X | X | O | X |
| *건강이야기 CRUD*    | X | X | X | O |

---

### 8. OCR 프로세스
| 전처리 기법 (Preprocessing) | 완벽+부분 | 완벽 | 부분 |
| :--- | :---: | :---: | :---: |
| 확대x2, 바이큐빅 보간, 흑백화, 패딩 | 86.9% | 68.9% | 18.0% |
| 확대x3, 바이큐빅 보간, 명암 조절, 이진화, 패딩 | 83.8% | 59.3% | 24.5% |
| 확대x2, 바이큐빅 보간, 가우시안 블러, 패딩 | 87.5% | 66.4% | 21.1% |
| **확대x2, 딜레이션, 가우시안 블러, 패딩** | **90.3%** | **69.8%** | **20.5%** |
| 확대x2, 딜레이션, 에로전, 패딩 | 87.1% | 66.1% | 21.0% |
| 확대x3, 딜레이션, 패딩 | 88.9% | 65.9% | 23.0% |
| 확대x2, 딜레이션, 명암 조절, 패딩 | 89.9% | 69.5% | 20.4% |
| 확대x2, 색상 반전, 패딩 | 78.0% | 67.1% | 10.9% |

- 정확도는 [`OcrAccuracyTest`](middleProject/src/test/java/com/mbc/mid/OcrAccuracyTest.java)로 측정했습니다. 파일 이름(차량번호)을 정답으로 삼아, OCR 결과가 번호 전체와 같으면 완벽 일치, 뒤 4자리만 맞으면 부분 일치로 셉니다.
- 테스트에 쓴 번호판 이미지는 AI Hub 데이터라 재배포할 수 없어서 저장소에서 뺐습니다. AI Hub에서 번호판 이미지를 받아 `차량번호.jpg` 이름으로 `middleProject/license_plates_AIhub/`에 넣으면 같은 테스트를 돌릴 수 있습니다.

---

### 9. 실행 방법
**준비**: JDK 17 이상, PostgreSQL, Node.js, Spring Tools for Eclipse(STS), Visual Studio Code

1. **DB 만들기**: PostgreSQL에 `mydb` 데이터베이스를 만들고 `middleProject/src/main/java/sqls/middleProject.sql`을 실행해 테이블과 기본 데이터(부서, 주차 위치 등)를 넣습니다.
2. **접속 정보**: `middleProject/src/main/resources/application.properties`의 DB 계정·비밀번호를 자기 환경에 맞게 바꿉니다.
3. **백엔드**: STS에서 `middleProject`를 Maven 프로젝트로 가져와 `com.mbc.mid.MiddleProjectApplication`을 실행합니다. (Lombok이 필요합니다. 아래 설치 방법 참고)
4. **프론트엔드**: 터미널에서 실행합니다.
   ```
   cd 260126-project
   npm install
   npm run dev
   ```

<details>
<summary><b>STS에 Lombok 설치하기</b></summary>

1. Maven이 받아 둔 `C:\Users\<사용자>\.m2\repository\org\projectlombok\lombok\<버전>\lombok-<버전>.jar`를 실행합니다.
2. **Specify location...** 에서 STS 실행 파일(`SpringToolsForEclipse.exe`)을 고르고 **Install / Update**를 누릅니다.
3. STS를 다시 켜고 **Project → Clean**을 합니다.

</details>

---

### 10. 서비스 확장 계획
- AI 기반 차량 인식 고도화
1. Python YOLO 기반의 딥러닝 객체 탐지 모델 도입
2. 기상 악화 및 야간 환경에서의 OCR 인식 정밀도 개선
3. 차량 객체 추적(Object Tracking)을 통한 주차 유도 자동화

- E-Mobility 연동형 스마트 파킹
1. 전기차(EV) 충전 구역 자동 배정 및 점유 현황 관제
2. 충전 시간과 주차 요금을 결합한 통합 정산 시스템 확장
3. IoT 센서 연동을 통한 실시간 주차 시각화 대시보드 구축
