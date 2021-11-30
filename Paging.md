<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144005687-8eafc681-ee25-455c-97a7-86da09030466.png" width = "600px"></p>

> 그물잠🐟 은 성능, 메모리, 비용 적인 측면을 고려하여 Paging을 구현하였습니다.
> 

### 🤷‍♂️ Why Paging?

- 피드 데이터 전체를 한번에 요청하여 가져오는 경우, 아래와 같은 문제가 있었습니다.
    - 데이터 요청 후, 과도한 대기 시간
        
        ⇒ 속도가 느린 파이어베이스로 인해 15개의 데이터 요청에도 2초의 로딩시간이 필요함
        
    - 메모리, 데이터(네트워크) 손해
        
        ⇒ 끝까지 피드를 보는 경우를 제외하면, 필요이상의 메모리와 데이터가 소모됨
        
    - 시스템에 필요이상의 부하
        
        ⇒View, ViewModel, Model 각 층 사이에서 전체 데이터를 주고 받음.
        
- 위와 같은 문제를 해결하고자, 데이터를 필요할 때 마다 나눠서 요청하는 Paging을 구현하였습니다.

### 🤷‍♂️ Why Paging3 Library?

- 저희 팀은 Paging을 구현하기위해 2가지 방법을 고려하였습니다.
    1. Scroll 리스너를 통한 paging 커스텀 구현
    2. Paging3 라이브러리 사용
- 2가지의 방법 중 아래와 같은 장점을 가진 Paging3 라이브러리를 사용하였습니다.
    - 요청 중복 제거 기능 제공
    - 마지막 스크롤에서 어댑터가 데이터 자동 요청
    - 재시도 및 새로고침 기능 지원
    - Coroutine  및 flow 지원

<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144005575-5da69ae3-e29b-41ba-854c-d7241b269bf0.png"></p>