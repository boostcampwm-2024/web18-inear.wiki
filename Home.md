  
<img width="1600" alt="기본 배너" src="https://github.com/user-attachments/assets/a3969a94-850e-4a41-b588-d05f4386f752">


<div align="center" style="display: flex;">

<a href="https://befitting-stock-c1b.notion.site/inear-139510ea038e8029ac9df235d635b474?pvs=74" width="36"><img src="https://github.com/user-attachments/assets/8c1e0460-66bd-4816-92b4-9276f0626fec" width="36"></a> &nbsp;
<a href="https://www.figma.com/design/67VbghdrhjZ3PbdBkBW3wK/inear?node-id=0-1&t=eOXsIKyRb4t5N69P-1"><img src="https://github.com/user-attachments/assets/ebfab3e8-bb91-4e47-a0a2-2abe180d0dad" width="36"></a>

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
- 앨범 발매 라이브 세션이 진행되기 1시간 전에 홈페이지에 배너가 등록이 됩니다
- 유저는 미리 들어와서 가수의 이전 앨범을 함께 들을 수 있습니다
- 앨범 발매 시간에 맞추어 세션 안에서 라이브로 신곡을 들을 수 있습니다  

### 실시간 채팅방에서 소통
> inear는 앨범 청취를 하면서 다른 사용자들과 소통할 수 있습니다
- 같은 팬들끼리 서로 실시간 채팅으로 다같이 소통할 수 있습니다
- 채팅방에서 본인이 직접 이미지 기반의 커스텀 이모지를 등록하고 사용할 수 있습니다
- 앨범 스트리밍을 하면서 가장 좋은 노래에 유저들이 실시간으로 투표를 진행할 수 있습니다  


## ✨ 부가 기능

### 커스텀 이모지 사용
- 자신이 가진 파일을 이모지로 등록하여 사용할 수 있습니다
- 채팅방에서 다른 사람이 올린 이모지도 사용할 수 있습니다

### 앨범 AI 요약
- 세션이 종료된 앨범의 요약을 볼 수 있습니다
- 요약은 세션에 참여한 사용자의 채팅 기반으로 자동 생성됩니다
- 사용자는 요약을 보고 앨범에 대한 반응을 파악할 수 있습니다

## 💻 시스템 아키텍처

![image](https://github.com/user-attachments/assets/afc496c1-70ea-481f-b289-63fd2be5ec0f)

![image](https://github.com/user-attachments/assets/c8f4d96d-487f-4a20-a9f3-702883d25320)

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
    BLUE -->|build & health check| BLUE_SERVER[(New Server:3000,5173)]
    
    NGINX -->|nginx root path update| DIST_BLUE
    NGINX -->|server port change| BLUE_SERVER
    CHECK -->|if sub server healthy, stop and remove existing server| GREEN_SERVER[(Already running Server:3000,5173)]
    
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