지난번 npm 공식문서를 통해 별생각없이 사용했었던 package.json 파일에 대해 공부하며 npm에 내가 만든 프로그램을 배포하여  오픈소스 생태계에 이바지하고 싶다는 생각이 들었다.

그리하여 나만의 패키지를 npm에 배포하고 배포된 패키지를 설치하고 사용하는 과정에 대해 학습하고 기록을 남기려고 한다.

## npm init —scope

이번에 배포할 패키지는 나의 개인 패키지이므로 스코프 영역을 설정하진 않았지만 특정 기관에서의 패키지를 개발할 경우 유용해보여 기록해두려고 한다.

```jsx
npm init --scope=<기관명>
ex) npm init --scope=openSource

npm install @<기관명>/<패키지명>
ex) npm install @openSource/<패키지명>
```

scope 영역을 지정하면 현재 내가 배포하려는 패키지명 앞에 기관이름을 앞에 포함시킬 수 있다.

## npm link

npm에 배포하기 전에 로컬 환경에서의 테스트가 필요했고 그 때 활용하기 좋은 npm 명령어가 [npm link](https://docs.npmjs.com/cli/v10/commands/npm-link)이다.

먼저 개발용 디렉토리와 배포된 패키지를 받아서 설치할 테스트용 디렉토리를 준비하고 link 명령어를 실행한다.

```jsx
// 개발용 폴더
cd ~/project/dev
npm link

// 테스트용 폴더
cd ~/project/test
npm link <패키지명(package.json의 name 필드값)>
```

그럼 테스트용 폴더에 배포하려는 프로젝트가 node_modules에 포함되어 생성된다.

그 후 index.js 파일을 실행하여 정상적으로 동작하는지 테스트 할 수 있다.

```jsx
// 테스트용 폴더 ~/project/test/index.js
const testModule = require("패키지명");
```

link 후 테스트까지 마친 상황에서 아래와 같이 전역에 참조된 링크를 확인하고 안전하게 제거하자.

```jsx
npm ls -g // 전역 패키지 모듈 확인
npm unlink -g <패키지명>
```

![](https://velog.velcdn.com/images/codenmh0822/post/d38ae114-3db3-4bdd-b395-51b229c73073/image.png)



## npm publish

나의 경우 cli환경에서 npm에 로그인을 하고 npm에 배포를 해보고 싶었는데 npm에서 제공하는 기능이였기에 쉽게 해결할 수 있었다.

```jsx
npm login // npm 웹사이트 로그인
npm publish --access=public
```

기본적으로 npm publish를 하게되면 패키지가 private 상태로 배포가 되기 때문에 초기 배포에는 public으로 옵션 설정을 해줘야한다.

배포가 완료된 후 배포 딜레이가 있을 수 있으므로 배포된 패키지를 확인하려면 `https://www.npmjs.com/package/<패키지명>`의 url에서 확인이 가능하다.

publish 명령어에서 주의할점은 초기 배포 이후에 패키지 업데이트를 진행하려면 코드를 수정하고나서 반드시 package.json의 `version` 필드의 값을 다르게 해야한다. version 명세의 경우 정해진 가이드라인이 없다면 [About semantic versioning](https://docs.npmjs.com/about-semantic-versioning) 가이드라인을 참고하자.

---

## 결론

CLI 프로그램을 만들고 npm 명령어를 활용하여 로컬환경 테스트 후 배포까지 진행해보았다. 단순해 보이는 과정이지만 처음 해보는 배포과정이라 여러가지 궁금한 설정들이 많았고 내가 원하는 실행환경을 구성하고 싶었는데 그 해결과정에 대한 내용은 다른 포스팅으로 다루려고 한다.

기초적인 로컬 테스트 및 배포의 과정을 통해 오픈소스 생태계에 기여할 수 있는 개발자로 초석을 다진 값진 시간이였다.

### 참고

- [npm Docs - npm-link](https://docs.npmjs.com/cli/v10/commands/npm-link)
- [npm Docs - npm-publish](https://docs.npmjs.com/cli/v10/commands/npm-publish)