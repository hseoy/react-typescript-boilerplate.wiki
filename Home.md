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

#### 2-1. webpack 관련 패키지 설치 및 webpack.config.js 작성

```bash
# webpack 관련 패키지 설치
$ yarn add -D webpack webpack-cli webpack-dev-server webpack-merge
```

`webpack-merge` 패키지는 두 웹팩 설정을 병합(merge)하여 적용할 수 있도록 하며 여기서는 공통 설정과 모드(development/production)에 따른 설정을 병합하여 모드에 따라 다른 설정을 사용하기 위한 목적으로 사용합니다. 

패키지를 설치하고 나면 프로젝트의 root 경로 바로 아래에 `webpack.config.js` 파일을 생성하고 아래의 내용을 작성해줍니다.

```js
'use strict';

const { merge } = require('webpack-merge');

// 공통으로 사용할 설정
const common = require('./webpack/webpack.common');
// development mode일 때 적용할 추가 설정
const developmentConfig = require('./webpack/webpack.dev');
// production mode일 때 적용할 추가 설정
const productionConfig = require('./webpack/webpack.prod');

module.exports = (_env, argv) => {
  // 만약 mode가 development이면 공통 설정과 developmentConfig를 병합하고 아니라면 productionConfig와 병합
  const isDevelopment = argv.mode === 'development';
  const config = isDevelopment ? developmentConfig : productionConfig;
  return merge(common, config);
};
```

webpack의 기본 설정 파일 경로는 `./webpack.config.js`입니다. 해당 경로에 webpack 설정을 작성하면 해당 설정대로 webpack이 동작하게 됩니다. 위 설정 코드는 `argv.mode`에 따라 각기 다른 설정을 적용하기 위한 코드로 실질적인 설정 코드는 없이 분기처리만 해주고 있습니다. CLI에서 환경 변수나 argument들을 넘겨줄 수 있는 데 이러한 값을 설정 파일에서 가져오기 위해서는 함수 형태로 export 하게 되면 첫 번째 인자로 환경변수, 두 번째 인자로 CLI argument들을 받게 됩니다.([공식 문서 참고](https://webpack.kr/configuration/configuration-types/#exporting-a-function)).

`webpack --mode=development`와 같이 `mode` argument를 설정해주면 분기되어 설정이 적용됩니다.

#### 2-2. mode 별 webpack 설정 파일 작성

이제 webpack.config.js에서 require하고 있는 `webpack/` 설정 파일들을 작성해야 합니다. 가장 기본적으로 공통 설정을 아래와 같이 작성해줍니다. entry point가 될 파일과 빌드 경로에 대한 설정 뿐 아니라 확장자가 없는 파일에 대한 확장자 해석 순서까지 지정해주었습니다.

- [resolve.extensions 속성 참고](https://webpack.kr/configuration/resolve/#resolveextensions)

```js
'use strict';

const path = require('path');

module.exports = {
  // entry point 설정
  entry: './src/index.tsx',
  output: {
    // 빌드 경로 설정
    path: path.resolve(__dirname, '../build'),
  },
  resolve: {
    // 확장자가 포함되지 않은 파일에 대해서 아래의 확장자 순서로 해석합니다.
    // 참고 : https://webpack.kr/configuration/resolve/#resolveextensions
    extensions: ['.ts', '.tsx', '.js', '.jsx', '.json'],
  },
};
```

공통 설정을 작성해주었으면 각 모드별 다른 설정을 적용하기 위한 `webpack.dev.js`와 `webpack.prod.js`를 생성해줍니다. 여기서는 가장 기본적인 mode 값만 지정을 해주고 이후에 추가 설정을 하도록 하겠습니다.

- webpack.dev.js

```js
'use strict';

module.exports = {
  mode: 'development',
};
```

- webpack.prod.js

```js
'use strict';

module.exports = {
  mode: 'production',
};
```

### 3. webpack loader 설정

#### 3-1. style 관련 webpack loader 설치 및 적용

```bash
# style 관련 loader 설치
$ yarn add -D css-loader style-loader
```

`css-loader` 패키지는 CSS 파일을 불러오기 위한 loader이고 `style-loader` 패키지는 이렇게 불러온 CSS 스타일을 `<style></style>` 태그 하위로 삽입하는 loader입니다. 