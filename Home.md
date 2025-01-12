# BobJool: 밥줄 
### 레스토랑 예약 및 웨이팅 서비스
<img src="https://raw.githubusercontent.com/wiki/BobJool/Waiting-Reservation-Service/resources/images/250112-bobjool-logo.png"  width="400" height="400"/>

<br>

## 팀원 소개
| 조해성 | 양지수 | 정광호 | 강희진 | 서연주 |
| --- | --- | --- | --- | --- |
| 리더 | 부 팀장 | 부 팀장 | 팀원 | 팀원 |
| 예약, 결제 | 알림 | 레스토랑, 스케줄 | 고객 | 웨이팅 |
| - 결제, 예약 관리<br> - Kafka 메시지 발행/수신 <br> - 배포, 발표 | - 비동기 통합 알림 관리 <br> - 히스토리, 템플릿 관리 <br> - 외부 API 연동 | - 레스토랑/ 스케줄 관리 <br> - 설정 서버 관리 <br>- 인프라 설계도 작성 | - JWT, Security <br>- 회원 관리, 인증인가 <br>- Gateway 패턴 | - 웨이팅 관리 <br>- Kafka 메시지 발행 <br>- 시스템 구조도 작성 |

---

## 기술 스택
### 주요 기술
- **Spring Boot**
  - JPA
  - Validation
  - Actuator
  - Security + JWT
  - Redis
- **Spring Cloud**
  - Eureka Server
  - Eureka Client
  - API Gateway
  - Config Server
  - OpenFeign
- **PostgreSQL**
- **Redis**: 데이터 캐싱 및 분산 락
- **QueryDSL**: 동적 쿼리 생성
- **Apache Kafka**: 메시지 브로커

### DevOps
- **Docker Compose**: 서비스 컨테이너화 및 환경 구성
- **Zipkin**: 분산 추적 시스템
- **Prometheus**: 메트릭 수집 및 모니터링
- **Grafana**: 대시보드 및 데이터 시각화
- **Slack**: 알림 연동

### 기타
- **Gson**: JSON 파싱 및 직렬화
- **Jackson**: JSON 처리 및 Java 8 LocalDateTime 지원

---

## Spring Java 심화 부트캠프
[[/resources/images/250112-sparta-background.png]]

### 실무 기반 대용량 트래픽 처리 프로젝트

| 일정 | 기간 |
| --- | --- |
| S.A 작성 및 피드백  | 24.12.26. ~ 25.12.31. |
| MVP 개발  | 24.12.31. ~ 25.01.12. |
| 중간 발표회  | 25.01.13. |
| 트러블 슈팅 및 웨비나  | 25.01.14. ~ 25.01.21 |
| 프로젝트 완성 및 최종 발표회 | 25.01.22. ~ 25.01.27. |
