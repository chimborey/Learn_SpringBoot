# 📄 Pagination & Sorting

---

**Pagination (ការបែងចែកទំព័រ)** គឺជាបច្ចេកទេសទាញយកទិន្នន័យពី Database មកម្តងបន្តិចៗ (ឧ. ១០ ជួរក្នុងមួយទំព័រ) ជំនួសឱ្យការទាញយកទាំងអស់ក្នុងពេលតែមួយ ដែលជួយឱ្យប្រព័ន្ធដំណើរការលឿន និងសន្សំសំចៃ Memory។

**Sorting (ការតម្រៀប)** គឺជាការតម្រៀបទិន្នន័យតាម Field ណាមួយ ដោយឡើង (`ASC`) ឬចុះ (`DESC`)។

Spring Data JPA ផ្តល់ Interface `Pageable` និង `Page<T>` ដែលដោះស្រាយទាំងពីរនេះបានយ៉ាងងាយស្រួល។

| Class / Interface | តួនាទី |
| :--- | :--- |
| `Pageable` | ផ្ទុកព័ត៌មានស្នើសុំ: លេខទំព័រ (`page`), ចំនួនក្នុងមួយទំព័រ (`size`), និងការតម្រៀប (`sort`) |
| `Page<T>` | លទ្ធផលដែលបានបែងចែកទំព័រ មានទាំងទិន្នន័យ និងព័ត៌មានទំព័រ (ចំនួនទំព័រសរុប, ទំព័រចុងក្រោយ...) |
| `Sort` | កំណត់ទិសដៅតម្រៀប (`ASC` / `DESC`) |

> 📝 **ចំណាំ:** លេខទំព័រ (`page`) ចាប់ផ្តើមពី **0** មិនមែន ១ ទេ។

---

## 📦 1. Dependency
````python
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
### ⚙️ 1.1. application.properties
ឯកសារនេះស្ថិតនៅ `src/main/resources/application.properties`
````properties
# ===== Pagination =====
# Size Default បើ Client មិនផ្ញើ
spring.data.web.pageable.default-page-size=10
# Size អតិបរមាដែលអនុញ្ញាត (ការពារ Client ស្នើច្រើនពេក)
spring.data.web.pageable.max-page-size=100
# false = page ចាប់ផ្តើមពី 0, true = ចាប់ផ្តើមពី 1
spring.data.web.pageable.one-indexed-parameters=false
````
## 📌 2. API Endpoints *(គំរូ)*
| Method | Endpoint | ការពិពណ៌នា (Description) |
| :--- | :--- | :--- |
| `GET` | `/api/page/getPage` | ទាញយកបញ្ជីបុគ្គលតាមទំព័រ ជាមួយការស្វែងរក និងតម្រៀប |

**Query Parameters**
| Parameter | ប្រភេទ | Default | ការពិពណ៌នា |
| :--- | :--- | :--- | :--- |
| `keyword` | String | *(គ្មាន)* | ស្វែងរកតាម `firstName` (មិនប្រកាន់អក្សរតូច/ធំ) |
| `page` | int | `0` | លេខទំព័រ (ចាប់ផ្តើមពី 0) |
| `size` | int | `10` | ចំនួនទិន្នន័យក្នុងមួយទំព័រ |
| `sort` | String | `firstName,asc` | តម្រៀបតាម `field,ទិសដៅ` (ឧ. `lastName,desc`) |

## 📨 3. PageResponse
````java
package com.example.person_demo.dto.response;

import org.springframework.data.domain.Page;

import java.util.List;
import java.util.function.Function;

// Generic Record សម្រាប់ផ្ញើលទ្ធផលបែងចែកទំព័រត្រឡប់ទៅ Client (ប្រើបានជាមួយគ្រប់ប្រភេទទិន្នន័យ T)
public record PageResponse<T>(
        List<T> content,    // ទិន្នន័យក្នុងទំព័របច្ចុប្បន្ន
        int size,           // ចំនួនទិន្នន័យអតិបរមាក្នុងមួយទំព័រ (size ដែលបានស្នើសុំ)
        int page,           // លេខទំព័របច្ចុប្បន្ន (ចាប់ផ្តើមពី 0)
        int elementPage,    // ចំនួនទិន្នន័យពិតប្រាកដក្នុងទំព័រនេះ (អាចតិចជាង size នៅទំព័រចុងក្រោយ)
        long totalPage,     // ចំនួនទំព័រសរុប
        boolean last        // true បើជាទំព័រចុងក្រោយ
) {
    // Static Method: បម្លែង Page<E> (Entity) ទៅជា PageResponse<T> (DTO)
    // <E, T>  : E = ប្រភេទ Entity ដើម, T = ប្រភេទ DTO ដែលចង់បាន
    // mapper  : Function សម្រាប់បម្លែង Entity ម្តងមួយៗទៅជា DTO
    public static <E, T> PageResponse<T> fromPage(Page<E> pageContent, Function<E, T> mapper) {

        // បម្លែងទិន្នន័យ Entity ទាំងអស់ក្នុងទំព័រទៅជា DTO
        List<T> mappedContent = pageContent.getContent()
                .stream()
                .map(mapper)
                .toList();

        return new PageResponse<>(
                mappedContent,
                pageContent.getSize(),             // size
                pageContent.getNumber(),           // លេខទំព័របច្ចុប្បន្ន
                pageContent.getNumberOfElements(), // ចំនួនទិន្នន័យក្នុងទំព័រនេះ
                pageContent.getTotalPages(),       // ចំនួនទំព័រសរុប
                pageContent.isLast()               // ជាទំព័រចុងក្រោយឬទេ
        );
    }
}
````

## 🗄️ 4. Repository
````java
package com.example.person_demo.repository;

import com.example.person_demo.model.PersonEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository // ប្រាប់ Spring ថា Interface នេះជា Repository (Data Access Layer)
public interface PageRepo extends JpaRepository<PersonEntity, Long> {

    // ស្វែងរក Person ដែល firstName មានផ្ទុកពាក្យ keyword (មិនប្រកាន់អក្សរតូច/ធំ) ជាមួយ Pagination
    // Containing  : បកប្រែជា SQL  LIKE '%keyword%'
    // IgnoreCase  : មិនប្រកាន់អក្សរតូច/ធំ
    // Pageable    : ផ្ទុក page, size និង sort ដែល Spring បន្ថែមទៅ Query ដោយស្វ័យប្រវត្តិ (LIMIT, OFFSET, ORDER BY)
    Page<PersonEntity> findByFirstNameContainingIgnoreCase(String firstName, Pageable pageable);
}
````
> 💡 `findAll(Pageable pageable)` មានស្រាប់ក្នុង `JpaRepository` (តាមរយៈ `PagingAndSortingRepository`) ដូច្នេះមិនចាំបាច់សរសេរថែមទេ។

## ⚙️ 5. PageService
````java
package com.example.person_demo.service;

import com.example.person_demo.dto.response.PageResponse;
import com.example.person_demo.dto.response.PassportResponse;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.model.PersonEntity;
import com.example.person_demo.repository.PageRepo;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

@Service              // ប្រាប់ Spring ថា Class នេះជា Service (Business Logic Layer)
@Transactional        // ដំណើរការក្នុង Transaction (ចាំបាច់សម្រាប់ទាញ PassPort ដែលជា LAZY)
@RequiredArgsConstructor // Inject PageRepo តាម Constructor
public class PageService {

    private final PageRepo pageRepo;

    public PageResponse<PersonResponse> getPage(String keyword, Pageable pageable) {

        // ១. ប្រសិនបើគ្មាន keyword (null ឬទទេ) ទាញទាំងអស់ ប្រសិនបើមាន keyword ស្វែងរកតាម firstName
        //    trim() : លុបចន្លោះដើម/ចុង (មិនចាំបាច់ toLowerCase ព្រោះ Repository មិនប្រកាន់អក្សរតូច/ធំរួចហើយ)
        Page<PersonEntity> page = (keyword == null || keyword.isBlank()) ?
                pageRepo.findAll(pageable) :
                pageRepo.findByFirstNameContainingIgnoreCase(keyword.trim(), pageable);

        // ២. បម្លែង Page<PersonEntity> ទៅជា PageResponse<PersonResponse>
        //    Lambda នេះត្រូវបានហៅម្តងសម្រាប់ Entity នីមួយៗក្នុងទំព័រ
        return PageResponse.fromPage(page, personEntity -> {

            // បម្លែង PassPortEntity ទៅជា PassportResponse (បើ Person មាន PassPort)
            PassportResponse passportResponse = null;
            if (personEntity.getPassPort() != null) {
                passportResponse = PassportResponse.builder()
                        .personID(personEntity.getPassPort().getId())
                        .passPortNo(personEntity.getPassPort().getPassPortNo())
                        .createAt(personEntity.getPassPort().getCreateAt())
                        .build();
            }

            // បម្លែង PersonEntity ទៅជា PersonResponse
            return PersonResponse.builder()
                    .id(personEntity.getId())
                    .firstName(personEntity.getFirstName())
                    .lastName(personEntity.getLastName())
                    .passPort(passportResponse)
                    .build();
        });
    }
}
````

## 🎮 6. PageController
````java
package com.example.person_demo.controller;

import com.example.person_demo.dto.response.PageResponse;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.service.PageService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController                      // Controller សម្រាប់ REST API (ត្រឡប់ទិន្នន័យជា JSON)
@RequestMapping(value = "/api/page") // Path មូលដ្ឋានរបស់ API ទាំងអស់ក្នុង Controller នេះ
@RequiredArgsConstructor             // Inject PageService តាម Constructor
public class PageController {        // ឈ្មោះ PageController (មិនត្រូវដូច PersonController ទេ ដើម្បីកុំឱ្យជាន់គ្នា)

    private final PageService pageService;

    // GET /api/page/getPage?keyword=...&page=0&size=10&sort=firstName,asc
    // @RequestParam(required = false) : keyword មិនចាំបាច់បញ្ចូលក៏បាន
    // @PageableDefault : កំណត់តម្លៃ Default ពេល Client មិនបានផ្ញើ
    //      page = 0               : ទំព័រទី ០ (ទំព័រដំបូង)
    //      size = 10              : ១០ ជួរក្នុងមួយទំព័រ
    //      sort = "firstName"     : តម្រៀបតាម firstName
    //      direction = ASC        : ពីតូចទៅធំ (A → Z)
    // Spring បម្លែង Query Parameter (page, size, sort) ទៅជា Object Pageable ដោយស្វ័យប្រវត្តិ
    @GetMapping(value = "/getPage")
    public ResponseEntity<PageResponse<PersonResponse>> getPage(
            @RequestParam(required = false) String keyword,
            @PageableDefault(page = 0, size = 10, sort = "firstName", direction = Sort.Direction.ASC) Pageable pageable
    ) {
        PageResponse<PersonResponse> response = pageService.getPage(keyword, pageable);
        return ResponseEntity.ok(response); // ត្រឡប់ HTTP 200 OK ជាមួយទិន្នន័យ
    }
}
````

## 🧪 7. Test
សាកល្បង API ដោយប្រើ Postman ឬ curl។

### 📑 7.1. Pagination (កំណត់ page និង size)
````
GET http://localhost:8080/api/page/getPage?page=0&size=2&sort=firstName,asc
````
**curl**
````bash
curl "http://localhost:8080/api/page/getPage?page=0&size=2&sort=firstName,asc"
````
**Response (200 OK)**
````json
{
  "content": [
    {
      "id": 2,
      "firstName": "Chan",
      "lastName": "Vuthy",
      "passPort": { "personID": 2, "passPortNo": "P0000002", "createAt": "2026-11-29T10:00:00" }
    },
    {
      "id": 5,
      "firstName": "Dara",
      "lastName": "Sao",
      "passPort": { "personID": 5, "passPortNo": "P0000005", "createAt": "2026-11-29T10:00:00" }
    }
  ],
  "size": 2,
  "page": 0,
  "elementPage": 2,
  "totalPage": 3,
  "last": false
}
````

### ⏭️ 7.2. ទំព័រចុងក្រោយ
````
GET http://localhost:8080/api/page/getPage?page=2&size=2
````
**លទ្ធផល:** ទទួលបាន ១ នាក់ (**Sophea**) ➜ `elementPage = 1`, `last = true`

### 🔃 7.3. Sorting (តម្រៀប)
| Request | លទ្ធផល (តាមលំដាប់) |
| :--- | :--- |
| `?sort=firstName,asc` | Chan, Dara, Rith, Sok, Sophea |
| `?sort=firstName,desc` | Sophea, Sok, Rith, Dara, Chan |
| `?sort=lastName,desc` | Chan Vuthy, Dara Sao, Sophea Lim, Rith Kim, Sok Dara |
| `?sort=id,desc` | ID 5, 4, 3, 2, 1 |

**តម្រៀបច្រើន Field** (ឧ. តម្រៀបតាម `lastName` ចុះ រួចតាម `firstName` ឡើង)៖
````
GET http://localhost:8080/api/page/getPage?sort=lastName,desc&sort=firstName,asc
````

### 🔍 7.4. Search + Pagination + Sorting រួមគ្នា
````
GET http://localhost:8080/api/page/getPage?keyword=so&page=0&size=10&sort=firstName,asc
````
**លទ្ធផល:** ស្វែងរក `firstName` ដែលមាន "so" (មិនប្រកាន់អក្សរតូច/ធំ) ➜ **Sok, Sophea** ➜ `elementPage = 2`, `totalPage = 1`, `last = true`

### ⚠️ 7.5. ករណីមានបញ្ហា
| Request | លទ្ធផល |
| :--- | :--- |
| `?sort=abc,asc` (Field មិនមានក្នុង Entity) | Error (`PropertyReferenceException`) ➜ ត្រូវប្រើតែ Field ដែលមានក្នុង `PersonEntity` (`id`, `firstName`, `lastName`) |
| `?page=99` (ហួសទំព័រសរុប) | `content` ទទេ (`[]`) ប៉ុន្តែមិនមាន Error |
| `?keyword=xyz` (រកមិនឃើញ) | `content` ទទេ, `totalPage = 0` |

## 💡 8. ចំណាំបន្ថែម
- **កំណត់ Size អតិបរមា** ដើម្បីការពារ Client ស្នើ `size` ធំពេក (Default របស់ Spring គឺ 2000) ក្នុង `application.properties`៖
````properties
spring.data.web.pageable.max-page-size=100
spring.data.web.pageable.default-page-size=10
````
- **`totalPage`** ក្នុង `PageResponse` ជាចំនួន **ទំព័រ** សរុប មិនមែនចំនួន **ទិន្នន័យ** សរុបទេ។ បើចង់បានចំនួនទិន្នន័យសរុប អាចបន្ថែម `pageContent.getTotalElements()` ទៅក្នុង Record។
