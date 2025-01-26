# jwt 토큰 인증 과정

## 프로세스

기본적인 개념은 다음과 같습니다.

- `Access Token`의 **유효기간은** **짧다**. (ex. 60일([마이크로소프트](https://learn.microsoft.com/en-us/linkedin/shared/authentication/programmatic-refresh-tokens)), 1시간([아마존](https://developer.amazon.com/docs/login-with-amazon/access-token.html)))
- `Refresh Token`의 **유효기간은** **길다**. (ex. 1년 ([마이크로소프트](https://learn.microsoft.com/en-us/linkedin/shared/authentication/programmatic-refresh-tokens)))

[[/resources/images/20250126-jwt-certification-process-1.png]]

# 흐름 정리

<로그인 후 토큰 발급>

1. 클라이언트는 로그인하여 인증 서버로부터 엑세스, 리프레시 토큰을 발급 받음.
    1. 

[[/resources/images/20250126-jwt-certification-process-2.png]]
    
2. 발급 받은 리프레시 토큰은 안전한 곳에 보관.
3. 토큰을 발급해줌과 동시에 서버는 레디스에 리프레시 토큰을 저장함.
    1. 

[[/resources/images/20250126-jwt-certification-process-3.png]]
    

<엑세스 토큰 만료>

1. 클라이언트가 api 요청시 만료된 엑세스 토큰을 헤더에 실어서 보냄.
2. 게이트웨이는 토큰 검증 후 401 에러코드 반환.
    1. 엑세스 토큰이 만료될 때마다 1~2번 과정을 거칠 필요는 없다.

[[/resources/images/20250126-jwt-certification-process-4.png]]
    
3. 클라이언트는 이를 반환받고 로그인할 때 받은 리프레시 토큰을 담아 새로운 토큰을 발급 받는 api를 인증 서버에 요청함.
4. 인증 서버에서 리프레시 토큰을 레디스에 있는 리프레시 토큰과 비교 검증.
5. 검증을 통과하면 엑세스 토큰과 리프레시 토큰 다시 발급(리프레시도 다시 발급하는 이유 = RTR(Refresh Token Rotation 적용) 보안성 강화)
    1. 

[[/resources/images/20250126-jwt-certification-process-5.png]]
    
6. 이전에 리프레시 토큰은 블랙리스트에 추가해서 사용 못하게함.
    1. 

[[/resources/images/20250126-jwt-certification-process-6.png]]
    
7. 클라이언트는 새로받은 엑세스 토큰으로 실패했던 api 요청 다시 보냄.
8. 성공

# 리프레시 토큰이 필요한 이유

**순수 JWT 기반 인증 시스템**에서는 **Stateless**(무상태성) 특성으로 인해 서버가 토큰을 발급한 후, 토큰에 대한 제어권을 상실함. 이로 인해 다음과 같은 문제점이 발생한다.

1. **탈취에 대한 대응 부족**
    - JWT는 클라이언트에 저장되어 사용되므로, 탈취될 경우 만료 시간 전까지 악용될 수 있음.
    - 탈취된 토큰을 무효화할 방법이 없다.
2. **짧은 유효 기간만으로는 충분하지 않음**
    - 보안을 강화하기 위해 엑세스 토큰의 유효 기간을 짧게 설정하면, 사용자는 자주 로그인을 반복해야 하는 불편함을 겪게 됨

# 장점

1. 사용자 경험성 증가.
    - 짧은 엑세스 토큰으로 인해 매번 로그인해야 하는 불편함 감소.
2. 안전한 로그아웃.
    - 순수 JWT 기반 인증에서는 발급된 토큰에 대한 서버의 제어권이 없기 때문에, 사용자가 로그아웃을 해도 기존 토큰이 여전히 유효함.
    - 리프레시 토큰을 사용하면, **블랙리스트** 또는 **중앙 저장소**에서 리프레시 토큰을 무효화하여 안전한 **로그아웃**이 가능함
3. **탈취 대응 및 제어 가능**
    - 리프레시 토큰이 탈취되더라도, 서버는 블랙리스트를 활용하여 해당 토큰의 사용을 차단할 수 있음.

# 단점

1. Stateless 특성 일부 상실
    - 이로 인해 인증 시스템의 복잡성과 관리 비용이 증가함.
2. 여전히 리프레시 토큰 탈취 위험은 있다.
    - 리프레시 토큰에 장치 ID, 사용자 IP 등을 넣어 보안성을 강화하기도 함
3. **블랙리스트 관리 비용**

# Refresh Token Rotation

[[/resources/images/20250126-jwt-certification-process-7.png]]

# 참고 자료

[https://inpa.tistory.com/entry/WEB-📚-Access-Token-Refresh-Token-원리-feat-JWT](https://inpa.tistory.com/entry/WEB-%F0%9F%93%9A-Access-Token-Refresh-Token-%EC%9B%90%EB%A6%AC-feat-JWT)

[https://engineerinsight.tistory.com/232](https://engineerinsight.tistory.com/232)

[https://engineerinsight.tistory.com/278](https://engineerinsight.tistory.com/278)

[https://hudi.blog/refresh-token/](https://hudi.blog/refresh-token/)

[https://colabear754.tistory.com/179](https://colabear754.tistory.com/179)

[https://velog.io/@chuu1019/Access-Token과-Refresh-Token이란-무엇이고-왜-필요할까](https://velog.io/@chuu1019/Access-Token%EA%B3%BC-Refresh-Token%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%A0%EA%B9%8C)

[https://developers.kakaopay.com/docs/login/kakaopay.login/kakaopay-login-common](https://developers.kakaopay.com/docs/login/kakaopay.login/kakaopay-login-common)