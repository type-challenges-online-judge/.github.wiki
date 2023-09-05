## 공통

### Naming Convention
- 변수명, 함수명 → `cammelCase`
- 상수 → `SNAKE_CASE`
- 클래스명, 컴포넌트명 → `PascalCase`
- 정적 파일명 → `kebab-case`


### 경로
- Path alias는 `src` 폴더를 기준으로 1 depth 아래의 폴더에 지정한다.
- 절대 경로를 나타내는 문자는 `@`
- 상대 경로의 사용은 같은 폴더 안에 있는 파일끼리만 사용이 가능하다.
- 각 컴포넌트 별로 `index.ts` 사용 , 상위 컴포넌트에 몰아서 `index.ts`로 export

<br>
<br>

## TypeScript

- type alias , interface - PascalCase 를 따른다.

- 전역 타입은 type 폴더에서 사용 

- 컴포넌트별로 쓰이는 타입은 해당 컴포넌트에 바로 작성해서 사용

- props로 보내는 타입 이름은 `Props` Suffix 사용

- 그외 일반 타입들은 `Type` Suffix 사용
    
- 객체 타입은 `interface` , 나머지 타입은 `type alias`

<br>
<br>

## 폴더구조 


### apis

> api 로직들을 보관한다

### components

> 각 페이지마다 사용되는 컴포넌트들을 최대한 잘게 나눠서 정의한다

- core
  
  각 페이지마다 공통적으로 사용되는 주요 컴포넌트들 이며 
  가장 작은 단위의 요소들을 정의한다 (`button` , `input` 등)

- layout
  
  라우팅 별로 지정할 공통 레이아웃을 지정한다

- widget
  
  각 페이지 안에서 구성되는 일반 컴포넌트들을 작성한다

### configs

> 각종 설정 사항들을 보관한다

- const
  프로젝트에 필요한 상수들

- path
  라우팅에 사용되는 경로들

### pages

> 라우팅에 사용되는 각 페이지들을 작성한다

### hooks

> 커스텀 훅들을 작성한다

### stores

> 전역 상태 설정 코드를 작성한다 (zustand 코드)

### type

> 전역적으로 사용 할 타입들을 보관한다

