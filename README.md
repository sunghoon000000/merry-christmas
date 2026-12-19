# 도원네컷 — 사진 받는 페이지

도원고 컴퓨터 동아리 부스 '도원네컷'에서 찍은 사진을 QR로 받는 페이지예요.

사이트 주소: https://sunghoon000000.github.io/merry-christmas/

## 어떻게 돌아가나

1. 부스 노트북의 `도원네컷.html`이 사진을 찍으면 Firebase Firestore의 `booth/{id}`에 올려요.
   - 완성된 네컷: `booth/{12자리 id}`
   - 한 컷씩 원본: `booth/{id}-1` ~ `booth/{id}-4`
2. 인쇄된 사진의 QR은 `https://sunghoon000000.github.io/merry-christmas/?id={id}` 로 연결돼요.
3. 이 페이지(`index.html`)가 그 사진을 불러와 보여 주고 저장하게 해 줘요.

## 설정 (Firebase 콘솔에서 한 번)

1. **Authentication → 로그인 방법 → 익명**이 켜져 있어야 해요.
2. **Firestore Database → 규칙** 탭에 `firestore.rules` 내용을 붙여 넣고 **게시**해요.

## 축제가 끝나면

- 12월 24일까지만 열 수 있어요. 12월 25일 0시(KST)부터는 규칙 때문에 사진이 안 열리고, 그 뒤 사진은 모두 지워요.
- 사진을 완전히 지우려면 Firestore 콘솔에서 `booth` 컬렉션을 삭제해요.

## 관리자 사진 보관함
- `admin.html` (https://sunghoon000000.github.io/merry-christmas/admin.html)
- 관리자 비밀번호 계정으로 로그인하면 지금까지 찍은 사진이 날짜별로 보이고, 전체를 zip으로 받을 수 있어요.
- Firebase 콘솔에서 Authentication > 로그인 방법 > Google 사용, 설정 > 승인된 도메인에 `sunghoon000000.github.io` 추가가 필요해요.
