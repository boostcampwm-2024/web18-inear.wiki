## 비트는 tsconfig.json이 세 개?

Vite + Typescript + React로 프로젝트를 구성하면 `tsconfig.json` `tsconfig.app.json` `tsconfig.node.json` 3개가 생성이 된다

왜 세 개나 생성이 되는 거고, 차이가 무엇일까?

![image](https://github.com/user-attachments/assets/03e24512-37cb-424c-956d-c59765a2a6fa)
Vite는 빌드와 배표 환경을 분리해 유연함을 가지면서도, 빠른 환경을 위해  tsconfig.json을 3개로 나누는 구조를 채택했다

프로젝트 환경에 따른 타입스크립트 설정을 분리해 각 환경마다 더 유연하게 컴파일러 옵션을 제공하여 관리하기 위해 나누었다

각 환경에 맞는 설정을 통해 프로젝트를 유연하게 관리하고, 변경된 모듈만 빠르게 업데이트하여 빌드 시간을 단축할 수 있다

## 각 파일의 역할

- `tsconfig.json` : 공통적인 설정을 정의하는 루트파일이다. 주로 빌드 설정, 전역 옵션, 참조 파일 목록 등을 포함한다
- `tsconfig.app.json` : 주로 브라우저와 관련된 옵션을 포함한다. Jsx 설정, 라이브러리, DOM 관련 옵션을 설정할 수 있다
- `tsconfig.node.json` : Node.js와 관련된 옵션을 포함한다

## 주요 특징

1. 환경 분리 : Node.js 환경과 브라우저 환경 분리
    1. vite는 개발 서버 실행 시 두 설정을 모두 사용하지만, 프로덕션 빌드 시에는 주로 app.json을 사용해 최종 번들을 생성한다
2. 보안 강화 : 환경 분리를 통해 Node.js 관련 코드가 클라이언트로의 노출 방지
3. 성능 최적화 
    1. Node.js : 빌드 시 성능 최적화
    2. 브라우저 : 런타임 성능 및 번들 크기 최적화
4. API 사용 최적화
    1. Node.js : fs, path 등 Node.js 특화 API 사용
    2. 브라우저 : DOM, WebAPI 등 브라우저 특화 기능 사용
5. 모듈 시스템 차이 고려
    1. Node.js : CJS 사용
    2. 브라우저 : ESM 사용
6. 타입 정의 최적화
    1. Node.js : Node.js 관련 타입 정의
    2. 브라우저 : DOM, Web API 관련 타입 정의

## Vite의 빌드 과정

1. 개발 서버 시작 시 Node.js 환경에서 최신 JS 기능을 활용해 빠른 빌드 및 HMR 제공.
    - `vite.config.ts` 파일을 `tsconfig.node.json` 설정으로 해석.
    - 이때, HMR이나 Rollup 등 빌드에 사용할 스크립팅 코드 결정.
2. 브라우저용 코드는 React JSX 지원, 더 넓은 브라우저 호환성을 고려해 컴파일.
    - `tsconfig.app.json` 설정을 기반으로 애플리케이션 코드 해석.
    - 이때, `/src`의 DOM API 등의 브라우저용 코드 해석.
3. 애플리케이션 코드와 설정 코드를 분리해 처리함으로써, 각 환경에 최적화된 빌드 프로세스 적용.
4. ESM을 기본으로 사용해 빠른 개발 환경과 효율적인 코드 분할 지원.
5. TS 컴파일과 번들링을 Vite가 직접 제어해 최적화된 빌드 결과물 생성.

## 정리

- vite가 빠른 빌드를 제공하기 위한 전략 중 하나를 알게 되는 계기가 되었다
- 왜 tsconfg.json이 3개나 필요한가에 대해 알게 되었다

## 참고자료

- [Vite 씨, 왜 그렇게 빌드하세요?](https://velog.io/@okko8522/Vite-%EC%94%A8-%EC%99%9C-%EA%B7%B8%EB%A0%87%EA%B2%8C-%EB%B9%8C%EB%93%9C%ED%95%98%EC%84%B8%EC%9A%94-%EA%B4%80%EC%8B%AC%EC%82%AC-%EB%B6%84%EB%A6%AC%EC%99%80-%EC%84%B1%EB%8A%A5-%ED%96%A5%EC%83%81%EC%9D%98-%EB%AC%98%ED%95%9C-%EC%A1%B0%ED%99%94)