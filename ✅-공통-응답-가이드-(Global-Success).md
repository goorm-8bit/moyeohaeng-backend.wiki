핵심 클래스: `GlobalSuccessResponseHandler`, `SuccessResponse`, `CommonSuccessCode`, `ErrorResponse`

본 핸들러는 모든 컨트롤러 응답을 일관된 성공 응답 포맷으로 래핑합니다. 컨트롤러는 비즈니스 로직의 반환값만 신경 쓰고, 응답 포맷/성공코드/직렬화는 전역에서 처리합니다.

---

## 4. GlobalSuccessResponseHandler가 하는 역할과 필요성

- __[역할]__
  - 컨트롤러가 반환하는 값을 `SuccessResponse`로 자동 래핑합니다.
  - `ResponseEntity` 사용 시 상태 코드는 유지하고, 본문만 래핑합니다.
  - `String` 반환의 JSON 직렬화 문제를 해결합니다.
  - `204 No Content`는 규격상 본문이 없어야 하므로 래핑을 생략합니다.
  - 이미 포맷팅된 `SuccessResponse`/`ErrorResponse`는 그대로 통과시킵니다.

- __[필요성]__
  - 성공 응답 포맷을 전역에서 강제해 API 일관성을 확보
  - 상태 코드 → 성공 코드(`CommonSuccessCode`) 매핑을 중앙화 가능
  - 컨트롤러의 보일러플레이트(래핑/직렬화/상태-코드 매핑)를 제거해 가독성/유지보수성을 향상

---

## 3. 설계 의도에 부합하는 사용 방법

- __[컨트롤러는 “데이터”만 반환]__
  - 기본적으로 DTO/리스트 등 “바디”만 반환하세요. 전역 핸들러가 자동 래핑
- __[상태 코드가 중요한 경우만 명시]__
  - `ResponseEntity` 또는 `@ResponseStatus`로 HTTP 상태를 지정하세요. 전역 핸들러가 상태에 맞춰 성공 코드를 선택해 래핑
- __[이미 래핑된 응답은 재래핑 금지]__
  - `SuccessResponse`/`ErrorResponse`를 직접 반환하면 그대로 사용됨
- __[문자열 응답은 지양]__
  - 가능한 DTO를 반환 지향. 문자열은 특별 경로로 직렬화되며 Content-Type 설정이 필요(핸들러가 처리).

---

## 1. Controller 반환값별 API 응답 결과

핸들러의 상태 코드 → 성공 코드 매핑:
- 201 Created → `CommonSuccessCode.CREATE_SUCCESS`
- 200 OK, 202 Accepted → `CommonSuccessCode.SELECT_SUCCESS`
- 204 No Content → 본문 없음(래핑 생략)
- 그 외 → 기본 `SELECT_SUCCESS`

- __[DTO 직접 반환]__
  - 예: `public ProjectDto get() { return service.get(); }`
  - 결과: 상태 200 OK, 바디는 `SuccessResponse.of(SELECT_SUCCESS, dto)`

- __[ResponseEntity로 반환]__
  - 예: `return ResponseEntity.status(HttpStatus.CREATED).body(dto);`
  - 결과: 상태 201 Created 유지, 바디는 `SuccessResponse.of(CREATE_SUCCESS, dto)`

- __[String 반환]__
  - 예: `return "ok";`
  - 결과: 상태 200 OK, 바디는 JSON 문자열로 직렬화된 `SuccessResponse.of(SELECT_SUCCESS, "ok")`
    - 핸들러가 `Content-Type: application/json`으로 강제하고 JSON 문자열로 변환합니다.

- __[void/빈 바디 + NO_CONTENT]__
  - 예: `@ResponseStatus(HttpStatus.NO_CONTENT) public void delete() { ... }`
  - 결과: 상태 204 No Content, 바디 없음(핸들러가 래핑 생략)

- __[이미 SuccessResponse/ ErrorResponse 반환]__
  - 예: `return SuccessResponse.of(CommonSuccessCode.SELECT_SUCCESS, dto);`
  - 결과: 그대로 통과(추가 래핑 없음)

---

## 2. Custom Response가 필요할 때

- __[성공 코드/메시지를 직접 제어]__
  - `SuccessResponse`를 명시적으로 반환:
  ```java
  return SuccessResponse.of(CommonSuccessCode.CREATE_SUCCESS, dto);
  ```
  - 주의: 이미 래핑되어 있으므로 핸들러는 건드리지 않습니다.

- __[HTTP 상태를 명확히 제어]__
  - `ResponseEntity` 사용:
  ```java
  return ResponseEntity.status(HttpStatus.CREATED).body(dto);
  ```
  - 또는 애노테이션:
  ```java
  @ResponseStatus(HttpStatus.CREATED)
  public ProjectDto create(...) { ... }
  ```

- __[헤더 등 추가 제어가 필요]__
  - `ResponseEntity.ok().headers(headers).body(dto)`로 제어하고, 핸들러가 바디만 래핑합니다.

---

## 예시 코드

- __[Create: 201 Created 보장]__
  - 선택 1: ResponseEntity
  ```java
  @PostMapping
  public ResponseEntity<ProjectDto> create(@RequestBody @Valid ProjectCreateRequest req,
                                           @AuthenticationPrincipal CustomUserDetails user) {
      ProjectDto dto = projectService.create(req, user);
      return ResponseEntity.status(HttpStatus.CREATED).body(dto);
  }
  ```
  - 선택 2: @ResponseStatus
  ```java
  @PostMapping
  @ResponseStatus(HttpStatus.CREATED)
  public ProjectDto create(@RequestBody @Valid ProjectCreateRequest req,
                           @AuthenticationPrincipal CustomUserDetails user) {
      return projectService.create(req, user);
  }
  ```

- __[Read/List: 기본 200 → SELECT_SUCCESS]__
  ```java
  @GetMapping("/{id}")
  public ProjectDto get(@PathVariable Long id) { 
      return projectService.findById(id);
  }
  ```

- __[Delete: 204 No Content, 바디 없음]__
  ```java
  @DeleteMapping("/{id}")
  @ResponseStatus(HttpStatus.NO_CONTENT)
  public void delete(@PathVariable Long id, @AuthenticationPrincipal CustomUserDetails user) {
      projectService.delete(id, user);
  }
  ```

---

## 주의사항 체크리스트

- __[204 No Content]__ 에서는 바디가 없어야 합니다(핸들러가 래핑 생략).
- __[문자열 응답]__ 은 특별 직렬화 경로를 타므로 가능하면 DTO를 사용
- __[예외/에러 응답]__ 은 글로벌 예외 처리(`ErrorResponse`)와 연동되어야 일관성이 유지 가능
- __[도메인 예외]__ 는 `BaseException`/`ErrorCode` 패턴 지향

---

## 요약

- 컨트롤러는 “데이터만 반환”하고, 필요 시 상태 코드만 명시
- 전역 핸들러가 응답 표준화, 성공 코드 매핑, 직렬화를 책임
- 커스텀 포맷이 필요하면 `SuccessResponse`를 직접 반환하거나, `ResponseEntity`/`@ResponseStatus`로 상태를 제어 요청드립니다. 
