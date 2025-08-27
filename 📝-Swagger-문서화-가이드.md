Swagger (OpenAPI) 문서를 효과적으로 작성하기 위한 가이드를 공유합니다. 이 가이드는 Spring Boot 환경에서 `springdoc-openapi` 라이브러리를 사용하는 것을 기준으로 작성되었습니다.

## Swagger 문서화 기본 가이드
Swagger는 개발자가 API 명세를 쉽게 만들고, 확인하며, 테스트할 수 있게 도와주는 강력한 도구입니다.
명확한 문서는 **프론트엔드 개발자와의 협업 효율을 극대화**하고, API의 유지보수를 용이하게 만듭니다.

### 1. @Tag
- API 그룹을 만들고 설명할 때 사용합니다. 보통 컨트롤러나 API 인터페이스 최상단에 붙여 관련 API들을 하나의 카테고리로 묶어줍니다.
- 주요 속성
  - `name`: API 그룹의 이름 (Swagger UI의 카테고리 제목)
  - `description`: API 그룹에 대한 상세 설명
```java
@Tag(name = "PlaceBlock", description = "장소블록 API - 장소블록 생성, 조회, 수정, 삭제")
public interface PlaceBlockApi {
}
```

### 2. @Parameter
- API가 받는 파라미터(Path Variable, Query Parameter 등)를 설명합니다.
- DTO에는 파라미터 어노테이션을 사용하지 않습니다.
- 주요 속성
  - `description`: 파라미터에 대한 설명
  - `required`: 필수 여부 (기본값 false)
  - `example`: 예시 값
```java
public interface PlaceBlockApi {
    ResponseEntity<PlaceBlockResponse> create(
        @Parameter(description = "프로젝트 ID", required = true)
        Long projectId,

        PlaceBlockCreateRequest request
    );
}
```

### 3. @Schema
- DTO(모델)의 각 필드를 설명할 때 사용됩니다. API의 요청(Request) 및 응답(Response) 본문에 사용되는 객체의 명세를 정의합니다.
- 주요 속성
  - `description`: 필드에 대한 설명
  - `example`: 예시 값
```java
@Schema(description = "장소블록 생성 요청 DTO")
public record PlaceBlockCreateRequest(
    @Schema(description = "이름", example = "경복궁")
    @NotBlank
    @Size(max = 100)
    String name,

    @Schema(description = "주소", example = "서울특별시 종로구 사직로 161")
    @Size(max = 255)
    String address,
}
```

### 4. @Operation
- 하나의 API 엔드포인트(메서드)**가 어떤 작업을 하는지 요약하고 설명합니다.
- 주요 속성
  - `summary`: API의 한 줄 요약 (목록에 표시됨)
  - `description`: API의 상세 설명
```java
public interface PlaceBlockApi {

    @Operation(summary = "장소블록 생성", description = "장소블록을 생성합니다. 프로젝트당 100개까지 생성할 수 있습니다.")
    ResponseEntity<PlaceBlockResponse> create(
        Long projectId,
        PlaceBlockCreateRequest request
    );
}

```

### 5. @ApiResponses & @ApiResponse
- API가 반환할 수 있는 모든 응답(성공, 실패 등) 케이스를 HTTP 상태 코드별로 설명합니다.
- SuccessCode의 message와 동일하게 맞춰도 좋을 것 같습니다.
- 주요 속성
  - `responseCode`: HTTP 상태 코드 (e.g., "201", "400")
  - `description`: 해당 응답에 대한 설명
  - `content`: 응답 본문의 데이터 모델(@Schema)을 명시할 때 사용
```java
public interface PlaceBlockApi {

    @ApiResponses(value = {
        @ApiResponse(responseCode = "201", description = "장소블록 생성 성공"),
        @ApiResponse(responseCode = "400", description = "잘못된 요청 데이터"),
    })
    ResponseEntity<PlaceBlockResponse> create(
        Long projectId,
        PlaceBlockCreateRequest request
    );
}
```