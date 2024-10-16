DB Jpa 테스트를 하기 위해 설정한 에노테이션 학습을 정리하였습니다.

## @DataJpaTest
- @DataJpaTest는 JPA 컴포넌트에 특화된 테스트 어노테이션이다.
- JPA 관련 자동 구성만 활성화하고, JPA ```Repository```와 ```Entity```만 스캔한다. 
- 기본적으로 트랜잭션을 사용하며 테스트 후 롤백된다.
- SQL 쿼리는 spring.jpa.show-sql 속성을 true로 설정하여 기본적으로 로깅된다.
- 내장 인메모리 데이터베이스를 사용한다. ( TodakTodak API에서는 H2 사용 )
- 사용자가 설정한 DB 정보 혹은 일반적으로 자동 구성된 DataSource가 아닌, 기본적으로 설정해주는 DataSource를 사용한다.
- @AutoConfigureTestDatabase를 사용하면 테스트에 사용할 DataSource를 변경할 수 있다.

### 인메모리 자동 설정
``` @DataJpaTest -> @AutoConfigureTestDatabase ->EmbeddedDatabaseConnection ```  
인메모리 DB 정보는 ```org.springframework.boot.test.autoconfigure.jdbc```의 ```EmbeddedDatabaseConnection``` 에서 기본적으로 지원되는 DB 정보를 가져온다.

<img src = https://github.com/user-attachments/assets/a13297d1-4afe-4c48-a82b-72083944de90 weight =200px height= 200px/>


## @AutoConfigureTestDatabase
- @AutoConfigureTestDatabase 어노테이션은 테스트 클래스에서 사용되며, 기존의 애플리케이션 DataSource 대신 테스트용 데이터베이스를 구성한다. 
- 여러 DataSource가 존재할 경우 @Primary로 지정된 것만 사용한다. 
- 이 어노테이션을 통해 테스트 환경에서 별도의 데이터베이스 설정을 할 수 있다.

### 참고자료
- https://docs.spring.io/spring-boot/api/java/org/springframework/boot/test/autoconfigure/orm/jpa/DataJpaTest.html
- https://docs.spring.io/spring-boot/api/java/org/springframework/boot/test/autoconfigure/jdbc/AutoConfigureTestDatabase.Replace.html