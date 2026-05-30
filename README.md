# Minday Landing Page

인스타그램 광고용 단일 링크 랜딩 페이지. iOS/Android 자동 감지 → 해당 스토어로 리다이렉트.

## 구조
- `index.html` — 단일 페이지 (HTML + 인라인 CSS + 인라인 JS)

## 동작
1. 사용자가 광고 클릭 → 이 페이지 도달
2. User-Agent 감지:
   - iPad/iPhone → App Store 자동 이동 (0.8초 후)
   - Android → Play Store 자동 이동 (0.8초 후)
   - PC/기타 → 두 버튼 표시
3. 인스타/카카오톡/페이스북 인앱 브라우저 감지 시 "외부 브라우저에서 열기" 안내 노출
4. UTM 파라미터가 있으면 스토어 링크에 그대로 전달

## 광고 링크 예시
```
https://<your-vercel-domain>.vercel.app/?utm_source=instagram&utm_medium=cpc&utm_campaign=launch
```

## 스토어 링크
- App Store: https://apps.apple.com/kr/app/minday/id6767638626
- Play Store: https://play.google.com/store/apps/details?id=com.sjunx.minday&hl=ko

## 배포
Vercel 에 GitHub 연동하면 main 푸시 시 자동 재배포.
