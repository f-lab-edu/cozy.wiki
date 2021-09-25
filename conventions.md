## java code
### google java convention
* google java convention을 따를 것.
  * [google java convention](https://google.github.io/styleguide/javaguide.html)
* 인텔리제이에 적용
  * [https://toma0912.tistory.com/93](https://toma0912.tistory.com/93)
  * [https://velog.io/@injoon2019/IntelliJ%EC%97%90-Google-Java-Style-Guide-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0](https://velog.io/@injoon2019/IntelliJ%EC%97%90-Google-Java-Style-Guide-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)
  * [https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)

### 객체지향 생활체조
* 객체지향 생활체조 원칙 중 다음 3가지 원칙을 따를 것.
  * else 키워드를 쓰지 않는다.
  * 줄여쓰지 않는다.
  * 한 메서드에 오직 한 단계의 들여쓰기만 한다. 
* [https://jamie95.tistory.com/99](https://jamie95.tistory.com/99)

### 어노테이션 사용 시
* 코드 상에 해당 어노테이션의 동작방식에 대한 주석을 추가할 것.
* 단, 기본적인 어노테이션은 제외
  * @Override, @Configuration, @RestController, @Service, @Repository 등

### 디렉토리 구조
* [https://github.com/jojoldu/freelec-springboot2-webservice/tree/master/src/main/java/com/jojoldu/book/springboot](https://github.com/jojoldu/freelec-springboot2-webservice/tree/master/src/main/java/com/jojoldu/book/springboot)
  * 여기서 web 디렉토리는 api으로 변경
* 추후에 DDD를 적용할 기회가 있다면
  * [https://github.com/cheese10yun/spring-guide/blob/master/docs/directory-guide.md](https://github.com/cheese10yun/spring-guide/blob/master/docs/directory-guide.md)

## git
### git branching 전략
* github flow를 따를 것.
  * [github flow](https://guides.github.com/introduction/flow)

### git commit message
* angular commit message를 따를 것.
  * [angular commit message](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type)
* commit message 강제
  * husky를 사용하여 개발자의 로컬환경에 angular commit message format을 강제할 것.
    * [husky](https://typicode.github.io/husky/#/)
    * [https://library.gabia.com/contents/8492/](https://library.gabia.com/contents/8492/)
  * 개발자 편의성을 위해 java api 프로젝트에서 package.json을 의존하는 방식 선택.

### git issue
* Issue 작성 시, issue template 따를 것.
  * bug_report
    * [bug_report issue template](https://github.com/f-lab-edu/cozy/blob/initial-settings/.github/ISSUE_TEMPLATE/bug_report.md)
  * feature_request
    * [feature_request issue template](https://github.com/f-lab-edu/cozy/blob/initial-settings/.github/ISSUE_TEMPLATE/feature_request.md)


### git PR
* PR 작성 시, PR template 따를 것.
  * [PR template](https://github.com/f-lab-edu/cozy/blob/initial-settings/.github/pull_request_template.md)
* PR은 나를 제외한 2명(전원)의 Approve가 있어야 main 브랜치로의 merge가 가능.


## test coverage
### jacoco
* jacoco 플러그인을 사용하여 test coverage를 작성을 자동화 할 것.
  * [jacoco](https://docs.gradle.org/current/userguide/jacoco_plugin.html)
  * gradle에 jacoco 적용
    * [https://techblog.woowahan.com/2661/](https://techblog.woowahan.com/2661/)
* test coverage가 branch 기준 **70%** 보다 낮을 시 빌드 실패.
### codecov
  * Code Coverage를 측정 및 visualize하는 도구
    * [codecov](https://about.codecov.io/)
    * [https://dublin-java.tistory.com/65](https://dublin-java.tistory.com/65)

## sementic versioning
* 프로젝트 versioning 시 sementic versioning을 따를 것
  * [semantic versioning](https://semver.org/lang/ko/)
* Semantic versioning 배포 자동화
  * [semantic release](https://github.com/semantic-release/semantic-release)
  * [https://www.youtube.com/watch?v=rCXq86FOlzQ](https://www.youtube.com/watch?v=rCXq86FOlzQ)