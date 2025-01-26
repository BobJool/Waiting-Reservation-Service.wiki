# Jmeter 시나리오 테스트

## 동적인 값 넣는 방법

1.  동적으로 값을 넣기 위해서는 csv 파일에 값을 넣어서 사용.
2. response의 값은 JSON Extractor를 사용하여 넣어줌.
3. RequestParam의 값은 쿼리 스트링으로 넣으면 됩니다.

[[/resources/images/20250126-jmeter-test-1.png]]

[[/resources/images/20250126-jmeter-test-2.png]]

[[/resources/images/20250126-jmeter-test-3.png]]    

    “73번째”: 38 인 data.next_users[3] 에서 30만 잘라내 targetUserId에 매핑되도록 정규식 적용

[[/resources/images/20250126-jmeter-test-4.png]]
    



---

## 웨이팅 등록 : 테스트 시나리오

1. CSV Data Set Config(username, password)

[[/resources/images/20250126-jmeter-test-5.png]]
    
2. HTTP Request Sampler (로그인)

[[/resources/images/20250126-jmeter-test-6.png]]
    
    2-a. Header Manager

[[/resources/images/20250126-jmeter-test-7.png]]
        
    2-b. JSON Extractor: authToken 추출

[[/resources/images/20250126-jmeter-test-8.png]]
        
3. CSV Data Set Config(userId)

[[/resources/images/20250126-jmeter-test-9.png]]
    
4. HTTP Request Sampler (대기열 등록 요청)

[[/resources/images/20250126-jmeter-test-10.png]]
    
    4-a.  Header: Authorization:  ${authToken}

[[/resources/images/20250126-jmeter-test-11.png]]