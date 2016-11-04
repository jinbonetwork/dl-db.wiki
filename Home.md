# 민변 디지털 도서관 데이터베이스 시스템 구축

민변이 지금까지 쌓아온 각종 인권/법률정보들을 데이터베이스화하여 체계적으로 관리할 수 있는 시스템을 구축하고, 민변 회원들이 온라인으로 자유롭게 검색하여 열람할 수 있도록 하고자 함.

### 가능한 주소
* /home
* /search?q=
* /document/:id
* /document/:id/edit
* /document/new
* /user
* /user/profile
* /user/bookmark
* /user/history
* /user/documents

### API
* api/
* api/fields
* api/history/add 이용자의 검색기록을 추가한다
* api/member?name= 이름에 따른 이용자 검색 결과를 가져온다

### 권한 코드 목록
| 권한      | 코드 |
|:----------|:---|
| admin     | 1  |
| write     | 3  |
| download  | 5  |
| view      | 7  |
| anonymous | 15 |

### 메모
* 추가할 테이블: action_show_field

|term  | field  |
|:-----|:-------|
|1     | 2      |

* 추가할 테이블: searchable_field

|group_field  | key_field | api    |
|-------------|-----------|--------|
|12           | 13        | member |

* 필드의 type이 textarea일 때는, form에 최대 글자수를 기입. 숫자가 아니라 textarea라면 최대 글자수가 없는 것으로.
* name이 '이름'인 필드는 type을 text가 아니라 search로 수정.
* field의 type에 select_multiple을 추가. name이 '위원회'인 필드의 type을 select_multiple로 수정.