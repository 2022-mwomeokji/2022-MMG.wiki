<h2>1. Branch Strategy</h2>
<img src=https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/git-flow_overall_graph.png height="839" width="633">
  <ul>
    <li><a href=https://gmlwjd9405.github.io/2018/05/12/how-to-collaborate-on-GitHub-3.html>[GitHub] GitHub로 협업하는 방법[3] - Gitflow Workflow</a></li>
    <li><a href=https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html>[GitHub] Git 브랜치의 종류 및 사용법 (5가지)</a></li>
    <li>'뭐먹지' 팀은 Git-Flow 전략을 사용합니다.</li>
  </ul>
<h2>2. Issue 발급</h2>
  <ul>
    <li>
    이슈 발급 전 다음 항목을 <b>반드시</b> 확인합니다.
      <ul>
        <li>Labels</li>
        <li>Projects</li>
      </ul>
    </li>
    <li>
    개발 시작 전 자신의 작업 내용을 알리기 위해 다음 항목을 <b>반드시</b> 확인합니다.
      <ul>
        <li>Assignees</li>
      </ul>
    </li>
  </ul>
<h2>3. Commit Convention</h2>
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
    <li>커밋 메시지는 한글로 작성하며, 명사형으로 작성합니다.</li>
      <code>ex) refactor: 인증 메소드를 수정합니다. (#132) --> (X)</code><br>
      <code>ex) refactor: 인증 메소드 수정 (#132) --> (o)</code>
      </code>
    <li>커밋 메시지 마지막에는 어떤 것에 대한 작업인지 반드시 이슈 번호를 함께 적습니다. (위 예시 참고)</li>
    <li>메시지 마지막에 마침표는 붙이지 않습니다.</li>
  </ol>
<h2>4. Pull Request Convention</h2>
  <ol>
    <li>Pull Request 시 conflict 를 방지하기 위해 하나의 파일(클래스) 는 되도록 한 사람이 수정하며, 작업 범위가 서로 겹치지 않도록 합니다. </li>
    <li>
    Pull Request 등록 전 다음 항목을 <b>반드시</b> 확인합니다.
      <ul>
        <li>Assignees</li>
        <li>Labels</li>
        <li>Projects</li>
      </ul>
    </li>
    <li>제목은 관련 이슈 번호를 명시하며, 명사형으로 작성합니다.</li>
      <code>ex) [#14] 추천 기능 추가</code>
    <li>
    Merge 전략은 아래 글을 참고하여 다음과 같이 진행합니다.
    <ul>
      <li><a href=https://meetup.toast.com/posts/122>GitHub의 Merge, Squash and Merge, Rebase and Merge 정확히 이해하기</a></li>
      <li><b>feature -> develop : Squash Merge</b>, feature 브랜치에서는 오타 수정 등 작은 변경사항들에 대한 커밋도 있을 수 있으므로 Squash Merge 를 진행합니다.</li>
      <li><b>hotfix -> develop : Squash Merge</b>, Squash, Rebase 모두 사용할 수 있지만, 어디서 분기하였는지 확인이 용이하도록 Squash 로 통일하겠습니다.</li>
      <li><b>hotfix -> main : Squash Merge</b>, 위와 동일합니다.</li>
      <li><b>develop -> main : Rebase Merge</b>, develop 의 변경사항을 main 에 반영할 때에는 새로운 커밋을 생성할 이유가 없으므로, 
          main 으로 rebase 하며, tag 로 버전을 기록하도록 합니다.</li>
    </ul>
    </li>
    <li>코드리뷰가 끝난 후 브랜치는 직접 merge 하며 브랜치 삭제, 이슈 close 는 자동으로 진행됩니다.</li>
  </ol>