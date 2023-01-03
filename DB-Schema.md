## ERD

<img width="1469" alt="스크린샷 2023-01-04 오전 12 24 03" src="https://user-images.githubusercontent.com/43961064/210387460-c8e81a7a-e587-4826-abf7-373943eb24c4.png">

### One to Many Relation ID

> "{Table Type}_" + Nickname + Sequence Number

* U : USER_INFO
* UC : USER_CATEGORY
* F : FEED
* FC : FEED_COMMENT

<br>

> "B_" + Sequence Number

* B : BOOK_LIST

### Column Description

#### USER_RELATION

* RELATION_USER : User와 Follower/Black List/Not Suggest 중 하나의 관계를 가진 User의 UID
* RELATION_TYPE : Follower/BlackList/NotSuggest

#### FEED_COMMENT

* COMMENT_SOURCE_ID : 댓글 대상 FEED_ID.
* REPLY_SOURCE_ID : 답글 대상 FEED_COMMENT_ID

#### BATCH_PROGRESS

* BATCH_TYPE : Search/NewBook/BestSeller/Recommend