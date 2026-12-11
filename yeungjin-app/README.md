# 영진전문대학교 안드로이드 앱

기존 웹페이지(Supabase 로그인·게시판)를 Capacitor로 감싼 안드로이드 앱입니다.
GitHub에 올리면 GitHub Actions가 자동으로 APK를 빌드해 **Releases**에 올려 줍니다.

## 사용 방법
1. GitHub에서 새 저장소를 만든다.
2. 이 폴더의 모든 파일(숨김 폴더 `.github` 포함)을 저장소에 올린다. (브랜치 이름: `main`)
3. 저장소의 **Actions** 탭에서 "Build Android APK"가 끝날 때까지 기다린다 (약 5~8분).
4. 오른쪽 **Releases**에서 `yeungjin-app.apk`를 받아 폰에 설치한다.
   (폰에서 "출처를 알 수 없는 앱 설치"를 허용해야 합니다.)

## 수정할 때
`www/index.html`을 고쳐서 올리면 APK가 다시 만들어집니다.
