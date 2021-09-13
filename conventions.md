## 🐹 java code convention
* google java convention을 따를 것.
  * [google java convention](https://google.github.io/styleguide/javaguide.html)
* 인텔리제이에 적용
  * [https://toma0912.tistory.com/93](https://toma0912.tistory.com/93)
  * [https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)

## 🐹 git branching 전략
* github flow를 따를 것.
  * [github flow](https://guides.github.com/introduction/flow)

## 🐹 git commit message
* angular commit message를 따를 것.
  * [angular commit message](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type)
* commit message 강제
  * husky를 사용하여 개발자의 로컬환경에 angular commit message format을 강제할 것.
    * [husky](https://typicode.github.io/husky/#/)
    * [https://library.gabia.com/contents/8492/](https://library.gabia.com/contents/8492/)
  * 개발자 편의성을 위해 java api 프로젝트에서 package.json을 의존하는 방식 선택.

## 🐹 어노테이션 사용 시 convention
* 코드 상에 해당 어노테이션의 동작방식에 대한 주석을 추가할 것.
* 단, 기본적인 어노테이션은 제외
  * @Override, @Configuration, @RestController, @Service, @Repository 등

## 🐹 test coverage
* jacoco 플러그인을 사용하여 test coverage를 작성할 것.
  * [jacoco](https://docs.gradle.org/current/userguide/jacoco_plugin.html)
* test coverage가 branch 기준 **70%** 보다 낮을 시 빌드 실패.
* gradle에 jacoco 적용
  * [https://techblog.woowahan.com/2661/](https://techblog.woowahan.com/2661/)

## 🐹 sementic versioning
* 프로젝트 versioning 시 sementic versioning을 따를 것
  * [semantic versioning](https://semver.org/lang/ko/)
* Semantic versioning 배포 자동화
  * [semantic release](https://github.com/semantic-release/semantic-release)
  * [https://www.youtube.com/watch?v=rCXq86FOlzQ](https://www.youtube.com/watch?v=rCXq86FOlzQ)