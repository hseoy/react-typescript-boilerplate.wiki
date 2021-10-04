## React & TypeScript without CRA

### 1. 프로젝트 초기화

```bash
$ yarn init
``` 

값을 입력하고 난 후 생성된 package.json의 결과물은 아래와 같습니다.

```json
{
  "name": "react-typescript-boilerplate",
  "version": "0.1.0",
  "description": "react & typescript boilerplate without CRA",
  "repository": "https://github.com/hseoy/react-typescript-boilerplate.git",
  "author": "Your Name <your.email@example.com",
  "license": "MIT",
  "private": true
}
```

### 2. webpack 초기 설정

```bash
# webpack 관련 패키지 설치
$ yarn add -D webpack webpack-cli webpack-dev-server webpack-merge
```

`webpack-merge` 패키지는 두 웹팩 설정을 병합(merge)하여 적용할 수 있도록 하며 여기서는 공통 설정과 모드(development/production)에 따른 설정을 병합하여 모드에 따라 다른 설정을 사용하기 위한 목적으로 사용합니다. 

### 3. webpack loader 설정

#### 3-1. style 관련 webpack loader 설치 및 적용

```bash
# style 관련 loader 설치
$ yarn add -D css-loader style-loader
```

`css-loader` 패키지는 CSS 파일을 불러오기 위한 loader이고 `style-loader` 패키지는 이렇게 불러온 CSS 스타일을 `<style></style>` 태그 하위로 삽입하는 loader입니다. 