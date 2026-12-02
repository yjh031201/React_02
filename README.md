# 202230220 양종호
# 2026-12-02
### 데이터 사전 로딩
1. 차단 요청 전에는 사전 드로하는 유틸리티 함수를 만들어서 데이터를 사전에 로딩 가능하다.   
2. ```<Item>```은 checkisAvilable()함수에 따라 조건부로 렌더링 된다.   
3. 차단되기 전에 미리 가져오는 함수   
# 2026-11-25
### Fatch의 이해
1. Promise의 기본 구조
   >new Promise()를 호출하면 promise 객체가 생성된다.   
   >생성자의 인자로 callback함수가 들어가는데, 이 callback은 두 개의 매개변수를 받는다.   
   >- resolve: 작업이 성공했을 때 호출하는 함수   
   >- reject: 작업이 실패했을 때 호출하는 함수
2. .then(res) =>...)
   >fetch()가 반환한 Promise 객체가 .then() 메서드를 가지고 있다.   
   >Promise객체가 resolve되면 .then()의 callback함수가 실행 된다.   
   >여기서 res는 서버에서 반환된 Promise 객체다.   
   >Promise 객체는 status, header, body 등 HTTP 응답 전체를 포함한다.   
   >res.ok는 상태코드가 200-299인지 불리언(Boolean)으로 알려준다.   
   >res.status는 숫자로 알려준다. (예: 200,404)   
   >fetch와 마찬가지로 예외처리는 별도로 해야한다.
3. res.json()
   >res.json()은 이 Response 객체의 본문(Body)을 JSON으로 파싱하는 비동기 함수다.   
   >내부적으로 문자열 형태의Response body를읽고 SON.parse()를 수행하여 자바스크립트 객체로 변환 한다.   
   >이 함수도 Promise를 반환하기 때문에 다시 then()체이닝을 통해 파싱된 데이터를 사용할 수 있다.   
# 2026-11-18
### 외부 component
1. component라이브러리를 빌드하는 경우, client 전용 기능에 의존하는 진입점에 "use client" 지시문을 추가   
   >이렇게 하면 사용자가 래퍼를 만들필요 없이 component를 server component로 가져올 수 있음   
2. 일부 번들러는 "use client" 지시어를 제거 가능하다.
### Fatch Data(데이터 가져오기)
1. 서버 컴포넌트
   >서버 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있다   
   >1. fetch API   
   >2. ORM 또는 데이터베이스
 
1-1. fetch API 사용
   >데이터를 가져오려면 fetch API를 사용하여 컴포넌트를 비동기식 함수로 변환하고 다음 fetch의 호출을 기다립니다.

1-2. ORM 또는 데이터베이스 사용
   >서버 컴포넌트는 서버에서 렌더링 되기 때문에 ORM 또는 데이터베이스 클라이언트를 사용해서   
> 안전하게 데이터베이스 쿼리를 실행 할 수 있다.
>
>컴포넌트를 비동기 함수로 변환하고 호출을 기다리면 됨   
* fetch 응답은 기본적으로 캐싱되지 않는다.   
* 그러나 Next.js는 라우팅 페이지를 미리 렌더링 하고, 성능 향상을 위해 출력은 캐싱된다.   
# 2026-11-04
### server 및 client component 인터리빙
1. 인터리빙은 여러 데이터 블럭이나 비트를 섞어서 전송하거나 처리하여 오류 발생기 영향을 최소화 하는 기술이다.   
2. 특히 데이터 통신에서 버스트 오류(연속적인 오류)를 줄이고 오류 정정 코드를 효과적으로 사용하기 위해 사용된다.   
3. 문서에서는 server 컴포넌트와 cliet 컴포넌트가 섞여서 동작할 때 자주 등장하는 패턴이다.
### context란 무엇인가?
1. context는 react에서 content api를 사용하여 컴포넌트 사이에 데이터를 공유하는 메커니즘을 의미한다.
2. 전역 상태 관리
   >context를 사용하면 애플리케이션 전체에서 공유해야 하는 데이터를 중앙 집중적으로 관리할 수 있다.   
3. props drilling 문제 해결
   >컴포넌트 트리가 깊어질수록 props를 계속 전달해야 하는 번거로움을 줄려줍니다.   
   >context를 사용하면 필요한 컴포넌트에서 바로 데이터를 가져올 수 있으므로, 코드의 가독성을 높이고 유지보수를 용이하게 할 수 있다.   
4. React컴포넌트에서 사용
   >context는 react에서 제공하는 기능이기 때문에, next.js에서도 react 컴포넌트를 사용하여 구현한다.   
# 2026-10-28
### 클라이언트 구성 요소 사용
1. "use client"클라이언트 컴포넌트를 생성하려면 파일 맨 위, 임포트 문 위에 지시문을 추가.
### JS bundle 크기 줄이기
1. client JavaScript 번들의 크기를 줄이려면 UI의 큰 부분을 client component로   
   표시하는 대신 대화형 구성 구성 요소를 정의 하는 파일의 가장 위에 "use client" 코드를 작성한다.
### server에서 client component로 데이터 전달
1. props를 사용하면 server component에서 client component로 데이터 전달이 가능하다.
# 2026-10-14
### server 및 client component
1. client 환경과 server환경은 서로 다른 기능을 가지고 있다.   
2. client component를 사용하는 경우   
   >state및 event handler 예) onClick, onChange   
   >Lifecycle logic 예) useEffect   
   >브라우저 전용 API 예) localStorage, window, Navigator.geolocation   
   >사용자 정의 Hook   
3. server component를 사용하는 경우   
   >서버의 데이터베이스 혹은 API에서 데이터를 가져오는 경우 사용함.   
   >API key, token 및 기타 보안 데이터를 client에 노출하지 않고 사용.   
   >브라우저로 전송되는 Javascript의 양을 줄이고 싶을 때 사용.   
   >콘텐츠가 포함된 첫 번째 페인트를 개선하고, 콘텐츠를 client에 점진적으로 스트리밍함.
### Next.js에서의 client와 server
1. server component의 작동
   >1. Next.js는 server에서 React의 API를 사용하여 렌더링을 조정한다.   
   >2. 렌더링 작업은 개별 라우팅 세그먼트 별 묶음으로 나뉜다.   
   >3. server component는 RSC payload라는 특수한 데이터형식으로 렌더링 된다.      
   >4. client component와 RSC payload는 html을 미리 렌더링 하는데 사용한다.      
   >5. RSC란 렌더링된 React 서버 컴포넌트 트리의 간결한 직렬화 표현입니다.   
   > 클라이언트 측 React는 이를 사용하여 브라우저의 DOM을 업데이트합니다.   
   > RSC 페이로드에는 다음 내용이 포함 된다.   
      >>서버 구성 요소의 렌더링 결과   
      >>클라이언트 컴포넌트가 렌더링될 위치를 지정하는 자리 표시자와 해당 JavaScript 파일에 대한 참조입니다.   
      >>서버 컴포넌트에서 클라이언트 컴포넌트로 전달되는 모든 속성   
# 2026-10-07
### await이 없어도 async를 붙여 두는 이유
1. 일관성 유지
   >같은 프로젝트에서 어떤 페이지는 async, 어떤 페이지는 일반 function이면 혼란스러울 수 있음   
2. 확장성   
   >지금은 더미데이터를 사용했지만 나중에 DB나 API에서 데이터를 가져오면   
   >await fetch(...) 같은 코드가 들어갈 수 있기 때문에, 미리 붙여두면 수정할 필요가 없다   
3. React Server Component 호환성   
   >Server Component는 Promise를 반환할 수 있어야 하고,   
   >Next.js는 내부적으로 async 함수 패턴에 맞춰 최적화된 렌더링 파이프라인을 갖고 있어서   
   >async가 붙어 있어도 불필요한 오버헤드가 거의 없다.   
# 2026-09-30
### 서버 렌더링
1. 서버 렌더링에는 발생 시점에 따라 두 가지 유형이 있음.
   >정적 렌더링   
   >>빌드 시점이나 재검증 중에 발생, 결과는 캐시됨
   
   >동적 렌더링   
   >>클라이언트 요청에 대한 응답으로 요청 시점에 발생
2. Prefetching(프리페칭: 미리 가져오기)
   >사용자가 해당 경로로 이동하기 전에 백그라운드에서 해당 경로를 로드해서   
   >사용자가 클릭하기전에 렌더링하여 사용자가 느끼기에 굉장히 빠르게 느껴짐

# 2026-09-23
### Link Component
1. ``` <Link> ```를 통해서 페이지간 이동이 가능
   >예시   
   >```   
   ><Link href={"/"}>Home</Link> | <Link href={"/blog"}>Blog</Link>   
   >```
2. searchParam
   >URL의 쿼리 문자열을 읽는 방법   
   >예시) /product?category=shoes&page=2   
   >여기서 ?뒤에 오는 category=shoes&page=2가 search param이다.   
   >예제   
   >```
   >export default async function ProductPage({
   > searchParams
   >}:{
   >    searchParams: Promise<{ id?: string; name?: string}>
   >}) {
   >    const {id ="non id", name="non name"}= await searchParams
   >    return(
   >     <div>
   >         <h1>Product Page</h1>
   >         <p>id: {id}</p>
   >         <p>name: {name}</p>
   >     </div>
   > )
   >}
   >```
# 2026-09-16
### Folder and file conventions
1. 라우팅 그룹 및 비공개 폴더
   >라우트 그룹을 사용하여 URL을 변경하지 않고 코드를 정리할 수 있다.   
   >라우팅되지 않는 파일들은 _folder라는 비공개 다렉토리에 함께 저장한다.      
2. 병렬과 가로채기 라우팅
   >슬롯 기반 레이아웃이나 모달 라우팅과 같은 특정 UI패턴에 적합   
   >인터셉트 패턴을 사용해 URL을 변경하지 않고도 현재 레이아웃 내에서 다른 경로를 렌더링 할 수 있다   
   >예시) 메인 페이지 + 사이드바   
# 2026-09-02
### pnpm vs npm
1. pnpm   
   >하드 링크 기반의 효율적인 저장 공간 사용
   >>패키지를 한 번만 설치하여 글로벌 저장소에 저장하고,   
   >>각 프로젝트의 node modules 디렉토리에는 설치된 패키지에 대한 하드링크가 생성됨

   >빠른 패키지 설치 속도
   >>이미 설치된 패키지는 재사용함 다시 다운로드 x

   >효율적인 종속성 관리   
   >다른 패키지 매니저의 비효율성을 개선한 패키지 관리자이다.   
   
* 우리가 파일 이라고 부르는 것은 세 부분으로 나눠져 있음   
   1. Directory Entry : 파일 이름과 해당 inode 번호를 매핑 정보가 있는 특수한 파일.   
   2. inode : 파일 또는 디렉토리에 대한 모든 메타데이터를 저장하는 구조체.   
   3. data blocks : 실제 데이터가 존재하는 영역   
* 하드링크를 생성하면 디렉토리 엔트리에 매핑 정보가 추가 되어 동일한 inode를 가르키게 됨   
* 따라서 원본과 하드링크는 완전히 동일한 파일   
* 원본과 사본의 개념이 아님   
