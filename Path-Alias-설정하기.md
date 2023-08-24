## 1. 문제점

- 기존 코드에서 `import`할 때 경로가 너무 길어지는 문제 존재
- `../../../`로 불러오던 기존 방식을 직관적인 **path alias**로 바꾸기로 결정

  <img src="https://velog.velcdn.com/images/yeguu037/post/50f856da-bbf2-4d0c-b679-fc88db7d960b/image.png" width="70%" height="70%"/>

<br><br>

## 2. 해결

### 2.1. Path Alias란

- 경로에 별칭을 붙인다는 뜻
- `"../../../recoil/SuryveyState"`과 같은 경로를 `"@recoil/SuryveyState"` 형식으로 변경할 수 있음

<br><br>

### 2.2. tsconfig 설정

- 컴파일 시 path alias를 인식할 수 있도록 typescript 컴파일러에게 설정할 path alias를 알려줘야 함
- `tsconfig.paths.json`이라는 파일을 `tsconfig.json`과 같은 위치에 생성하고, 그 안에 path를 정의
```json
// tsconfig.paths.json

{
  "compilerOptions": {
    "baseUrl": "src",
    "paths": {
      "@api/*": ["api/*"],
      "@assets/*": ["assets/*"],
      "@components/*": ["components/*"],
      "@fonts/*": ["fonts/*"],
      "@hooks/*": ["hooks/*"],
      "@pages/*": ["pages/*"],
      "@recoil/*": ["recoil/*"],
      "@styles/*": ["styles/*"],
      "@/types/*": ["types/*"],
    },
  }
}
```

- 사용할 폴더에 따라 커스텀해서 사용하면 됨
- `types`의 경우 `@types`로 사용하면 컴파일 에러가 발생
  - `@types`는 TypeScript의 `DefinitelyTyped` 선언 파일들을 위한 경로라서 발생하는 문제
  - 따라서 `@types` 대신 `@/types` 사용

<br>

- 다음으로 `tsconfig.json`에 확장 경로 파일을 추가함

```json
// tsconfig.json

{
  ...
  "extends": "./tsconfig.paths.json",
}
```

<br><br>

### 2.3. craco 설치

- 프로젝트 빌드 시에도 path alias를 보고 올바른 경로를 찾을 수 있도록 웹팩에도 path alias를 알려줘야 함
- 웹팩에서 path alias 설정은 `webpach.config.js` 파일을 변경해줘야 하는데 CRA로 만든 프로젝트라면 `eject`를 해야 해당 파일이 나타남
- `eject`를 하지 않고 webpack 설정을 확장하기 위해 `craco` 라이브러리를 사용
  - **`craco`**
    - Create React App Configuration Override의 약자
    - `eject` 없이 cra의 편리함과 자유로운 커스터마이징을 누리자!라는 취지로 만들어진 라이브러리
    - [craco 라이브러리 NPM 링크](https://www.npmjs.com/package/@craco/craco)

```bash
npm install @craco/craco
```

- `craco` 설치

<br>

- 웹팩 플러그인인 `tsconfig-paths-webpack-plugin`을 사용하면 간편하게 path alias를 설정 가능
- `tsconfig-paths-webpack-plugin`
  - `tsconfig.json`에서 설정한 path를 웹팩에 그대로 설정해주는 플러그인
  - [tsconfig-paths-webpack-plugin NPM 링크](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin)

```bash
npm install -D tsconfig-paths-webpack-plugin
```

<br><br>

### 2.4. craco.config.js 파일 생성

- `package.json`과 동일한 위치에 `craco.config.js` 파일 생성

<br><br>

### 2.5. package.json 수정

```json
// package.json

"scripts": {
    "start": "craco start",
    "build": "craco build",
  },
```

- `package.json` 파일의 `scripts`에서 `react-script`를 호출하는 부분을 `craco`로 변경

<br><br>

### 2.6. craco 설정 파일 수정

```javascript
// craco.config.js

const TsconfigPathsPlugin = require("tsconfig-paths-webpack-plugin");

module.exports = {
  plugins: [
    {
      plugin: {
        overrideWebpackConfig: ({ webpackConfig }) => {
          webpackConfig.resolve.plugins.push(new TsconfigPathsPlugin({}));
          return webpackConfig;
        },
      },
    },
  ],
};
```

- `craco.config.js`에서 웹팩 설정을 재정의

<br><br>

- 설정이 끝나면 아래와 같이 깔끔한 코드 사용 가능

   <img src="https://velog.velcdn.com/images/yeguu037/post/ae50719c-9d86-4e57-874f-c7503b81ffe7/image.png" width="70%" height="70%"/>

<br><br>

## 3. 느낀점

- 쉬워 보이는 설정이라 생각하고 `tsconfig.json`에 직접 path를 설정하였더니 에러가 발생했다.
- CRA는 start시 `tsconfig.json`에서 몇몇 설정만을 남겨놓고 초기화시키는데, path 설정은 이때 지워지는 설정 중 하나라고 한다.
- 쉬워 보였던 작업을 쉽게 처리하려고 했다가 몰랐던 개념을 알게 되어서 좋은 경험이 되었다.

<br><br>

## 4. 참고

https://leego.tistory.com/entry/React-CRA%EC%97%90%EC%84%9C-Path-alias-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0
