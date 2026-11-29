# 🔍 Spring Data JPA - JPQL Query

---

**JPQL (Java Persistence Query Language)** គឺជាភាសា Query របស់ JPA ដែលមានរចនាប័ទ្មដូច SQL ប៉ុន្តែធ្វើការជាមួយ **Entity (Class) និង Field** ជំនួសឱ្យ **Table និង Column** ក្នុង Database។ Hibernate នឹងបម្លែង JPQL ទៅជា SQL ដែលត្រូវនឹង Database ដោយស្វ័យប្រវត្តិ ដូច្នេះ Query តែមួយអាចប្រើបានជាមួយ Database ច្រើនប្រភេទ (MySQL, PostgreSQL...)។

ក្នុង Spring Data JPA យើងសរសេរ JPQL ដោយប្រើ Annotation **`@Query`** លើ Method ក្នុង Repository។

**ឧទាហរណ៍៖**
````sql
-- SQL (ធ្វើការជាមួយ Table និង Column)
SELECT * FROM person WHERE first_name = 'Sok';
````
````sql
-- JPQL (ធ្វើការជាមួយ Entity និង Field)
SELECT p FROM PersonEntity p WHERE p.firstName = 'Sok'
````

## ⚖️ ប្រៀបធៀប SQL, JPQL និង Derived Query
| ចំណុច | SQL (Native) | JPQL | Derived Query (`findByFirstName`) |
| :--- | :--- | :--- | :--- |
| ធ្វើការជាមួយ | Table / Column | Entity / Field | Entity / Field |
| ភាពអាស្រ័យលើ Database | មាន | គ្មាន | គ្មាន |
| ភាពបត់បែន | ខ្ពស់បំផុត | ខ្ពស់ | មានដែនកំណត់ (Query សាមញ្ញ) |
| ការសរសេរ | `@Query(nativeQuery = true)` | `@Query` | គ្រាន់តែដាក់ឈ្មោះ Method |
| ស័ក្តិសមសម្រាប់ | Query ពិសេសរបស់ Database | Query ស្មុគស្មាញ (JOIN, GROUP BY, DTO) | Query សាមញ្ញ |

> 📝 **ចំណាំ:** ក្នុង JPQL ត្រូវប្រើ **ឈ្មោះ Class** (`PersonEntity`) និង **ឈ្មោះ Field** (`firstName`) មិនមែនឈ្មោះ Table (`person`) ឬ Column (`first_name`) ទេ។ ឈ្មោះ Entity និង Field មានភាពប្រកាន់អក្សរតូច/ធំ (Case-sensitive) ប៉ុន្តែពាក្យគន្លឹះ (`SELECT`, `FROM`, `WHERE`) មិនប្រកាន់ទេ។

---

## 📦 1. Dependency
````
    <!-- 1. Spring Data JPA: សម្រាប់គ្រប់គ្រង Entity, Relationship និងភ្ជាប់ Database -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- 2. Lombok: សម្រាប់ប្រើ Annotations ដូចជា @Data, @Builder, @AllArgsConstructor -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <!-- 3. Spring Web: សម្រាប់បង្កើត REST API (Controller) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

````

## 📌 2. API Endpoints *(គំរូ)*
| Method | Endpoint | ការពិពណ៌នា | JPQL ដែលប្រើ |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/jpql/first-name/{firstName}` | ស្វែងរកតាម firstName ពិតប្រាកដ | `WHERE` + Named Parameter |
| `GET` | `/api/jpql/last-name?lastName=` | ស្វែងរកតាម lastName | `WHERE` + Positional Parameter |
| `GET` | `/api/jpql/search?keyword=` | ស្វែងរកផ្នែកនៃឈ្មោះ | `LIKE` + `LOWER` + `CONCAT` |
| `GET` | `/api/jpql/passport/{passPortNo}` | ស្វែងរកតាមលេខ PassPort | `JOIN` |
| `GET` | `/api/jpql/detail/{id}` | ទាញ Person ជាមួយ PassPort ក្នុង Query តែមួយ | `LEFT JOIN FETCH` |
| `GET` | `/api/jpql/passport-date?start=&end=` | ស្វែងរកតាមកាលបរិច្ឆេទ PassPort | `BETWEEN` |
| `GET` | `/api/jpql/ids?ids=1,2,3` | ស្វែងរកតាមបញ្ជី ID | `IN` |
| `GET` | `/api/jpql/count?lastName=` | រាប់ចំនួនតាម lastName | `COUNT` |
| `GET` | `/api/jpql/summary` | ទាញតែ Field ដែលត្រូវការ | Constructor Expression (DTO) |
| `GET` | `/api/jpql/group-by-last-name` | រាប់ចំនួនក្នុងមួយ lastName | `GROUP BY` |
| `GET` | `/api/jpql/page?keyword=&page=&size=&sort=` | ស្វែងរក + បែងចែកទំព័រ + តម្រៀប | `Pageable` + `countQuery` |
| `PUT` | `/api/jpql/{id}/last-name?lastName=` | កែ lastName | `UPDATE` + `@Modifying` |

## 🗂️ 3. Entity
ប្រើ Entity ពី `@OneToOne` (Person ↔ PassPort)៖

### 👤 3.1  PersonEntity
````java
package com.example.person_demo.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Data
@Entity
@Table(name = "person")
public class PersonEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false)
    private Long id;

    @Column(name = "first_name", nullable = false)
    private String firstName;  // ក្នុង JPQL ប្រើ p.firstName (មិនមែន first_name)

    @Column(name = "last_name")
    private String lastName;   // ក្នុង JPQL ប្រើ p.lastName (មិនមែន last_name)

    // ក្នុង JPQL ប្រើ p.passPort សម្រាប់ JOIN
    @OneToOne(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private PassPortEntity passPort;
}
````
### 🛂 3.2  PassPortEntity
````java
package com.example.person_demo.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Data
@Entity
@Table(name = "pass_port")
public class PassPortEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false)
    private Long id;

    @Column(name = "pass_port_no", nullable = false)
    private String passPortNo;   // ក្នុង JPQL ប្រើ pp.passPortNo

    @Column(name = "create_at", nullable = false)
    private LocalDateTime createAt; // ក្នុង JPQL ប្រើ pp.createAt

    @OneToOne
    @MapsId
    @JoinColumn(name = "person_id", nullable = false)
    private PersonEntity person;
}
````

## 📨 4. DTO
ប្រើ `PersonResponse`, `PassportResponse` និង `PageResponse` ដូចក្នុងឯកសារមុនៗ។ បន្ថែម Record ពីរទៀតសម្រាប់លទ្ធផល Query ដែលមិនទាញ Entity ទាំងមូល៖

### 📄 4.1. PersonSummary
````java
package com.example.person_demo.dto.response;

// Record សម្រាប់ទទួលលទ្ធផលពី Constructor Expression (ទាញតែ 3 Field មិនទាញ PassPort)
// ឈ្មោះ និង ប្រភេទ Parameter ត្រូវត្រូវនឹងលំដាប់ក្នុង JPQL: new ...PersonSummary(p.id, p.firstName, p.lastName)
public record PersonSummary(
        Long id,
        String firstName,
        String lastName
) {
}
````
### 📊 4.2. LastNameCount
````java
package com.example.person_demo.dto.response;

// Record សម្រាប់លទ្ធផល GROUP BY
// COUNT(...) ក្នុង JPQL ត្រឡប់ប្រភេទ Long ដូច្នេះត្រូវប្រើ Long
public record LastNameCount(
        String lastName,
        Long total
) {
}
````

## 🗄️ 5. Repository
````java
package com.example.person_demo.repository;

import com.example.person_demo.dto.response.LastNameCount;
import com.example.person_demo.dto.response.PersonSummary;
import com.example.person_demo.model.PersonEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;

@Repository
public interface PersonQueryRepo extends JpaRepository<PersonEntity, Long> {

    // ១. WHERE + Named Parameter (:firstName)
    // p = Alias របស់ PersonEntity | @Param("firstName") ភ្ជាប់តម្លៃទៅ :firstName
    @Query("SELECT p FROM PersonEntity p WHERE p.firstName = :firstName")
    List<PersonEntity> findByFirstNameJpql(@Param("firstName") String firstName);

    // ២. WHERE + Positional Parameter (?1 = Parameter ទី១)
    // ?1 ពិបាកអានជាង Named Parameter ដូច្នេះគួរប្រើ Named Parameter ជាអាទិភាព
    @Query("SELECT p FROM PersonEntity p WHERE p.lastName = ?1 ORDER BY p.id DESC")
    List<PersonEntity> findByLastNameJpql(String lastName);

    // ៣. LIKE មិនប្រកាន់អក្សរតូច/ធំ (ស្វែងរកផ្នែកនៃឈ្មោះ)
    // LOWER(...)  : បម្លែងជាអក្សរតូច | CONCAT('%', :keyword, '%') : បង្កើត '%keyword%'
    @Query("SELECT p FROM PersonEntity p WHERE LOWER(p.firstName) LIKE LOWER(CONCAT('%', :keyword, '%'))")
    List<PersonEntity> searchByFirstName(@Param("keyword") String keyword);

    // ៤. JOIN: ភ្ជាប់ទៅ PassPort តាម Field "passPort" (មិនចាំបាច់សរសេរ ON ទេ JPA ដឹងពី Mapping)
    @Query("SELECT p FROM PersonEntity p JOIN p.passPort pp WHERE pp.passPortNo = :passPortNo")
    Optional<PersonEntity> findByPassPortNo(@Param("passPortNo") String passPortNo);

    // ៥. LEFT JOIN FETCH: ទាញ Person និង PassPort ក្នុង Query តែមួយ (ជៀសវាងបញ្ហា N+1)
    // LEFT : Person ដែលគ្មាន PassPort ក៏នៅតែត្រូវបានទាញ
    @Query("SELECT p FROM PersonEntity p LEFT JOIN FETCH p.passPort WHERE p.id = :id")
    Optional<PersonEntity> findDetailById(@Param("id") Long id);

    // ៦. BETWEEN: ចន្លោះកាលបរិច្ឆេទ
    @Query("SELECT p FROM PersonEntity p JOIN p.passPort pp WHERE pp.createAt BETWEEN :start AND :end ORDER BY pp.createAt")
    List<PersonEntity> findByPassPortDate(@Param("start") LocalDateTime start,
                                          @Param("end") LocalDateTime end);

    // ៧. IN: ស្វែងរកតាមបញ្ជី ID (ត្រូវផ្តល់ Collection)
    @Query("SELECT p FROM PersonEntity p WHERE p.id IN :ids ORDER BY p.id")
    List<PersonEntity> findByIds(@Param("ids") List<Long> ids);

    // ៨. COUNT: រាប់ចំនួន (ត្រឡប់ជា long)
    @Query("SELECT COUNT(p) FROM PersonEntity p WHERE p.lastName = :lastName")
    long countByLastNameJpql(@Param("lastName") String lastName);

    // ៩. Constructor Expression: ទាញតែ Field ដែលត្រូវការ ហើយបម្លែងទៅជា DTO ភ្លាមៗ
    // ត្រូវសរសេរឈ្មោះ Class ពេញលេញ (រួមទាំង Package) បន្ទាប់ពី "new"
    @Query("SELECT new com.example.person_demo.dto.response.PersonSummary(p.id, p.firstName, p.lastName) " +
            "FROM PersonEntity p ORDER BY p.id")
    List<PersonSummary> findAllSummary();

    // ១០. GROUP BY: រាប់ចំនួនបុគ្គលក្នុងមួយ lastName
    @Query("SELECT new com.example.person_demo.dto.response.LastNameCount(p.lastName, COUNT(p)) " +
            "FROM PersonEntity p GROUP BY p.lastName ORDER BY p.lastName")
    List<LastNameCount> countGroupByLastName();

    // ១១. Pagination + Sorting
    // Pageable : ផ្ទុក page, size, sort (Spring បន្ថែម LIMIT, OFFSET, ORDER BY ដោយស្វ័យប្រវត្តិ)
    // countQuery : Query សម្រាប់រាប់ចំនួនសរុប ដើម្បីគណនាចំនួនទំព័រ
    @Query(value = "SELECT p FROM PersonEntity p WHERE LOWER(p.firstName) LIKE LOWER(CONCAT('%', :keyword, '%'))",
            countQuery = "SELECT COUNT(p) FROM PersonEntity p WHERE LOWER(p.firstName) LIKE LOWER(CONCAT('%', :keyword, '%'))")
    Page<PersonEntity> searchPage(@Param("keyword") String keyword, Pageable pageable);

    // ១២. UPDATE (Bulk Update)
    // @Modifying : ប្រាប់ថា Query នេះកែប្រែទិន្នន័យ (UPDATE / DELETE) មិនមែន SELECT
    // clearAutomatically = true : សម្អាត Persistence Context ក្រោយ Update ដើម្បីកុំឱ្យទិន្នន័យចាស់នៅសល់ក្នុង Cache
    // ត្រឡប់ int = ចំនួនជួរដែលត្រូវបានកែ
    @Modifying(clearAutomatically = true)
    @Query("UPDATE PersonEntity p SET p.lastName = :lastName WHERE p.id = :id")
    int updateLastName(@Param("id") Long id, @Param("lastName") String lastName);
}
````

## ⚙️ 6. PersonQueryService
````java
package com.example.person_demo.service;

import com.example.person_demo.dto.response.LastNameCount;
import com.example.person_demo.dto.response.PageResponse;
import com.example.person_demo.dto.response.PassportResponse;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.dto.response.PersonSummary;
import com.example.person_demo.model.PersonEntity;
import com.example.person_demo.repository.PersonQueryRepo;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

import java.time.LocalDateTime;
import java.util.List;

@Service
@Transactional   // ចាំបាច់សម្រាប់ទាញ PassPort (LAZY) និង @Modifying Query
@RequiredArgsConstructor
public class PersonQueryService {

    private final PersonQueryRepo repo;

    public List<PersonResponse> findByFirstName(String firstName) {
        return repo.findByFirstNameJpql(firstName).stream().map(this::toResponse).toList();
    }

    public List<PersonResponse> findByLastName(String lastName) {
        return repo.findByLastNameJpql(lastName).stream().map(this::toResponse).toList();
    }

    public List<PersonResponse> search(String keyword) {
        return repo.searchByFirstName(keyword.trim()).stream().map(this::toResponse).toList();
    }

    public PersonResponse findByPassPortNo(String passPortNo) {
        PersonEntity person = repo.findByPassPortNo(passPortNo)
                .orElseThrow(() -> new RuntimeException("PassPort not found with " + passPortNo));
        return toResponse(person);
    }

    public PersonResponse findDetail(Long id) {
        PersonEntity person = repo.findDetailById(id)
                .orElseThrow(() -> new RuntimeException("Person not found with id " + id));
        return toResponse(person);
    }

    public List<PersonResponse> findByPassPortDate(LocalDateTime start, LocalDateTime end) {
        return repo.findByPassPortDate(start, end).stream().map(this::toResponse).toList();
    }

    public List<PersonResponse> findByIds(List<Long> ids) {
        return repo.findByIds(ids).stream().map(this::toResponse).toList();
    }

    public long count(String lastName) {
        return repo.countByLastNameJpql(lastName);
    }

    public List<PersonSummary> summary() {
        return repo.findAllSummary();
    }

    public List<LastNameCount> groupByLastName() {
        return repo.countGroupByLastName();
    }

    // Pagination + Sorting: ប្រើ PageResponse.fromPage ពីឯកសារ Pagination
    public PageResponse<PersonResponse> page(String keyword, Pageable pageable) {
        String key = keyword == null ? "" : keyword.trim(); // keyword ទទេ = ស្វែងរកទាំងអស់ (LIKE '%%')
        return PageResponse.fromPage(repo.searchPage(key, pageable), this::toResponse);
    }

    public int updateLastName(Long id, String lastName) {
        return repo.updateLastName(id, lastName); // ត្រឡប់ចំនួនជួរដែលត្រូវបានកែ (0 = រកមិនឃើញ ID)
    }

    // បម្លែង PersonEntity ទៅជា PersonResponse (រួមទាំង PassPort បើមាន)
    private PersonResponse toResponse(PersonEntity person) {
        PassportResponse passportResponse = null;
        if (person.getPassPort() != null) {
            passportResponse = PassportResponse.builder()
                    .personID(person.getPassPort().getId())
                    .passPortNo(person.getPassPort().getPassPortNo())
                    .createAt(person.getPassPort().getCreateAt())
                    .build();
        }
        return PersonResponse.builder()
                .id(person.getId())
                .firstName(person.getFirstName())
                .lastName(person.getLastName())
                .passPort(passportResponse)
                .build();
    }
}
````

## 🎮 7. PersonQueryController
````java
package com.example.person_demo.controller;

import com.example.person_demo.dto.response.LastNameCount;
import com.example.person_demo.dto.response.PageResponse;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.dto.response.PersonSummary;
import com.example.person_demo.service.PersonQueryService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.web.PageableDefault;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDateTime;
import java.util.List;

@RestController
@RequestMapping(value = "/api/jpql")
@RequiredArgsConstructor
public class PersonQueryController {

    private final PersonQueryService service;

    @GetMapping("/first-name/{firstName}")
    public ResponseEntity<List<PersonResponse>> byFirstName(@PathVariable String firstName) {
        return ResponseEntity.ok(service.findByFirstName(firstName));
    }

    @GetMapping("/last-name")
    public ResponseEntity<List<PersonResponse>> byLastName(@RequestParam String lastName) {
        return ResponseEntity.ok(service.findByLastName(lastName));
    }

    @GetMapping("/search")
    public ResponseEntity<List<PersonResponse>> search(@RequestParam String keyword) {
        return ResponseEntity.ok(service.search(keyword));
    }

    @GetMapping("/passport/{passPortNo}")
    public ResponseEntity<PersonResponse> byPassPortNo(@PathVariable String passPortNo) {
        return ResponseEntity.ok(service.findByPassPortNo(passPortNo));
    }

    @GetMapping("/detail/{id}")
    public ResponseEntity<PersonResponse> detail(@PathVariable Long id) {
        return ResponseEntity.ok(service.findDetail(id));
    }

    // @DateTimeFormat(iso = DATE_TIME) : ទទួលទម្រង់ 2026-03-01T00:00:00
    @GetMapping("/passport-date")
    public ResponseEntity<List<PersonResponse>> byPassPortDate(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) LocalDateTime start,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) LocalDateTime end) {
        return ResponseEntity.ok(service.findByPassPortDate(start, end));
    }

    // ?ids=1,2,3 ➜ Spring បម្លែងទៅជា List<Long> ដោយស្វ័យប្រវត្តិ
    @GetMapping("/ids")
    public ResponseEntity<List<PersonResponse>> byIds(@RequestParam List<Long> ids) {
        return ResponseEntity.ok(service.findByIds(ids));
    }

    @GetMapping("/count")
    public ResponseEntity<Long> count(@RequestParam String lastName) {
        return ResponseEntity.ok(service.count(lastName));
    }

    @GetMapping("/summary")
    public ResponseEntity<List<PersonSummary>> summary() {
        return ResponseEntity.ok(service.summary());
    }

    @GetMapping("/group-by-last-name")
    public ResponseEntity<List<LastNameCount>> groupByLastName() {
        return ResponseEntity.ok(service.groupByLastName());
    }

    @GetMapping("/page")
    public ResponseEntity<PageResponse<PersonResponse>> page(
            @RequestParam(required = false) String keyword,
            @PageableDefault(page = 0, size = 10, sort = "firstName", direction = Sort.Direction.ASC) Pageable pageable) {
        return ResponseEntity.ok(service.page(keyword, pageable));
    }

    @PutMapping("/{id}/last-name")
    public ResponseEntity<String> updateLastName(@PathVariable Long id, @RequestParam String lastName) {
        int rows = service.updateLastName(id, lastName);
        return ResponseEntity.ok("Updated rows: " + rows);
    }
}
````

## 🧪 8. Test
សាកល្បង API ដោយប្រើ Postman ឬ curl។

### 🛠️ 8.1. រៀបចំទិន្នន័យ
បង្កើត Person ៦ នាក់ ជាមួយ PassPort (តាម `POST /api/person/create` ឬ Insert ដោយ SQL)៖

| id | firstName | lastName | passPortNo | createAt |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Sok | Dara | P0000001 | 2026-01-10 |
| 2 | Chan | Vuthy | P0000002 | 2026-03-15 |
| 3 | Sophea | Lim | P0000003 | 2026-06-20 |
| 4 | Rith | Kim | P0000004 | 2026-09-05 |
| 5 | Dara | Sao | P0000005 | 2026-11-01 |
| 6 | Sokha | Dara | P0000006 | 2026-11-20 |

### ✅ 8.2. តារាងសាកល្បង
| Request | លទ្ធផល |
| :--- | :--- |
| `GET /api/jpql/first-name/Sok` | Sok Dara (id 1) |
| `GET /api/jpql/last-name?lastName=Dara` | Sokha Dara (6), Sok Dara (1) (តម្រៀប `id DESC`) |
| `GET /api/jpql/search?keyword=so` | Sok, Sophea, Sokha (មិនប្រកាន់អក្សរតូច/ធំ) |
| `GET /api/jpql/passport/P0000003` | Sophea Lim |
| `GET /api/jpql/detail/2` | Chan Vuthy ជាមួយ PassPort (Query តែមួយ) |
| `GET /api/jpql/passport-date?start=2026-03-01T00:00:00&end=2026-09-30T23:59:59` | Chan, Sophea, Rith |
| `GET /api/jpql/ids?ids=1,3,5` | Sok, Sophea, Dara Sao |
| `GET /api/jpql/count?lastName=Dara` | `2` |
| `GET /api/jpql/summary` | បញ្ជី `{id, firstName, lastName}` ៦ នាក់ (គ្មាន PassPort) |
| `GET /api/jpql/group-by-last-name` | ដូចខាងក្រោម |
| `GET /api/jpql/page?keyword=so&page=0&size=2` | Sok, Sokha (`totalPage = 2`, `last = false`) |
| `PUT /api/jpql/1/last-name?lastName=Chea` | `Updated rows: 1` |

**ឧទាហរណ៍ Response របស់ `/group-by-last-name`**
````json
[
  { "lastName": "Dara",  "total": 2 },
  { "lastName": "Kim",   "total": 1 },
  { "lastName": "Lim",   "total": 1 },
  { "lastName": "Sao",   "total": 1 },
  { "lastName": "Vuthy", "total": 1 }
]
````

**ឧទាហរណ៍ Response របស់ `/detail/2`**
````json
{
  "id": 2,
  "firstName": "Chan",
  "lastName": "Vuthy",
  "passPort": { "personID": 2, "passPortNo": "P0000002", "createAt": "2026-03-15T00:00:00" }
}
````

### 🔎 8.3. មើល SQL ដែល Hibernate បង្កើត
បើបានបើក `spring.jpa.show-sql=true` ក្នុង `application.properties` នឹងឃើញ SQL ក្នុង Console។ ឧទាហរណ៍ JPQL ខាងក្រោម៖
````
SELECT p FROM PersonEntity p WHERE p.firstName = :firstName
````
ត្រូវបានបម្លែងទៅជា SQL (សង្ខេប)៖
````sql
select p1_0.id, p1_0.first_name, p1_0.last_name
from person p1_0
where p1_0.first_name = ?
````

## 💡 9. ចំណាំបន្ថែម
- **ឈ្មោះក្នុង JPQL**: ប្រើឈ្មោះ Entity (`PersonEntity`) និង Field (`firstName`) មិនមែនឈ្មោះ Table/Column ទេ។ បើសរសេរខុស នឹង Error ពេល Application Start (មិនមែនពេលហៅ API)។
- **Named Parameter (`:name`) ល្អជាង Positional (`?1`)**: ងាយអាន និងមិនច្រឡំលំដាប់។ ត្រូវប្រើ `@Param("name")` ភ្ជាប់។
- **`JOIN FETCH` ជួយជៀសវាង N+1**: ប៉ុន្តែកុំប្រើជាមួយ `Pageable` លើ Collection (`@OneToMany`) ព្រោះ Hibernate នឹងបែងចែកទំព័រក្នុង Memory (មានការព្រមាន `HHH90003004`)។ សម្រាប់ `@OneToOne` ដូចឧទាហរណ៍នេះមិនមានបញ្ហាទេ។
- **`@Modifying` ត្រូវការ Transaction**: Method ដែលហៅ `UPDATE`/`DELETE` ត្រូវនៅក្នុង `@Transactional`។ ប្រើ `clearAutomatically = true` ដើម្បីសម្អាត Cache។
- **Bulk `DELETE` មិនដំណើរការ Cascade**: `DELETE FROM PersonEntity ...` ជា SQL ផ្ទាល់ មិនឆ្លងកាត់ `CascadeType.ALL` ឬ `orphanRemoval` ទេ ហើយអាច Error ដោយសារ Foreign Key របស់ `pass_port`។ ប្រើ `repo.delete(entity)` ជំនួសវិញ។
- **Constructor Expression**: ត្រូវសរសេរឈ្មោះ Class ពេញលេញ (Package + Class) ហើយលំដាប់/ប្រភេទ Parameter ត្រូវត្រូវនឹង Constructor របស់ DTO។ បើចង់ខ្លី អាចប្រើ Interface Projection ជំនួស។
- **Native Query**: បើត្រូវការមុខងារពិសេសរបស់ Database ប្រើ `@Query(value = "SELECT * FROM person WHERE first_name = :name", nativeQuery = true)`។ ក្នុងករណីនោះត្រូវប្រើឈ្មោះ Table/Column ពិត។
- **Derived Query ឬ JPQL?** បើ Query សាមញ្ញ (`findByFirstName`) ប្រើ Derived Query។ បើមាន JOIN, GROUP BY, DTO ឬឈ្មោះ Method វែងពេក ប្រើ `@Query`។
