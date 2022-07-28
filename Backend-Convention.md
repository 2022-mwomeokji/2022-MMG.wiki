<h2>Backend Coding Convention (22.07.08. 회의)</h2>
<ol>
  <li><a href=#check1>DTO 의 사용범위</a></li>
  <li><a href=#check2>DTO 매핑 방식</a> (2022.07.13. 수정)</li>
  <li><a href=#check3>Directory Structure</a></li>
  <li><a href=#check4>Service Layer 패턴</a></li>
  <li><a href=#check5>의존성 주입</a></li>
  <li><a href=#check6>테스트코드</a> (2022.07.28. 수정)</li>
  <li><a href=#check7>Exception 처리 전략</a> (2022.07.28. 수정)</li>
  <li><a href=#check8>Backend 팀문화</a></li>
</ol>
<br>
<h3 id="check1">1. DTO 의 사용 범위</h3>
<ul>
  <li><b>Entity - DTO 간 변환은 Service layer 에서 이루어지도록 합니다.</b></li>
  <li><a href=https://my-codinglog.tistory.com/52>1. DTO 를 사용해야 하는 이유</a> - by. Eddie / 이도원</li>
</ul>
<h3 id="check2">2. DTO 매핑 방식 (2022.07.13. 수정)</h3>
<ul>
  <li>DTO 는 Nested Class 로 관리하며, MapStruct 를 이용하여 매핑을 진행합니다.</li>
  <li><a href=https://my-codinglog.tistory.com/53>DTO 는 어떻게 구성하고, 변환해야 할까?</a> - by.Eddie / 이도원</li>
  <li><a href=https://my-codinglog.tistory.com/55>Nested Class 에 언제 static 을 붙여야 할까?</a> - by.Eddie / 이도원</li>
</ul>
<h3 id="check3">3. Directory Structure</h3>
<ul>
  <li>프로젝트의 구조는 <a href=https://github.com/cheese10yun/spring-guide/blob/master/docs/directory-guide.md>해당링크</a> 를 참고하여, 
      클래스의 역할에 따라 domain, global, infra 중 적절한 곳에 위치시키도록 합니다.</li>
</ul>
<h3 id="check4">4. Service Layer 패턴</h3>
<ul>
  <li><b>도메인 모델 패턴을 사용합니다. Service Layer 는 트랜잭션과 도메인 간의 순서만 보장해주도록 합니다. 비즈니스 로직 처리는 Domain 이 담당합니다.</b></li>
  <li>트랜잭션 스크립트 방식의 경우 <b>모든 로직이 Service 클래스 내부에서 처리됩니다.</b> 이 경우 <b>서비스 계층이 무의미하며, 객체란 단순히 데이터 덩어리</b>
      역할만 하게 됩니다.</li>
  <li><a href=https://github.com/cheese10yun/spring-guide/blob/master/docs/domain-guide.md#rich-obejct>Domain Guide - Rich Object</a> 해당 링크와 책 
      <a href=https://digital.kyobobook.co.kr/digital/ebook/ebookDetail.ink?barcode=4808965402602&orderClick=JL5>스프링 부트와 AWS로 혼자 구현하는 웹 
      서비스</a> p.102~104 를 참고합니다. </li>
</ul>
<h3 id="check5">5. 의존성 주입</h3>
<ul>
  <li>의존성 주입은 생성자 주입, 필드 주입, Setter 주입 중 <b>생성자 주입</b>을 사용합니다.</li>
</ul>
<h3 id="check6">6. 테스트코드 (2022.07.28. 수정)</h3>
<ul>
  <li>사용자 시나리오를 확인해보는 <b>인수테스트</b>, 서버에서의 동작을 검증해보는 <b>단위테스트</b> 둘로 나누어 진행합니다.</li>
  <li>
    인수테스트 컨벤션
    <ul>
      <li><b>실제 사용자가 마주하게 될 상황</b>에 대해서만 테스트하도록 합니다. 
          (잘못된 URI 요청 등 조금 더 엄격한 상황에 대한 테스트는 슬라이스 테스트에서 확인)</li>
      <li>테스트 격리에 대해서는 다음을 참고 <a href=https://my-codinglog.tistory.com/entry/%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%BD%94%EB%93%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%BD%94%EB%93%9C%EC%97%90%EC%84%9C-Transactional-%EC%9D%98-%EB%8F%99%EC%9E%91%EA%B3%BC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%A9%EB%A6%AC>
         [테스트코드] 테스트코드에서 @Transactional 의 동작과 테스트 격리</a> - 에디/이도원</li>
      <li>조금 더 자세한 정리는 다음을 참고 <a href=https://my-codinglog.tistory.com/entry/%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%BD%94%EB%93%9C-Spring-boot-ATDD-%EC%9D%B8%EC%88%98%ED%85%8C%EC%8A%A4%ED%8A%B8>
          [테스트코드] Spring boot ATDD, 인수테스트</a> - 에디/이도원 </li>

```
< 인수테스트 시나리오 작성 기본 포맷 >
Scenario: 시나리오(예시) 제목
Given: 사전조건
When: 발생해야하는 이벤트
Then: 사후조건
 - Then 검증 방법에 대해 적기

< Test fixture 공통화 규칙 >
1. 너무 어렵게 생각하지 말고 given / when / then 만 지켜서 테스트 메소드 작성
2. 여러 테스트의 given 절을 묶을 수 있거나, 메소드로 분류하는 것이 더 깔끔해보인다면, 그 때 test fixture 을 따로 클래스로  분류하기
```

  <li>Controller, Repository 슬라이스 테스트의 경우 <code>@WebMvcTest</code> 와 <code>@DataJpaTest</code> 어노테이션을 사용합니다.</li>
  <li>Repository 테스트의 경우 <code>JpaRepository</code> 에서 기본적으로 제공해주는 <code>findById</code>, <code>findAll()</code>, <code>deleteById()</code> 등은 테스트하지 않습니다. 조금 더 복잡하게 작성된 쿼리 메소드, <code>@Query</code> 를 통해 작성된 JPQL 등 커스텀하게 추가된 메소드를 테스트합니다.</li>
  <li>Service 의 단위 테스트의 경우 <b>BDD Mockito</b> 를 이용하여 테스트합니다.</li>
</ul>
<h3 id="check7">7. Exception 처리 전략 (2022.07.28. 수정)</h3>
<ul>
  <li>ExceptionResponse 라는 예외 통합 클래스를 만들어, 예외는 모두 해당 포맷으로 반환되도록 작성합니다.</li>
  <li>예외에 대한 Http status, code , message 를 담는 Enum 클래스를 만들어 한 곳에서 관리하도록 합니다.</li>
  <li>발생한 예외는 모두 GlobalExceptionHandler 클래스에 모이도록 하며, 해당 클래스에서 ExceptionResponse 에 적절히 매핑하여 예외를 반환하도록 합니다.</li>
  <li>비즈니스 로직에서의 Exception 은 각 domain 의 exception 폴더 아래에 exception 클래스로 관리하며, 클래스 이름으로 한 눈에 예외 상황을 알 수 있도록 작성합니다.</li>
</ul>
<h3 id="check8"> 8. Backend 팀문화</h3>
<ul>
  <li>서버가 2명밖에 없어서 계속 새로운 거 공부하고, 개발하고...하다보면 나도 모르게 금방 지칠 수도 있다, <br>
      '제대로 찾아보지도 않았는데 질문해도 괜찮은가..?' 고민하지 말고 서로 모르는 게 있다면 무조건 빠르게 질문, 서로 지식공유 할 수 있도록 하자</li>
</ul>