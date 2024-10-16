todaktodak-api를 개발하며 고민하고 학습한 내용을 정리한 Wiki 입니다.

<h1> Database </h1>
<details> # Database Id 생성 전략 By 창현

### Identity
- 기본 키 생성을 DB에 위임 (ex MySql의 Auto_Increment, PostgreSql)
- Insert 쿼리가 실행되면 DB가 ID를 생성한다.
- 따라서 대량의 데이터를 삽입할 때, 데이터 하나 마다 Insert 쿼리를 날려 비효율적이다.

### Sequence
- ID를 부여할 테이블 마다 Sequence 객체를 생성해서 ID를 생성한다.
- DB의 Sequence 객체로부터 ID 값들을 가져온 뒤, ID를 설정한다.
- Sequence 객체로부터 ID 값을 가져올 때, 가져올 ID 값의 개수를 지정할 수 있다. 이로인해 DB와의 연결을 최소화 하여 효울적인 운영을 할 수 있다. 
- EX) allocatoinSize = 50 이라면, DB로부터 50개의 값을 미리 가져와 ID 생성이 필요할 때 가지고 있는 값을 할당한다.
- 그러나 50까지의 ID값을 가지고 할당 하던 도중, 서비스 장애가 일어나 30번 까지만 ID를 할당하고 나머지 값들은 잃어버리는 경우가 있다. -> 연속성을 잃지만, 유일성은 유지되기에 큰 문제가 되지 않는다.
- 동시성 문제 또한 해결 가능하다. A 서버는 1~50, B 서버는 51~100 까지 ID를 미리 가지고 할당하면 되기 때문이다.
- 모든 RDBMS가 Sequence를 지원하는 것은 아니다.

### Table
- 키 생성 전용 테이블을 하나 만들어서 DB Sequence를 흉내낸다.
- 모든 RDBMS에서 사용 가능하다.
- 그러나 테이블을 직접 사용하는 것 이기에 성능에 문제가 있다. (Lock이 걸리거나, ID를 뽑는 것에 최적화가 이루어지지 않았거나 등등)

### Auto
- DB 방언에 맞춰 생성 전략을 자동으로 생성됨.
ex) Oracle 이라면 Sequence를 생성해서 ID 할당함, 따라서 잘 알아보고 설정해야됨.
</details>
<h1> Java </h1>
<h1> Spring </h1> 