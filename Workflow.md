## 전체 피드 보기

<img width="960" alt="스크린샷 2022-12-14 오후 8 14 15" src="https://user-images.githubusercontent.com/43961064/207581018-eab87719-958e-4fc7-8967-7a5d83675aca.png">


### 조회 명령어

* 최초 조회

```
xrange Key ID - + Count N
```

* 일반 조회

```
xrange Key ID - {Oldest ID} Count N
```

<br>

> ID는 {User}-{글 작성 시간의 Timestamp}를 사용한다.

### 데이터 요청 절차

* 최초 요청

  1. Redis가 비어있으면 DB에서 데이터를 가져온다.
  2. Redis의 최신 데이터로부터 1분 이상 경과되었다면 DB에서 최신 데이터를 가져온다.

* 최초 요청이 아닐 때

  1. 최초 요청으로부터 과거 데이터를 Redis로부터 꺼내온다.
  2. Redis에 더이상 데이터가 없다면, 마지막 데이터 날짜를 기준으로 과거의 데이터를 db로부터 가져온다.