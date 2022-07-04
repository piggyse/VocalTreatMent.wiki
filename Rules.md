
# **🛠 브랜치 전략**  
- feature 단위 개발이 끝나면 PR을 통해 develop 브랜치에 병합한다.
```
release
develop
    |--> feat/{featrue_name}-{issue_number}
```
- release : 메인 배포 브랜치
- develop : 개발과 테스트가 완료된 브랜치로 다음 릴리즈에 포함될 코드를 포함
- 이슈 카드를 생성하여 해당 브랜치와 연동하여 작업한다.

# **🔥 Commit Rule**

| 타입     | 설명                                                       |
| -------- | ---------------------------------------------------------- |
| feat     | 기능 추가, 구현                                            |
| fix      | 버그 수정                                                  |
| refactor | 리팩토링                                                   |
| chore    | 빌드 테스트 업데이트, 패키지 매니저 설정 등 -> 코드 변경 x |
| docs     | 문서 수정 (ex. readme)                                     |
| test     | 테스트 코드                                    |
| build     | build 에 영향을 주는 작업(패키지 설치, 프로젝트 설정 등)                                 |
