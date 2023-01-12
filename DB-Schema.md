## ERD

<img width="1382" alt="스크린샷 2023-01-11 오후 10 23 31" src="https://user-images.githubusercontent.com/43961064/211817233-b617f1bb-15ce-404c-bb90-0e9a518e1933.png">

### One to Many Relation ID

> "{Table Type}_" + Nickname + Sequence Number

* U : USER_INFO
* F : FEED
* FC : FEED_COMMENT

<br>

> "B_" + Sequence Number

* B : BOOK_LIST

### Column Description

#### BOOK_SUGGESTION

* SUGGESTION_TYPE : NewBook/BestSeller/Recommend 중 Home 화면에 제공할 데이터 타입.

#### USER_RELATION

* RELATION_USER : User와 Follower/Black List/Not Suggest 중 하나의 관계를 가진 User의 UID
* RELATION_TYPE : Follower/BlackList/NotSuggest

#### FEED_COMMENT

* FEED_ID : 댓글 대상 FEED_ID.
* REPLY_FEED_COMMENT_ID : 답글 대상 FEED_COMMENT_ID

#### BATCH_PROGRESS

* BATCH_TYPE : Search/NewBook/BestSeller/Recommend