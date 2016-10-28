# 민변 디지털 도서관 데이터베이스 시스템 구축

민변이 지금까지 쌓아온 각종 인권/법률정보들을 데이터베이스화하여 체계적으로 관리할 수 있는 시스템을 구축하고, 민변 회원들이 온라인으로 자유롭게 검색하여 열람할 수 있도록 하고자 함.

## 가능한 주소
* /home
* /search?q=
* /article/:id
* /article/:id/edit
* /article/new
* /user
* /user/profile
* /user/bookmark
* /user/history
* /user/documents
* /user/

## API
* api/role 현재 페이지의 권한 코드 목록을 가져온다
* api/history/add 이용자의 활동 내역을 추가한다
* api/member?name= 이름에 따른 이용자 검색 결과를 가져온다

## 권한 코드
* admin: 1
* write: 3
* download: 5
* view: 7
* anonymous: 15

| 권한      | 코드 |
|:----------|----|
| admin     | 1  |
| write     | 3  |
| download  | 5  |
| view      | 7  |
| anonymous | 15 |