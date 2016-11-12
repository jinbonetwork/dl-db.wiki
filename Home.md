# 민변 디지털 도서관 데이터베이스 시스템 구축

민변이 지금까지 쌓아온 각종 인권/법률정보들을 데이터베이스화하여 체계적으로 관리할 수 있는 시스템을 구축하고, 민변 회원들이 온라인으로 자유롭게 검색하여 열람할 수 있도록 하고자 함.

### 브라우저 호환성
|       | Firefox | Chrome | IE | Edge | Safari | Opera | Android | Chrome for Android |
|:-----:|:------:|:-----:|:------:|:------:|:-----:|:-----:|:------:|:-----:|
| axios | 45 | 48 | 9, 10, 11 |14 | 9 |
| formData | 4 | 7 | 10 | | 5 |12 | 3 | yes |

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
| api/members?q= | 이름에 따른 이용자 검색 결과를 가져온다 |
| api/document/save?mode=add| 새 문서를 저장한다 |
| api/document/save?mode=modify| 문서를 수정한다 |
| api/document/save?mode=delete| 문서를 삭제한다 |
| api/user/profile | 이용자 프로필을 가져온다 |
| api/user/bookmark | 이용자의 북마크를 가져온다 |
| api/user/bookmark?mode=adde&did= | 이용자의 북마크에 did 값의 문서를 추가한다 |
| api/user/bookmark?mode=delete&bid= | 이용자의 북마크 중 bid 값의 북마크를 지운다 |
| api/user/history | 이용자의 검색목록을 가져온다 |
| api/user/history?mode=delete&hid= | 검색목록을 지운다 |
| api/user/documents | 내가 작성한 문서 목록을 가져온다 |
| api/user/documents?id= | 내가 작성한 문서 한개를 가져온다 |

### 권한 코드 목록
| 권한      | 코드 |
|:----------|:---|
| admin     | 1  |
| write     | 3  |
| download  | 5  |
| view      | 7  |
| anonymous | 15 |

### 문서를 저장한 후 반환되는 정보
| error     | message | did | document |
|:---------:|---------|:---:|:---------:|
| 0  | - | [did] | |
| [fid] | [필드이름]을 입력하세요 | - | - |
| [fid] | [필드이름]에 지정된 분류값은 존재하지 않습니다. | - | - |
| [fid] | [필드이름] 입력하세요 | - | - |
| [fid] | [파일관련 에러 메시지] | - | - |
| -1 | 문서번호를 입력하세요 | - | - |
| -2 | 존재하지 않는 문서입니다 | - | - |
| -3 | 데이터베이스를 수정하는 도중 >장애가 발생했습니다. | - | - |
| -4 | 제목을 입력하세요 | - | - |

### 메모
#### multitple이 적용되지 않을 경우
* parent가 0이 아닐 때
* form이 search나 fieldset일 때

#### DB 변경
| table| row | column | 이전 | 이후 |
|------|-----|--------|------|-----|
| dldb_fields | 주요내용 | 제거 |
|             | 위원회 | multiple| 0 | 1 |
|             | 이름 | form| text | search |
#### Table 추가
dldb_options

| name | value(JSON으로 표현) |
|------|--------|
| search_in_docform | {"field": 13, "api": "member?name=", "resultmap": {"fname": ["name", "class", "email", "phone"], "fid": [13, 14, 15, 16]}|
| action_show | {"term": 1, "field": 2} |

#### path의 추가
/framework/classes/Model/URIHandler.class.php(66): if( in_array($uri['fragment'][0], array( 'user', 'document', 'error' )

#### 나중에 할 일
* display_form: 문서를 읽을 때 보이는 방식에 대한 설정
* display_position: 문서를 읽을 때 그 요소가 위치하는 곳. 예) header, content, footer
* multiple=1일 때 보이는 방식에 대한 설정