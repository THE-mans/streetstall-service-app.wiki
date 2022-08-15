# ⛳ 그라운드 룰

- 매주 일요일 회의를 통해서, 이전주차 회고 및 다음주차의 TODO 작성(issue-projects)


# 📜기획서

- [간식 뭐먹지?](https://github.com/KIMTHE/KNU-MAP1-20212-Team01) 프로젝트를 리팩토링 하는 프로젝트입니다.

    - android : jetpack 라이브러리 사용 및 ui 수정, 구글 플레이스토어 출시 목표

    - backend : 기존 firebase 대신, java-springboot, oracle db, AWS cloud 로 구현


# 📜명세서

- [API 명세서](https://potent-stop-a1b.notion.site/API-02783d52422b474d9f04d0932696892c) 

- [DB 명세서](https://potent-stop-a1b.notion.site/DB-aa29e29dad55482fb12d0192140558db)

- [UI 명세서](https://www.figma.com/file/YPFSQZ3HyuWapsYdnohItl/street-stall-service?node-id=0%3A1)


# 📣 개발 룰

- Github Rule

    - branch 전략 : github-flow([reference](https://potent-stop-a1b.notion.site/Git-e43250a2ff5a44dfa8559e967fc18052))
    
        - master,dev(android,backend),feature

    - issue(세부 task)-projects(주차별 TODO)-pull request 로 이어지는 Task 관리

        - issue : tag, milestone 이용


- Commit Message Convention

```
- Base Structure
#{issue_number} [TYPE] : subject

body(optional)

- Issue Number
이슈 단위 커밋으로 기능 개발을 관리합니다
GitHub에서 이슈를 트래킹을 할 수 있게 Issue Number를 커밋 메시지에 넣어줍니다

- TYPE
FEAT: 새로운 기능 개발

FIX: 버그 수정

DOCS: 문서 수정/추가

STYLE: 스타일(xml file) 코드 변경

REFACTOR: 리팩토링, 코멘트

TEST: 테스트 코드 추가/테스트 리팩토링(Room, Retrofit 동작 확인을 위한)

CHORE: Gradle이나 설정 세팅할 때

CI&CD: github actions workflow 작성

- Subject(영어)
Subject는 50글자를 넘어가면 안된다
어떤 변경점이 있는지 설명한다
시작을 add,modify,remove 등

- Body
부연 설명이나 커밋의 이유를 설명할 때만 사용
```


- Pull Request Convention

    - 간단하게 설명


- Code Convention

    - 각 메소드마다 코멘트 추가



