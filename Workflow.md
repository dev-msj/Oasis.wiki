## 전체 피드 보기

<img width="684" alt="스크린샷 2022-12-16 오후 7 44 49" src="https://user-images.githubusercontent.com/43961064/208254297-6224b160-c84f-41d9-b8a1-3c8b67350ecd.png">


### 조회 명령어

* 최초 조회

```
zrangebyscore Key -inf +inf limit 0, N
```

* 일반 조회

```
zrangebyscore Key -inf +{Oldest Score} limit 0, N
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


## 회원가입

<img width="1164" alt="스크린샷 2022-12-20 오후 2 37 04" src="https://user-images.githubusercontent.com/43961064/208591907-3eada67a-2bed-4e95-be8c-84ac81ede3dc.png">

### 기본 절차

<img width="781" alt="스크린샷 2022-12-20 오전 2 42 39" src="https://user-images.githubusercontent.com/43961064/208487234-2fe1f384-3490-455c-bedc-2e46fe977bd3.png">

### Google API

<img width="1168" alt="스크린샷 2022-12-20 오전 2 41 19" src="https://user-images.githubusercontent.com/43961064/208487036-aeafb414-1d06-4082-89ed-9c9938d639ea.png">

## 로그인 및 비밀번호 찾기

<img width="947" alt="스크린샷 2022-12-20 오후 2 51 09" src="https://user-images.githubusercontent.com/43961064/208593652-1ef2064d-ddec-473f-bf76-f0c95308457e.png">

