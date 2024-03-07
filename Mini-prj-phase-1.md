# <미니 프로젝트 1단계 : TIL & 회고>
  
## [1. Team, Employee entity 생성]
  
미니 프로젝트의 요구사항에 Team 및 Employee 엔티티가 가지는 필드(table column)가 제시된 상태. 일단 그 필드들에 다음과 같이 구성하였다.  
  
<details>
<summary>Employee 엔티티</summary>

```java

@Entity
@Getter
@NoArgsConstructor
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private String teamName;

    @Column(nullable = false)
    private LocalDate workstartDate;

    @Column(nullable = false)
    private LocalDate birthday;

    @Enumerated
    private Role role;

    @ManyToOne(cascade = CascadeType.PERSIST)
    private Team team;

    public Employee(String name, LocalDate workstartDate, LocalDate birthday) {
        this.name = name;
        this.workstartDate = workstartDate;
        this.birthday = birthday;
    }

    public void modifyEmployee(
            String name, LocalDate workstartDate, LocalDate birthday) {
        this.name = name;
        this.workstartDate = workstartDate;
        this.birthday = birthday;
    }

    public void modifyEmployeePosition(Role role, Team team, String teamName) {
        this.role = role;
        this.team = team;
        this.teamName = teamName;
    }
}
```
</details>
  
<details>
<summary>Team 엔티티</summary>
  
```java
@Entity
@Getter
@NoArgsConstructor
public class Team {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private String manager;

    private Integer memberCount;

    @OneToMany(mappedBy = "team", cascade = CascadeType.REMOVE)
    private List<Employee> teamCrews = new ArrayList<>();

    public Team(String name) {
        this.name = name;
    }

    public void modifyTeamName(String newTeamName) {
        this.name = newTeamName;
    }

    public void setTeamManagerName(String name) {
        this.manager = name;
    }
}
```
</details>
  
조금 특이한 부분은  
- Employee 엔티티에서 teamName(직원이 속한 팀의 이름) 필드에 nullable = false 설정 없이 `private String teamName;`으로만 선언했다. 신규직원 채용 시, 팀이 정해지지 않는 상황도 가정한 것. (솔직히 지금 생각은... 그럴 일이 있나?라는 의구심이 들지만, 수정하는 것은 2단계 이후에서 진행하겠음)
- Team 엔티티에서는 manager (팀의 매니저 이름), memberCount (해당 팀의 구성원 숫자) 필드에 nullable = false 설정이 없다. 이유는 위와는 다르다.
    - Employee 엔티티에서 enum 타입의 Role 필드가 있으며 MANAGER, MATE 중 하나로 팀 내에서의 역할을 선택할 수 있어서 -> team에 MANAGER가 정해지면 그 직원의 이름을 불러오는 비즈니스 로직을 작성하려고 했기 때문이다.
    - memberCount 또한 실제 팀에 속한 인원을 계산하는 비즈니스 로직을 작성하려고 했기 때문이다.
  
엔티티에서 작성이 어려웠던 부분은 Team, Employee의 연관관계를 설정하는 부분이었다.  
- 하나의 team에 여러 명의 employee가 속하게 되므로 Team : Employee = N : 1
- 이 서비스에서 특정 team에 속한 구성원이 누구인지 확인하는 로직, 특정 employee는 어느 팀에 속해 있는지 확인해야 하기 때문에 (단방향이 아닌) 양방향 연관관계
- 이 경우, 연관관계의 주인은 Team이므로
  
```java

// ...
public class Team {
// ...
    @OneToMany(mappedBy = "team")
    private List<Employee> teamCrews = new ArrayList<>();
// ...
}

/* ----- */

// ...
public class Employee {
// ...
    @ManyToOne
    private Team team;
// ...
}
```
  
와 같이 연관관계를 맺어 주었다. 그런데 곧 cascadeType을 정해야 한다는 것을 알았고 아무 생각 없이 양쪽 엔티티 모두 ALL로 설정했다. 그러다가 몇 분도 지나지 않아 이런 생각이 들었다.      

_`DB에 저장된 특정 team 레코드가 삭제된다면 그것은 회사에서 해당 팀이 사라지거나 해체됨을 의미한다. 이 경우, 그 team에 속했던 employee들은 삭제되어도 상관없을 것이라 판단했다. 왜냐하면 이런 경우의 는 해당 팀원의 퇴사를 의미하는 것이 아니라 팀이 해체되었기에 다른 팀으로 배정받는 것이라고 판단하는 게 더 합리적이기 때문이다. 반대로 실제로 특정 직원이 퇴사할 경우, DB에 저장된 특정 Emploeyee 레코드가 삭제된다면 그 team까지 삭제되어서는 안 된다고 생각한다.  `_
  
그래서 코드를 아래와 같이 수정했다.  
  
```java

// ...
public class Team {
// ...
    @OneToMany(mappedBy = "team", cascade = CascadeType.REMOVE)
    private List<Employee> teamCrews = new ArrayList<>();
// ...
}

/* ----- */

// ...
public class Employee {
// ...
    @ManyToOne(cascade = CascadeType.PERSIST)
    private Team team;
// ...
}
```
  
Team 엔티티 내부에서 List<Employee> teamCrews에는 REMOVE, Employee 엔티티 내부의 Team team에는 PERSIST를 설정하였다. 이 상태로 이틀 정도 유지하다가~ 다시 이런 생각이 들었다.  
  
_`특정 team이 해체한다고 그 구성원들이 다 짤리는 건 아니지... 특정 employee가 해고 또는 퇴사했다고 몸 담았던 team이 사라지는 것은 당연히 아니고...`_  
  
이에 cascadeType 이나 orphanRemoval 설정은 할 필요가 없다고 판단하고, 아래와 같이 코드를 수정하였다.  
  
```java

// ...
public class Team {
// ...
    @OneToMany(mappedBy = "team")
    private List<Employee> teamCrews = new ArrayList<>();
// ...
}

/* ----- */

// ...
public class Employee {
// ...
    @ManyToOne
    @JoinColumn(name = "team_id")
    private Team team;
// ...
}
```
  
Employee 테이블에서 Team을 참조하는 column이 필요한데, 이를 매핑하기 위해 `@JoinColumn` 어노테이션을 사용하였고, 실제 참조하는 것은 team의 id이므로 `(name = "team_id")`를 설정하였다. 어떤 필드가 외래키로 사용되는지 명확히 알려주고, 외래키의 이름을 직접 지정해서 코드와 DB스키마 사이의 일관성을 유지하기 위해서 외래키의 @JoinColumn 설정을 꼭 기억해야겠다.  
  
---  
  
## [2. ~]