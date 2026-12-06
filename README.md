# aquaheyday · Developer Portfolio

GitHub Pages용 반응형 개발자 포트폴리오입니다. HTML, CSS, JavaScript로 구성해 빌드나 패키지 설치가 필요 없습니다.

## 로컬에서 보기

저장소 루트에서 실행한 뒤 `http://localhost:8000`으로 접속하세요.

```sh
python3 -m http.server 8000
```

## GitHub Pages 배포

1. 파일을 GitHub 저장소의 기본 브랜치에 커밋하고 푸시합니다.
2. 저장소의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**를 선택합니다.
3. 푸시한 브랜치와 **/(root)**를 선택하고 저장합니다.
4. 배포가 완료되면 `https://aquaheyday.github.io/`에서 확인합니다.

`.nojekyll`은 정적 파일을 그대로 제공하기 위한 파일입니다. 별도의 빌드 워크플로는 필요하지 않습니다.

## 나의 정보로 수정하기

- `index.html`: 소개 문구, 프로젝트 카드, GitHub 링크, 연락처, 페이지 제목과 설명
- `styles.css`: `:root`의 색상 변수와 반응형 레이아웃
- `script.js`: 분야별 프로젝트 필터, 테마 설정 저장, 푸터 연도
- `favicon.svg`: 브라우저 탭 아이콘

프로젝트 영역은 편집용 예시를 포함합니다. 실제 프로젝트의 이름·설명·기술·저장소 주소로 교체하고 예시 배지를 제거하세요. 카드를 추가하면 전체 필터의 개수도 수정하세요. 새로운 분야를 추가할 때는 필터 버튼의 `data-filter`와 카드의 `data-category`를 일치시키세요.

연락처는 현재 GitHub 프로필로 연결됩니다. 이메일을 공개하려면 실제 주소의 `mailto:` 링크로 교체할 수 있습니다. 경력, 이메일, 사용 기술 등 확인되지 않은 개인 정보는 포함하지 않았습니다.

Google Fonts를 사용할 수 없는 환경에서는 시스템 sans-serif 글꼴로 표시됩니다. 사이트의 나머지 기능에는 외부 라이브러리가 필요하지 않습니다.
