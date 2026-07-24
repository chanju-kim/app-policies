# app-policies

Chanju Kim이 만든 iOS 앱들의 **개인정보처리방침 · 지원 페이지**를 모아둔 정적 사이트다.
App Store Connect가 앱마다 공개 URL을 필수로 요구하기 때문에 존재한다.

앱 소스는 각자의 비공개 저장소에 있고, 이 저장소에는 **공개해도 되는 문서만** 둔다.

## 공개 URL

<https://chanju-kim.github.io/app-policies/>

| 앱 | 개인정보처리방침 | 지원 |
| --- | --- | --- |
| 한번더? | `/app-policies/hanbeondeo/privacy.html` | `/app-policies/hanbeondeo/support.html` |
| 내기고? | `/app-policies/naegigo/privacy.html` | `/app-policies/naegigo/support.html` |

## 구조

```
.
├── .nojekyll        # Jekyll 빌드를 끈다 (정적 HTML만 서빙)
├── index.html       # 앱 목록
├── style.css        # 전 페이지 공용 스타일 (다크 모드 대응)
├── hanbeondeo/
│   ├── privacy.html
│   └── support.html
└── naegigo/
    ├── privacy.html
    └── support.html
```

Jekyll을 쓰지 않으므로 빌드 단계가 없다. `main`에 푸시하면 GitHub Pages가 그대로 서빙한다.

## 앱을 추가할 때

1. `<앱이름>/` 디렉터리를 만들고 `privacy.html`, `support.html`을 추가한다.
   기존 앱 파일을 복사해 내용만 바꾸는 편이 빠르다. CSS 경로는 `../style.css`다.
2. `index.html`의 `.apps` 목록에 항목을 추가한다.
3. 이 README의 표에 URL을 추가한다.

## 문서를 고칠 때

- 내용을 바꿨으면 각 페이지의 **최종 수정일**을 함께 갱신한다.
- 개인정보처리방침의 내용은 **실제 코드와 일치해야 한다.** 앱에 저장 기능이나 SDK를
  추가했다면 방침도 같이 고쳐야 한다. 특히 `UserDefaults` 같은 Required Reason API를
  새로 쓰기 시작하면 앱 쪽 `PrivacyInfo.xcprivacy`도 함께 손봐야 한다.
