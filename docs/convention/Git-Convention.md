## COMMIT
### Message

```java
[{도메인}] {tag}: {작업 사항} #{이슈번호}

// 예시
- [User] feat: 로그인 기능 구현 #3
- [User, Gateway] feat: 로그인 기능 구현 #3
```

### Tag

```java
- feat : 새로운 기능 추가
- fix : 버그 픽스
- refactor : 성능적인 로직 개선
- test : 테스트 관련
- docs : 문서 관련
- chore : 환경 설정, 로직과 관계 없는 변경사항
```

<br>

## BRANCH

```java
main
dev
	feat/{도메인}-{기능}
	refactor/{도메인}-{기능}
	fix/{도메인}-{기능}
hotfix
release
```

<br>

## ISSUE
### Template

```java
---
name: 이슈 생성 템플릿
about: 해당 이슈 생성 템플릿을 사용하여 이슈를 생성해주세요.
title: ''
labels: ''
assignees: strongcookdas

---

## Description
내용
### Todo
- [ ] 할일1
- [ ] 할일2
```

### Labels
[[/resources/images/250111-git-label.png]]

<br>

## PULL REQUEST
### Template

```java
### PR 타입
- [x] 기능 추가
- [ ] 리팩토링
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트
### 반영 브랜치
- 브랜치 명 -> develop
### 이슈
- 이슈 번호 #3
### Description
- 해당 PR에서 작업한 내용을 간략히 설명
### To Reviewers
- 리뷰받고 싶은 부분에 대해 작성
```

### Ruleset
[[/resources/images/250111-git-ruleset.png]]

- 2명 이상 참여자의 승인 필요
- 모든 대화의 해결 필요