# Prep Tracker — 배포 가이드

주간 식단·운동 자동 보고 트래커 (React + Vite + PWA).
데이터는 IndexedDB로 **기기에 영구 저장**되며, 폰 홈 화면에 추가하면 앱처럼 실행됩니다.

## 가장 쉬운 배포 (Vercel, 추천)

1. https://github.com 에서 새 저장소(repository) 생성
2. 이 폴더의 모든 파일을 그 저장소에 업로드 (드래그&드롭 가능)
   - `node_modules`, `dist` 폴더는 올리지 않아도 됩니다 (.gitignore 처리됨)
3. https://vercel.com 가입 → "Add New Project" → 방금 만든 깃허브 저장소 선택
4. 별도 설정 없이 "Deploy" 클릭 → 1~2분 뒤 URL 생성 완료

## Netlify로 배포 (대안)

1. https://app.netlify.com → "Add new site" → "Import an existing project"
2. 깃허브 저장소 연결 → 자동으로 `netlify.toml` 인식 → Deploy

## 깃허브 없이 Netlify에 바로 올리기 (가장 빠름)

1. 로컬에서 `npm install` 후 `npm run build` 실행
2. 생성된 `dist` 폴더를 https://app.netlify.com/drop 에 드래그&드롭
3. 즉시 URL 생성

## 폰에서 앱처럼 쓰기

- 배포된 URL을 폰 브라우저(Safari/Chrome)로 열기
- **iPhone**: 공유 버튼 → "홈 화면에 추가"
- **Android**: 메뉴(⋮) → "홈 화면에 추가" 또는 "앱 설치"
- 홈 화면 아이콘으로 실행하면 주소창 없이 전체화면 앱처럼 작동

## 로컬에서 테스트

```bash
npm install
npm run dev      # 개발 서버
npm run build    # 배포용 빌드 (dist 폴더 생성)
npm run preview  # 빌드 결과 미리보기
```

## 데이터 저장 안내

- 모든 기록은 사용 중인 **기기·브라우저에 저장**됩니다 (서버 없음).
- 브라우저 데이터를 지우면 기록도 삭제되니 주의하세요.
- 기기 간 동기화는 지원하지 않습니다.
