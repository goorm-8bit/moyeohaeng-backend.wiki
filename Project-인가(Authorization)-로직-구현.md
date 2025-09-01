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

## 구현 방법
1. 커스텀 어노테이션으로 각 API 마다 필요한 최소 권한 명시 
2. Project가 속한 팀 멤버, Project의 travelers colum에 member가 있는지, Project가 guest 또는 viwer를 허용 했는지 확인 

 
