# 🪪 Project 인가(Authorization) 로직 구현

## 현재 인증/인가 구조

### 인증(Authentication) 시스템
- **JWT 기반 인증**
  - 일반 사용자: 로그인 시 발급되는 표준 JWT
  - 게스트/뷰어: Project 공유 시 발급되는  UUID를 통해 접근

### 인가(Authorization) 계층
```
Team 레벨
└── Owner/Member (팀의 모든 프로젝트 접근/편집)
    └── Project 레벨
        └── Traveler (특정 프로젝트 접근/편집)
            └── 외부 접근 레벨
                ├── Guest (읽기/쓰기)
                └── Viewer (읽기 전용)
```

## 권한별 상세 역할

### 1. Team 기반 권한: Owner & Member
- **접근 범위**: Team 내 모든 Project
- **주요 기능**:
  - ✅ 프로젝트 생성/수정/삭제
  - ✅ Traveler 초대
  - ✅ 외부 공유 링크 생성
  - ✅ 모든 컨텐츠 접근/수정

### 2. Project 기반 권한: Traveler
- **접근 범위**: 초대받은 특정 Project
- **주요 기능**:
  - ✅ 프로젝트 컨텐츠 생성/수정
  - ❌ 다른 Team Project 접근 불가

### 3. 외부 접근 권한
#### Guest
- **접근 범위**: 공유받은 Project
- **주요 기능**:
  - ✅ 컨텐츠 생성/수정
  - ✅ Guest 표시와 함께 작성
  - ⏱️ 제한된 기간 동안 접근

#### Viewer
- **접근 범위**: 공유받은 Project
- **주요 기능**:
  - ✅ 읽기 전용 접근
  - ❌ 컨텐츠 수정 불가

## 인증/인가 시퀀스

```mermaid
sequenceDiagram
    actor User
    participant API
    participant AuthGuard
    participant ProjectService
    participant TeamService

    User->>API: API 요청 + JWT
    Note over AuthGuard: @RequiredAccessRole 어노테이션 체크
    API->>AuthGuard: 권한 검증 요청
    AuthGuard->>AuthGuard: JWT 토큰 검증
    
    alt 일반 사용자 토큰
        AuthGuard->>TeamService: Team 멤버십 확인
        TeamService-->>AuthGuard: Team 권한 반환
        AuthGuard->>ProjectService: Project 권한 확인
        ProjectService-->>AuthGuard: Traveler 권한 반환
    else 게스트/뷰어 토큰
        AuthGuard->>ProjectService: Project 공유 설정 확인
        ProjectService-->>AuthGuard: 접근 권한 반환
    end
    
    alt 권한 충족
        AuthGuard-->>API: 권한 승인
        API->>User: API 응답
    else 권한 부족
        AuthGuard-->>API: 권한 거부
        API->>User: 401/403 에러
    end
```

## 구현 세부사항

### 1. 권한 검증 어노테이션
```java
@RequiredAccessRole(role = ProjectRole.MEMBER)
public class ProjectController {
    @GetMapping("/api/projects/{projectId}")
    public ProjectResponse getProject(@PathVariable Long projectId) {
        return projectService.getProject(projectId);
    }
}
```

### 2. 권한 검증 프로세스
1. JWT 토큰 검증
2. Project 접근 권한 확인
   - Team 멤버십 확인 (Owner/Member)
   - Traveler 관계 확인
   - Guest/Viewer 공유 설정 확인
3. API 요구 권한과 사용자 권한 비교
4. 권한 부족 시 401/403 반환



### 3. 에러 처리
- **401 Unauthorized**: 유효하지 않은 토큰
- **403 Forbidden**: 권한 부족
