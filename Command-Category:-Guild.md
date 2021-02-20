카테고리: Guild
==============================
서버의 관리를 위한 카테고리입니다

# 명령어 목록

* ~~[setPunishRole](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#setpunishrole)~~     **[Deprecated]**
* ~~[setMemberRole](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#setmemberrole)~~     **[Deprecated]**
* ~~[setBotRole](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#setbotrole)~~        **[Deprecated]**
* ~~[setWelcomeMessage](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#setwelcomemessage)~~ **[Deprecated]**
* ~~[setWelcomeChannel](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#setwelcomechannel)~~ **[Deprecated]**
* ~~[setNoticeChannel](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#setnoticechannel)~~  **[Deprecated]**
* [clear](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#clear)
* [출석](https://github.com/chae03yb/DaeGal/wiki/Command-Category:-Guild#%EC%B6%9C%EC%84%9D)

------------------------------
# setPunishRole
* 명령어: `setPunishRole`

### 설명
> 제제를 당할 경우 받는 역할을 설정합니다

### 인수 목록
> `Role`: `역할 언급/이름`

### 사용법
> `?setPunishRole <Role>`

### 별칭
* `정지_역할_설정`
------------------------------
# setMemberRole
* 명령어: setMemberRole

### 설명
> 서버에 입장하는 멤버에게 자동으로 부여할 역할을 설정합니다

### 인수 목록
> `Role`: `역할 언급/이름`

### 사용법
> `?setMemberRole <Role>`

### 별칭
* `기본_역할_설정`
------------------------------
# setBotRole
* 명령어: setBotRole

### 설명
> 서버에 입장하는 봇에게 자동으로 부여할 역할을 설정합니다

### 인수 목록
> `Role`: `역할 언급/이름`

### 사용법
> `?setBotRole <Role>`

### 별칭
* `봇_역할_설정`
------------------------------
# setWelcomeMessage
* 명령어: `setWelcomeMessage`

### 설명
> 서버의 환영 메세지를 설정합니다
> 환영 채널을 설정해야 합니다

### 인수 목록
> `Message`: `메세지 내용`

### 사용법
> `?setWelcomeMessage <Message>`

### 별칭
**없음**
------------------------------
# setWelcomeChannel
* 명령어: `setWelcomeChannel`

### 설명
> 입장시 환영 메세지를 보낼 채널을 설정합니다

### 인수 목록
> `Channel`: `채널 언급/이름`

### 사용법
> `?setWelcomeChannel <Channel>`

### 별칭
**없음**
------------------------------
# setNoticeChannel
* 명령어: `setNoticeChannel`

### 설명
> 봇 공지를 받을 채널을 설정합니다

### 인수 목록
> `Channel`: `채널 언급/이름`

### 사용법
> `setNoticeChannel`

### 별칭
* `공지채널_설정`
------------------------------
# clear
* 명령어: `clear`

### 설명
> 채널에서 메세지들을 삭제합니다

### 인수 목록
> `Reach`: `삭제할 수량, *Keyword* 인수가 있다면 키워드를 찾는 범위`
> `Keyword`: `삭제할 메세지의 키워드`

### 사용법
> `?clear <Reach> [Keyword]`

### 별칭
**없음**
------------------------------
# 출석
* 명령어: `출석`

### 설명
> 출석 체크합니다

### 인수 목록
> `Comment`: `남길 코멘트`

### 사용법
> `?출석 [Comment]`

### 별칭
* `ㅊㅊ`