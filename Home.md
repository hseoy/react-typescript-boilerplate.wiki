## React & TypeScript without CRA

1. 프로젝트 초기화

```
$ yarn init
``` 

2. webpack 관련 패키지 설치

```
$ yarn add -D webpack webpack-cli webpack-dev-server webpack-merge
```

`webpack-merge` 패키지는 두 웹팩 설정을 병합(merge)하여 적용할 수 있도록 하며 여기서는 공통 설정과 모드(development/production)에 따른 설정을 병합하여 모드에 따라 다른 설정을 사용하기 위한 목적으로 사용합니다. 