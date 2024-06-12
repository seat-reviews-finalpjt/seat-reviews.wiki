# ✅Account

**django JWT 기반**

**회원가입**

- 로그인하지 않은 사용자가 회원가입 폼을 통해 회원 가입
- 비밀번호는 보안을 위해 자동 해싱 처리


**로그인**

- IsAuthenticated 권한 클래스 사용하여 로그인 후 해당 서비스 사용할 수 있도록 함

**회원 프로필**

- 타인의 프로필

: 타 사용자의 usernamer과 프로필 이미지를 열람할 수 있도록 함

- 본인 프로필

: 사용자의 정보와 더불어, 회원 탈퇴 기능이 가능하도록 함 (메시지 창을 통한 2중 확인)

**Kakao 연동 로그인(O auth)**

- Kakao API 로그인 구현

: 사용자가 기존에 사용하던 kakao 계정을 통한 로그인 가능

: kakao 계정을 통한 로그인 시, 프로필 이미지가 기본값으로 설정.

> 회원가입 필수 입력 항목 (아이디와 닉네임의 경우, 중복확인 진행)
<img width="430" alt="image" src="https://github.com/seat-reviews-finalpjt/seat-reviews/assets/160835276/e910ab7e-64b8-4ee8-adab-fdd6df7cadba">


> 본인 프로필 화면
<img width="463" alt="image" src="https://github.com/seat-reviews-finalpjt/seat-reviews/assets/160835276/76f9ff70-6cba-455c-8e40-d18cf5b75f4f">
<img width="467" alt="image" src="https://github.com/seat-reviews-finalpjt/seat-reviews/assets/160835276/f7462b88-2f7d-4775-9709-0585c45f39fe">


> 로그인 화면
<img width="466" alt="image" src="https://github.com/seat-reviews-finalpjt/seat-reviews/assets/160835276/dfe1300a-9be0-4a1f-8c43-3e59d16e02c9">

