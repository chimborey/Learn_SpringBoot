# 🚚 Fetch (LAZY vs EAGER) ក្នុង Spring Data JPA

---

**Fetch** គឺជាការកំណត់ថា នៅពេល JPA ទាញ Entity មួយពី Database តើវាគួរទាញ **ទិន្នន័យទំនាក់ទំនង (Relationship)** របស់ Entity នោះមកជាមួយភ្លាមៗ ឬរង់ចាំរហូតដល់ពេលហៅប្រើ។ កំណត់ដោយ Attribute `fetch` នៅលើ `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`។

| FetchType | ន័យ | គុណសម្បត្តិ | គុណវិបត្តិ |
| :--- | :--- | :--- | :--- |
| `LAZY` | ទាញពេលហៅប្រើ (`getAddresses()`) | សន្សំ Query និង Memory | ត្រូវមាន Session/Transaction បើមិនដូច្នេះ Error `LazyInitializationException` |
| `EAGER` | ទាញមកជាមួយភ្លាមៗ | ប្រើបានគ្រប់ពេល គ្មាន Error | ទាញទិន្នន័យលើសត្រូវការ អាចបង្កើត Query ច្រើន |

## ⚖️ តម្លៃ Default
| Annotation | Default |
| :--- | :--- |
| `@OneToOne` | `EAGER` |
| `@ManyToOne` | `EAGER` |
| `@OneToMany` | `LAZY` |
| `@ManyToMany` | `LAZY` |

> 💡 **អនុសាសន៍:** កំណត់ `LAZY` ជាមូលដ្ឋាន ហើយទាញទិន្នន័យទំនាក់ទំនងតែពេលចាំបាច់ ដោយប្រើ `JOIN FETCH` ឬ `@EntityGraph` ។
---

## 📦 1. Dependency
````
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
````

### ⚙️ 1.1. application.properties
````properties
# បង្ហាញ SQL ក្នុង Console (ចាំបាច់ដើម្បីរាប់ចំនួន Query)
spring.jpa.show-sql=true
# រៀបចំ SQL ឱ្យងាយមើល
spring.jpa.properties.hibernate.format_sql=true
# បិទ Open Session In View
# Default = true : Session បើកពេញ Request ដូច្នេះ LAZY ដំណើរការក្នុង Controller ដោយលាក់បញ្ហា
# false          : LAZY ដំណើរការតែក្នុង @Transactional (ធ្វើឱ្យឃើញ LazyInitializationException ពិតប្រាកដ)
spring.jpa.open-in-view=false
````

## 📌 2. API Endpoints *(គំរូ)*
| Method | Endpoint | ការពិពណ៌នា | បច្ចេកទេស |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/fetch/lazy-error` | បង្ហាញ `LazyInitializationException` | LAZY ដោយគ្មាន Transaction |
| `GET` | `/api/fetch/n-plus-one` | បង្ហាញបញ្ហា N+1 | LAZY + `findAll()` |
| `GET` | `/api/fetch/join-fetch` | ដោះស្រាយ N+1 ដោយ JPQL | `LEFT JOIN FETCH` |
| `GET` | `/api/fetch/entity-graph` | ដោះស្រាយ N+1 ដោយ Annotation | `@EntityGraph` |
| `GET` | `/api/fetch/batch` | កាត់បន្ថយ Query ជាក្រុម | `@BatchSize` |

## 🗂️ 3. Entity
### 👤 3.1  PersonEntity
````java
package com.example.person_demo.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import org.hibernate.annotations.BatchSize;

import java.util.ArrayList;
import java.util.List;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Getter
@Setter
@Entity
@Table(name = "person")
public class PersonEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false)
    private Long id;

    @Column(name = "first_name", nullable = false)
    private String firstName;

    @Column(name = "last_name")
    private String lastName;

    // @BatchSize(size = 10) : ពេល Address ត្រូវទាញ Hibernate នឹងទាញ Address របស់ Person ១០ នាក់ក្នុង Query តែមួយ
    //                         (ប្រើជាមួយ endpoint /batch ដើម្បីបង្ហាញ)
    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    @BatchSize(size = 10)
    @Builder.Default
    private List<AddressEntity> addresses = new ArrayList<>();

    @OneToOne(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private PassPortEntity passPort;
}
````
### 🏠 3.2  AddressEntity
````java
package com.example.person_demo.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Getter
@Setter
@Entity
@Table(name = "address")
public class AddressEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false)
    private Long id;

    @Column(name = "street", nullable = false)
    private String street;

    @Column(name = "city", nullable = false)
    private String city;

    // @ManyToOne : Default គឺ EAGER ដូច្នេះត្រូវកំណត់ LAZY ដោយខ្លួនឯង
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "person_id", nullable = false)
    private PersonEntity person;
}
````
## 📨 4. DTO
### 📤 4.1. PersonFetchResponse
````java
package com.example.person_demo.dto.response;

// Record សម្រាប់ផ្ញើលទ្ធផល (មិនផ្ញើ Entity ផ្ទាល់ ដើម្បីជៀសវាង Infinite Loop និង LazyInitializationException ពេលបម្លែងជា JSON)
public record PersonFetchResponse(
        Long id,
        String firstName,
        String lastName,
        int addressCount,   // ចំនួន Address (ការហៅ addresses.size() ធ្វើឱ្យ Collection LAZY ត្រូវទាញ)
        boolean hasPassPort // មាន PassPort ឬអត់
) {
}
````

## 🗄️ 5. Repository
````java
package com.example.person_demo.repository;

import com.example.person_demo.model.PersonEntity;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface FetchRepo extends JpaRepository<PersonEntity, Long> {

    // findAll() ពី JpaRepository : ទាញតែ Person (Address និង PassPort នៅ LAZY)
    // ➜ ពេលហៅ getAddresses() សម្រាប់ Person នីមួយៗ នឹងមាន Query បន្ថែមម្តងម្នាក់ (បញ្ហា N+1)

    // 🔹 វិធីទី១: JOIN FETCH (JPQL)
    // LEFT JOIN FETCH : ទាញ Person និង Address ក្នុង Query តែមួយ (Person គ្មាន Address ក៏នៅតែទាញបាន)
    // DISTINCT        : ដោយសារ JOIN បង្កើតជួរច្រើនក្នុងមួយ Person ត្រូវលុបជួរស្ទួនចេញ
    @Query("SELECT DISTINCT p FROM PersonEntity p LEFT JOIN FETCH p.addresses ORDER BY p.id")
    List<PersonEntity> findAllWithAddresses();

    // 🔹 វិធីទី២: @EntityGraph (មិនចាំបាច់សរសេរ JPQL)
    // attributePaths : បញ្ជី Field ដែលត្រូវទាញមកជាមួយ (ទាញ addresses និង passPort ក្នុង Query តែមួយ)
    @EntityGraph(attributePaths = {"addresses", "passPort"})
    List<PersonEntity> findAllByOrderByIdAsc();
}
````

## ⚙️ 6. FetchService
````java
package com.example.person_demo.service;

import com.example.person_demo.dto.response.PersonFetchResponse;
import com.example.person_demo.model.PersonEntity;
import com.example.person_demo.repository.FetchRepo;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
@RequiredArgsConstructor
public class FetchService {

    private final FetchRepo repo;

    // ❌ គ្មាន @Transactional : Session បិទភ្លាមក្រោយ repo.findAll() ចប់
    // ពេល toResponse() ហៅ getAddresses().size() ➜ LazyInitializationException
    // (ត្រូវការ spring.jpa.open-in-view=false ដើម្បីឃើញ Error នេះ)
    public List<PersonFetchResponse> lazyError() {
        return repo.findAll().stream().map(this::toResponse).toList();
    }

    // ⚠️ បញ្ហា N+1 : findAll() = 1 Query ទាញ Person + (N Query ទាញ Address ម្នាក់ម្តង) ពេល toResponse()
    @Transactional
    public List<PersonFetchResponse> nPlusOne() {
        return repo.findAll().stream().map(this::toResponse).toList();
    }

    // ✅ JOIN FETCH : Address ត្រូវទាញរួមជាមួយ Person ក្នុង Query តែមួយ
    @Transactional
    public List<PersonFetchResponse> joinFetch() {
        return repo.findAllWithAddresses().stream().map(this::toResponse).toList();
    }

    // ✅ @EntityGraph : Address និង PassPort ត្រូវទាញរួមជាមួយ Person ក្នុង Query តែមួយ
    @Transactional
    public List<PersonFetchResponse> entityGraph() {
        return repo.findAllByOrderByIdAsc().stream().map(this::toResponse).toList();
    }

    // ✅ @BatchSize : Address ត្រូវទាញជាក្រុមៗ (ក្រុមចំនួន ១០ Person ក្នុង ១ Query) ជំនួស ១ Query ក្នុងមួយ Person
    @Transactional
    public List<PersonFetchResponse> batch() {
        return repo.findAll().stream().map(this::toResponse).toList();
    }

    // បម្លែង Entity ទៅជា DTO ➜ ការហៅ getAddresses().size() និង getPassPort() ធ្វើឱ្យ LAZY ត្រូវដំណើរការ
    private PersonFetchResponse toResponse(PersonEntity p) {
        return new PersonFetchResponse(
                p.getId(),
                p.getFirstName(),
                p.getLastName(),
                p.getAddresses().size(),
                p.getPassPort() != null
        );
    }
}
````

## 🎮 7. FetchController
````java
package com.example.person_demo.controller;

import com.example.person_demo.dto.response.PersonFetchResponse;
import com.example.person_demo.service.FetchService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping(value = "/api/fetch")
@RequiredArgsConstructor
public class FetchController {

    private final FetchService service;

    @GetMapping("/lazy-error")
    public ResponseEntity<List<PersonFetchResponse>> lazyError() {
        return ResponseEntity.ok(service.lazyError());
    }

    @GetMapping("/n-plus-one")
    public ResponseEntity<List<PersonFetchResponse>> nPlusOne() {
        return ResponseEntity.ok(service.nPlusOne());
    }

    @GetMapping("/join-fetch")
    public ResponseEntity<List<PersonFetchResponse>> joinFetch() {
        return ResponseEntity.ok(service.joinFetch());
    }

    @GetMapping("/entity-graph")
    public ResponseEntity<List<PersonFetchResponse>> entityGraph() {
        return ResponseEntity.ok(service.entityGraph());
    }

    @GetMapping("/batch")
    public ResponseEntity<List<PersonFetchResponse>> batch() {
        return ResponseEntity.ok(service.batch());
    }
}
````

## 🧪 8. Test
### 🛠️ 8.1. រៀបចំទិន្នន័យ
បង្កើត Person ៣ នាក់ ម្នាក់ៗមាន Address ២ និង PassPort ១ (ប្រើ API ពីឯកសារមុន ឬ SQL)។

| id | firstName | lastName | ចំនួន Address |
| :--- | :--- | :--- | :--- |
| 1 | Sok | Dara | 2 |
| 2 | Chan | Vuthy | 2 |
| 3 | Sophea | Lim | 2 |

> 📝 **វិធីរាប់ Query:** បើក `spring.jpa.show-sql=true` ហើយរាប់ចំនួនបន្ទាត់ `select` ក្នុង Console ក្រោយហៅ API នីមួយៗ។ សូមសម្អាត Console មុនហៅរាល់ដង។

### ❌ 8.2. LazyInitializationException
````
GET http://localhost:8080/api/fetch/lazy-error
````
**លទ្ធផល:** `500 Internal Server Error` ជាមួយ `LazyInitializationException: failed to lazily initialize a collection of role ... could not initialize proxy - no Session`

ដោយសារ `FetchService.lazyError()` គ្មាន `@Transactional` ហើយ `open-in-view=false` Session បិទមុនពេលហៅ `getAddresses()`។ បើ `open-in-view=true` (Default) Error នេះនឹងមិនកើតទេ ប៉ុន្តែបញ្ហា N+1 ក៏នៅតែមាន។

### ⚠️ 8.3. បញ្ហា N+1
````
GET http://localhost:8080/api/fetch/n-plus-one
````
សង្កេតក្នុង Console៖ មាន `select ... from person` ១ Query ហើយបន្ទាប់មកមាន `select ... from address where person_id=?` ម្តងមួយក្នុងមួយ Person (ប្រហែល ៣ Query សម្រាប់ទិន្នន័យ ៣ នាក់)។ ចំនួនសរុប ≈ **1 + N** (ក្នុងនោះ PassPort ក៏អាចមាន Query បន្ថែមដែរ)។ បើមាន Person ១០០០ នាក់ នឹងមានជាង ១០០០ Query។

### ✅ 8.4. ដោះស្រាយដោយ JOIN FETCH
````
GET http://localhost:8080/api/fetch/join-fetch
````
Address ត្រូវទាញរួមជាមួយ Person ក្នុង `select ... from person left join address ...` តែ **១ Query**។ ចំណាំ៖ PassPort មិនត្រូវបាន Fetch ក្នុង Query នេះ ដូច្នេះអាចនៅមាន Query បន្ថែមសម្រាប់ PassPort។

### ✅ 8.5. ដោះស្រាយដោយ @EntityGraph
````
GET http://localhost:8080/api/fetch/entity-graph
````
ទាញ Person, Address និង PassPort ក្នុង Query តែមួយ (`left join` ទាំងពីរ)។

### ✅ 8.6. កាត់បន្ថយដោយ @BatchSize
````
GET http://localhost:8080/api/fetch/batch
````
Address ត្រូវទាញជាក្រុមដោយ `where person_id in (?, ?, ?)` ជំនួស ១ Query ក្នុងមួយ Person។ ចំនួន Query ធ្លាក់ពី `1 + N` ទៅ `1 + ⌈N / 10⌉` (សម្រាប់ Address)។

**Response ដែលរំពឹងទុក (ដូចគ្នាគ្រប់ Endpoint ដែលជោគជ័យ)៖**
````json
[
  { "id": 1, "firstName": "Sok",    "lastName": "Dara",  "addressCount": 2, "hasPassPort": true },
  { "id": 2, "firstName": "Chan",   "lastName": "Vuthy", "addressCount": 2, "hasPassPort": true },
  { "id": 3, "firstName": "Sophea", "lastName": "Lim",   "addressCount": 2, "hasPassPort": true }
]
````

## ⚖️ 9. ប្រៀបធៀបវិធីដោះស្រាយ N+1
| វិធី | ចំនួន Query | គុណសម្បត្តិ | ដែនកំណត់ |
| :--- | :--- | :--- | :--- |
| `LAZY` ធម្មតា + ហៅប្រើ | 1 + N | សាមញ្ញ | បញ្ហា N+1 |
| `JOIN FETCH` | 1 | ច្បាស់លាស់ គ្រប់គ្រងបាន | ត្រូវសរសេរ JPQL ម្តងមួយៗ |
| `@EntityGraph` | 1 | មិនចាំបាច់សរសេរ JPQL | កំណត់តាម Method |
| `@BatchSize` | 1 + ⌈N/size⌉ | មិនប្តូរ Query ដើម | នៅមានច្រើនជាង 1 Query |

## 💡 10. ចំណាំបន្ថែម
- **កុំប្រើ `EAGER` លើ `@OneToMany` / `@ManyToMany`**: វាទាញ Collection ទាំងអស់រាល់ពេលទាញ Entity ទោះមិនត្រូវការ ហើយអាចបង្កើត Query ច្រើនមិនចាំបាច់។
- **កំណត់ `@ManyToOne` ជា `LAZY`**: Default គឺ `EAGER` ដែលជាប្រភពទូទៅនៃ N+1។
- **`JOIN FETCH` ច្រើន Collection (`List`) ក្នុង Query តែមួយ**: បណ្តាលឱ្យ `MultipleBagFetchException`។ ប្រើ `Set` ឬទាញម្តងមួយ Collection។
- **`JOIN FETCH` / `@EntityGraph` លើ Collection ជាមួយ `Pageable`**: Hibernate បែងចែកទំព័រក្នុង Memory (មានការព្រមាន `HHH90003004`) ដូច្នេះគួរប្រើ `@BatchSize` ជំនួសសម្រាប់ករណីនេះ។
- **ផ្ញើ DTO មិនមែន Entity**: ការបម្លែង Entity LAZY ទៅជា JSON ផ្ទាល់អាចបណ្តាល `LazyInitializationException` ឬ Infinite Loop (Person ↔ Address)។
- **`spring.jpa.open-in-view=false` ជាអនុសាសន៍**: ធ្វើឱ្យអ្នកឃើញបញ្ហា LAZY ពេល Develop ជំនួសឱ្យការលាក់វារហូតដល់ Production។
