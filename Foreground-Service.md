<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144003942-67ab6ed5-21a9-4da7-acf1-ec9488599453.png" width="800px"><p/>

> 그물잠🐟 은 어플이 종료되어도 스톱워치 실행이 유지되고, 사용자와 상호작용 할 수 있도록 Foreground Servicie를 사용하였습니다
> 

### 🤷‍♂️ Why Foreground Service?

- 낚시타임 기록(스톱워치) 기능에서 아래와 같은 요구사항(기획)이 있었습니다.
    - 실행중인 기능이 어플이 종료되어도 계속 실행되기
    - 어플이 종료되어도 Notification(알림)을 통해 계속해서 사용자에게 정보를 주기
    - Notification을 통해 어플을 다시 실행하기
    - 어플이 실행되면 Service를 종료하고, 어플에서 이어서 기능을 실행하기
- 위의 요구사항을 구현하기 위해 Foreground Service를 사용하였고, 아래와 같은 흐름으로 구현하였습니다.

<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144003898-18ff1d12-9b15-47a2-9907-064b86693638.png" width="800px"><p/>

### 🤷‍♂️ Develop detail

- 어플이 종료되어도 서비스에서 스톱워치가 이어서 실행됩니다.
    - 어플 종료시 Foreground Service를 실행시키고, 인텐트로 시간을 전달합니다.
- Notification에서 현재 스톱워치 시간을 확인할 수 있고, 터치를 통해 어플을 실행할 수 있습니다.
    - Notification을 터치하면 Pending Intent로 어플을 실행합니다.
- 어플이 다시 실행되면, 서비스가 종료되고 어플에서 스톱워치가 이어서 실행됩니다.
    - 어플 시작시 서비스를 종료하고, 서비스의 스톱워치 시간을 어플에게 브로드캐스팅 합니다.