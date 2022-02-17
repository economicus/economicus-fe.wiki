# 1.Git Commit Convention

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `docs` : 문서 수정
- `style` : 코드 포맷팅
- `refactor` : 코드 리팩토링
- `test` : 테스트 코드 관련
- `build` : npm 관련
- `ci` : Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- `perf` : 성능 향상
- `chore` : 빌드 업무 수정, 패키지 매니저 수정

<br/>  

# 2.Git Branch
## 2.1.Git Flow
```
1. 페이지단위 작업에 대한 이슈를 생성한다.
2. Feature branch를 생성한다.
3. Add - Commit - Push - Pull Request - Merge의 과정을 거친다.
   i. Merge 중 문제가 생기면 회의시간을 이용해 해결한다.
4. main ←(pr) dev ←(pr) feat/페이지명 ←(pr) feat/페이지명/기능_아이디
5. pr 은 마지막에 확인한 사람이 merge하기 → 브랜치도 삭제
6. 종료된 Issue와 Pull request의 Label과 Project를 관리한다.
```
<br/>

- `main` : 라이브 서버에 제품으로 출시되는 브랜치.
- `dev` : main의 하위 브랜치. 개발을 주로 하는 브랜치.
- `feat/페이지명` :  dev의 하위 브랜치. 개발하는 페이지 단위.
- `feat/페이지명/기능_아이디` : feat/페이지명의 하위 브랜치. 개발하는 기능 단위.
- `release` : main의 하위 브랜치. 다음 버전 출시를 준비하는 브랜치.
  dev 브랜치를 release 브랜치로 옮긴 후 QA, 테스트를 진행하고 main, dev 와 동기화
- `hotfix` : main의 하위 브랜치. main 브랜치에서 발생한 버그를 수정하고 main과 동기화

<br/>  

## 2.2.branch 예시
```
main
  │ 
  │── dev
  │    │ 
  │    │── feat/QuantLabPage
  │    │       │── feat/QuantLabPage/checkBox_youjeon
  │    │       │── feat/QuantLabPage/sider_mher
  │    │       └── ...
  │    │── feat/MainPage
  │    │       │── feat/MainPage/header_ji-kim
  │    │       │── feat/MainPage/grahpList_gmoon
  │    │       └── ...
  │    └── feat/LoginPage
  │            │── feat/LoginPage/loginForm_jinukim
  │            └── ... 
  │        
  │── release/ver_1.0_test
  │    
  └── hotfix/QuantLabPage/graph_gmoon
   
```