<h2>Branch Stretagy</h2>
<img src=https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/git-flow_overall_graph.png>
  <ul>
    <li><a href=https://gmlwjd9405.github.io/2018/05/12/how-to-collaborate-on-GitHub-3.html>[GitHub] GitHub로 협업하는 방법[3] - Gitflow Workflow</a></li>
    <li><a href=https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html>[GitHub] Git 브랜치의 종류 및 사용법 (5가지)</a></li>
    <li>'뭐먹지' 팀은 Git-Flow 전략을 사용합니다.</li>
  </ul>
<h2>Commit Convention</h2>
  <ol>
    <li>개발을 시작하기 전, 발행된 이슈에서 Assignee 를 꼭 가져가도록 합니다.</li>
    <li>
      커밋 메시지는 아래와 같이 '{type}: ' 으로 시작하도록 적습니다. (띄어쓰기는 다음과 같이 합니다. 'feat: ')
      <ul>
        <li>feat: 새로운 기능 추가</li>
        <li>fix: 버그 수정</li>
        <li>docs: 레포지토리 문서 수정</li>
        <li>style: 코드 포맷팅, 세미콜론 누락 등 코드 로직 변경 없는 수정 사항</li>
        <li>refactor: 코드 리펙토링</li>
        <li>test: 테스트 코드 추가</li>
        <li>chore: 기타 비개발 관련 업무</li>
      </ul>
    </li>
    <li>커밋 메시지는 한글로 작성하며, 명사형으로 끝마칩니다.</li>
      <code>ex) refactor: 인증 메소드를 수정했습니다 (#132) --> (X)</code><br>
      <code>ex) refactor: 인증 메소드 수정 (#132) --> (o)</code>
      </code>
    <li>커밋 메시지 마지막에는 어떤 것에 대한 작업인지 반드시 이슈 번호를 함께 적습니다. (위 예시 참고)</li>
    <li>메시지 마지막에 마침표는 붙이지 않습니다.</li>
  </ol>
<h2>Pull Request Convention</h2>
  <ol>
    <li>Pull Request 시 conflict 를 방지하기 위해 하나의 파일(클래스) 는 되도록 한 사람이 수정하며, 작업 범위가 서로 겹치지 않도록 합니다. </li>
    <li>
    <ul>
      <li></li>
      <li></li>
      <li></li>
      <li></li>
    </ul>    
    </li>
    <li></li>
    <li></li>
  </ol>