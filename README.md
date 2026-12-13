# 사이트 이름
날씨네(Nal-cine)
- 한 줄 소개 : 날씨의 상태: 현재 기온, 체감 기온, 풍속을 확인해 그에 맞는 영화 찾을 수 있는 웹페이지
- 만든 사람 : 박세준(nazign)
- 사이트 주소 : https://nazign.github.io/web-final/
- 저장소 주소 : https://github.com/nazign/web-final
- Velog 글 : https://velog.io/@nazign/
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css | API 요청을 통해 TMDB에서 현재 상영 중인 영화 20개를 불러온다. 검색, 정렬, 찜 기능을 제공하고 포스터와 평점을 보여줍니다. |
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | API 요청을 통해 작일까지 기준 박스오피스 리스트를 불러오고 TMDB 포스터 이미지를 가져와 순위 변동, 누적 관객, 개봉날짜를 보여줍니다. |
| 상세 | detail.html, detail.js, detail.css | 영화의 세부사항(상영 시간, 평점, 개요, 장르, 개봉일)을 보여줍니다. |
| 플러스원 | pages/nazign/ | OpenWeatherMap API를 사용해 현재 기온, 체감 기온, 풍속, 날씨 상태, 도시 이름을 보여줍니다. |

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB | TMDB | https://api.themoviedb.org/3/movie/now_playing?api_key=KEY&language=ko-KR | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 | https://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=KEY&targetDt=YYYYMMDD | KOBIS_KEY | 박스오피스 |
| OpenWeatherMap | OpenWeatherMap | https://api.openweathermap.org/data/2.5/weather?q={city}&appid=KEY&lang={lang}&units=metric | Open_weather_map_KEY | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 | 완성 | index.html을 열면 loadNowPlaying()이 실행되어 TMDB movie/now_playing(region: "KR") 목록을 불러와 카드(.board)에 렌더링하고 총 편수(#count)를 표시합니다. |
| 2 요청을 바꾸는 검색 | 완성 | index.html의 검색 입력창에 검색어를 입력하고 Enter를 누르면 loadSearch(keyword)가 TMDB search/movie 요청을 보내 결과를 갱신하고, 빈 값으로 Enter를 누르면 다시 상영 중 목록을 불러옵니다. |
| 3 정렬 2가지 | 완성 | 정렬 선택 상자(#sort)에서 평점순(rating), 최신 개봉순(date), 제목 가나다순(title)을 변경하면 refresh()가 호출되어 sortBy 기준으로 카드 목록을 다시 정렬해 그립니다. |
| 4 상세 두 번째 호출(목록에 없던 정보 2개) | 완성 | 카드를 열면 detail.js에서 loadDetail()이 호출되어 장르, 상영시간, 평점, 포스터를 표시합니다. |
| 5 찜과 찜 모두 지우기 | 완성 | 카드의 ♥(.like) 버튼을 눌러 찜 상태를 토글하면 liked 배열이 갱신되고 localStorage(final-liked)에 저장되며 찜 개수가 바뀝니다. 찜 모두 지우기(#clearLiked) 버튼을 누르면 찜 목록이 비워지고 저장된 값도 초기화됩니다. |
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 | 완성 | boxoffice.html을 열면 loadBoxOffice()가 어제 날짜(yesterday()) 기준 KOBIS 일별 박스오피스를 불러와 순위(#boxoffice)를 그린 뒤, matchPosters(movies)가 findPoster(m)로 개봉연도가 같은 TMDB 영화를 찾아 .bo-poster에 포스터 이미지를 채웁니다. |
| 플러스원 페이지(키가 필요한 API) | 완성 | OpenWeatherMap API를 이용해 원하는 도시 이름을 입력하면 현재 기온, 체감 기온, 풍속, 날씨 상태를 보여줍니다. |
| 도전 과제(했다면 이름) | 없음 | |

## 주고받은 페이지
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| jabcho7 | https://github.com/jabcho7/web-final/pull/1  |
| kimkisongasd7-droid | https://github.com/kimkisongasd7-droid/web-final/pull/4 |
| nan041768-ui | https://github.com/nan041768-ui/web-final/pull/1 |
| lunar3827 | https://github.com/Lunar3827/web-final/pull/7 |
| binbin-ai | https://github.com/binbin-ai/web-final/pull/7 |

받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| jabcho7 | 근처 영화관 조회 | https://github.com/nazign/web-final/pull/1 |
| kimkisongasd7-droid | 애니북 아카이브 | https://github.com/nazign/web-final/pull/2 |
| nan041768-ui | 과몰입보드 | https://github.com/nazign/web-final/pull/3 |
| 030-4aud | SNS 인증 | https://github.com/nazign/web-final/pull/5 |
| binbin-ai | 개봉일에 어떤 사건이? | https://github.com/nazign/web-final/pull/8 |

## 첫 사용자 의견과 고친 것
- 받은 의견 3줄 : 없음
- 고친 것 1개 : 없음

## 생성형 AI 사용 내역 (없으면 "없음")
- 날짜, 질문 요지, 답변 요약, 채택 여부, 관련 파일 : 질문 요지
1. const로 선언한 변수를 직접적으로 변경하지 않고 class 이름이나 추가 등 다른 행위를 할 때 충돌하지 않는가에 대해 질문함. -> 직접적인 접근을 제외하고 가능하다는 답변을 받음
2. 검색어가 있다면 encodeURIComponent로 어떻게 감싸는가? -> 사용자가 입력한 검색어, 특수문자, 한글, 공백 등등 섞일 수 있는 값들에 encodeURIComponent(값) 사용
3. fork를 잘못해 수정하려면 어떻게 해야 하는가 질문함. -> 자신의 레포지토리에서 setting을 들어가 delete repository를 누르고 다시 하면 된다는 답변을 받음
