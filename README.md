<!--타이틀 부분-->
<!-- ![header](https://capsule-render.vercel.app/api?type=wave&color=auto&height=300&section=header&text=Dasol's%GitHub&fontSize=90) -->

# 정다솔 · Data Platform Engineer

> 시스템 사이에서 데이터를 옮기는 일을 3년 했고, 이제는 그 데이터가 모이고 쌓이는 곳을 만들려고 합니다.

EAI 연계 개발·운영 3년 2개월 동안 SAP·DB·REST API를 잇는 인터페이스를 만들고, 장애가 나면 로그와 JVM을 뒤져 원인을 찾았습니다.
이후 Kafka·Lakehouse 같은 데이터 플랫폼과, AI 서비스를 실제로 돌리는 인프라·데이터 파이프라인까지 영역을 넓혀 왔습니다.

<br>

## 해온 일
 
### 🔗 시스템 연계 · 미들웨어 운영 — 실무 (퓨처젠씨플래닛, 3년 2개월)
- TIBCO BW 기반 SAP·DB·REST API 인터페이스 개발·운영 (F&F, 제주항공, G마켓)
- 유통사 차세대 시스템 연계 구축에서 인터페이스 개발·테스트
- 이중화 EAI 서버 사전 재부팅 절차 수행 (트래픽 차단 → 중지 → 기동 → 헬스체크)
- API Gateway 구축: Red Hat 3scale(OpenShift Operator)
 
<br>
 
### 🌊 데이터 파이프라인 · 스트리밍
- **실무** Kafka·Schema Registry PoC (Avro 호환성 정책 검증), Confluent Kafka 3노드 KRaft 구축·롤링 업그레이드 (7.9.0 → 8.0.0)
- **개인 실습** Kafka 3브로커 복제·장애 테스트 (리더·ISR 변화, acks·min.insync.replicas 쓰기 조건)
- **개인 실습** Trino·Iceberg·JDBC Catalog로 Lakehouse 구성, 스냅샷·Time Travel·Rollback 검증
- **팀 프로젝트** 리뷰 15만여 건 수집·정제, 체크포인트 기반 임베딩 → 벡터DB 적재 파이프라인 (Nolit)
 
<br>
 
### 🤖 AI 서비스 인프라 · 데이터 품질
- **팀 프로젝트** Workit AWS 인프라 설계·구축·운영 — Private EC2·ALB·RDS·Redis·S3, SSM, GitHub Actions OIDC 배포
- **팀 프로젝트** 학습 데이터 골든셋 구축, Cohen's kappa로 LLM 라벨 신뢰도 측정 후 검수 모델 선정
- **팀 프로젝트** RAG 기반 서비스 DB·벡터 검색 구성 (Qdrant, FAISS, Pinecone)
 
<br>
 
## 기술
 
**연계 · 미들웨어**
<br>
![TIBCO](https://img.shields.io/badge/TIBCO_BW-0077C8?style=flat-square&logo=tibco&logoColor=white)
![Kong](https://img.shields.io/badge/Kong-003459?style=flat-square&logo=kong&logoColor=white)
![3scale](https://img.shields.io/badge/Red_Hat_3scale-EE0000?style=flat-square&logo=redhat&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
 
**데이터 플랫폼**
<br>
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Confluent](https://img.shields.io/badge/Confluent_Platform-0A1E3F?style=flat-square)
![Apache Iceberg](https://img.shields.io/badge/Apache_Iceberg-4E8EE9?style=flat-square)
![Trino](https://img.shields.io/badge/Trino-DD00A1?style=flat-square&logo=trino&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
 
**클라우드 · 인프라**
<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
 
**AI · 데이터**
<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

<br>

## 프로젝트

- **[Workit](https://github.com/soll07/Workit)** 🏆 — 교육청 SI 계약 검토 플랫폼 · AWS 인프라, DB·시스템 설계, 데이터 수집·전처리
- **[Nolit](https://github.com/soll07/Nolit.git)** — 오프라인 게임 추천 서비스 · DB 구축, 데이터 전처리·임베딩
- **[DermaLense](https://github.com/soll07/DermaLense.git)** — AI 스킨케어 성분 분석 · OCR 성분 스캐너, Streamlit UI
- **[motor-chata](https://github.com/soll07/motor-chata)** — 자동차 리콜 정보 제공 사이트 · (담당 업무)

<br>

## 연락

📧 tksemf075@gmail.com · 📝 [기술 포트폴리오](노션 링크)
