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
- 휴먼테크에 논문을 제출하기로 결정
    * 삼성 주최, 규모가 큼
    * 기존의 주제 확장 필요
    * 초록 제출 : ~11/9
    * 논문 제출 : ~12/13
    * 발표 : 2017/1/17
- 논문 초록 작성
    * 간단한 개요와 모델 몇 가지를 정리함
    * 내용이 많이 부족하므로 이후 보충 필요
    * 알고리즘 구체화 필요

***

> ## 9/9
- 트렌드 알고리즘 정리
    * 내가 원하는 트렌드란??
        * 사회적 이슈, 유행어(신조어), 인물의 이름 등
        * 일반적으로 사용되는 단어나 대명사 등은 제외
        * 순간적으로 언급 수가 급증하는 것들을 위주로
        * 시간 단위로 갱신되는 트렌드
        * 절대적인 수치가 많다고 트렌드가 되는 것이 아니라 급증하는 수치가 클 수록 트렌드에 가까워짐
    * 내가 얻고 싶어하는 결과는??
        * 처음에는 급변하는 최신 IT 트렌드의 핵심 키워드를 알고 싶어서...
        * 차라리 분야를 IT 에만 국한시키지 말고 전체적으로 본다면??
        * 그렇게 한다면 SNS의 특징 상 일정 분야에서만 트렌드가 발견될 확률이 높음
        * 때문에 트렌드를 검출하는 분야를 세분화함
        * 최근 어떤 단어가 출현하는 횟수가 급증했는지, 같이 언급되는 단어에는 무엇이 있는지
        * 트렌드인 키워드가 어떤 카테고리에 속해 있는지 얻어내는 알고리즘

***

> ## 9/14
- 3.3 A Data-driven Method 파트 일부 번역
- 4 Conclusion 번역
    * 논문을 전체적으로 한 번 훑어본 결과 성능은 A Data-driven Method가 가장 뛰어나지만 대량의 누적된 데이터를 가지고 있어야 함
    * 이는 아직 데이터 수집을 제대로 시작도 하지 않은 현 상황에는 알맞지 않음
    * 따라서 필요한 데이터가 그렇게 많지 않은 **point-by-point Poisson**을 프로젝트의 핵심 모델로 사용하기로 함\
    * github에 있는 소스 코드 분석 필요
- 페이스북 Graph API를 이용하여 게시글과 인기 코멘트 5개를 크롤링하는 프로그램 작업 시작
    * 페이스북 앱을 등록하여 ACCESS_TOKEN을 받음(API 이용시 필수) 
    * 기존에 socialbakers에서 받아왔던 페이스북의 페이지들의 id를 이용하여 게시글 크롤링
    * 아래의 api 구문을 이용하여 페이스북 페이지의 특정 시간부터 올라온 게시글의 본문과 링크, 그리고 좋아요 수가 많은 코멘트 5개를 얻어올 수 있음
`284788688835/?fields=posts.since(1471577006){comments.limit(5){id,like_count,message},link,message,message_tags}`  
    * 대략 아래와 같은 메세지를 받을 수 있음(일부 생략)  
```
{
  "posts": {
    "data": [
      {
        "link": "https://www.facebook.com/KFA/photos/a.10152860778398836.1073741827.284788688835/10154606612708836/?type=3",
        "message": "여러분의 한가위 소원은 무엇인가요? 🌕🙏🏼",
        "id": "284788688835_10154606612708836",
        "comments": {
          "data": [
            {
              "id": "10154606612708836_10154606658368836",
              "like_count": 3,
              "message": "앆ㅋㄱㅋㄱㅋ귀여우어ㅠㅠㅠㅠㅠㅠ아진짜 이 사진 너무좋다ㅠㅠㅠㅠㅠㅜㅜㅜ대한민국 축구 국가대표팀 감사합니다ㅠㅠㅠㅠ진짜 이런 예쁜사진 만들어줘서 고마워용😍 
보름달님, 제 소원은 흥민선수랑 결혼하는거 입니다ㅠㅠㅠㅠ주변에서 다 이루어 질 수 없다고하는데 진짜 보란듯이 제 소원이 이뤄졌움 좋겠어요ㅠㅠ흥민선수와 대한민국 축구 국가대표팀 모두 응원합니당!😝💚💚💚 화이팅! 흥해라 손흥민✊💕"
            },
            {
              "id": "10154606612708836_10154606701323836",
              "like_count": 3,
              "message": "민정 손흥민 감독한테 제대로 예쁨받고 교체안당하고 주전자리잡고 더더 성공하기😂😂😂"
            },
            {
              "id": "10154606612708836_10154606914898836",
              "like_count": 1,
              "message": "서수민 동기되는거 바라지도않아요 물론 그랬으좋겟지만 우리 대학교 붙게해주세요 면접 잘보게해주세요"
            },
            {
              "id": "10154606612708836_10154606846448836",
              "like_count": 1,
              "message": "인천전자랜드엘리펀츠농구단이 이종현 강상재 최준용 허훈중 두명을얻는거랑 포웰선수가다시돌아왔으면 대한민국월드컵축구대표팀이 10월6일키타르전 10월11일이란전이기는모습보고싶습니다 그리고 fc서울이전북현대흘딱한판이라도이기는모습보고싶습니다 피파온라인3유로전설한명얻고싶습니다"
            },
            {
              "id": "10154606612708836_10154606937878836",
              "like_count": 2,
              "message": "9회 연속 월드컵 본선 진출 꼭 할수 있게 해 주세요 다시가자 나가자 싸우자 이기자 승리하자 아자아자가자 가자 대한민국 축구 국가대표팀 슈틸리케 감독님 화이팅!!! 🌕🌕🌕"
            }
          ]
```

***

> ## 9/15
- 위에서 언급한 방법으로도 충분히 원하는 데이터를 얻어낼 수 있지만 이와 같은 요청을 적어도 800번은 반복해야 함
    * Graph API 문서에서 단일 GET 요청에서 여러 노드를 검색할 수 있는 방법을 알아냄
    * 문서내용([참조 문서](https://developers.facebook.com/docs/graph-api/using-graph-api))
```
GET graph.facebook.com
  /?ids=platform,me
이 호출은 다음 개별 API 요청과 동일합니다.
GET graph.facebook.com
  /platform
GET graph.facebook.com
  /me
```
- 여러 시행착오를 겪었지만 결국 결과적으로 해결방법을 찾음(시행착오(위), 해결방법(아래))
```
https://graph.facebook.com/?ids=284788688835/?fields=posts.since(1471577006){comments.limit(5){id,like_count},link}&access_token=183403405424388|P0NKn-DWwcKfNpLB99nfKDLNTH0
https://graph.facebook.com/posts?ids={111668955554282},{284788688835}
```
```
https://graph.facebook.com/?ids=111668955554282,496657243716553,176568119021613,194806033875286,141962659170409,431665770216673,102272326495825,281196138649965,10150097174480584,113968985369946,161344933920283,282560198486122,7144906559,207168969380470,122271421173562,314882591487,113411472062884,144295415698036,198222053563803,210960618957553,121866131216888,102926723088020,204071546359884,188245544527182,190935550953478,130609873649000,416098605075505,178230372316432,131041580292444,152857838107621,315033951845369,167987083242450,214824885202505,261960300603503,182368861838705,227849523977652,176419105710759,269835863087249,289955041017153,657120014400763,112886518755127,130282737031996,154934744601693,143887898965409,215712131799664,237249132994502,100312556835964,692730187404788,181888958532168,319438251423068&fields=posts.since(1473897600){comments.limit(5){id,like_count,message},link,message,message_tags}&access_token=183403405424388|P0NKn-DWwcKfNpLB99nfKDLNTH0
```
- 먼저 https://graph.facebook.com/로 어디에 GET 요청을 할지 지정
    * ?ids={id1}, {id2}... 를 이용하여 어떤 객체에 대한 정보를 요청할 것인지 페이지(노드)의 id를 입력해야 함
    * &fields=... 부분은 객체에서 어떠한 정보를 얻어낼 것인지 명시해야 함
    * &access_token에서 | 앞의 부부은 등록한 페이스북 앱 ID임, 뒤의 내용은 앱 시크릿 코드를 암호화한 것이라고 추측함
    * 위의 request url을 브라우저에 입력하면 json 형태의 데이터를 얻어낼 수 있음(이하 생략), 알아볼 수 없는 글자들은 문자 인코딩 필요
```
{
   "111668955554282": {
      "id": "111668955554282"
   },
   "496657243716553": {
      "posts": {
         "data": [
            {
               "link": "https://www.facebook.com/himart/videos/1179865435395727/",
               "message": "\ubbf8\ubaa8\ub9cc\ud07c \uc0c1\ud07c\ubc1c\ub784\ud55c \uadf8\ub140, \uc18c\uc720\uc9c4\uc758 \uc8fc\ubc29\u2605\n\ud558\uc774\ub9c8\ud2b8 \ud0a4\uce5c\ub300\uc804 \ube44\ud558\uc778\ub4dc \uc2a4\ud1a0\ub9ac~\n\n#\ud558\uc774\ub9c8\ud2b8\uc5d0\uc11c\n#\ub611\uc18c\ub9ac_\ub098\uac8c_\uc900\ube44\ud558\uc138\uc694!#\uc18c\uc720\uc9c4_\ub3c4_\ubc18\ud568\n\n\u261e\ub86f\ub370\ud558\uc774\ub9c8\ud2b8 \ub300\ud55c\ubbfc\uad6d \ud504\ub9ac\ubbf8\uc5c4 \ud0a4\uce5c\ub300\uc804\n\u2714\uae30\uac04 : 2016.09.02(\uae08) ~ 2016.09.26(\uc6d4)",
               "id": "496657243716553_1179865435395727"
            },
            {
               "link": "https://www.facebook.com/himart/photos/a.497185556997055.1073741827.496657243716553/1179853945396876/?type=3",
               "message": "\ubc14\ub78c\ucc98\ub7fc \uc2a4\uccd0\uac00\ub294\n\ud754\ud55c Promise\uac00 \uc544\ub2c8\uae38\u2026\u2605\n\n\ub0b4 \uc790\uc2e0\uacfc \uc9c0\ud0ac \uc218 \uc5c6\ub294 \uc57d\uc18d of \uc57d\uc18d\uc740?\n\n#\uc544\ubb34\ub9ac_\ub2e4\uc9d0\ud574\ubd10\ub3c4\n#\ubafc\ube44\uc6b0\uc2a4\uc758_\ub760",
               "id": "496657243716553_1179854048730199",
               "comments": {
                  "data": [
                     {
                        "id": "1179854048730199_1184729821575955",
                        "like_count": 0,
                        "message": "#\ud558\uc774\ub9c8\ud2b8 #\ubc14\ub78c\ucc98\ub7fc\uc2a4\uccd0\uac00\ub294\ud754\ud55c\uc57d\uc18d #\ub0b4\uc790\uc2e0\uacfc\uc9c0\ud0ac\uc218\uc5c6\ub294\uc57d\uc18d #\uc544\ubb34\ub9ac\ub2e4\uc9d0\ud574\ubd10\ub3c4 #\ubafc\ube44\uc6b0\uc2a4\uc758\ub760 \ud558\ub098\ub9cc\uba39\uace0\uadf8\ub9cc\uba39\uc5b4\uc57c\uc9c0\ub9e8\ub0a0\ud558\ub294\ub370 \uc774\uc81c\uba39\ub294\uac70\uc5d0\uc190\ub300\uc9c0\uc54a\uaca0\uc5b4\u3160\u3160 \uc784\ud604\ucca0 \ub3c4\uc640\uc918"
                     },
                     {
                        "id": "1179854048730199_1184893451559592",
                        "like_count": 0,
                        "message": "\uae40\uc218\ud76c \ud06c\uc544\ud558\uba74\uc11c \ud558\ub098\ub9cc\uba39\uace0 \uc774\ub530 \uc0b0\ucc45\uac00\uc57c\uc9c0\u314e\u314e\u314e\ud06c\uc544 \ud55c\ud310\ub9cc\ud558\uace0 \uacf5\ubd80\ud574\uc57c\uc9c0 \uc544 \ub208\uc544\ud504\ub124 \uc2ed\ubd84\ub9cc \uc26c\ub2e4 \uacf5\ubd80\ud574\uc57c\uc9c0"
                     },
                     {
                        "id": "1179854048730199_1184736311575306",
                        "like_count": 0,
                        "message": "\uc2ac\uae30 \ud06c\uc544\ub97c\ud558\uba74\uc11c \ud558\ub098\ub9cc\uba39\uace0 \ub0b4\uc77c\uc6b4\ub3d9\ud558\uc790.\n\uc544 \ud06c\uc544\ud55c\ud310\ub9cc \ub354\ud558\uace0 \ub044\uc790 \uc544\uacf5\ubd80\ud560\uc2dc\uac04\uc774\ub124 \uc2ed\ubd84\ub9cc \ub354\uc26c\uace0 \uacf5\ubd80\ud574\uc57c\uc9c0"
                     },
                     {
                        "id": "1179854048730199_1184812521567685",
                        "like_count": 0,
                        "message": "\ub531 10\ubd84\ub9cc \uc624\ubc84\uc6cc\uce58 \ud558\uba74\uc11c \uc26c\uc5b4\uc57c\uc9c0.."
                     },
                     {
                        "id": "1179854048730199_1184895158226088",
                        "like_count": 0,
                        "message": "\uc804\ubd80\ub2e4\u314b\u314b"
                     }
                  ]
```

***

> ## 9/16
- 자연어 라이브러리를 이용하여 크롤링한 데이터에서 키워드를 얻어내야 함
    * 참고 자료 : [파이콘 발표 ppt](https://www.lucypark.kr/slides/2014-pyconkr/#1), [korean stop words](http://www.ranks.nl/stopwords)
    * stop words란 일반적으로 자주 사용되는 형태소, 어구 등을 말하며 이러한 것들은 트렌드 분석에서 제외되어야 함(추후 추가 예정)
    * 파이썬에는 NLP(National Language Processing, 자연 언어 처리)를 지원하는 NLTk라는 라이브러리가 있음
    * 하지만 이는 영어를 기준으로 만들어졌기 때문에 한글로는 불가능
    * KoNLPy라는 라이브러리 지원([github 주소](https://github.com/konlpy/konlpy))
    * 페이스북에서 사람들이 작성한 글에서 형태소 분석을 통해 키워드의 카운트 등을 알아낼 수 있음

***

> ## 9/17
- 데이터 수집 로직을 간단하게 구현해보았으니 데이터 분석을 해보자
    * [Gnip-Trend-Detection](https://github.com/jeffakolb/Gnip-Trend-Detection)을 참고하기로 함
    * 코드 예제를 실행해보기로 함(bash shell 필요, README.md 참고)
- 아래 내용은 실제 예제를 실행해본 것임

`
    1. 먼저 적절하고 크기가 균등하게 된 기간 단위를 얻기 위해서` [rebin](https://en.wiktionary.org/wiki/rebin) `스크립트를 사용한다. 2시간 기간 단위를 이용하여 example 디렉터리에 아웃풋 값을 넣어보자.
`
```
cat example/example.csv | python trend_rebin.py -c example/config.cfg > example/scotus_rebinned.csv  

- 파이프 연산자는 간단하게 설명하면 파이프 연산자 왼쪽의 표준출력 값을 우측 명령어의 표준입력으로 얻어옴  
- 여기서 > 기호는 python trend_rebin.py -c example/config.cfg 의 출력 값을 example/scotus_rebinned.csv라는 파일로 저장하겠다는 의미임  
(원문에는 python 명령어가 없었지만 그대로 실행하면 오류 발생, 임의로 넣었지만 정상적으로 구동함)
```
`
    2. 다음으로 우리는 re-binned 된 데이터를 기반으로 분석 스크립트를 실행할 것이다. 모든 모델링 명세는 config file 안에 있다는 것을 명심하자.
`
```
cat example/scotus_rebinned.csv | python trend_analyze.py -c example/config.cfg > example/scotus_analyzed.csv  

Traceback (most recent call last):
  File "trend_rebin.py", line 14, in <module>
    from gnip_trend_detection.analysis import rebin
  File "C:\Users\SeungWoo_2\Desktop\AnalysisTrend\Gnip-Trend-Detection-master\gnip_trend_detection\analysis.py", line 16, in <module>
    import matplotlib.pyplot as plt
  File "C:\Python27\lib\site-packages\matplotlib\pyplot.py", line 29, in <module>
    from matplotlib.figure import Figure, figaspect
  File "C:\Python27\lib\site-packages\matplotlib\figure.py", line 36, in <module>
    from matplotlib.axes import Axes, SubplotBase, subplot_class_factory
  File "C:\Python27\lib\site-packages\matplotlib\axes\__init__.py", line 4, in <module>
    from ._subplots import *
  File "C:\Python27\lib\site-packages\matplotlib\axes\_subplots.py", line 10, in <module>
    from matplotlib.axes._axes import Axes
  File "C:\Python27\lib\site-packages\matplotlib\axes\_axes.py", line 14, in <module>
    from matplotlib import unpack_labeled_data
ImportError: cannot import name unpack_labeled_data
```
    3. 결과를 보기 위해서, 분석 이후에 plotting 스크립트에서 모두 패키징 된 plotting을 실행해보자
```
cat example/scotus_analyzed.csv | python trend_plot.py -c example/config.cfg
```
**오류 해결**
- [참조 링크](http://stackoverflow.com/questions/33720656/python-2-import-error-cannot-import-name-unpack-labeled-data)
- 혹시나 하는 심정으로 matplotlib을 업그레이드 하였더니 정상적으로 실행됨
```
pip uninstall matplotlib
pip uninstall matplotlib
pip install --upgrade matplotlib
```
- 위의 예제에서 ~~오류가 발생하여~~ 소스 코드를 분석해보기로 함
    * 모듈 : [logging 모듈](http://gyus.me/?p=418), [ConfigParser 모듈](http://flowerykeyboard.tistory.com/8)
    * 약간 낯선 개념들이기는 하지만 오픈 소스에서 유용하게 쓰이니 알아두자

***

> ## 9/20
- 중소기업융합학회 논문 준비
    * 10/3 까지 논문 2장의 내용을 준비, 대충 어떤 느낌인지
    * 10/20 까지는 논문 6장 준비 완료
    * 논문은 구체적인 코드보다는 방향성 제시(~한 방법으로 분석을 해보았고 ~한 결과를 얻어낼 수 있었다. 아마 이렇게 하면 ~처럼 할 수 있을 것이다 등)
    * 시각적 자료(그림, 차트 등 8개 정도)를 적극적으로 활용

***

> ## 9/22
- Gnip-Trend-Detection 소스 코드 분석 중
    * 디렉터리 구조는 아래 사진을 참고
    * gnip_trend_detection
        * rebin.py : 시계열 데이터를 원하는 시간 간격으로 통합(예를 들면 한 시간 간격의 시계열 데이터들을 두 시간 간격의 데이터로 변환함)
        * analysis.py : rebin 된 데이터들을 모델을 통해 eta 값을 얻어냄
        * model.py : 트렌드 분석 모델들을 구현한 코드(LinearRegressionModel, WeightedDataTemplates, DistanceMeasures), 모델들의 공통적인 함수로는 이전 데이터를 통해 분석값을 얻어내는 update(), 최종 결과를 출력 또는 반환하는 get_result()가 있음
    * config.cfg : 프로그램을 실행할 때 필요한 설정 파일로 데이터 분석 범위, 모델 종류, 모드, 모델 설정 등이 있음(애당초 이 파일이 인자로 전달되지 않으면 프로그램에서 오류가 발생함)
    * trend_rebin.py : 수집된 데이터를 rebin 할 때 사용, 핵심 알고리즘은 gnip_trend_detection에 있음
    * trend_analyze.py : rebin된 데이터를 이용하여 트렌드 분석을 할 때 사용, 핵심 모델 및 알고리즘은 gnip_trend_detection에 있음
    * trend_plot.py : 수집 및 분석된 데이터를 기반으로 그래프 출력 및 이미지 저장을 할 때 사용
    * 이후 간단한 로직 같은 경우에는 소스 코드에 첨부한 주석을 참고
    * 트렌드 분석 핵심 알고리즘 및 모델은 추후 추가 예정
![image](https://cloud.githubusercontent.com/assets/16646208/18772165/a059f1f8-817f-11e6-96dc-8f82a087bb3b.png)

***

> ## 9/23
- 