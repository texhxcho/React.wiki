## 작업환경 설정
Node JS 및 npm 이 설치되어 있어야 함
- webpack 을 이용하는 방법과 browserfiy 를 이용하는 방법 2가지가 있음
- NPM 은 2.15.9 버전에서는 babel-preset-es2015 설치용량이 144MB
- NPM 은 3.10.6 버전에서는 babel-preset-es2015 설치용량이 6.14MB => 권장

### Global Package 설치
- babel : 아직 ECMAScript6 를 지원하지 않는 환경에서 ECMAScript6 Syntax를 사용 할 수 있게 해줍'
- webpack : 모듈 번들러로 Browserify 처럼 브라우저 위에서 import (require) 을 할 수 있게 해주고 자바스크립트 파일들을 하나로 합쳐줌
- webpack-dev-server : wepback에서 지원하는 간단한 개발서버, hot-loader 를 이용하여 코드 수정시 자동으로 리로드됨
~~~
npm install -g babel webpack webpack-dev-server
~~~ 

### Dependency 및 Plugin 설치
- react 설치
~~~
npm install --save react react-dom
~~~
- babel 설치
~~~
npm install --save-dev babel-core bable-loader babel-preset-react bable-preset-es2015 webpack webpack-dev-server
~~~

### 디렉토리 구조
~~~
react-tutorial
├── package.json         
├── public            # 서버 public path
│   └── index.html    # 메인 페이지
├── src               # React.js 프로젝트 루트
│   ├── components    # 컴포넌트 폴더
│   │   └── App.js    # App 컴포넌트
│   └── index.js      # Webpack Entry point
└── webpack.config.js # Webpack 설정파일
~~~

### 컴파일러, 서버 및 로더 설정
- ECMAScript6 를 컴파일해주고 개발서버를 열어주는 webpack 의 설정파일은 webpack.config.js
- webapck 의 역할은 entry 부터 시작하여 필요한 모듈을 다 불러온 후, 한 파일로 합쳐 bundle.js 에 저장함
- 추가적으로, 모듈을 통해 ES6 문법으로 작성된 코드를 ES5 형태로 변환도 해줌
- 개발서버 PORT 는 7777
~~~
module.exports = {
    entry: './src/index.js',

    output: {
        path: __dirname + '/public/',
        filename: 'bundle.js'
    },

    devServer: {
        inline: true,
        port: 7777,
        contentBase: __dirname + '/public/'
    },

    module: {
            loaders: [
                {
                    test: /\.js$/,
                    loader: 'babel-loader',
                    exclude: /node_modules/,
                    query: {
                        cacheDirectory: true,
                        presets: ['es2015', 'react']
                    }
                }
            ]
        }
};
~~~

- package.json 을 수정하여 npm start 명령어를 콘솔에서 입력시 webpack-dev-server 가 실행될수 있게 수정합니다.
- 만약에 localhost 가 아닌 외부 서버에서 dev-server 실행 시, –host 옵션을 추가하지 않으면 접근이 안됩니다.
~~~
  "scripts": {
    "start": "webpack-dev-server --hot --host 0.0.0.0"
  },
~~~