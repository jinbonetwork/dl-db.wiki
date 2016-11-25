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
| api/members?q=[keyword] | 이름에 따른 이용자 검색 결과를 가져온다 |
| api/document?id=[did]| 문서 하나를 가져온다 |
| api/document/save?mode=add| 새 문서를 저장한다 |
| api/document/save?mode=modify| 문서를 수정한다 |
| api/document/save?mode=delete| 문서를 삭제한다 |
| api/document/text?id=[did]&fid=[fid]| parsing된 text 가져오기 |
| api/document/text?mode=modify&id=[did]&fid=[fid]| parsing된 text 수정하기 |
| api/user/profile | 이용자 프로필을 가져온다 |
| api/user/bookmark | 이용자의 북마크를 가져온다 |
| api/user/bookmark?mode=adde&did= | 이용자의 북마크에 did 값의 문서를 추가한다 |
| api/user/bookmark?mode=delete&bid= | 이용자의 북마크 중 bid 값의 북마크를 지운다 |
| api/user/history | 이용자의 검색목록을 가져온다 |
| api/user/history?mode=delete&hid= | 검색목록을 지운다 |
| api/user/documents | 내가 작성한 문서 목록을 가져온다 |
| api/user/documents?id= | 내가 작성한 문서 한개를 가져온다 |
| api/search?[query] | 검색, query에 대해서는 아래를 참고한다 |

### 검색 쿼리
| 파라미터   | 설명 |
|:----------|:------|
| q | 검색어를 url encoding한 값 |
| f1 | '자료종류'의 배열. 예) f1={1,2} |
| f10 | 검색기간을 url encoding한 값. 두 번째 값이 없으면 '-'없이. 첫 번째 값이 없으면 '-'를 붙인다. 예) f10=1985.01-2016.12 |

### 권한 코드 목록
| 권한      | 코드 | 비고 |
|:----------|:---|:-----|
| admin     | 1  | 모든 권한 |
| write     | 3  | 자료입력, 자료수정(사용자가 작성한 파일에 대해서만) |
| download  | 5  | 첨부문서 다운로드 |
| view      | 7  | 자료검색, 자료열람 |
| anonymous | 15 | 권한이 없음 |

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
#### path의 추가
/framework/classes/Model/URIHandler.class.php(66): if( in_array($uri['fragment'][0], array( 'user', 'document', 'error' )