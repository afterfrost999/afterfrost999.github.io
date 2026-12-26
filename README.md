# afterfrost999.github.io

루트(`/`)는 포트폴리오 페이지이고, 아래 경로는 각 서비스로 연결하는 고정 주소입니다.
`main` 브랜치에 push하면 GitHub Pages가 자동으로 배포합니다.

| 고정 주소 | 서비스 | 파일 |
| --- | --- | --- |
| https://afterfrost999.github.io/pickong/ | 찜콩 | `pickong/index.html` |
| https://afterfrost999.github.io/voin/ | Voin | `voin/index.html` |

실제 서비스 주소는 각 파일의 `<base href="...">` 한 곳에만 있습니다.

## 서비스 주소 변경

1. 새 주소가 브라우저에서 HTTPS로 정상 접속되는지 먼저 확인합니다.
2. 해당 `index.html`의 `<base href="...">` 값만 새 주소로 바꿉니다. `https://`로 시작하고 `/`로 끝나야 합니다.

   ```html
   <base href="https://새-주소/" />
   ```

3. `main`에 커밋 · push한 뒤 고정 주소로 접속해 새 주소로 이동하는지 확인합니다.

GitHub Pages는 페이지를 최대 10분(`Cache-Control: max-age=600`) 캐시하며 이 값은 바꿀 수 없습니다.
배포 직후에는 이전 주소로 이동할 수 있으므로, 이전 주소가 종료되기 전에 미리 변경합니다.

## 새 프로젝트 추가

1. `voin/` 폴더를 복사해 새 이름으로 만듭니다. 폴더 이름이 고정 주소의 경로가 됩니다. (영어 소문자)
2. 새 `index.html`에서 아래 값을 바꿉니다.
   - `<base href>`: 서비스 주소
   - `<title>`과 `<h1>`: 프로젝트 이름
   - `--brand`, `--on-brand`: 버튼 배경색과 글자색
3. 로고가 있으면 `pickong/index.html`의 `.logo` 스타일(2곳)과 `<img class="logo">`를 참고해 넣습니다.
   `<base>` 때문에 상대 경로 이미지는 서비스 주소에서 찾게 되므로 `data:` URI로 넣습니다.
4. 위 표에 새 주소를 추가합니다.
