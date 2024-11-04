S3에 대해 환경 변수를 관리하고 있었다.
```yaml
aws:  
  region: ${AWS_REGION:region}  
  access-key: ${AWS_ACCESS_KEY:access}  
  secret-key: ${AWS_SECRET_KEY:secret}  
  s3:  
    bucket-name: ${AWS_S3_BUCKET_NAME:bucket}  
    presign-duration: ${AWS_S3_PRESIGN_DURATION:1}  
    default-key:  
      character: ${AWS_S3_DEFAULT_CHARACTER_IMAGE_KEY:default-character}  
      webtoon: ${AWS_S3_DEFAULT_WEBTOON_IMAGE_KEY:default-webtoon}  
      bgm: ${AWS_S3_DEFAULT_BGM_IMAGE_KEY:default-bgm}
```

환경 변수를 사용하는 방식으로 `@Value`가 있다.
```java
@Configuration
public class S3Config {
  @Value("${aws.access-key}")
  String accessKey;

  @Value("${aws.secret-key}")
  String secretKey;

  @Value("${aws.region}")
  String region;

  // 중략..
}
```
하지만, `@Value`로 환경 변수를 주입하니 **테스트가 번거로운** 적이 있었다.

# @Value의 문제점: 테스트 번거로움
```java
@RequiredArgsConstructor
@Service
public class S3FileStorageService {
  private final S3Presigner s3Presigner;

  @Value("${aws.s3.bucket-name}")
  private String BUCKET_NAME;

  @Value("${aws.s3.presign-duration}")
  private Long PRE_SIGN_DURATION;

  @Value("${aws.s3.default-key.character}")
  private String DEFAULT_CHARACTER_IMAGE_KEY;

  @Value("${aws.s3.default-key.webtoon}")
  private String DEFAULT_WEBTOON_IMAGE_KEY;

  @Value("${aws.s3.default-key.bgm}")
  private String DEFAULT_BGM_IMAGE_KEY;

  // 비즈니스 로직 생략..
}
```
이 서비스에 대해 **테스트를 진행하려면 Reflection**을 사용할 수 밖에 없다.
이러한 환경 변수가 많아지면, Reflection 관련 코드도 많아지게 된다.
부가 코드가 많아져 테스트 코드 가독성이 좋지 않다 생각된다.
## 환경변수를 관리하자
`@ConfigurationProperties` 어노테이션을 사용하면, 특정 `prefix`로 시작하는 환경 변수를 필드로서 관리할 수 있다.
아울러 `record` 클래스로 정의하면 하위 `prefix`의 환경 변수들도 쉽게 관리할 수 있다.
```java
@ConfigurationProperties(prefix = "aws.s3")  
public record S3Properties(String bucketName, Long presignDuration, DefaultKeys defaultKey) {  
  public record DefaultKeys(String character, String webtoon, String bgm) {}  
}
```
이러한 Propertie를 스캔하기 위해, 메인 클래스에도 다음 어노테이션을 추가한다.
```java
@ConfigurationPropertiesScan
```

## 테스트 코드
```java
@ExtendWith(MockitoExtension.class)  
final class S3FileStorageServiceTest {  
  
  @Mock private static S3Presigner s3Presigner;  
  @Mock private static S3Properties s3Properties;  
  
  @InjectMocks private static S3FileStorageService s3Service;  
  
  private static final String TEST_BUCKET = "test-bucket";  
  private static final Long TEST_DURATION = 3600L;  
  private static final String TEST_PRE_SIGNED_URL =  
      "https://test-bucket.s3.amazonaws.com/presigned-url";  
  private static final String DEFAULT_WEBTOON_KEY = "default/webtoon.jpg";  
  private static final String DEFAULT_CHARACTER_KEY = "default/character.jpg";  
  private static final String DEFAULT_BGM_KEY = "default/bgm.mp3";  
  
  @BeforeEach  
  void setUp() {  
    s3Service = new S3FileStorageService(s3Presigner, s3Properties);  
    mockBasicProperties();  
  }

  // 테스트 생략..
}
```
위와 같이 Reflection을 진행하지 않고도, 테스트를 진행할 수 있게 됐다.