# 🪪 Project 인가(Authorization) 로직 구현

## 현재 인증/인가 시스템

### 인증 (Authentication)
모여행은 JWT 기반의 인증 시스템을 사용합니다:

1. **토큰 구조**
   - Access Token: API 접근용 (짧은 유효기간)
   - Refresh Token: Access Token 갱신용 (긴 유효기간)

2. **로그인 유형**
   - 일반 사용자: 정식 JWT 토큰 발급
   - 임시 사용자(Guest/Viewer): 제한된 권한의 임시 토큰 발급

### 인가 (Authorization)
각 API 엔드포인트는 최소 필요 권한이 명시되어 있으며, 4가지 권한 레벨로 관리됩니다:

#### 1. Owner & Member
- **권한 범위**: 팀의 모든 프로젝트
- **가능한 작업**:
  - 프로젝트 생성/수정/삭제
  - 멤버 초대/관리
  - 모든 콘텐츠 접근 및 수정
  - 외부 공유 링크 생성

#### 2. Traveler
- **권한 범위**: 초대받은 특정 프로젝트
- **가능한 작업**:
  - 프로젝트 콘텐츠 보기
  - 게시물 생성 및 수정
  - 댓글 작성
- **제한사항**: 다른 프로젝트 접근 불가

#### 3. Guest
- **권한 범위**: 공유 링크로 접근한 프로젝트
- **가능한 작업**:
  - 게시물 생성 및 수정
  - 댓글 작성
- **특이사항**: 작성자가 'guest'로 표시됨

#### 4. Viewer
- **권한 범위**: 공유 링크로 접근한 프로젝트
- **가능한 작업**:
  - 콘텐츠 조회만 가능
- **제한사항**: 수정/생성 권한 없음

## 시퀀스 다이어그램

### 1. 일반 사용자 인증 흐름
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Auth
    participant API
    participant DB

    User->>Frontend: 로그인 요청
    Frontend->>Auth: 인증 요청
    Auth->>DB: 사용자 검증
    Auth-->>Frontend: JWT 발급 (Access + Refresh)
    Frontend->>API: API 요청 + JWT
    API->>Auth: 토큰 검증 + 권한 확인
    Auth-->>API: 권한 검증 결과
    API-->>Frontend: API 응답
```

### 2. 임시 사용자(Guest/Viewer) 접근 흐름
```mermaid
sequenceDiagram
    actor Guest
    participant Frontend
    participant Auth
    participant API

    Guest->>Frontend: 공유 링크 접속
    Frontend->>Auth: 임시 토큰 요청
    Auth-->>Frontend: 제한된 JWT 발급
    Note over Auth: projectId, userType 포함
    Frontend->>API: API 요청 + 임시 JWT
    API->>Auth: 토큰 검증 + 권한 확인
    Auth-->>API: 제한된 권한 확인
    API-->>Frontend: API 응답
```

## 구현 세부사항

### 1. JWT 토큰 구조
```json
{
  "sub": "user@email.com",
  "type": "MEMBER/TRAVELER/GUEST/VIEWER",
  "projectId": "project-123",
  "exp": 1632150400
}
```

### 2. API 권한 설정
```java
@MinimumAuth(UserType.MEMBER)
@PostMapping("/projects")
public ResponseEntity<ProjectResponse> createProject() {
    // 구현 내용
}
```

### 3. 권한 검증 로직
1. JWT 토큰 유효성 검증
2. 사용자 타입 확인
3. 프로젝트 접근 권한 검증
4. API 최소 권한 요구사항 충족 확인

### 4. 에러 처리
- 401 Unauthorized: 인증 실패 또는 토큰 만료
- 403 Forbidden: 권한 부족
- 404 Not Found: 리소스 없음
