# X Project

사용자가 게시글을 올리고, 친구를 추가하고, 실시간으로 대화할 수 있는 소셜 웹 앱

[프로젝트 발표 자료 (PDF)](docs/X_Project.pdf)

## 주요 기능

- 회원가입, 로그인, 프로필 관리
- 이미지가 포함된 게시글 작성·수정·삭제와 좋아요
- 사용자 검색, 친구 요청, 친구 목록
- 실시간 1:1 채팅과 그룹 채팅

프론트엔드는 React와 Vite, 백엔드는 Express와 MongoDB를 사용하며, 실시간 채팅은 Socket.IO로 구현

## 개발 환경 실행

`backend/.env`에 사용할 MongoDB 연결 주소와 JWT 서명 키를 설정

```dotenv
MONGODB_URI=<MongoDB 연결 주소>
JWT_SECRET=<직접 생성한 서명 키>
```

프로젝트 루트에서 터미널을 두 개 열고 각각 실행

```bash
# 백엔드
cd backend
npm ci
npm run dev
```

```bash
# 프론트엔드
cd frontend
npm ci
npm run dev
```

로컬에서 연결하려면 `frontend/src`의 API·Socket.IO 주소를 `http://localhost:5000`으로 바꾸고, 
`backend/server.js`의 HTTP와 Socket.IO CORS 설정에 Vite가 출력한 프론트엔드 주소를 추가
