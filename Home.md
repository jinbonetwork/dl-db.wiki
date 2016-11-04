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
| API              | 설명 |
|:-----------------|:---|
| api/             | 이용자 정보를 가져온다 |
| api/fields       | DB의 field와 taxonomy_terms를 가져온다 |
| api/history/add  | 이용자의 검색기록을 추가한다 |
| api/member?name= | 이름에 따른 이용자 검색 결과를 가져온다 |
| api/document/new | 새 문서를 저장한다 |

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

#### 변경사항
| table | column | 이전 | 이후 |
|-------|--------|------|-----|
|dldb_fields|sdfsf|ㄴㅇㄹㄴㅇㄹ|ㅇㄴㄹㄴㅇㄹ|
|           |sdfsf|ㄴㅇㄹㄴㅇㄹ|ㅇㄴㄹㄴㅇㄹ|
 
* subject가 '주요내용'인 필드의 type을 textarea에서 200으로 수정.
* subject가 '이름'인 필드의 type을 text에서 search로 수정.
* subject가 '위원회'인 필드의 type을 select에서 select_multiple로 수정.
* sujbect가 '담당자/작성자'인 필드의 type을 fieldset에서 fieldset_searchable로 수정.
