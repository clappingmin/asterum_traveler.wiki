## 문서 목적
이 문서는 기존 SPA 구조에서 발생한 SEO 최적화 문제를 해결하고자 vite-plugin-ssr을 도입하게 된 기술적 배경과 도입 과정을 정리한 기록이다.

##  도입 배경 및 목표
기존 프로젝트는 React 기반의 SPA(Single Page Application)로 구성되어 있어, 클라이언트 사이드에서만 렌더링이 이루어지고 있었다. 이로 인해 다음과 같은 문제가 발생했다.
- 검색 엔진(특히 Google 이외)에서 페이지 내용을 제대로 크롤링하지 못함
- SNS 공유 시 메타 태그가 반영되지 않아, 링크 미리보기에 문제가 생김
- 초기 로딩 시 사용자 경험(UX)이 자연스러우나, SEO가 완전히 무시되는 구조
 
따라서 검색 엔진 최적화(SEO) 대응을 위해 SSR(Server Side Rendering) 방식의 도입이 필요했고, 이를 위해 선택한 도구가 vite-plugin-ssr 이었다.

## 목표
기존의 ```index.html```에서 고정된 meta 태그가 아닌 페이지별로 다르게 메타 태그를 적용하여 SEO 최적화를 한다.

### 1차 선택 방안: react-helmet-async
초기에는 SPA 구조를 그대로 유지한 채 SEO 대응을 시도하고자, 클라이언트 사이드에서 동적으로 <meta> 태그를 설정할 수 있는 라이브러리인 ```react-helmet-async```를 도입했다.

```tsx
import { Helmet } from 'react-helmet-async';

<Helmet>
  <title>페이지 제목</title>
  <meta name="description" content="설명 내용" />
</Helmet>
```
이 방식은 라우트 변경에 따라 메타태그도 즉시 반영 가능하고  React 컴포넌트 수준에서 손쉽게 메타태그를 설정할 수 있다. 그러나 검색 엔진 크롤러(특히 JS 실행을 지원하지 않는 봇)나 SNS 링크 공유에서는 여전히 다음과 같은 문제가 발생했다.
- 크롤러는 JS가 실행되기 전의 HTML만 보기 때문에, <title>, <meta> 등이 반영되지 않음
- SNS 공유 시에도 링크 미리보기에 설정한 이미지, 설명, 제목 등이 정상 반영되지 않음
- 결과적으로 SEO와 오픈그래프(OG) 대응에는 실패

이러한 한계로 인해 정적 HTML 수준에서 메타태그가 삽입되는 SSR 구조가 필요하다는 판단에 도달했다.

### 2차 선택 방안: vite-plugin-ssr