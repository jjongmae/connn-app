<h1 align="center">
  <img src="frontend/public/resource/icon_logo_connn.svg" width="60" alt="CONNN Logo" /><br/>
  CONNN
</h1>

<p align="center">
  게임 · 관심사 기반 실시간 음성 채팅 플랫폼
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.io-4.7.5-010101?style=flat-square&logo=socket.io&logoColor=white" />
  <img src="https://img.shields.io/badge/WebRTC-P2P-333333?style=flat-square&logo=webrtc&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white" />
</p>

---

<p align="center">
  <img src="connn.png" alt="CONNN 서비스 화면" width="50%" />
</p>

---

## 📌 프로젝트 소개

**CONNN**은 게임 유저 및 관심사가 같은 사람들이 실시간으로 소통할 수 있는 웹 기반 음성 채팅 플랫폼입니다.

WebRTC P2P 기술을 활용해 별도의 프로그램 설치 없이 브라우저만으로 음성 채팅이 가능하며, 텍스트 채팅과 사용자 제어 기능을 함께 제공합니다. 게임 카테고리별로 채팅방을 분류해 원하는 유저와 빠르게 연결될 수 있도록 설계했습니다.

---

## ✨ 주요 기능

### 🎙 실시간 음성 채팅
- WebRTC P2P 연결 기반의 저지연 음성 통신
- Web Audio API를 활용한 음성 활동 감지 및 시각화 (발언자 테두리 표시)
- 개인 마이크 / 상대방 스피커 개별 음소거

### 💬 텍스트 채팅
- RTCDataChannel을 통한 실시간 텍스트 메시지 송수신
- 입장 / 퇴장 시스템 메시지 및 효과음 제공
- URL 자동 링크 변환

### 🏠 채팅방 관리
- 카테고리 · 제목 · 최대 인원 설정으로 방 생성
- 카테고리 필터링 및 키워드 검색 (디바운스 처리)
- 초대 링크 생성 및 복사로 간편한 참여 유도
- 모든 사용자 퇴장 시 채팅방 자동 삭제

### 👑 방장 권한
- 특정 사용자 강제 퇴장 (kick)
- 방장 / 게스트 권한 구분

---

## 🛠 기술 스택

| 구분 | 기술 |
|------|------|
| **Frontend** | React 18, React Router DOM v6, Socket.io-client |
| **Backend** | Node.js, Express.js, Socket.io |
| **Database** | MySQL 8 (mysql2) |
| **실시간 통신** | WebRTC (RTCPeerConnection, RTCDataChannel), Socket.io |
| **인프라** | Rocky Linux, Nginx, PM2 |
| **CI/CD** | GitHub Actions |

---

## 📁 프로젝트 구조

```
connn-app/
├── backend/
│   ├── bin/www                          # 서버 진입점 (포트 3100)
│   ├── db/
│   │   └── connn.sql                    # DB 스키마 및 초기 데이터
│   └── src/
│       ├── app.js                       # Express 앱 설정 (CORS, 미들웨어)
│       ├── socket.js                    # Socket.io 이벤트 핸들러 (WebRTC 시그널링)
│       ├── controllers/
│       │   ├── categoriesController.js  # 카테고리 CRUD
│       │   └── chatRoomsController.js   # 채팅방 CRUD
│       ├── routes/
│       │   ├── categoriesRouter.js
│       │   └── chatRoomsRouter.js
│       └── database/
│           └── db.js                    # MySQL 커넥션 풀
│
└── frontend/
    ├── public/
    │   ├── resource/                    # SVG 아이콘, 게임 로고 이미지
    │   ├── sounds/                      # 입장/퇴장 효과음
    │   └── ui.css                       # 전역 UI 스타일
    └── src/
        ├── App.js                       # 라우팅 설정
        ├── components/
        │   ├── mainPage.js              # 채팅방 목록 / 검색 / 필터
        │   ├── chatRoom.js              # 음성+텍스트 채팅 (WebRTC 핵심 로직)
        │   ├── createChatModal.js       # 채팅방 생성 모달
        │   ├── enterChatModal.js        # 채팅방 입장 모달
        │   └── invitePage.js            # 초대 링크 처리 페이지
        └── utils/
            └── commonFunctions.js       # 공통 유틸 함수
```

---

## ⚙️ 설치 및 실행

### 사전 요구사항

- Node.js 18 이상
- MySQL 8.0 이상
- npm

---

### 1. 저장소 클론

```bash
git clone https://github.com/jjongmae/connn-app.git
cd connn-app
```

---

### 2. 데이터베이스 설정

```bash
# DB 생성 및 스키마 적용
mysql -u root -p < backend/db/connn.sql
```

---

### 3. 백엔드 설정 및 실행

```bash
cd backend

# 환경변수 파일 생성
cp .env.example .env
```

`.env` 파일을 열어 DB 접속 정보를 입력합니다.

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=connn
```

```bash
# 의존성 설치 및 서버 실행
npm install
npm start
# → http://localhost:3100
```

---

### 4. 프론트엔드 설정 및 실행

```bash
cd frontend

# 환경변수 파일 생성
cp .env.example .env
```

`.env` 파일 내용 확인 (기본값으로 동작):

```env
NODE_ENV=development
REACT_APP_API_HOST=localhost
REACT_APP_API_PORT=3100
```

```bash
# 의존성 설치 및 개발 서버 실행
npm install
npm start
# → http://localhost:3000
```

---

## 📡 API 명세

### 채팅방

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/chatRooms` | 채팅방 목록 조회 (정원 미만만 반환) |
| `POST` | `/api/chatRooms` | 채팅방 생성 |
| `GET` | `/api/chatRooms/:id` | 특정 채팅방 조회 |
| `PUT` | `/api/chatRooms/:id` | 채팅방 정보 수정 |
| `DELETE` | `/api/chatRooms/:id` | 채팅방 삭제 |
| `POST` | `/api/chatRooms/search` | 카테고리 + 키워드 검색 |

### 카테고리

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/categories` | 카테고리 목록 조회 |
| `POST` | `/api/categories` | 카테고리 생성 |
| `PUT` | `/api/categories/:id` | 카테고리 수정 |
| `DELETE` | `/api/categories/:id` | 카테고리 삭제 |

---

## 🔌 Socket.io 이벤트

### Client → Server

| 이벤트 | 설명 | 데이터 |
|--------|------|--------|
| `join` | 채팅방 입장 | `{ roomId, name, auth }` |
| `offer` | WebRTC Offer 전달 | `{ sdp, to }` |
| `answer` | WebRTC Answer 전달 | `{ sdp, to }` |
| `candidate` | ICE Candidate 전달 | `{ candidate, to }` |
| `kickUser` | 사용자 강제 퇴장 | `{ userId }` |

### Server → Client

| 이벤트 | 설명 | 데이터 |
|--------|------|--------|
| `userId` | 소켓 연결 시 UUID 발급 | `string` |
| `allUsers` | 입장 시 기존 사용자 목록 | `[{ userId, name, auth }]` |
| `userJoined` | 새 사용자 입장 알림 | `{ userId, name, auth }` |
| `userDisconnected` | 사용자 퇴장 알림 | `string (userId)` |
| `offer` / `answer` / `candidate` | WebRTC 시그널링 릴레이 | 각 SDP / ICE 데이터 |
| `kickUser` | 강제 퇴장 알림 | `{ userId }` |
| `roomFull` | 정원 초과 알림 | `{ message }` |
| `duplicateName` | 닉네임 중복 알림 | `{ message }` |

---

## 🗄 데이터베이스 스키마

```sql
-- 카테고리
CREATE TABLE categories (
  category_id   INT AUTO_INCREMENT PRIMARY KEY,
  category_name VARCHAR(255) NOT NULL,
  description   TEXT,
  created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 채팅방
CREATE TABLE chat_rooms (
  room_id       INT AUTO_INCREMENT PRIMARY KEY,
  category_id   INT NOT NULL,
  title         VARCHAR(255) NOT NULL,
  total_members INT NOT NULL,
  status        VARCHAR(50),
  created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**기본 카테고리**: ALL / 리그 오브 레전드 / 배틀 그라운드 / 발로란트 / 오버워치 / 주식·코인 / 잡담

---

## 🚀 배포 구조

GitHub Actions를 통해 `main` 브랜치 푸시 시 자동 배포됩니다.

```
GitHub Push → GitHub Actions
  ├── SSH로 서버 접속
  ├── git pull (최신 코드 반영)
  ├── PM2 재시작 (백엔드)
  ├── npm run build (프론트엔드)
  └── Nginx 정적 파일 배포 및 재시작
```

**서버 환경**: Rocky Linux · Nginx · PM2

---

## 📝 환경변수 목록

### Backend `.env`

| 변수 | 설명 | 기본값 |
|------|------|--------|
| `DB_HOST` | DB 호스트 | `localhost` |
| `DB_USER` | DB 사용자 | `root` |
| `DB_PASSWORD` | DB 비밀번호 | - |
| `DB_NAME` | DB 명 | `connn` |

### Frontend `.env`

| 변수 | 설명 | 기본값 |
|------|------|--------|
| `NODE_ENV` | 실행 환경 | `development` |
| `REACT_APP_API_HOST` | API 서버 호스트 | `localhost` |
| `REACT_APP_API_PORT` | API 서버 포트 | `3100` |

---

## 📄 라이선스

MIT License
