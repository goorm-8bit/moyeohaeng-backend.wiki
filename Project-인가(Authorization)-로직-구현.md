[권한별 기능 메트릭스 v1.1](https://www.notion.so/goormkdx/v1-1-261c0ff4ce31800485d9c377873c1d54)

## 권한 요약
### Owner & Member 
- 같은 Team 속한 유저
- Team에서 생성한 모든 project에 접근과 편집할 권한이 있다. 


### Travler
- Owner가 특정 project에 초대할 수 있는 유저 
- project내에서 게시물 생성 가능 
- Team에서 생성된 다른 project에 접근 불가능

### Guest
- moyeoheang에 로그인 하지 않은 유저 
- Owner가 외부 링크 생성 후, 링크를 타고 들어온 유저 
- 게시물 생성, 수정 권한이 있음 (단, guest가 생성했다고만 나옴) 

### Viewer 
- moyeoheang에 로그인 하지 않은 유저
- Owner가 외부 링크 생성 후, 링크를 타고 들어온 유저 
- 게시물 생성, 수정 권한 없음, 보는 것만 가능 

## 구현전 필요
- [ ] Project와 Member에 travler 관계 추가 (travler로 관계를 맺은 Member는 Team이 아니라도 Project에 접근 가능)
- [ ] Project 모든 controller에서 사용할 수 있는 API에 대한 최소 권한 어노테이션 추가 
- [ ] Guest, Viewer는 로그인하지 않는 사용자 임으로 Project에서 공유 허용시 Guest, Viewer가 사용할 JWT 토큰 생성 로직 추가 
    1. 토큰 생성시 projectId, ownerEmail, userType: "guest" 또는 View 넣어서 생성 
    2. 유효 기간은 일단 3일로 지정 나중에 Owner가 최대 14일까지 가능하게 생성 가능 
- [ ] Guest, Viewer의 JWT 검증을 할 수 있는 로직 추가 
## 구현 방법
1. 커스텀 어노테이션으로 각 API 마다 필요한 최소 권한 명시 
2. 현재 유저가 접속한 Project에 [Owner, Member, Traveler, Guest, Viewer]인지 확인 
(Project가 속한 팀 멤버, Project의 travelers colum에 member가 있는지, Project가 guest 또는 viwer를 허용 했는지 확인 )
3. 현재 유저가 API를 사용할 수 있는 권한을 가졌는지 확인
4. 권한이 안되면 403또는 401 리턴, 권한이 된다면 API 실행 후 결과 리턴



 
