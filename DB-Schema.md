## ERD

<img width="1541" alt="스크린샷 2023-01-04 오후 3 42 21" src="https://user-images.githubusercontent.com/43961064/210498551-a734a326-e38f-4d46-ae4d-0869f48a0d08.png">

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

* FEED_ID : 댓글 대상 FEED_ID.
* REPLY_FEED_COMMENT_ID : 답글 대상 FEED_COMMENT_ID

#### BATCH_PROGRESS

* BATCH_TYPE : Search/NewBook/BestSeller/Recommend