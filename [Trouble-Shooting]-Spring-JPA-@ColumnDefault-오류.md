### 문제상황
`@ColumnDefault`

### 원인
`@ColumnDefault`는 데이터베이스 수준에서 기본값을 제공하는 것이며, JPA나 Hibernate가 자동으로 Java 객체수준에서 값을 설정하는 것이 아니기 때문에 디폴트 값이 들어가는 것이 아닌 null 값이 할당된다.

### 해결방안
직접 값을 할당해준다