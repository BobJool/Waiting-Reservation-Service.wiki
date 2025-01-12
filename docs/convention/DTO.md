# DTO 네이밍
## Presentation Layer
### 요청 DTO
`ReqDto`를 접미사로 사용한다.
```Java
UserSignReqDto
```

### 응답 DTO
`ResDto`를 접미사로 사용한다.
```Java
UserSignResDto
```

<br>

## Application Layer

`Dto`를 접미사로 사용한다.
```java
UserSignupDto
```

<br>

# Recode 클래스
자바 17 에서 Stable 이 된 데이터 클래스 타입
클래스 정의 시에 `Getter`와 같은 보일러 플레이트 코드를 줄이기 위해 사용한다.

# 변환 로직
### DTO 초기화
`of` 를 메서드명으로 사용한다.

### Entity를 DTO로
`from` 을 메서드명으로 사용한다.

```java
// example

package com.sparta.project.application.dto;

import com.sparta.project.domain.Address;
import java.time.LocalDateTime;

public record AddressAdminResponse(
        String AddressId,
        String city,
        String district,
        String streetName,
        String streetNumber,
        String detail
) {  
    public static AddressAdminResponse from(final Address address) {
        return new AddressAdminResponse(
                address.getAddressId(),
                address.getCity(),
                address.getDistrict(),
                address.getStreetName(),
                address.getStreetNumber(),
                address.getDetail(),
        );
    }
}
```