카테고리: Set
==============================
설정을 관리합니다

# 명령어 목록

* [set](#set)

------------------------------
# set
* 명령어: `set`

### 설명
> 설정을 관리합니다

### 인수 목록
> `Category`: 관리할 카테고리
* 카테고리 목록
  * `Guild`: 서버
  * `User`: 사용자

> `SubCategory`: 하위 카테고리
* 하위 카테고리 목록
  * `Guild/Role/`: 서버 역할 설정
    * `Guild/Role/Member`: 멤버 역할
    * `Guild/Role/Bot`: 봇 역할
    * `Guild/Role/Punish`: 정지 역할
  * `Guild/Channel/`: 서버 채널 설정
    * `Guild/Channel/Welcome`: 입장 채널
    * `Guild/Channel/Notice`: 봇 공지 채널
  * `User/`: 사용자 설정
    * `User/Profile`: 프로필 메세지

> `Value`: 설정할 값, 비워둘 경우 제거합니다

### 사용법
> `?set <Category> [SubCategory ...] [Value]`

### 별칭
**없음**