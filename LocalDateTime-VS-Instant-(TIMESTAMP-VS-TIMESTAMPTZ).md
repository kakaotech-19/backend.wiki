LocalDateTime과 Instant  선정에 관한 고민

## LocalDateTime
- 고정된 지역 날짜/시간 다룰 때 편리함.
- 고정된 시간대 정보를 가지고 있기 때문에 글로벌 서비스에서 혼란 야기함.

## Instant
- 세계적으로 일관된 시점 표현함(UTC).
- 나라별 시간대 문제 없이 시간 비교/계산에 용이함.
- 글로벌 서비스에 적합.
- 특정 지역 날짜/시간 표현을 위해 변환 필요함.

## 결론
Instant 객체를 다뤄본 경험이 없기도 하고, Instant를 사용한다면 사용자가 위치하고 있는 시간대 정보를 바탕으로 응답하는 것으로 확장할 수 있다. 따라서 Instant를 고려했지만, <u>하루에 한 번만 일기를 작성</u> 할 수 있는 TodakTodak 서비스에서 시간대가 꼬이게 되었을 때를 고려한다면 그리 간단한 문제는 아니다. 많은 논의가 필요할 것 으로 예상되어 __<u>LocalDateTime</u>을 사용하는 것으로 결정했다.__


### 참고자료
- https://blog.naver.com/glgkwls1/223492900212
- https://gngsn.tistory.com/209#google_vignette
- https://www.daleseo.com/java8-instant/
- https://velog.io/@hazzang/LocalDateTime-vs-Instant-vs-ZonedDateTime
- https://dev-monkey-dugi.tistory.com/175#2.5.%20LocalDateTime%EC%9D%80%20%ED%83%80%EC%9E%84%EC%A1%B4%20%EC%A0%81%EC%9A%A9%EC%9D%B4%20%EB%B6%88%EA%B0%80%EB%8A%A5%ED%95%98%EB%8B%A4.
***
