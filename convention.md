# Conventions of iOS team2

### Layer Rule
- {domain name} / {controller/dto/request|response}|{service}|{repository}|{entity}

### commit rule
- https://www.conventionalcommits.org/ko/v1.0.0/

### Pull Request
- PR 템플릿 적용
- "resolves #{이슈번호}" 명시하기

### Issue
- 이슈와 PR은 1대1로 관리

### Merge 전략
- feature 브랜치 -> dev 브랜치 : squash 방식
- dev 브랜치 -> main 브랜치 : rebase 방식

### Branch 전략
- main
  + dev
    + feature/#{이슈번호}-{간단한기능명}

### Dto Validation
- 정규표현식을 이용한 Pattern matching이 기본임
