# <미니 프로젝트 2단계 : TIL & 회고>
  
## [1. 출퇴근 API 구현을 위한 WorkRecord 엔티티 생성]
  
날짜별로 출퇴근 기록을 담을 테이블 생성을 위해 WorkRecord 엔티티를 아래와 같이 생성했다.  
  
<details>
<summary>WorkRecord 엔티티 - 열기</summary>

```java

@Entity(name = "work_record")
@Getter
@NoArgsConstructor
public class WorkRecord extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(updatable = false)
    private LocalDate workDate;

//    @Column(updatable = false)
    private LocalDateTime punchInTime;

//    @Column(updatable = false)
    private LocalDateTime goHomeTime;

    @ManyToOne
    private Employee employee;

    public WorkRecord(LocalDate workDate, LocalDateTime punchInTime, LocalDateTime goHomeTime, Employee employee) {
        this.workDate = workDate;
        this.punchInTime = punchInTime;
        this.goHomeTime = goHomeTime;
        this.employee = employee;
    }

    public void logPunchInTime(LocalDateTime punchInTime) {
        this.punchInTime = punchInTime;
    }

    public void logGoHomeTime(LocalDateTime goHomeTime) {
        this.goHomeTime = goHomeTime;
    }
}

```
</details>
  
날짜, 출근시각, 퇴근시각, 그리고 Employee와 연관관계를 설정하였다.  
주석처리된 `@Column(updatable = false)`를 삭제하지 않고 남겨둔 이유는 아래에서 설명하겠다.  
  
---  
  
## [2. Swagger 사용 설정]
  
API 문서자동화 도구로는 Swagger를 사용했다. Postman으로 테스트하는 것보다 Swagger로도 테스트가 가능하고, 내 입장에서 더 사용하기 편하다는 이유도 있었다.  
설정은 매우 간단했다. build.gradle에 아래와 같이 의존성을 추가하면 된다.  

<details>
<summary>Swagger 의존성 추가 - 열기</summary>

```groovy
dependencies {
//...
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.0.2'
//...
```
</details>
  
Spring Boot 3버전에서는 build.gradle에 위와 같이 의존성 추가 외 더 할 일이 없다.  
구글링 검색결과는 SwaggerConfig 클래스를 설정하는 경우가 많았지만, 작성하지 않아도 Swagger가 정상작동되는 상태이다.  
  
---  
  
## [3. 출근 API 작성]
  
아래와 같이 EmployeeCommuteController에 출퇴근 및 총 근무시간 합계 확인 API를 작성하였다.  
  
<details>
<summary>출근 API - 열기</summary>
  
```java

@RestController
@RequestMapping("/employee")
@RequiredArgsConstructor
public class EmployeeCommuteController {

    private final EmployeeCommuteService employeeCommuteService;

    /**
     * 직원 출근 등록
     * @param request
     */
    @Operation(summary = "직원 출근 등록", description = "특정 직원의 출근시간을 저장합니다")
    @Parameter(name = "EmployeeCommuteReqDto", description = "출근 등록 시, 해당 직원 id 필수 입력")
    @PostMapping("/commute/punchin")
    public void employeePunchIn(@RequestBody EmployeeCommuteReqDto request) {
        employeeCommuteService.employeePunchIn(request);
    }

// ...

/* ----- */

@Service
@RequiredArgsConstructor
public class EmployeeCommuteService {

    private final EmployeeRepository employeeRepository;
    private final WorkRecordRepository workRecordRepository;

    @Transactional
    public void employeePunchIn(EmployeeCommuteReqDto request) {

        Employee employee = employeeRepository.findById(request.getEmployeeId())
                .orElseThrow(IllegalArgumentException::new);

        LocalDate today = LocalDate.now();
        LocalDateTime currentTime = LocalDateTime.now();

        WorkRecord workRecord = workRecordRepository.findByEmployeeAndWorkDate(employee, today);
        if (workRecord == null) workRecordRepository.save(new WorkRecord(today, currentTime, null, employee));
        else {
            if (workRecord.getPunchInTime() == null && workRecord.getGoHomeTime() == null) {
                workRecord.logPunchInTime(currentTime);
                workRecordRepository.save(workRecord);
            }

            else throw new IllegalArgumentException();
        }
    }

// ...
```
</details>
  
출근 API를 실행시키는 순간, 해당 날짜와 해당 시각을 `LocalDate.now()`, `LocalDateTime.now()`으로 확인 후,  
- WorkRecord에 오늘 날짜가 저장되지 않았다면 -> 업무 날짜, 출근 시각이 WorkRecord에 바로 저장
- WorkRecord에 오늘 날짜는 존재하지만 출근도 퇴근도 기록되지 않았다면 -> 업무 날짜, 출근 시각이 WorkRecord에 바로 저장
- 나머지는 모두 예외 처리
  
작성에 큰 시간은 들지 않았지만, 뭔가 로직이 마음에 들지는 않는다. 그 이유는    
- '한 번 출근이 등록되었다면 이 저장 내역은 수정할 수 없다'는 생각만 났는데, 적용해야 할 다른 가정은 없었을까 찝찝하다.
- else의 조건을 사실 큰 의미가 없지 않을까~하는 생각이 든다.
  
하지만 2단계까지 완성 후, 전체적으로 리팩토링을 할 생각이라 여기까지 작성하였다.  
  
---  
  
## [4. 퇴근 API 작성]
  
퇴근 API도 출근과 마찬가지로 실행 시 해당 날짜와 해당 시각을 `LocalDate.now()`, `LocalDateTime.now()`으로 확인한 후 퇴근을 기록하는 로직이다.  
  
<details>
<summary>퇴근 API - 열기</summary>

```java

    /**
     * 직원 퇴근 등록
     * @param request
     */
    @Operation(summary = "직원 퇴근 등록", description = "특정 직원의 퇴근시간을 저장합니다")
    @Parameter(name = "EmployeeCommuteReqDto", description = "퇴근 등록 시, 해당 직원 id 필수 입력")
    @PostMapping("/commute/gohome")
    public void employeeGoHome(@RequestBody EmployeeCommuteReqDto request) {
        employeeCommuteService.employeeGoHome(request);
    }

/* ----- */

    @Transactional
    public void employeeGoHome(EmployeeCommuteReqDto request) {

        Employee employee = employeeRepository.findById(request.getEmployeeId())
                .orElseThrow(IllegalArgumentException::new);

        LocalDate today = LocalDate.now();
        LocalDateTime currentTime = LocalDateTime.now();

        WorkRecord workRecord = workRecordRepository.findByEmployeeAndWorkDate(employee, today);
        if (workRecord != null && workRecord.getPunchInTime() != null && workRecord.getGoHomeTime() == null) {
            workRecord.logGoHomeTime(currentTime);
            workRecordRepository.save(workRecord);
            System.out.println(workRecord.getGoHomeTime());
        }
        else throw new IllegalArgumentException();
    }

```
</details>
  
WorkRecord에 해당날짜의 출근기록은 있지만 퇴근기록이 없는 경우에만 퇴근 기록이 저장된다.  
뜬금 없는 System.out.println이 뭔가 싶으실텐데, WorkRecord에서 주석처리해두고 삭제하지 않은 `@Column(updatable = false)`와 관계가 있어 일부러 삭제하지 않았다.  
  
출퇴근시간은 한 번 기록되면 수정될 수 없도록 WorkRecord에서 출근시간(punchInTime), 퇴근시간(goHomeTime)에 `@Column(updatable = false)`을 설정했는데  
출근, 퇴근 API는 별도로 작동하고, 아래와 같이 WorkRecordResDto(출퇴근 요청에 응답하는 dto)를 작성했다는 것은 간과하고 있었다. 그리고 그 결과는...  
  
<details>
<summary>WorkRecordResDto - 열기</summary>

```java

@Getter
@AllArgsConstructor
public class WorkRecordResDto {

    private LocalDate workDate;

    private LocalDateTime punchInTime;

    private LocalDateTime goHomeTime;

    private Long employeeId;
}
```
</details>
  
출근 API 실행 시, 그 기록을 WorkRecordResDto으로 반환하면서 퇴근시간까지 null로 입력하고 -> 이를 updatable = false로 수정하지 못하게 하니...  
아무리 퇴근 API를 정상적으로 실행시켜도 WorkRecord에는 퇴근시간이 null로만 나오는 것이었던 것이었다. ㅠ.ㅠ   
그래서 가장 간단한 해결방법인 updatable = false 설정을 우선 주석처리했다. ... 역시나 많이 아쉽다.  
- 일이 너무 많아서 다음날 퇴근할 경우는 어떻게 처리할까? 생각은 했지만 답은 못내서 이 부분은 고려되지 않았다.
- 다음날 퇴근할 경우를 일단 구현하지 않으니까, 예외처리할 케이스가 별로 없었다. 하지만 현실은 이렇지 않을텐데...
  
---  
  
## [5. 개별 직원의 특정 월의 총 근무시간 확인]
  
요구사항에 적힌 반환 포맷은 아래와 같다.  
  
<details>
<summary>개별 직원의 특정 월 총근무시간 - 열기</summary>

```JSON

{
    "detail": [
        {
            "date": "2024-01-01",
            "workingMinutes": 480
        },
        {
            "date": "2024-01-02",
            "workingMinutes": 490
        },
        // 2024년 1월 31일까지 존재할 수 있다.
    ]
    "sum": 10560
}
```
</details>
  
각 날짜의 근무시간은 한 달에 2일 이상일 것이 분명하니까 -> List에 담긴다고 볼 수 있는데, 해당 월 총 근무시간은 한번만 응답하면 된다.  
이런 식으로 응답을 어떻게 구성해야 할까~ 고민이 생겼다.
  
고민 끝에 구현한 API와 service의 로직은 아래와 같다.  
  
<details>
<summary>총 근무시간 확인 API - 열기</summary>

```java

    @Operation(summary = "개별 직원 월별 근무기록 및 총 근무시간 확인", description = "특정 직원의 월별 근무기록 및 총 근무시간 확인합니다")
    @Parameter(name = "WorkingHourReqDto", description = "퇴근 등록 시, 해당 직원 id / 검색하려는 연월 필수 입력")
    @PostMapping("/hours-worked")
    public WorkingHourResDto showEmployeeWorkingHours(@RequestBody WorkingHourReqDto request) {
        WorkingHourResDto workingHour = employeeCommuteService.showEmployeeWorkingHours(request);
        return workingHour;
    }

/* ----- */

    @Transactional
    public WorkingHourResDto showEmployeeWorkingHours(WorkingHourReqDto request) {
        Employee employee = employeeRepository.findById(request.getEmployeeId())
                .orElseThrow(IllegalArgumentException::new);

        List<WorkingHourDetailDto> workingHourDetails = new ArrayList<>();
        final int[] totalWorkTimeInMinutes = {0};
        LocalDate firstDayOfMonth = request.getYearMonth().atDay(1);
        LocalDate lastDayOfMonth = request.getYearMonth().atEndOfMonth();

        for (LocalDate date = firstDayOfMonth; !date.isAfter(lastDayOfMonth); date = date.plusDays(1)) {
            Optional<WorkRecord> optionalRecord = workRecordRepository.findByEmployee_IdAndWorkDate(request.getEmployeeId(), date);

            optionalRecord.ifPresent(record -> {
                        LocalDateTime punchInTime = record.getPunchInTime();
                        LocalDateTime goHomeTime = record.getGoHomeTime();

                        if (punchInTime != null && goHomeTime != null) {
                            Duration duration = Duration.between(punchInTime, goHomeTime);
                            int workTimeInMinutes = (int) duration.toMinutes();
                            totalWorkTimeInMinutes[0] += workTimeInMinutes;
                            workingHourDetails.add(new WorkingHourDetailDto(record.getWorkDate(), workTimeInMinutes));
                        }
                    }
            );
        }

        WorkingHourResDto response = new WorkingHourResDto(request.getEmployeeId(), workingHourDetails, totalWorkTimeInMinutes[0]);
        return response;
    }

```
</details>
  
총 근무시간을 구하는 로직이 생각보다 복잡해서 여러 차례 고쳐가면서 로직을 완성했다. 단계를 간단히 설명하면  
1. 날짜별 근무시간 및 해당 월 총근무시간을 응답하는 Dto인 WorkingHourDetailDto 타입의 List를 만든다.
2. RequestBody 통해 제공받은 연월의 첫날과 마지막 날을 구한 후
3. 첫날부터 마지막날까지 반복문을 돌리면서 해당 직원의 WorkRecord가 기록된 날짜가 존재하면
    - 퇴근시각 - 출근시각 = 그 날의 근무시간 계산하면서
    - 계산시간을 누적으로 더 해서 해당 월 총근무시간을 구함

가장 큰 고민이었던 응답 포맷의 구현은 구글링한 결과, 다음과 같이 구현하였다.  
- 총 근무시간 totalWorkTimeInMinutes을 int나 long이 아닌 int[]로 선언 및 초기화. 하지만 이 배열의 원소는 하나이고 {0}으로 초기화.
- 해당 월의 첫 날~마지막 날을 반복문 돌리면서, 근무한 날짜"들"의 총 근무시간을 WorkingHourDetailDto을 생성하여 저장한다
- 해당 월의 근무한 날짜는 2일 이상일 확률이 매우 높으니, 반복문을 돌면서 List<WorkingHourDetailDto>에 생성된 WorkingHourDetailDto를 add한다.
- 반복문 돌리면서, 근무한 날짜의 근무시간 합을 totalWorkTimeInMinutes[0]에 누적시킴.
- 반복문을 다 돌리면, **_`해당 직원의 id`_** & **_`List<WorkingHourDetailDto>`_** & **_`totalWorkTimeInMinutes[0]`_** 을 매개변수로 -> 개별 직원의 특정 월 총근무시간을 반환할 타입인 WorkingHourResDto를 생성 후 반환한다.
  <details>
  <summary>WorkingHourResDto - 열기</summary>

  ```java
  
  @Getter
  @AllArgsConstructor
  public class WorkingHourResDto {
  
      private Long employeeId;
  
      private List<WorkingHourDetailDto> workingHourDetails;
  
      private int totalWorkTimeInMinutes;
  }
  ```
  </details>
  
WorkingHourResDto는 1급 컬렉션이다. 1급 컬렉션(First-Class Collection)은 컬렉션을 감싸는 단 하나의 클래스로, 컬렉션을 필드로 가지며 그 외 다른 멤버 변수는 가지지 않는다.  
특정 날짜의 근무시간을 반환하는 WorkingHourDetailDto를 컬렉션으로 담는 List<WorkingHourDetailDto>를 필드로 가지게 한 것.  
  
또한 반복문 - 정확히는 람다 내에서 누적시켜야 하는 totalWorkTimeInMinutes을 effectively final(변수가 한 번 초기화된 후 다시 변경되지 않는 상태)인 final int[]로 선언하고, {0}으로 초기화하여 단 하나의 원소만을 가지게 만들었다. 람다 내에서 외부 변수를 사용하려면 해당 변수가 final 또는 effectively final 이어야 하기 때문.  
  
---  
  
## [6. 프로젝트 2단계 회고]
  
이렇게 출퇴근, 총근무시간 API를 작성한 직후 바로 리팩토링 해야겠다는 생각이 들었다. 특강에서 비대해지는 Service의 로직을 도메인 계층을 활용해서 분산시키는 것을 강조했는데...  
나의 코드는 Service가 너무 비대해졌다. 게다가 출퇴근의 로직에 대한 고민이 적어서 구현이 쉬원찮다.  
  
이번 2번째 phase의 전체 기간은 생각보다 며칠 더 걸렸지만... 사실 코드를 작성한 시간은 얼마 되지 않는다. 이번 미니 프로젝트 외에도 반드시 해야만 하는 일들이 좀 많기 했지만...  
사실 코드 작성하는 시간만큼은 더 집중했어야 했는데 그러지 못했고, 그 결과는 에러 없이 작동은 되지만 맘에는 들지 않는 API 구현이 되었던 것 같다.  
  
리팩토링이 필요한 부분을 명확히 정리하고 있다. 곧 이대로 전면적인 리팩토링을 통해 조금 더 객체지향적이고, JPQL을 쓰던 다른 방법을 쓰던 쿼리는 더 적게 날리고, 가독성도 좋은 코드를 만들어겠다.  
  