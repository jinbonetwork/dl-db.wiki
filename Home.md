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

### 문서를 저장한 후 반환되는 정보
| error     | message | 의미 |
|-----------|---------|-----|
| 0  | [did] | 문서 저장 성공. did 반환. |
| -1 |  | 파일 파싱에 문제가 발생 |
| -2 | [fid 또는 subject 또는 content] | 입력된 값 중에 잘못된 것이 있음. 문제가 있는 필드의 아이디를 반환. |
| -10 | | 알 수 없는 문제 |

### 메모
#### 변경
| table| row | column | 이전 | 이후 |
|------|-----|--------|------|-----|
| dldb_fields | 주요내용 | 제거 |
|             | 위원회 | multiple| 0 | 1 |
|             | 이름 | form| text | search |
#### 추가
dldb_options

| name | value(JSON으로 표현) |
|------|--------|
| search_in_docform | {"field": 13, "api": "member?name=", "resultmap": {"fname": ["name", "class", "email", "phone"], "fid": [13, 14, 15, 16]}|
| action_show | {"term": 1, "field": 2} |

#### path의 추가
/framework/classes/Model/URIHandler.class.php(66): if( in_array($uri['fragment'][0], array( 'user', 'document', 'error' )