## 개요
로컬에서 도커를 실행시키고 여러방면에서 디버깅을 진행하려다보니 내가 아직 여러 컨테이너들의 트래픽을 관리해주는 nginx의 정확한 흐름을 파악하지 못한다는 생각을 하게 되었다. 이를 기반으로 여러 정보를 서칭하다보니 조금은 흐름을 알게 되었는데 정리차 문서로 만들기로 했다

일단 우리 프로젝트의 큰 컨테이너는 총 3개이다

- `server container`: 백엔드 서버
- `client contianer`: 클라이언트 코드 서빙을 진행하는 컨테이너
- `nginx container`: 트래픽을 알맞게 전달하는 컨테이너
- `redis container`: 로컬에서는 필요한데 ncloud 위에서는 이미 돌아가고 있는 인스턴스가 VPC 안에 들어가 있음으로 별도로 필요하지는 않다

## Docker 내부에서 트래픽 관리 셋업

우선 알면 좋은게 바로 다중 Docker container들을 관리하는 docker compose 내부에서 네트워크 트래픽을 관리 하는 방법이다

우선 docker compose를 예시로 들면
```YAML
services:
  nginx:
    ports:
      - "80:80"  # 외부 노출
  
  backend:
    expose:
      - "3000"   # 내부 네트워크에만 노출
  
  database:
    expose:
      - "5432"   # 내부 네트워크에만 노출

networks:
  default:       # 자동으로 project-name_default 네트워크 생성
    driver: bridge
```

요런식으로 각 프로젝트마다 하나의 compose 파일안에서 컨테이너끼리의 통신 상태를 관리하는 것을 명시한 것을 볼 수가 있다

가장 눈여겨봐야하는 것은 ports와 expose, 그리고 각 컨테이너 이름의 역할이다

- `ports`: 호스트 머신(외부)의 80포트로 들어온 요청을 컨테이너 내부의 80포트로 포워딩한다는 의미
```Mermaid
graph LR
    External[외부]
    Host[호스트 머신<br/>localhost:80]
    Container[Nginx 컨테이너<br/>내부 포트 80]

    External -->|"domain.com:80"| Host
    Host -->|포워딩| Container

    style Host fill:#f9f,stroke:#333
    style Container fill:#bbf,stroke:#333