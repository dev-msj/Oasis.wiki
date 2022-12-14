## 도서 검색

URL : https://book.interpark.com/api/search.api<br>
Query String : key={인증키}&query={제목}&start={페이지 번호}&categoryId={카테고리}&maxResults=100&queryType=title&output=json

### query에 검색할 단어

* a-z(대소문 구분 없이 검색됨).

* 한글은 한글자씩 만들어서 검색한다.

* CategoryID 별로 Thread를 생성한다.

```
String[] cho = { "ㄱ","ㄲ","ㄴ","ㄷ","ㄸ","ㄹ","ㅁ","ㅂ","ㅃ", "ㅅ","ㅆ","ㅇ","ㅈ","ㅉ","ㅊ","ㅋ","ㅌ","ㅍ","ㅎ" };
String[] joong = { "ㅏ","ㅐ","ㅑ","ㅒ","ㅓ","ㅔ","ㅕ","ㅖ","ㅗ","ㅘ", "ㅙ","ㅚ","ㅛ","ㅜ","ㅝ","ㅞ","ㅟ","ㅠ","ㅡ","ㅢ","ㅣ" };
String[] jong = { "","ㄱ","ㄲ","ㄳ","ㄴ","ㄵ","ㄶ","ㄷ","ㄹ","ㄺ","ㄻ","ㄼ", "ㄽ","ㄾ","ㄿ","ㅀ","ㅁ","ㅂ","ㅄ","ㅅ","ㅆ","ㅇ","ㅈ","ㅊ","ㅋ","ㅌ","ㅍ","ㅎ" };

String keyword = cho[3] + joong[1] + jong[0];
String searchWord = Normalizer.normalize(keyword, Normalizer.Form.NFC);
```


## 신간 도서

URL : http://book.interpark.com/api/newBook.api<br>
Query String : key={인증키}&categoryId={카테고리}&output=json

* 배치 시작할 때 제일 먼저 신간도서 검색을 통해 새로 등록된 책들을 업데이트 해준다.

* 만약 API 결과값의 첫번째 도서가 이미 있는 도서라면 업데이트된 목록이라고 판단하고 종료한다.

* Single Thread


## 검색 조건

* categorId 별로 검색한다.

* 검색된 item이 없으면 다음 작업을 진행한다.

* 하루 검색 제한에 걸렸다면 현재 상태를 파일로 저장하고 종료한다.

* DB에 저장할 데이터 - 저자, 제목, 출판사, 발행일, 책설명, 카테고리ID, 책 이미지 url(large)

* api 검색은 제목, 저자, 출판사를 동시에 검색할 수 없다. 제목 검색 결과를 목록에 뿌려주고 유저가 선택하게 한다.

* 이미지 url은 api 상에서 제공한다.