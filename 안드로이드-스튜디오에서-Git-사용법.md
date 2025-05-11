목차

기본 설정
원격 Repository 연결 및 Clone
브랜치 관리 (Branch Management)
변경사항 관리 (Commit & Push)
충돌 해결하기 (Conflict Management)
GitHub Pull Request 사용법
유용한 팁


기본 설정
Git 설치 여부 확인
Android Studio에서 메뉴:
File → Settings → Version Control → Git에서 Git 설치 경로 확인.

GitHub 계정 연결하기
메뉴에서:
File → Settings → Version Control → GitHub
GitHub 계정 로그인 및 인증.

프로젝트 Git 초기화하기
새 프로젝트 생성 후:
메뉴에서 VCS → Enable Version Control Integration → Git 선택.

원격 Repository 연결 및 Clone
원격 Repo에서 프로젝트 가져오기:

GitHub에서 저장소 URL 복사.

Android Studio에서 메뉴: File → New → Project from Version Control...

GitHub URL 입력 후 Clone.

기존 프로젝트를 GitHub에 연결하기:

메뉴 → Git → Manage Remotes → GitHub Repo URL 추가

브랜치 관리 (Branch Management)
새 브랜치 만들기:
우측 하단 브랜치 이름 클릭 → New Branch

브랜치 전환하기:
우측 하단 브랜치 이름 클릭 → 원하는 브랜치 선택

브랜치 병합하기 (Merge):
메뉴 → Git → Branches → 브랜치 선택 후 Merge into Current

변경사항 관리 (Commit & Push)
변경된 파일 확인:
메뉴 → View → Tool Windows → Commit

Commit 하기:

메시지 작성
원하는 파일 체크
하단의 Commit 버튼 클릭

Push하기:
메뉴 → Git → Push 또는 Commit 창에서 Push

Pull하기 (최신 변경 가져오기):
메뉴 → Git → Pull

충돌 해결하기 (Conflict Management)
충돌 발생 시 표시된 파일 선택
Merge Conflict 창에서 수동으로 충돌 해결 후, 변경 사항 적용:
우클릭 → Git → Resolve Conflicts → 해결 완료 후 Commit & Push

GitHub Pull Request 사용법
GitHub Repository에서 직접 PR 생성 및 병합 관리

브랜치 변경사항 확인 후 Pull Request 생성

코드 리뷰 후 Merge

Android Studio 내에서 PR 관리는 제한적이며, GitHub 웹에서 주로 관리.

유용한 팁
주기적으로 Pull을 하여 최신 상태 유지

Commit 메시지는 구체적으로 작성
예시: "feat: 로그인 화면 구현 완료"