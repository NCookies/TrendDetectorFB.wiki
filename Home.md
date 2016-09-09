# 작업일지

## Description
- 페이스북에서 인기가 많은 페이지의 포스트와 댓글에서 키워드를 파싱하여 최근 자주 사용되는 단어들을 알아낸다
- 좋아요의 절대적인 수치가 아니라 최근 일주일 동안의 증가량에 따라서 표본을 정한다
- 페이스북 전체가 아닌 자신의 계정을 기준으로 자주 보이는 키워드를 얻어낸다
- 위의 데이터를 기반으로 사용자에 맞는 페이지를 추천해준다

***

> ## 8/24
- 첫 번째 기능을 만들 때 표본의 대상이 되는 페이지들은 좋아요 수가 절대적으로 많다고 선택되는 것이 아니라 최근 일주일 또는 일정 기간 동안 늘어난 좋아요 수를 기준으로 한다.
- 트렌드 알고리즘 조사
```
v2-v1/t or dv/dt
We can consider v1 to be initial likes/votes/count-of-comments per hour and v2 to be current "velocity" per hour in last 24 hours?
This is more like a question than an answer, but seems it may just work. Any content with highest acceleration will be the trending topic...
=========================================================================================================================
 log-likelihood-ratios
=========================================================================================================================
probably a simple gradient of topic frequency would work -- large positive gradient = growing quickly in popularity.
=========================================================================================================================
1. Low-pass filter, or any other spectral analysis technique, and use the low frequencies to determine trend.
2. Linear regression (time/value) to find "r" (the correlation between time and the value).
3. Moving average of last "n" samples. If "n" is large enough this is my favorite as many times this is sufficient, and is very easy to code. It's a sort of approximation to #1 above.
```

***

> ## 8/25
- 키워드를 파싱할 때 포스트가 너무 많은 경우에는 좋아요가 많은 포스트와 인기 댓글을 대상으로 한다
- 파싱할 요소는 글 제목, url, 태그, 본문, 인기 댓글 등이다
- **socialbakers에서 얻어야 할 정보**  
    1. 카테고리 별로 TOP 100의 페이지
    2. 위의 페이지를 기반으로 지난 일주일 동안 좋아요를 누른 사람이 가장 많이 늘어난 페이지의 순으로 가중치를 설정
    3. 가중치에 따라 페이지의 feed에서 언급되는 키워드들의 가중치도 결정됨
    4. 즉, 페이지 A, B 가 있고 A가 B보다 가중치가 클 때, 각각 다른 키워드가 똑같은 횟수 만큼 언급되더라도 A에서의 키워드가 더 중요함
    5. 페이지에서 파싱하는 포스트는 하루 또는 일주일 내로 올라온 것으로 제한함(경우는 더 늘어날 수 있음)

***

> ## 8/26
- socialbakers 파싱
    * 자체적으로 페이스북에서 원하는 기준으로 페이지 랭킹을 얻는 것은 힘들고 시간이 오래 걸릴 것이라고 생각함  
    => socialbakers라는 통계 및 솔루션 제공 사이트에서 무료로 볼 수 있는 페이스북 통계를 파싱하기로 함
    * 처음에는 git에 있는 소스로 가져다 쓰려고 하였지만 오래된 코드라서 현재의 웹 페이지에 맞지 않음 => 직접 웹을 뜯어봐야 함
    * https://www.socialbakers.com/statistics/facebook/pages/local/south-korea/sport/page-1-5/
    * 페이스북 통계 페이지의 로컬 팬, 한국에서 카테고리는 스포츠, 그리고 보이는 순위는 1-5
    * 만약 TOP 100을 얻고 싶다면 맨 뒤의 url을 page-1-5, page-6-10 으로 두 번  얻어야 한다(한 번에 50개씩만 보임)
- 페이스북 페이지 TOP 100에서 얻어야 할 정보는 페이지를 좋아요한 팬 수, 1주일 간 팬 변화량, 1달 간 팬 변화량임
- 3가지 요소를 똑같이 취급하는 것이 아닌 1주일 간 팬 변화량, 1달 간 팬 변화량, 팬 수의 순으로 가중치를 부여함
- facebook graph api
    * 최근 일주일 동안의 페이지에서 인기 댓글 얻기  
`page_id/?fields=posts.since(1471577006){comments.limit(5){id,like_count},link}`

***

> ## 8/28
- 페이스북 페이지 랭킹에 따라 가중치를 부여하기 위해서 자료를 찾아봄
    * 그에 따라 AHP 라는 기법을 발견함
    * 설문조사를 분석하기 위해서 파생된 것으로 주관적인 것을 객관적인 수치로 바꾸어주고, 수학적인 증거도 있음
    * 그 중 대표적인 것은 쌍대비교로 서로 다른 의견이나 대안들을 두개씩 비교하여 우선순위를 결정하는 방법임
    * 하지만 이 방법이 내가 부여하려는 가중치를 설정할 때 과연 적합한지 의문이 들었고, 만약 비교를 한다고 해도 그 가중치를 어떻게 적용할 것인지 잘 모르겠음
    * 결론은 우선 가중치를 적용하는 것은 **보류** 하고 TOP 100의 페이지 id를 얻어 그래프 api를 통해 파싱하기로 함
- log-likelihood-ratios

***

> ## 8/29
- 트위터의 트렌드를 분석하고 알고리즘을 설계한 논문
    * 링크 참조  [https://blog.twitter.com/2015/trend-detection-social-data](https://blog.twitter.com/2015/trend-detection-social-data)
    * 자세한 내용은 [여기에](https://github.com/jeffakolb/Gnip-Trend-Detection/raw/master/paper/trends.pdf)

***

> ## 9/2
- 논문 작성 내용
    * 참고 논문은 어떤 내용인가?
    * 트렌드의 키워드를 어떻게 추출할 것인가?
    * 만약 키워드의 형태가 조금씩 바뀌지만 같은 뜻이라면?? 유사도?? 토픽??
    * 얻은 키워드를 어디에 사용할 것인가?
    * Mean Shift 같은 모양은 신조어?? 일정하게 가다가 갑자기 상승, 그리고 다시 일정하게
    * 미국의 가장 큰 도서관에서 모든 책을 스캔 -> 자주 사용하는 단어를 분석(어떤 시대에는 어떤 단어가 많이 사용되었고 그것이 그 당시의 트렌드가 아닌가?)
    * 9/9 까지 한글 8페이지 분량으로 간단하게 작성
- socialbakers 파싱 프로그램 구현 시작

***

> ## 9/3
- 저녁 이후부터 코딩을 시작했지만 beautiful soup를 오랜만에 사용해봐서 시행착오를 많이 겪음

***

> ## 9/4
- 파싱 프로그램 완성
    * soicalbaker에서 제공하는 모든 카테고리에 대하여 TOP 100의 페이지를 파싱한 후 csv 형식으로 저장함
    * 프로그램은 정상적으로 작동하지만 시간이 너무 오래 걸림(20~30분 정도?)
    * 아마 파일 입출력이 빈번히 일어나서 그런 듯 -> 로직 수정 필요
    * 파싱을 시작한 시간과 마친 시간을 새로운 파일을 만들어 표기해야 함
    * 시행착오
        * beautiful soup에서 태그로부터 속성 값을 얻어올 때에는 (tag).attrs.get('attribute_name')의 방식으로 해야 함
        * csv에 데이터를 입력하려고 할 때 유니코드 관련 에러가 발생함. 그렇지만 기본적으로 내장된 csv 모듈에서는 이를 해결하기 귀찮고 어려워 unicodecsv 라는 외부 모듈을 사용함
        * 이후 참고 사항은 git에 올려져 있는 소스를 참고할 것.

***

> ## 9/6
- gnip 의 트위터 트렌드 논문을 눈으로 읽다가 한 번 훑고나니 기억에 남는 것이 없어 직접 번역해서 글을 쓰기로 함
    * 번역한 부분 : 3  Brief Survey of Analytical Approaches
    * 간단요약 : 성능 지수를 나타내는 η, 클 수록 트렌드일 가능성이 높아짐

***

> ## 9/7
- point-by-point Possion model 파트를 번역함
    * 일반적으로 트윗 같은 예상되는 수가 일 때, 주어진 시간 창에서 관측된  “#scouts” 트윗의 가능성이 P인 푸아송 분포를 따름
    * 이 모델은 빠르고 구현하기 쉬우며, 설명하기에도 어렵지 않다

***

> ## 9/8
- 휴먼테크에 논문을 제출해보기로 결정
        * 삼성 주최, 규모가 큼
        * 기존의 주제 확장 필요
- 논문 초록 작성
        * 간단한 개요와 모델 몇 가지를 정리함
        * 내용이 많이 부족하므로 이후 보충 필요
        * 알고리즘 구체화 필요
