<h2>Backend Coding Convention (22.07.08. 회의)</h2>
<ol>
  <li><a href=#check1>DTO 의 사용범위</a></li>
  <li><a href=#check2>DTO 매핑 방식</a></li>
  <li><a href=#check3>Directory Structure</a></li>
  <li><a href=#check4>Service Layer 패턴</a></li>
  <li><a href=#check5>의존성 주입</a></li>
  <li><a href=#check6>테스트코드</a></li>
  <li><a href=#check7>Exception 처리 전략</a></li>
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
  <li>사용자 시나리오를 확인해보는 인수테스트, 서버에서의 동작을 확인해보는 단위테스트 둘로 나누어 진행</li>
  <li>인수테스트 컨벤션</li>
  <li>사용자 시나리오를 확인해보는 인수테스트, 서버에서의 동작을 확인해보는 단위테스트 둘로 나누어 진행</li>
</ul>
<h3 id="check7">7. Exception 처리 전략</h3>
<ul>
  <li>ExceptionResponse 라는 예외 통합 클래스를 만들어, 예외는 모두 해당 포맷으로 반환되도록 작성</li>
  <li></li>

</ul>
<h3 id="check8"> 8. Backend 팀문화</h3>
<ul>
  <li>서버가 2명밖에 없어서 계속 새로운 거 공부하고, 개발하고...하다보면 나도 모르게 금방 지칠 수도 있다, <br>
      '제대로 찾아보지도 않았는데 질문해도 괜찮은가..?' 고민하지 말고 서로 모르는 게 있다면 무조건 빠르게 질문, 서로 지식공유 할 수 있도록 하자</li>
</ul>