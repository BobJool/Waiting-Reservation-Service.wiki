## 토픽 네이밍 전략
```json
<서비스명>.<이벤트행동>
```

<br>

[[/resources/images/250111-kafka-flow.png|kafka-flow-image]]

<br>

## 토픽 정보
### 예약

| 이벤트 유형 | 주요 역할 | 토픽 이름 | 컨슈머 | 필수 전달 데이터  |
| --- | --- | --- | --- | --- |
| 예약 요청 | 예약 등록 후 결제 요청을 결제 서비스로 전달 | `reservation.created` | payment |  |
| 결제 성공 | 예약 후 10분 이내에 결제가 성공하면 예약 서비스로 전달 | `payment.completed` | reservation |  |
| 결제 실패 | 외부 PG사에서 결제가 실패되면 예약 서비스로 전달 | `payment.failed` | reservation |  |
| 결제 타임아웃 | 예약 후 10분이 넘으면 결제 실패 → 예약 서비스로 전달 | `payment.timeout` | reservation |  |
| 예약 완료 | 예약을 완료하면 알림 서비스로 전달 | `reservation.completed` | notification | // 유저 ID <br> Long userId, <br> // 식당 ID <br> UUID restaurantId, <br> // 예약 날짜 <br> LocalDate date, <br> // 예약 시간 <br> LocalTime time, <br> // 예약 인원 <br> Integer count |
| 예약 실패 | 예약을 실패하면 알림 서비스로 전달 | `reservation.failed` | notification | // 유저 ID <br> Long userId, <br> // 식당 ID <br> UUID restaurantId, <br> // 예약 날짜 <br> LocalDate date, <br> // 예약 시간 <br> LocalTime time, <br> // 예약 인원 <br> Integer count |
| 예약 환불 |  | `reservation.refund` | notification | // 유저 ID <br> Long userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 예약 날짜 <br>LocalDate date, <br>// 예약 시간 <br>LocalTime time, <br>// 예약 인원 <br>Integer count |
| 예약 리마인드 |  | `reservation.remind` | notification | // 유저 IDLong userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 예약 날짜 <br>LocalDate date, <br>// 예약 시간 <br>LocalTime time, <br>// 예약 인원 <br>Integer count |

<br>

### 웨이팅
| 이벤트 유형 | 주요 역할 | 토픽 이름 | 컨슈머 | 필수 전달 데이터  |
| --- | --- | --- | --- | --- |
| 웨이팅 등록 | 웨이팅 등록 후 사용자에게 등록 알림 전달 | `queue.registered` | notification | // 유저 IDLong userId, <br> // 식당 ID <br>UUID restaurantId, <br>// 대기 순번 <br>Long rank, <br>// 대기 번호 <br>Long position, <br>// 대기 인원 <br>Integer member |
| 웨이팅 줄미루기 | 웨이팅 줄미루기 후 사용자에게 미뤄진 순번 알림 전달 | `queue.delayed` | notification | // 유저 IDLong userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 대기 순번 <br>Long rank, <br>// 대기 번호 <br>Long position, <br>// 대기 인원 <br>Integer member |
| 웨이팅 취소 | 웨이팅 취소 상태를 알림 서비스에 전달 | `queue.canceled` | notification | // 유저 IDLong userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 취소 사유 <br>String reason |
| 대기 알림 | 대기열에서 사용자가 체크인될 때 다음(3번째) 사용자 알림 발송 | `queue.remind` | notification | // 유저 IDLong userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 대기 순번 <br>Long rank, <br>// 대기 번호 <br>Long position |
| 입장 알림 | 오너가 상태를Alerted로 상태를 변경했을 때 메시지 발행 | `queue.alerted` | notification | // 유저 IDLong userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 대기 번호 <br>Long position | <br>
| 입장호출 알림 | 오너가 사용자가 재촉(입장알림)하면 메시지 발행 | `queue.rush` | notification | // 유저 ID <br> Long userId, <br>// 식당 ID <br>UUID restaurantId, <br>// 대기 번호 <br>Long position |