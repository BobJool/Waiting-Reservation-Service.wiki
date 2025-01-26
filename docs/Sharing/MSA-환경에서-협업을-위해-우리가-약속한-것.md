# MSA 환경에서 협업을 위해 우리가 약속한 것

# **API 명세와 테스트 환경 통일**

URL 규칙과 요청/응답 형식을 명확히 정의하여 상세한 API 명세서를 작성했습니다. API 테스트 도구로 `.http` 파일을 기본적으로 사용하도록 정했고, 이를 레포지토리에 함께 커밋하여 팀원들이 동일한 환경에서 API를 테스트할 수 있도록 했습니다.

[API 명세서]

[[/resources/images/20250126-MSA-Collaboration-Commitment-1.png]]

API 명세서

[API 요청/응답 상세설명]

[[/resources/images/20250126-MSA-Collaboration-Commitment-2.png]]

API 요청/응답 상세설명

[.http 파일]

[[/resources/images/20250126-MSA-Collaboration-Commitment-3.png]]

.http 파일

---

# **서비스 간 통신 및 문서화**

서비스 간 통신 과정에서 혼동이 발생할 수 있는 부분을 사전에 파악하여, 전달 프로세스와 데이터 정의를 명확히 했습니다. 이를 문서화하여 혼란을 방지하고 팀 내 일관성을 유지했습니다.

[팀 노션 내 페이지]

[[/resources/images/20250126-MSA-Collaboration-Commitment-4.png]]

팀 노션 내 페이지

[템플릿 명세서 상세 페이지]

[[/resources/images/20250126-MSA-Collaboration-Commitment-5.png]]

템플릿 명세서 상세 페이지

[Kafka 토픽 명세서]

[[/resources/images/20250126-MSA-Collaboration-Commitment-6.png]]

Kafka 토픽 명세서

---

# **공통 의존성과 코드 관리**

공통으로 사용하는 의존성과 라이브러리를 모노레포 구조의 공통 모듈로 코드를 관리하고, CI/CD 파이프라인을 통해 마이크로 서비스를 독립적으로 배포했습니다. 이를 통해 디펜던시의 모델과 버전 불일치로 인한 문제를 예방하고, 서비스 간 안정적인 연동을 보장했습니다.

[프로젝트 계층]

[[/resources/images/20250126-MSA-Collaboration-Commitment-7.png]]

프로젝트 계층

[cd.yml]

[[/resources/images/20250126-MSA-Collaboration-Commitment-8.png]]

cd.yml

---

# **에러 처리 표준화**

서비스 간 에러 처리를 위해 팀 내에서 표준화된 에러 코드와 처리 방식을 정의하고 적용했습니다.

[공통 모듈 내 예외 패키지]

[[/resources/images/20250126-MSA-Collaboration-Commitment-9.png]]

공통 모듈 내 예외 패키지

[에러코드]

[[/resources/images/20250126-MSA-Collaboration-Commitment-10.png]]

에러코드

---

# **변경 사항 공유 및 협업 프로세스**

서비스 변경 사항은 가장 신속하게 공유할 수 있는 오픈 카톡방에서 공지하고, 상세 내용은 노션 및 GitHub 이슈 및 PR을 통해 기록했습니다. 추가적인 논의는 스크럼 미팅에서 진행하여 팀 간의 소통과 협업을 강화했습니다.

[팀 노션 내 정보 공유]

[[/resources/images/20250126-MSA-Collaboration-Commitment-11.png]]

팀 노션 내 정보 공유

[GitHub Issue]

[[/resources/images/20250126-MSA-Collaboration-Commitment-12.png]]

GitHub Issue

[데일리스크럼 페이지]

[[/resources/images/20250126-MSA-Collaboration-Commitment-13.png]]

데일리스크럼 페이지