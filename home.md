#  모여행 프로젝트 위키 🌏
## 📚 백엔드 가이드
- [Project 인가(Authorization) 로직 구현](Project-인가(Authorization)-로직-구현)
- [✅ 공통 응답 가이드 (Global Success)](공통-응답-가이드-(Global-Success))
- [🍪 쿠키 보안 설정 가이드](쿠키-보안-설정-가이드)
- [✨ 코드 컨벤션 가이드](코드-컨벤션-가이드)
- [📝 Swagger 문서화 가이드](Swagger-문서화-가이드)

## 📌 주요 문서 요약

### Authorization
- 권한 체계: Owner & Member, Traveler, Guest, Viewer
- 구현 방식: 커스텀 어노테이션 기반 권한 검증
- JWT 토큰 기반 인증

### 응답 표준화
- `GlobalSuccessResponseHandler`를 통한 일관된 응답 포맷
- 성공/에러 응답 구조 통일
- HTTP 상태 코드와 비즈니스 코드 매핑

### 보안
- 쿠키 보안 설정 (Secure, HttpOnly, SameSite)
- 환경별 설정 분리 (local/production)
- CSRF/XSS 방지

### 코드 컨벤션
- Entity 설계 규칙
- Repository/Service/Controller 계층별 규칙
- DTO 설계 및 빌더 패턴 활용
- API 버전 관리

### API 문서화
- Swagger/OpenAPI 기반 문서화
- API 그룹화 및 상세 설명
- 요청/응답 예시 제공

## 🔄 업데이트 내역
마지막 업데이트: 2025-09-15
