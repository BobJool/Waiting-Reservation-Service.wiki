## URL
```plain text
/api/{version}/{service}
```
### 엔드포인트
- 복수형을 사용 한다.
- 소문자로 사용하고 `-`로 띄어쓰기를 구분한다.
- 행위는 포함하지 않고 HTTP Method 타입으로 정한다.

### CamelCase
Query String, Path Parameter는 카멜 케이스를 사용한다.
```
/api/v1/stores/{storeId}/?userId=1
```

### snake_case
HTTP Body에 포함하는 Json은 스네이크 케이스를 사용한다.

```json
{
  "user_id" : 1,
  "email" : "bobjool@sparta.com"
}
```

<br>

## 레퍼런스
[DZone - 7 Rules for REST API URI Design](https://dzone.com/articles/7-rules-for-rest-api-uri-design-1)