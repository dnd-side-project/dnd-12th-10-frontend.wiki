## Commit Convention

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 수정
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor : 코드 리펙토링
- test : 테스트 코드, 리펙토링 테스트 코드 추가
- chore : 빌드 업무 수정, 패키지 매니저 수정

```
{type}: {message}(#{issue_num})
```

커밋 메시지는 한글로 작성합니다. 괄호에는 현재 작업 중인 이슈 번호를 작성합니다.

## Branch Convention

- main : 릴리즈 브랜치 (프로덕션용)
- develop : 개발 브랜치 
- `feat/#{issue_num}` : 피처 개발 브랜치
피처 브랜치는 develop에서 생성하여 작업합니다. 


## PR Rules
- 이슈 브랜치에서 작업 후 develop 브랜치로 PR을 요청합니다.
- 1명 이상 approve 되면, develop 브랜치로 머지합니다.

## Merge Rules
- feature 브랜치 -> develop 시에는 PR로 fast forward merge
- develop 브랜치 -> main 머지 시에는 논의하여 배포
