## Naming Convention
- 컴포넌트 폴더명, 컴포넌트명: 파스칼케이스
- 컴포넌트 외 나머지 파일명, 속성명, 클래스명: 카멜케이스
- 축약어는 되도록 사용하지 않기
## 클린 코드
- 함수형 컴포넌트 정의시 함수 선언문 사용
- export default는 함수형 컴포넌트 정의시 바로 앞에 쓰기
- defaultProps를 따로 써준다.
- prop-types를 사용한다.
- 불필요한 주석 삭제 후 커밋하기
## CSS
- global.css에 공통 css를 적는다.
- normalize.css, reset.css를 사용해 초기화 후 스타일링한다.
- css module 방식을 사용한다.
- font-size는 rem 단위를 사용한다.
## 컴포넌트 폴더 구성
- .stories.js
- .module.css
- .jsx
## 기타
- var는 사용하지 않으며 가능한 let보다 최대한 const를 사용하기
- 하나의 파일에 하나의 component만 작성
- 전역 상태는 recoil로 관리한다.
- 선언부와 실행부를 나눌 때 줄 주석을 사용한다.
[Comment Divider - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=stackbreak.comment-divider)
- 외부 모듈과 내부 모듈은 한줄 공백으로 구분하기
 
```javascript
    // bad
    import React from 'react';
    import Button from '../src/components/Button';
    import styled from 'styled-components';
    
    // good
    import React from 'react';
    import styled from 'styled-components';
    
    import Buttonfrom '../src/components/Button';
```
    
    
