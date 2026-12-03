# ROASTLOG

Union Roast Log의 버전별 HTML 아카이브입니다.

## 구성

- `index.html`: GitHub Pages 기본 접속 화면 (v8)
- `archive/v1/` ~ `archive/v8/`: 각 버전 원본 HTML 보관

각 버전 폴더의 `index.html`은 해당 버전을 바로 실행할 수 있도록 만든 파일이며, 원래 파일명도 함께 보존했습니다. HTML 내부 코드는 수정하지 않았습니다.

## GitHub Pages 배포

1. GitHub에서 새 저장소 `ROASTLOG`를 만듭니다.
2. 이 ZIP의 압축을 풉니다.
3. 저장소 최상위에 `index.html`, `README.md`, `archive/`가 보이도록 업로드합니다.
4. 저장소의 **Settings → Pages**로 이동합니다.
5. **Deploy from a branch**를 선택하고 `main` 브랜치의 `/(root)`를 지정한 뒤 저장합니다.
6. 잠시 후 `https://<GitHub아이디>.github.io/ROASTLOG/`에서 v8이 열립니다.

## 이전 버전 열기

- `/archive/v1/`부터 `/archive/v8/`까지 주소 끝에 버전 경로를 붙이면 됩니다.

## 데이터 저장 참고

현재 HTML은 브라우저 `localStorage` 기반으로 동작합니다. GitHub Pages에 배포하는 것만으로 서버 저장이나 기기 간 동기화가 활성화되지는 않습니다. 서버 동기화가 필요하면 별도로 백엔드 연동이 필요합니다.
