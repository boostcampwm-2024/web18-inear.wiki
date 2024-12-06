
![image](https://github.com/user-attachments/assets/d08a1bb8-31d9-4639-b755-38745c997a95)

<div align="center" style="display: flex;">

<br>

### link

<a href="https://befitting-stock-c1b.notion.site/inear-139510ea038e8029ac9df235d635b474?pvs=74" width="36"><img src="https://github.com/user-attachments/assets/8c1e0460-66bd-4816-92b4-9276f0626fec" width="48"></a> &nbsp;
<a href="https://www.figma.com/design/67VbghdrhjZ3PbdBkBW3wK/inear?node-id=0-1&t=eOXsIKyRb4t5N69P-1"><img src="https://github.com/user-attachments/assets/ebfab3e8-bb91-4e47-a0a2-2abe180d0dad" width="48"></a>

</div>


## 🎵 inear 프로젝트 개요

iNear는 팬들끼리 좋아하는 아티스트의 신규 앨범을 함께 공감하는 서비스입니다

사용자는 앨범 발매 시간에 맞춰 열리는 세션에서 좋아하는 아티스트의 노래를 실시간으로 듣고,  
같은 팬들과 함께 서로의 감상평을 실시간 채팅으로 함께 공유하며 즐거운 추억을 보낼 수 있습니다.

## 🔔 유저 페르소나

아무래도 많은 최초공개 스트리밍 플랫폼들은 사진 혹은 동영상과 같은 시각적인 미디어를 주 매개체로 사용을 하다보니  
노래 위주의 앨범 단위로만 작업하는 아티스트, 그리고 그들의 팬들을 위한 소통의 창구가 부족하다고 생각을 하였습니다.

iNear는 기존의 소통의 창구가 적었던 장르의 아티스트를 팔로우하고 있던 팬들을 위한 소통의 장입니다.  
같은 취향을 공유하는 사람들과 함께 좋아하는 아티스트의 앨범 발매 당일날을 더 풍성하게 만들어보세요.

## 🚀 핵심 기능

### 실시간 앨범 스트리밍 
> inear는 아티스트의 신규 앨범을 실시간으로 청취할 수 있습니다
- 신규 앨범 발매 3일 전, 홈페이지에 세션 배너가 공개됩니다
- 발매 시간이 되면 모든 참여자가 함께 신곡을 감상하는 라이브 세션이 시작됩니다
- 세션에 참여한 팬들과 실시간으로 같은 곡을 들으며 소통할 수 있습니다

### 실시간 채팅방에서 소통
> inear는 앨범 청취를 하면서 다른 사용자들과 소통할 수 있습니다
- 같은 팬들끼리 서로 실시간 채팅으로 의견을 나눌 수 있습니다
- 앨범 스트리밍을 하면서 가장 좋은 노래에 유저들이 실시간으로 투표를 진행할 수 있습니다 


## 기술적 도전

### FE
- ### ❗ [앨범 전체를 스트리밍한다고? (with HLS)](https://github.com/boostcampwm-2024/web18-inear/wiki/%F0%9F%9A%80-%EC%95%A8%EB%B2%94-%EC%A0%84%EC%B2%B4%EB%A5%BC-%EC%8A%A4%ED%8A%B8%EB%A6%AC%EB%B0%8D%ED%95%9C%EB%8B%A4%EA%B3%A0%3F-(with-HLS))
  - ❓ 앨범에 있는 여러 노래들을 스트리밍해줘야하는데, 클라이언트에서 처리해야할까?
  - ✔ HLS 작동 방식에 대해 정리해보자!

- ### ❗ [렌더링 범인은 하나!](https://github.com/boostcampwm-2024/web18-inear/wiki/%F0%9F%9A%80-%EB%A0%8C%EB%8D%94%EB%A7%81-%EB%B2%94%EC%9D%B8%EC%9D%80-%ED%95%98%EB%82%98!)
  - ❓ 왜 채팅을 치면 스트리밍 컴포넌트가 렌더링이 될까?
  - ✔ React Dev Tools로 확인해보자!
* * *

### BE


- ### ❗ [도커와 nginx의 사용기](https://github.com/boostcampwm-2024/web18-inear/wiki/%F0%9F%9A%80-%EB%8F%84%EC%BB%A4%EC%99%80-nginx%EC%9D%98-%EC%82%AC%EC%9A%A9%EA%B8%B0)
  - ❓ 다양한 도커 컨테이너가 사용된 프로젝트에서 트래픽 관리를 어떻게 효율적으로 할 수 있을까?
  - ✔ docker-compose와 nginx proxy pass를 통해 디테일한 관리를 하자!

- ### ❗ [HLS로 음악 주고 받기](https://github.com/boostcampwm-2024/web18-inear/wiki/%F0%9F%9A%80-HLS%EB%A1%9C-%EC%9D%8C%EC%95%85-%EC%A3%BC%EA%B3%A0%EB%B0%9B%EA%B8%B0)
  - ❓ 어떻게 음악 스트리밍을 구현할 수 있을까?
  - ✔ `HLS` 프로토콜을 한 번 사용해보자!

- ### ❗ [Socket.io 최(강)적화](https://github.com/boostcampwm-2024/web18-inear/wiki/%F0%9F%9A%80-Socket.io-%EC%B5%9C(%EA%B0%95)%EC%A0%81%ED%99%94)
  - ❓ 소켓 연결에 관해서 불필요한 리소스가 존재하는 것 같다.
  - ✔ handshaking 방법을 다르게 구현해보자!

- ### ❗ [소켓 부하 테스트의 필요성](https://github.com/boostcampwm-2024/web18-inear/wiki/%F0%9F%9A%80-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8%EB%A5%BC-%ED%95%B4%EB%B3%B4%EC%9E%90)
  - ❓ 구현한 소켓 환경이 트래픽이 몰려도 잘 작동될까?
  - ✔ `artillery` 툴을 사용해서 테스트 해보자!

- ### ❗ [코드의 안정성을 높이기 위해 테스트코드를 작성해보자](https://github.com/boostcampwm-2024/web18-inear/wiki/%EC%BD%94%EB%93%9C%EC%9D%98-%EC%95%88%EC%A0%95%EC%84%B1%EC%9D%84-%EB%86%92%EC%9D%B4%EA%B8%B0-%EC%9C%84%ED%95%B4-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%BD%94%EB%93%9C%EB%A5%BC-%EC%9E%91%EC%84%B1%ED%95%B4%EB%B3%B4%EC%9E%90)
  - ❓ 코드의 안정성을 어떻게 확인하고 유지할 수 있을까?
  - ✔ integration 테스트를 진행해보자!

## 💻 시스템 아키텍처

![image](https://github.com/user-attachments/assets/2f33a1b6-e989-4e6c-b580-f93bf3f7e0b3)


### higher architecture

![image](https://github.com/user-attachments/assets/c8f4d96d-487f-4a20-a9f3-702883d25320)


### deploy architecture

```mermaid

%% graph TD
flowchart 
    %% Main Components
    GH[(GitHub)]
    GA[(GitHub Actions)]
    HUB[(Docker Hub)]
    NC[ncloud]
    NGINX[NGINX]
    
    %% Deployment Flow
    GH -->|PR & Push| GA
    GA --> CLIENT(client file build)
    GA -->|server Image Push| HUB
    GA -->|dist scp| NC
    GA -->|SSH| NC
    HUB -->|Image Pull| NC

    NC -->|run| CHECK{deploy.sh}
    NC -->|dist file update & change| DIST_BLUE[Dist-New]
    CHECK -->|if Green server already running| BLUE[New Server Compose]
    BLUE -->|build & health check| BLUE_SERVER[(New Server:3000)]
    
    NGINX -->|nginx root path update| DIST_BLUE
    NGINX -->|server port change| BLUE_SERVER
    CHECK -->|if sub server healthy, stop and remove existing server| GREEN_SERVER[(Already running Server:3000)]
    
    %% Nginx Reload
    CHECK -->|nginx reload| NGINX

    %% Styling
    classDef github fill:#000000,stroke:#000000,color:#FFFFFF
    classDef hub fill:#0DB7ED,stroke:#0DB7ED,color:#FFFFFF
    classDef nginx fill:#019639,stroke:#009639,color:#FFFFFF
    classDef server fill:#1F1F1F,stroke:#1F1F1F,color:#FFFFFF
    classDef NC fill:#31D494, stroke: #31D494, color: #FFFFFF


    class GH github
    class HUB hub
    class NGINX nginx
    class BLUE_SERVER,GREEN_SERVER server
    class NC NC
```