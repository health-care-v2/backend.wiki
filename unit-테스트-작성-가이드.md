# unit 테스트 작성 가이드

## 테스트 작성 대상
* unti 테스트 코드 작성 대상은 비즈니스 로직(service), 컨트롤러를 대상으로 한다. 

## 패키지 경로 및 클래스 명
* prodcution 코드와 동일한 패키지 구조를 가져가도록 한다.<br>
* prodcution 코드의 클래스 명에 Test를 붙혀 네이밍하도록 한다. 
* 예시
  * 프로덕션 패키지 경로: src/main/java/com/projectboard/controller/ArticleCommentController.java
  * 테스트 패키지 경로: src/test/java/com/projectboard/controller/ArticleCommentControllerTest.java

## 단위테스트 라이브러리
* assertj / Mosckito를 조합하여 테스트를 작성한다.

## Mosckito 사용법
* @Mock: 가짜 객체를 만들어 반환
  * 외부 의존성을 대체할 때 사용
  * 특정 메서드에 대한 Stup을 설정하거나 메서드 호출
* @Spy
  * 실제 객체의 일부 메서드를 실제로 호출하고 나머지는 가짜로 처리
  * Stup 하지 않은 메서드들은 원본 메서드를 그대로 사용
* @InjectMocks
  * 테스트 대상 객체에 @Mock, @Spy로 선언된 객체의 의존성을 주입

```java
public class UserServiceImpl {

    private final UserRepository userRepository;
    private final BCryptPasswordEncoder passwordEncoder;
    
}

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @InjectMocks private UserService sut; 

    @Mock private UserRepository userRepository;

    @Spy private BCryptPasswordEncoder passwordEncoder; 

}
```

## 비즈니스 로직(service) unit 테스트 작성 가이드

* 클레스 레벨에 @DisplayName("비즈니스 로직 - 기능")을 붙혀서 작성한다.
* Mockito를 연동하기 위해서는 @ExtendWith(MockitoExtension.class)를 사용한다.
* 메서드 레벨에 @DisplayName()을 사용하여 해당 메서드가 어떤 테스트인지 충분히 이해하도록 내용을 작성한다.
* given - when - then 구조로 작성한다.
  * given: 어떤 데이터가 주어질 때
  * when: 어떤 기능을 실행하면
  * then: 어떤 결과를 기대한다.
 
```java
@ExtendWith(MockitoExtension.class)
@DisplayName("비즈니스 로직 - 댓글")
class ArticleCommentServiceTest {
    @InjectMocks private ArticleService sut;
    @Mockprivate HashtagService hashtagService;
    @Mock private ArticleRepository articleRepository;
    @Mock private UserAccountRepository userAccountRepository;
    @Mock private HashtagRepository hashtagRepository;

    @DisplayName("게시글 ID로 조회하면, 해당하는 댓글 리스트를 반환한다.")
    @Test
    void givenArticleId_whenSearchingComments_thenReturnsArticleComments() {
        // Given
        long articleId = 1L;
        ArticleComment expected = createArticleComment("content");
        given(articleCommentRepository.findByArticle_Id(articleId)).willReturn(List.of(expected));

        // When
        List<ArticleCommentDto> actual = sut.searchArticleComments(articleId);

        // Then
        assertThat(actual)
               .hasSize(1)
               .first().hasFieldOrPropertyWithValue("content", expected.getContent());
        then(articleCommentRepository).should().findByArticle_Id(articleId);
   }

   private ArticleComment createArticleComment(String content) {
       return ArticleComment.of(
           createArticle(),
           createUserAccount(),
           content
       );
   }
}
```
<br>




## 컨트롤러(controller) unit 테스트 작성 가이드 

* 클레스 레벨에 @DisplayName("컨트롤러 - 기능")을 붙혀서 작성한다.<br>
* Mockito를 연동하기 위해서는 @ExtendWith(MockitoExtension.class)를 사용한다.

```java
@DisplayName("View 컨트롤러 - 댓글")
@ExtendWith(MockitoExtension.class)
class ArticleCommentControllerTest {

}
```
<br>

* 메서드 레벨에 @DisplayName()을 사용하여 해당 메서드가 어떤 테스트인지 충분히 이해하도록 내용을 작성한다.
* given - When&Then 구조로 작성한다.


```java
@DisplayName("View 컨트롤러 - 게시글")
@Import({TestSecurityConfig.class, FormDataEncoder.class})
@WebMvcTest(ArticleController.class)
class ArticleControllerTest {

    private final MockMvc mvc;
    private final FormDataEncoder formDataEncoder;

    @MockBean
    private ArticleService articleService;

    @MockBean
    private PaginationService paginationService;

    public ArticleControllerTest(@Autowired MockMvc mvc, @Autowired FormDataEncoder formDataEncoder) {
        this.mvc = mvc;
        this.formDataEncoder = formDataEncoder;
    }

    @DisplayName("[view][POST] 게시글 수정 - 정상 호출")
    @Test
    void givenUpdatedArticleInfo_whenRequesting_thenUpdatesNewArticle() throws Exception {
       // Given
       long articleId = 1L;
       ArticleRequest articleRequest = ArticleRequest.of("new title", "new content");
       willDoNothing().given(articleService).updateArticle(eq(articleId), any(ArticleDto.class));

       // When & Then
      mvc.perform(
          post("/articles/" + articleId + "/form")
             .contentType(MediaType.APPLICATION_FORM_URLENCODED)
             .content(formDataEncoder.encode(articleRequest))
             .with(csrf())
           )
           .andExpect(status().is3xxRedirection())
           .andExpect(view().name("redirect:/articles/" + articleId))
           .andExpect(redirectedUrl("/articles/" + articleId));
       then(articleService).should().updateArticle(eq(articleId), any(ArticleDto.class));
    }
}
```

<br>
참고자료<br>
https://mangkyu.tistory.com/145 