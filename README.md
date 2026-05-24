# 일과 PWA · 설치 가이드

이 폴더에는 5개 파일이 있습니다.

```
index.html
manifest.json
sw.js
icon-192.png
icon-512.png
apple-touch-icon.png
```

PWA를 폰에서 앱처럼 쓰려면 **HTTPS로 호스팅**되어야 합니다. (file:// 로 열면 service worker가 작동 안 함). GitHub Pages가 무료에 가장 간단합니다. 아래 순서대로 따라 하세요.

---

## 1단계 · GitHub 계정 + 저장소 만들기

1. https://github.com 가서 가입 (이메일만 있으면 됨)
2. 오른쪽 위 `+` 버튼 → `New repository`
3. Repository name: `schedule` (아무거나 가능)
4. **Public** 선택 (Pages는 무료 플랜에서 Public만 됨)
5. `Create repository`

## 2단계 · 파일 업로드

1. 만든 저장소 페이지에서 `uploading an existing file` 링크 클릭
2. 이 폴더 안의 **6개 파일 전부** 드래그해서 올리기
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. 페이지 아래 `Commit changes` 클릭

## 3단계 · Pages 활성화

1. 저장소 상단 `Settings` 탭
2. 왼쪽 메뉴 `Pages`
3. Source: `Deploy from a branch`
4. Branch: `main` / Folder: `/ (root)` → `Save`
5. 1~2분 기다리면 위쪽에 URL 표시됨
   - 형식: `https://<내아이디>.github.io/schedule/`

## 4단계 · 폰에 설치

### 안드로이드 (크롬)
1. 폰 크롬에서 위 URL 열기
2. 잠시 뒤 하단에 `INSTALL` 버튼 뜸 → 누르기
3. 또는 우상단 `⋮` 메뉴 → `홈 화면에 추가`
4. 홈 화면에 라임색 체크 아이콘 생김

### 아이폰 (사파리)
1. 사파리에서 URL 열기 (크롬 말고 사파리)
2. 하단 공유 버튼 `⬆️`
3. `홈 화면에 추가`
4. 홈 화면에 아이콘 생김

---

## 매일 일과 업데이트하는 법

매일 일과가 바뀌니까, 새 일과를 받으면 `index.html` 안의 데이터만 바꾸면 됩니다.

`index.html`을 텍스트 에디터(메모장이나 VSCode 등)로 열면 `<script>` 안에 이 부분이 있습니다:

```javascript
const STORAGE_KEY = 'schedule-2026-05-25';  // 날짜 바꾸기
const SHOOT_DATE = new Date(2026, 4, 25);   // 월은 0부터 시작 (4 = 5월)

const PREP_TASKS = [
  { id: 'p1', text: '...' },  // 여기 수정
  ...
];

const SCHEDULE = [
  { id: 's1', start: '10:00', end: '', tag: 'WAKE', task: '기상', detail: '...' },
  ...
];
```

이 부분만 바꾸고 GitHub에 다시 올리면 1~2분 후 폰 앱에서도 자동 반영됩니다. (한 번 더 앱 열면 새 데이터로 갱신)

저한테 그날 일과를 받으면 새로 만든 `index.html` 통째로 드리겠습니다. 그러면 GitHub에서 파일만 교체하시면 됩니다.

---

## 문제가 생기면

- **앱 설치 버튼이 안 뜸**: 사이트를 한 번 닫았다가 다시 열어보세요. 또는 안드로이드 크롬 최신 버전인지 확인.
- **체크가 저장 안 됨**: 시크릿 모드/프라이빗 브라우징에서는 저장 안 됩니다. 일반 모드로 여세요.
- **오프라인에서 안 열림**: 최소 한 번은 온라인에서 열어야 service worker가 캐시함.
- **아이콘이 안 보임**: 캐시 문제. 폰 크롬 설정 → 사이트 데이터 삭제 후 재방문.
