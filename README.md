# ai-glasses

카메라에 보이는 장면을 실시간으로 글로 설명하는 단일 파일 웹 페이지다.

- 파일: `index.html` 하나. 외부 스크립트나 CDN 의존성이 없다.
- 카메라는 HTTPS 주소(또는 `localhost`)에서만 켜진다.
- Anthropic API 키가 필요하다. 키는 페이지를 연 브라우저의 localStorage에만 저장하고 `api.anthropic.com`으로만 보낸다. 이 저장소에는 키를 넣지 않는다.
- 설명 한 번마다 API 호출 한 번이 과금된다. 모델과 간격은 페이지의 설정에서 바꾼다.

주소: https://whwhd11-hub.github.io/ai-glasses/
