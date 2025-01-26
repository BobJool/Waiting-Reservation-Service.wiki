# api와 implementation 차이

### **`implementation`**

- **정의**: `implementation`으로 선언된 의존성은 **현재 모듈 내부에서만 사용 가능**
- 다른 모듈에서 이 의존성을 볼 수 없음
- **특징**:
    - 의존성의 노출을 제한하여 컴파일 및 빌드 속도를 최적화
    - 현재 모듈 내부에서만 의존성을 사용할 수 있기 때문에 외부에서 접근할 필요가 없는 경우 적합
    - 사용하지 않는 의존성을 외부로 노출하지 않음으로써 모듈 간 결합도를 줄이는 데 도움이 됌.

**예시**:

```

implementation 'org.springframework.cloud:spring-cloud-starter-config'
```

- 현재 모듈에서는 `spring-cloud-starter-config`를 사용할 수 있음
- 이 모듈을 사용하는 다른 모듈은 `spring-cloud-starter-config`에 직접 접근할 수 없음.

---

### 2. **`api`**

- **정의**: `api`로 선언된 의존성은 **현재 모듈뿐만 아니라 이 모듈에 의존하는 다른 모듈에서도 사용 가능**
- **특징**:
    - 의존성이 외부에 노출되며, 다른 모듈도 해당 의존성을 사용
    - 모듈 간 인터페이스나 공통 라이브러리를 제공할 때 유용
    - 하지만 외부에 노출되기 때문에 의존성을 많이 사용할 경우 모듈 간 결합도가 높아질 수 있음

**예시**:

```

api 'org.springframework.cloud:spring-cloud-starter-config'

```

- 현재 모듈과 이 모듈에 의존하는 다른 모듈 모두 `spring-cloud-starter-config`를 사용할 수 있습니다.

---

### 주요 차이점 요약

| **속성** | **`implementation`** | **`api`** |
| --- | --- | --- |
| **의존성 노출 범위** | 현재 모듈 내부에서만 사용 가능 | 다른 모듈에서도 사용 가능 |
| **컴파일 성능** | 더 빠르고 최적화됨 | 상대적으로 느림 |
| **의존성 관리 방식** | 비공개 의존성(Encapsulation) | 공개 의존성(Open Dependency) |
| **전이 의존성** | 불가 | 허용 |
| **사용 사례** | 내부 구현에만 필요한 의존성 | 인터페이스 제공이나 공통 라이브러리 |

---

### 어떤 것을 사용해야 할까?

1. **`implementation` 사용 권장**:
    - 의존성이 현재 모듈에서만 필요하고 외부에 노출할 필요가 없는 경우.
    - 모듈 간 결합도를 줄이고 성능을 최적화하고 싶을 때.
2. **`api` 사용 권장**:
    - 의존성을 다른 모듈에서도 사용할 수 있도록 노출해야 하는 경우.
    - 공통 라이브러리나 API를 정의하는 모듈인 경우.

---

### 결론

- 일반적으로 **`implementation`*을 기본으로 사용하고, 의존성을 외부 모듈에 노출해야 하는 경우에만 **`api`*를 사용합니다.
- 예를 들어, `spring-cloud-starter-config`는 대부분 모듈 내부에서만 사용하는 경우가 많으므로 **`implementation`*이 적합합니다.

### 결론 도출(의견)

- `common` 에 

`api 'org.springframework.cloud:spring-cloud-starter-config'` 를 사용해보는 것은 어떨까요? 추후 모든 서비스에서 config, gateway를 사용한다면, 허용이 되어있다는 가정 하에 이렇게 진행하는 것은 어떨지 궁금합니다.
    
    
     `common` 은 변경점이 거의 없을 예정이라 생각중이고 모든 서비스가 `org.springframework.cloud:spring-cloud-starter-config` 를 바라본다면, 위의 이해가 맞는 것 같아서요.
    

- 또는, api를 지양하는 방향으로 가기도 하는 것 같습니다.

참고

chatGPT

[참고한 블로그](https://mangkyu.tistory.com/296)