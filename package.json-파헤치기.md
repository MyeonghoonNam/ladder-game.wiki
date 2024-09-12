프로젝트 관련된 코딩을 시작하기 전에 가장 먼저 참고하는 package.json 파일에 대해 내 스스로 설명을 하기 힘들었다.

그래서 이번에 좀 더 깊게 학습해보려고 글을 작성한다.

## package.json

아래는`package.json` 파일에 대한 공식문서 내용 일부를 인용해왔다.

> [npm Docs](https://docs.npmjs.com/creating-a-package-json-file)
> 
> 
> You can add a `package.json` file to your package to make it easy for others to manage and install. Packages published to the registry must contain a `package.json` file.
> 
> A `package.json` file:
> 
> - lists the packages your project depends on
> - specifies versions of a package that your project can use using [semantic versioning rules](https://docs.npmjs.com/about-semantic-versioning)
> - makes your build reproducible, and therefore easier to share with other developers

개발자가 배포한 패키지들에 대해서 다른 사람들이 사용할 수 있도록 도와주는 문서로 아래의 특징을 가진다.

- 자신의 프로젝트가 의존하는 패키지의 리스트
- 자신의 프로젝트의 버전을 명시
- 다른 환경에서도 빌드를 재생 가능하게 만들어, 다른 개발자가 쉽게 사용할 수 있도록 한다.

npm에 패키지를 배포하기 위한 **필수문서파일**로 패키지에 대한 여러 명세의 집합체이다.

## 기본 구성 요소

먼저 package.json 파일의 여러 속성들 중에서 기본적으로 npm init 명령을 수행하여 생성되는 속성들에 대해 알아보자.

```jsx
// 명령 입력
npm init -y
--------------------------------
// 생성된 package.json 파일
{
  "name": "프로젝트명",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

### name

패키지에서 반드시 포함되어야 하는 필드로 누락되면 패키지를 설치할 수 없다.

패키지의 이름을 명세하며 아래의 규칙이 존재한다.

- must be lowercase, 소문자로 작성되어야 한다.
- must be one word, 한 단어로 작성되어야 한다.
- may contain hyphens and underscore,`-`(하이픈)이나 `_`(언더스코어)를 포함할 수 있다.

### version

name 필드와 마찬가지로 반드시 포함되어야 하는 필드이다.

package.json 에 명시된 버전 표기법은 크게 [About semantic versioning](https://docs.npmjs.com/about-semantic-versioning) 가이드라인을 따른다.

버전은 크게 3가지로 분류 된다.

[Major].[Minor].[Patch]

- Major : 이전 버전과 호환성이 보장되지 않는 업데이트이며 주로 대규모 업데이트가 일어났을 때 메이저 버전이 변경됩니다.
- Minor : 이전 버전과 호환 되면서 일부 새로운 기능이 추가되거나 수정되는 업데이트가 일어났을 때 마이너 버전이 변경됩니다.
- Patch : 버그 수정 및 성능 개선과 관련된 업데이트가 일어났을 때 패치 버전이 변경됩니다.

버전을 표현하는 방법은 크게 2가지로 분류 된다.

package.json 을 보면 다음과 같이 버전 앞에  `~`  또는  `^`  문자가 붙은 것을 볼 수 있습니다.

**Tilde (틸드, ~)**

버전 앞에 ~ 표시는 tilde (틸드) 라고 부르며, 최신 패치 버전을 가리키는 데 사용됩니다. 예를 들어 package.json 에 ~2.4.1 으로 명시를 한 상태에서 패키지 저장소에 2.4.3 최신 버전이 출시된 상태라고 한다면 npm install 을 진행 할 때 설치 되는 버전은 2.4.3 이 되는 것입니다. 이 때 패키지 저장소에 메이저 및 마이너 버전보다 높은 버전이 출시 되었다 하더라도 tilde 는 앞에 메이저 버전과 마이너 버전은 유지하고 패치 버전에 대해서만 최신 버전을 가져옵니다.

**Caret (캐럿, ^)**

버전 앞에 ^ 표시는 caret (캐럿) 이라고 부르며, 최신 패치 버전 뿐만 아니라 최신 마이너 버전을 가리키는 데 사용됩니다. 예를 들어 package.json 에 ^2.4.1 으로 명시를 한 상태에서 패키지 저장소에 2.7.7 최신 버전이 출시된 상태라고 한다면 npm install 을 진행 할 때 설치되는 버전은 2.7.7 이 되는 것입니다. 이 때 패키지 저장소에 메이저 버전보다 높은 버전이 출시 되었다 하더라도 caret 은 앞에 메이저 버전은 유지하고 마이너 버전과 패치 버전에 대해서만 최신 버전을 가져옵니다.

### description

프로젝트의 설명을 지정하며, npm 사이트의 search에 도움이 된다.

### main

패키지의 진입점을 지정한다.

패키지의 이름이 **`axios`**이고, 사용자가 **`require('axios')`** or **`import 'axios'`**를 사용하면 진입점의 메인 모듈에서 exports 객체가 반환(return)됩니다.

패키지 root의 상대경로로 지정해야 하며 지정하지 않은 경우, root 폴더의 `index.js`로 기본값이 설정된다.

### scripts

패키지의 생명 주기에서 다양한 시점에 실행되는 스크립트 명령이 포함된 딕셔너리이다. 키와 값으로 구분하며, 키는 명령 이벤트명으로 값은 명령 커맨드를 입력한다.

예제로 아래 cra의 package.json 일부를 참고하자

```jsx
// facebook/create-react-app/package.json
{
  "scripts": {
    "build": "cd packages/react-scripts && node bin/react-scripts.js build",
    "changelog": "lerna-changelog",
    "create-react-app": "node tasks/cra.js",
    "e2e": "tasks/e2e-simple.sh",
    "e2e:docker": "tasks/local-test.sh",
    "postinstall": "npm run build:prod -w react-error-overlay",
    "publish": "tasks/publish.sh",
    "start": "cd packages/react-scripts && node bin/react-scripts.js start"
    // ...
  }
}
```

이 스크립트의 생명주기에 따라 다영한 명령어들이 존재하는데 자세한 내용은 [문서](https://docs.npmjs.com/cli/v10/using-npm/scripts)를 참고하자

### keywords

프로젝트 관련 키워드들을 배열 형태로 지정하며, npm 사이트의 search에 도움이 된다.

### author

배포자 한 사람을 위한 필드인데, 다수의 사람을 표시하기 위해서는 “contributors” 필드로 작성해야 한다.

### license

패키지 사용을 허용하는 방법과 제한사항을 알 수 있도록 라이센스를 지정한다. 대표적으로 ISC, MIT, Apache 등이 있는데 이들 종류에 따라 사용 가능 범위가 다르기에 사용 목적에 맞게 주의하자.

### dependencies & devDependencies

개발과 관련된 의존성 관련 항목으로써 패키지의 이름을 키로 가지고 패키지의 버전 범위를 값으로 가지는 객체 형태의다.

현재 프로젝트다 어떤 외부 라이브러리에 의존성을 가지고 있는지 명세하고 관리하는 필드라고 할 수 있다.

두 필드의 차이점은 아래와 같다.

**dependencies**

프로젝트의 로직 구현과 관련이 있고, 화면의 동작에 직접 관여하는 라이브러리들을 관리한다.

즉, 배포용 라이브러리이다.

**devDependencies**

기능과 관련된 동작에 직접 관여하지 않고 개발의 관점에서 편리하게 도와주는 보조 라이브러리들을 관리한다.

즉, 개발용 라이브러리이다.

```jsx
// **dependencies
npm i 라이브러리명

// devDependencies
npm i -D 라이브러리명**
```

이렇게 나누는 이유는 프로젝트를 빌드하고 배포시 기능 동작과 관련하여 필요없는 개발용 라이브러리들은 포함하지 않고 배포하여 최적화하기 위함이다.

---

## 결론

오늘은 npm 공식문서를 토대로 다시금 프로젝트의 명세에 대한 각 필드들에 대해 살펴보는 시간을 가졌다.

항상 내가 다루는 코드에 대해서 남에게 설명이 가능하도록 정진하려고 노력하고 있는데 오늘도 좋은 학습을 기록으로 남길 수 있어서 뿌듯하다.

그리고 생각보다 npm 공식문서가 정보를 잘 전달해줘서 편하게 공부할 수 있었던 것 같다.

이 문서를 토대로 떠오른 생각이 나만의 CLI 프로그램을 만들어 npm 오픈 소스 생태계에 이바지 하는 개발자가 되고 싶다는 생각이 들었고 프로그램을 npm에 배포하는 실천의 시간을 가져야겠다.

### 참고문헌

- [npm Docs - package.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-json)