# 개요
vite로 CSR을 SSR로 마이그레이션 하는 과정에서 발생한 오류들과 SSR의 대한 개념의 미흡으로 마이그레이션함에 있어서 어려움이 있어 이렇게 wiki를 통해 SSR을 알아보고 개념을  잡고 마이그레이션을 해보려 한다.

# 참고문헌
- [vite 공식문서](https://ko.vite.dev/guide/ssr)
- [vite 마이그레이션 영상](https://www.youtube.com/watch?v=89jM6LYsnAM)
- [vite 마이그레이션 Github](https://github.com/hoosierhuy/vite-react-server-side-render/tree/main)

# CSR이란
CSR은 Client Side Rendering의 약자이다. 렌더링이 클라이언트쪽에서 일어나는 것이다. 클라이언트가 해당 사이트에 접속하는 순간 클라이언트에서 서버에게 요청을 한다. 서버는 요청을 받고 HTML과 JS를 보내준다. 여기서 착각을 하지 않아야 하는 것은 서버라는 단어이다. 서버라는 단어 자체는 너무 넓은 범주를 지칭하고 있다. 여기에서 말하는 서버는 웹 서버를 의미한다.

# SSR이란
SSR은 Server Side Rendering의 약작이며, CSR과 달리 서버에서 클라이언트가 바로 렌더링 직전인 HTML파일을 만들어 준다. 따라, 클라이언트가 서버로부터 HTML을 받으면 HTML이 즉시 렌더링 되며 UIUX적으로 동작 가능한 상태라는 인지를 인터페이스로부터 시각적 반영을 해준다. 하지만 HTML만 렌더링이 완료 된 것 이기 때문에 JS는 읽히기 전이라서 조작은 불가능하다. 여기서 JS는 클라이언트에서 받아 다운로드가 완료되는 시점부터 동작할 수 있게 된다.

# 결론
CSR은 초기로딩 시간이 있기 때문에 비어있는 HTML을 보고 있는 클라이언트 입장에서는 매우 당혹스럽다. 이에 SSR은 렌더링이 완료된 HTML을 인터페이스에서 시각적으로 읽고 있는 동안 JS가 클라이언트 쪽에서 다운되고 완료되며, 클라이언트는 CSR에 비해 SSR은 시각적 불편함과 웹 사이트 이탈을 미연에 방지를 할 수 있게 된다. 따라서 CSR은 서버 부하가 적고 SSR은 서버 부하가 높다.

---

# 코드로 보는 CSR
CSR의 디렉토리는 기본적으로 express, server 없이 오로지 컴파일 package로 잘 동작을 한다. 그래서 스캐폴딩방식에서 제공해주는 구조를 생각하면 쉽다.

# 코드로 보는 SSR
SSR은 CSR과 달리 server코드를 직접 마이그레이션 해야 한다. server.js 파일을 보면서 server 코드를 살펴보자.
```
const templateHtml = isProduction
  ? await fs.readFile('./dist/client/index.html', 'utf-8')
  : ''
```
해당 코드는 비동기적으로 `./dist/client/index.html` 파일을 미리 읽는다. 그리고 클라이언트가 요청이 들어오게 되면 SSR 미들웨어를 사용한다.

```
// Add Vite or respective production middlewares
/** @type {import('vite').ViteDevServer | undefined} */
let vite
if (!isProduction) {
  const { createServer } = await import('vite')
  vite = await createServer({
    server: { middlewareMode: true },
    appType: 'custom',
    base,
  })
  app.use(vite.middlewares)
} else {
  const compression = (await import('compression')).default
  const sirv = (await import('sirv')).default
  app.use(compression())
  app.use(base, sirv('./dist/client', { extensions: [] }))
}
```
여기서 isProdution이 true라면 else문이 실행이 된다. `compression()`은 Gzip 압축 활성화 (HTML, CSS, JS 파일 크기를 줄여서 전송)되며 `sirv`는 sirv('./dist/client', { extensions: [] }) → 정적 파일(dist/client 내부 파일) 제공하는 패키지 함수들이다. 이제 정상적으로 app(express())이 동작하게 되면 마지막으로 렌더링을 하게 되는데 해당 코드는 다음과 같다.
```
app.use('*all', async (req, res) => {
  try {
  <-- 이하생략 -->
  } else {
      template = templateHtml
      render = (await import('./dist/server/entry-server.js')).render
    }
```
번들링된 entry-server.js를 index.html에 `<!--app-html-->`로 처리해둔 부분을 스위치하게 되며 이를 클라이언트에게 응답 값을 전송해준다.

# CSS를 인식하지 못하는 문제

# 이미지를 인식하지 못하는 문