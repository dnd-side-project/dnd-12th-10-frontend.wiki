## 명명 규칙

**변수 및 함수는 [카멜 케이스](https://en.wikipedia.org/wiki/Camel_case)를 사용한다.**


```js
const count = 1
const totalCount = 1
function onClick(){}
```

**컴포넌트 및 class 는 [파스칼 케이스](https://en.wiktionary.org/wiki/Pascal_case)를 사용한다.**

```js
export default function MainComponent() {}
class ChannelService {}
```

**정적으로 선언되는 상수는 영문 대문자 [스네이크 케이스](https://en.wikipedia.org/wiki/Snake_case)를 사용한다.**

```js
const MAX_COUNT = 100
```

**enum 은 영문 대문자 스네이크 케이스를 사용한다.**
```js
enum ERROR_CODES
```

**단어를 축약하지 않고 최대한 자세히 명명한다.**
```js
// Bad
let totalCnt
let selectedIdx
// Good
let totalCount
let selectedIndex
// 이런 경우 허용
let addressInfo
```

**유추하기 어려운 이름은 사용하지 않는다.**
```js
// Bad
let a
let ls
let qs
```

**복수를 나타내는 변수명은 단수+`List`를 사용한다**
```js
// Bad
const categories
const users

// Good
const categoryList
const userList
```

## 변수

**전역변수 사용을 최대한 지양한다.**

```js
// Bad
myGlobalVariable = true
window.myGlobalVariable = true
```
**var를 사용하지 않는다.**
```js
// Bad
var index
// Good
let index
```

**boolean 변수의 형태는 아래와 같다. 컴포넌트에서는 HTML Attribute 형식을 최대한 사용한다.**
```js
// Good
let isOpen
let hasContent
let shouldRenderIcon
let needPassword
// 컴포넌트에서 허용
let disabled
let opened
let showButton
```

## 함수
**함수의 선언은  화살표 함수를 권장한다.**
```js
const getData = () => {}
```

**함수에 한해 [TSDoc](https://tsdoc.org/) 활용하도록 노력한다.**
```js
/**
* Returns data
*
* @param key - data key 
* @returns data
*/
function getData(key) {}
```

**매개변수는 3개까지만 사용하고 그 이상은 object 형식을 활용한다.**
```js
// Good
function getResult(a, b, c)
function getResult(dataObject)
function getResult({ a, b, c, d})
```

## 컴포넌트

**컴포넌트의 선언은 화살표 함수를 권장한다.**
```ts
const App = () => {}
export default App
```

**이벤트 핸들러의 이름은 handle 로 시작한다.**

```js
const handleClick = () => {}
```

## 구현

**if-else 로 이루어진 조건식은 early return 을 활용한다.**
```js
// Bad
if(value !== null) {
  ...logic
}

// Good
if(value === null) return
... logic
```

**변수를 활용하여 문자열을 조합할 경우 템플릿 문자열을 사용한다.**

```js
// Bad
return "i am" + name

// Good
return `i am ${name}` 
```

**등호는 삼중 등호(===, !==) 만 사용하도록 한다.**
```js
// Bad
if(value1 == value2)
// Good
if(value1 === value2) 
```

## 모듈

**타입인 경우 `import type` 으로 사용한다.**

```js
// Bad
import { Data, DataType } from './Data'
import { DocumentType } from './Document'

// Good
import { Data } from './Data'
import type { DataType } from './Data'
import type { DocumentType } from './Document'
```

**import 문으로부터 직접 export 하지 않는다.**
```js
// Bad
export * from './data'
// Good
import { data } from './data'
export { data }
```

