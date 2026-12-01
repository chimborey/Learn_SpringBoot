# 🔗 @OneToOne

---

@OneToOne គឺជា Annotation របស់ JPA (Jakarta Persistence) ដែលប្រើសម្រាប់កំណត់ ទំនាក់ទំនងមួយទល់នឹងមួយ (One-to-One Relationship) រវាង Entity ពីរ មានន័យថា ទិន្នន័យ ១ ជួរ (Row) នៅក្នុង Table ទីមួយ អាចភ្ជាប់ទៅកាន់ទិន្នន័យតែ ១ ជួរប៉ុណ្ណោះនៅក្នុង Table ទីពីរ ហើយផ្ទុយមកវិញក៏ដូចគ្នា។ ទំនាក់ទំនងនេះត្រូវបានតភ្ជាប់តាមរយៈ Foreign Key និង Primary Key

````
Person (1) : (1) Address
        @OneToOne
```` 
---

## 📦 1. Dependency
````
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
````

## 📌 2. API Endpoints *(គំរូ)*
| Method | Endpoint | ការពិពណ៌នា (Description) |
| :--- | :--- | :--- |
| `GET` | `/api/persons` | ទាញយកបញ្ជីឈ្មោះបុគ្គលទាំងអស់ |
| `GET` | `/api/persons/{id}` | ទាញយកព័ត៌មានបុគ្គលតាមរយៈ ID |
| `POST` | `/api/persons` | បង្កើតព័ត៌មានបុគ្គលថ្មី (រួមទាំង PassPort) |
| `PUT` | `/api/persons/{id}` | កែប្រែព័ត៌មានបុគ្គល |
| `DELETE` | `/api/persons/{id}` | លុបព័ត៌មានបុគ្គល |

## 🗂️ 3. Entity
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
    private String firstName;

    @Column(name = "last_name")
    private String lastName;

    // @OneToOne  : PersonEntity ជាអ្នកកាន់កាប់ Primary Key
    // mappedBy = "person"      : ប្រាប់ថា Field "person" នៅក្នុង PassPortEntity ជាអ្នកគ្រប់គ្រងទំនាក់ទំនង (Owning Side)
    // cascade = CascadeType.ALL: ប្រតិបត្តិការលើ Person (save, update, delete) នឹងដំណើរការលើ PassPort ផងដែរ
    // orphanRemoval = true     : ប្រសិនបើ PassPort ត្រូវបានផ្តាច់ពី Person វានឹងត្រូវលុបចេញពី Database
    // fetch = FetchType.LAZY   : ទាញទិន្នន័យ PassPort តែនៅពេលដែលហៅប្រើប៉ុណ្ណោះ (ជួយឱ្យដំណើរការលឿន)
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
    private String passPortNo;

    @Column(name = "create_at", nullable = false)
    private LocalDateTime createAt;

    // @OneToOne  : PersonEntity ជាអ្នកទទួល​ Foriegn Key
    @OneToOne
    // @MapsId : ប្រើតម្លៃ Primary Key របស់ Person ធ្វើជា Primary Key របស់ PassPort (Shared Primary Key)
    @MapsId
    // @JoinColumn : កំណត់ Column "person_id" ជា Foreign Key ដែលភ្ជាប់ទៅ Table person
    @JoinColumn(name = "person_id", nullable = false)
    private PersonEntity person;
}
````
## 📨 4.DTO (Request)
### 📥 4.1. PersonRequest
````java
package com.example.person_demo.dto.request;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;

@AllArgsConstructor
@NoArgsConstructor
@Data
@Builder
public class PersonRequest implements Serializable { // DTO សម្រាប់ទទួលទិន្នន័យ Person ពី Client

    // @NotBlank : មិនអនុញ្ញាតឱ្យទទេ, null ឬមានតែចន្លោះ (Space)
    @NotBlank(message = "First Name is required.")
    private String firstName;

    @NotBlank(message = "Last Name is required.")
    private String lastName;

    // @Valid   : ឱ្យ Validate Field ខាងក្នុង Object PassportRequest ផងដែរ
    // @NotNull : PassPort ត្រូវតែមាន មិនអាច null បាន
    @Valid
    @NotNull(message = "PassPort is required.")
    private PassportRequest passPort;
}
````
### 📥 4.2. PassPortRequest
````java
package com.example.person_demo.dto.request;

import jakarta.validation.constraints.NotBlank;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Data
public class PassportRequest implements Serializable { // DTO សម្រាប់ទទួលទិន្នន័យ PassPort ពី Client

    @NotBlank(message = "PassPortNo is required.") // លេខលិខិតឆ្លងដែនត្រូវតែបញ្ចូល
    private String passPortNo;

    private LocalDateTime createAt; // កាលបរិច្ឆេទបង្កើត
}
````
### 📤 4.3. PersonResponse
````java
package com.example.person_demo.dto.response;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import java.io.Serializable;

@AllArgsConstructor
@NoArgsConstructor
@Getter   // ប្រើតែ Getter ព្រោះ Response មិនត្រូវការកែប្រែតម្លៃ
@Builder
public class PersonResponse implements Serializable { // DTO សម្រាប់ផ្ញើទិន្នន័យ Person ត្រឡប់ទៅ Client

    private Long id;
    private String firstName;
    private String lastName;
    private PassportResponse passPort; // ព័ត៌មាន PassPort
}
````
### 📤 4.4. PassPortResponse
````java
package com.example.person_demo.dto.response;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.time.LocalDateTime;


@AllArgsConstructor
@NoArgsConstructor
@Getter
@Builder
public class PassportResponse implements Serializable { // DTO សម្រាប់ផ្ញើទិន្នន័យ PassPort ត្រឡប់ទៅ Client

    private Long personID;          // ID របស់ Person ដែលជាម្ចាស់ PassPort
    private String passPortNo;
    private LocalDateTime createAt;
}
````
## 🗄️ 5. Repository
````java
package com.example.person_demo.repository;

import com.example.person_demo.model.PersonEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository // ប្រាប់ Spring ថា Interface នេះជា Repository (Data Access Layer)
public interface PersonRepo extends JpaRepository<PersonEntity, Long> { // JpaRepository<Entity, ប្រភេទ ID>

    // ស្វែងរក Person តាម ID (JpaRepository មានស្រាប់ ប៉ុន្តែប្រកាសឡើងវិញក៏បាន)
    Optional<PersonEntity>findById(Long id);

    // ពិនិត្យថាមាន firstName នេះក្នុង Database ហើយឬនៅ (Spring Data JPA បង្កើត Query ដោយស្វ័យប្រវត្តិពីឈ្មោះ Method)
    boolean existsByFirstName(String firstName);
}
````
## ⚙️ 6. PersonService
````java
package com.example.person_demo.service;

import com.example.person_demo.dto.request.PersonRequest;
import com.example.person_demo.dto.response.PassportResponse;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.model.PassPortEntity;
import com.example.person_demo.model.PersonEntity;
import com.example.person_demo.repository.PersonRepo;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service              // ប្រាប់ Spring ថា Class នេះជា Service (Business Logic Layer)
@Transactional        // រាល់ Method ដំណើរការក្នុង Transaction (បរាជ័យ = Rollback ទាំងអស់)
@RequiredArgsConstructor // បង្កើត Constructor សម្រាប់ Field ដែលជា final (Dependency Injection)
public class PersonService {

    private final PersonRepo personRepo; // Inject Repository

    public PersonResponse create(PersonRequest request){

        // ១. ពិនិត្យថា firstName មានក្នុង Database ហើយឬនៅ ប្រសិនបើមាន ឱ្យបោះ Exception
        if (personRepo.existsByFirstName(request.getFirstName())){
            throw new RuntimeException("First Name is already exists with " + request.getFirstName() + " in database");
        }

        // ២. បង្កើត PersonEntity ពីទិន្នន័យ Request
        PersonEntity person = PersonEntity.builder()
                .firstName(request.getFirstName())
                .lastName(request.getFirstName())
                .build();

        // ៣. បង្កើត PassPortEntity (បើ Request មាន PassPort)
        PassPortEntity passPort = null;
        if (request.getPassPort() != null){
            passPort = PassPortEntity.builder()
                    .passPortNo(request.getPassPort().getPassPortNo())
                    .createAt(request.getPassPort().getCreateAt())
                    .build();
            passPort.setPerson(person); // ភ្ជាប់ PassPort ទៅ Person
        }
        person.setPassPort(passPort); // ភ្ជាប់ Person ទៅ PassPort

        // ៤. រក្សាទុក Person ចូល Database (PassPort ក៏ត្រូវរក្សាទុកដែរ ដោយសារ CascadeType.ALL)
        PersonEntity savePerson = personRepo.save(person);

        // ៥. បម្លែង PassPortEntity ទៅជា PassportResponse
        PassportResponse passportResponse = null;
        if (savePerson.getPassPort() != null){
            passportResponse = PassportResponse.builder()
                    .personID(savePerson.getPassPort().getId())
                    .passPortNo(savePerson.getPassPort().getPassPortNo())
                    .createAt(savePerson.getPassPort().getCreateAt())
                    .build();
        }

        // ៦. បម្លែង PersonEntity ទៅជា PersonResponse ហើយបញ្ជូនត្រឡប់
        return PersonResponse.builder()
                .id(savePerson.getId())
                .firstName(savePerson.getFirstName())
                .lastName(savePerson.getLastName())
                .passPort(passportResponse)
                .build();
    }
}
````
## 🎮 7. PersonController
````java
package com.example.person_demo.controller;

import com.example.person_demo.dto.request.PersonRequest;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.service.PersonService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController                         // Controller សម្រាប់ REST API (ត្រឡប់ទិន្នន័យជា JSON)
@RequestMapping(value = "/api/person")  // Path មូលដ្ឋានរបស់ API ទាំងអស់ក្នុង Controller នេះ
@RequiredArgsConstructor                // Inject PersonService តាម Constructor
public class PersonController {

    private final PersonService personService;

    // POST /api/person/create : បង្កើត Person ថ្មីជាមួយ PassPort
    // @Valid       : Validate ទិន្នន័យ Request តាម Annotation (@NotBlank, @NotNull ...)
    // @RequestBody : បម្លែង JSON ពី Request Body ទៅជា Object PersonRequest
    @PostMapping(value = "/create")
    public ResponseEntity<PersonResponse>post(@Valid @RequestBody PersonRequest request){
        PersonResponse response = personService.create(request); // ហៅ Service ដើម្បីដំណើរការ
        return ResponseEntity.ok(response);                      // ត្រឡប់ HTTP 200 OK ជាមួយទិន្នន័យ
    }
}
````
## 🧪 8. Test
សាកល្បង API ដោយប្រើ Postman ឬ curl។

### ✅ 8.1. បង្កើត Person ថ្មី (Success)
**Request**
````
POST http://localhost:8080/api/person/create
Content-Type: application/json
````
````json
{
  "firstName": "Sok",
  "lastName": "Dara",
  "passPort": {
    "passPortNo": "P1234567",
    "createAt": "2026-11-29T10:00:00"
  }
}
````
**curl**
````bash
curl -X POST http://localhost:8080/api/person/create \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Dara","passPort":{"passPortNo":"P1234567","createAt":"2026-11-29T10:00:00"}}'
````
**Response (200 OK)**
````json
{
  "id": 1,
  "firstName": "Sok",
  "lastName": "Dara",
  "passPort": {
    "personID": 1,
    "passPortNo": "P1234567",
    "createAt": "2026-11-29T10:00:00"
  }
}
````
> 📝 **ចំណាំ:** Response ខាងលើជាលទ្ធផលដែលរំពឹងទុក បន្ទាប់ពីកែ `lastName(request.getLastName())` និង `personID(savePerson.getId())` ក្នុង `PersonService`។

### ⚠️ 8.2. Validation Error (ខ្វះ PassPort)
**គោលបំណង:** បង្ហាញថា Request ដែលខ្វះ `passPort` ត្រូវបានបដិសេធ **មុនពេល** ចូលដល់ Service ហើយគ្មានទិន្នន័យណាត្រូវបានរក្សាទុកក្នុង Database ទេ។

> ⚙️ **តម្រូវការ:** `@Valid`, `@NotBlank`, `@NotNull` ដំណើរការបានលុះត្រាតែមាន Dependency `spring-boot-starter-validation` ក្នុង `pom.xml`។ បើគ្មាន Annotation ទាំងនេះមិនធ្វើអ្វីទេ ហើយ Request នឹងឆ្លងកាត់ដោយមិនមាន Error។

#### ជំហានទី១: រៀបចំ Database ទទេ
````sql
SELECT COUNT(*) FROM person;     -- ត្រូវបាន 0
SELECT COUNT(*) FROM pass_port;  -- ត្រូវបាន 0
````

#### ជំហានទី២: ផ្ញើ Request ដែលគ្មាន `passPort`
**Request Body**
````json
{
  "firstName": "Sok",
  "lastName": "Dara"
}
````
**curl** (`-i` ដើម្បីមើល HTTP Status Line)
````bash
curl -i -X POST http://localhost:8080/api/person/create \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Dara"}'
````

#### ជំហានទី៣: មើលលទ្ធផលក្នុង Response
**លទ្ធផលដែលរំពឹងទុក (Spring Boot 3 ដោយគ្មានការកំណត់បន្ថែម)**
````
HTTP/1.1 400
Content-Type: application/json
````
````json
{
  "timestamp": "2026-12-01T08:50:12.345+00:00",
  "status": 400,
  "error": "Bad Request",
  "path": "/api/person/create"
}
````
> 📝 **ហេតុអ្វីមិនឃើញសារ `PassPort is required.` ក្នុង Response?** Spring Boot លាក់សារ Error ជា Default (`server.error.include-message=never`) ដើម្បីសុវត្ថិភាព។ Status `400` ប្រាប់ថា Validation បរាជ័យ។ សារពិតប្រាកដនៅក្នុង Console (ជំហានទី៤) ឬបើកក្នុង Response តាមជំហានទី៥។

#### ជំហានទី៤: មើលសារពិតប្រាកដក្នុង Console
ក្នុង Console របស់ Application នឹងឃើញបន្ទាត់ `WARN` ដូចខាងក្រោម (សង្ខេប)៖
````
WARN ... .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.web.bind.MethodArgumentNotValidException:
Validation failed for argument [0] in public org.springframework.http.ResponseEntity<...PersonResponse>
com.example.person_demo.controller.PersonController.post(...PersonRequest) with 1 error:
[Field error in object 'personRequest' on field 'passPort': rejected value [null];
 codes [NotNull.personRequest.passPort, ...]; default message [PassPort is required.]]]
````
ចំណុចសំខាន់ក្នុងបន្ទាត់នេះ៖
| ផ្នែក | ន័យ |
| :--- | :--- |
| `MethodArgumentNotValidException` | Exception ដែល `@Valid` បោះ ពេល Validation បរាជ័យ |
| `on field 'passPort'` | Field ដែលមានបញ្ហា |
| `rejected value [null]` | តម្លៃដែលបានផ្ញើមាន គឺ `null` |
| `default message [PassPort is required.]` | សារពី `@NotNull(message = ...)` |

> ✅ **មិនមាន** បន្ទាត់ `insert into person ...` ក្នុង Console ទេ (បើបើក `spring.jpa.show-sql=true`) ព្រោះ Request ត្រូវបានបដិសេធមុនចូលដល់ `PersonService`។

#### ជំហានទី៥ *(ជម្រើស)*: ឱ្យ Response បង្ហាញសារ Error ផ្ទាល់
បន្ថែមក្នុង `application.properties`៖
````properties
# បង្ហាញសារ Error ក្នុង Response (ប្រើពេល Develop ប៉ុណ្ណោះ)
server.error.include-message=always
# បង្ហាញបញ្ជី Field ដែលមានបញ្ហា
server.error.include-binding-errors=always
````
ផ្ញើ Request ដូចក្នុងជំហានទី២ ម្តងទៀត នឹងទទួលបាន (សង្ខេប)៖
````json
{
  "timestamp": "2026-12-01T08:50:12.345+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed for object='personRequest'. Error count: 1",
  "errors": [
    {
      "objectName": "personRequest",
      "field": "passPort",
      "rejectedValue": null,
      "defaultMessage": "PassPort is required.",
      "code": "NotNull"
    }
  ],
  "path": "/api/person/create"
}
````
#### ជំហានទី៦: បញ្ជាក់ថា Database មិនមានការផ្លាស់ប្តូរ
````sql
SELECT COUNT(*) FROM person;     -- នៅតែ 0
SELECT COUNT(*) FROM pass_port;  -- នៅតែ 0
````

#### 🔬 ករណីពាក់ព័ន្ធ: មាន `passPort` ប៉ុន្តែ `passPortNo` ទទេ
`@Valid` លើ `passPort` ធ្វើឱ្យ Validate Field ខាងក្នុងផងដែរ។
````json
{
  "firstName": "Sok",
  "lastName": "Dara",
  "passPort": { "passPortNo": "", "createAt": "2026-11-29T10:00:00" }
}
````
**លទ្ធផល:** `400 Bad Request` ដូចគ្នា។ ក្នុង Console ឬ `errors` នឹងបង្ហាញ `field: "passPort.passPortNo"` និង `default message [PassPortNo is required.]`។

| Request ដែលខ្វះ | Field ក្នុង Error | សារ |
| :--- | :--- | :--- |
| គ្មាន `firstName` ឬ `""` | `firstName` | `First Name is required.` |
| គ្មាន `lastName` ឬ `""` | `lastName` | `Last Name is required.` |
| គ្មាន `passPort` | `passPort` | `PassPort is required.` |
| `passPortNo` ទទេ | `passPort.passPortNo` | `PassPortNo is required.` |

### 🔁 8.3. First Name ស្ទួន (Duplicate)
**គោលបំណង:** បង្ហាញថា ពេលផ្ញើ `firstName` ដែលមានរួចហើយ `PersonService` បោះ Exception ហើយ Database មិនបន្ថែមទិន្នន័យថ្មីទេ។

> ⚠️ **ត្រូវធ្វើ 8.1 ជាមុន** ដើម្បីឱ្យមាន Person ឈ្មោះ `Sok` ក្នុង Database។ បើ Database ទទេ Request នឹងជោគជ័យជាធម្មតា (មិនមែន Error)។

#### ជំហានទី១: បង្កើត Person ជាលើកទី១ (ជោគជ័យ)
````bash
curl -i -X POST http://localhost:8080/api/person/create \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Dara","passPort":{"passPortNo":"P1234567","createAt":"2026-11-29T10:00:00"}}'
````
**ត្រូវបាន:** `HTTP/1.1 200` ជាមួយ `"id": 1`។ ពិនិត្យ Database៖
````sql
SELECT COUNT(*) FROM person;     -- 1
SELECT COUNT(*) FROM pass_port;  -- 1
````

#### ជំហានទី២: ផ្ញើ Request ដដែលម្តងទៀត (`firstName` ដដែល)
ប្រើ `firstName` ដដែល (`Sok`)។ ការផ្លាស់ប្តូរ `passPortNo` ឬ `lastName` មិនជួយទេ ព្រោះ Service ពិនិត្យតែ `firstName`៖
````bash
curl -i -X POST http://localhost:8080/api/person/create \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Chea","passPort":{"passPortNo":"P7654321","createAt":"2026-11-29T11:00:00"}}'
````

#### ជំហានទី៣: មើលលទ្ធផលក្នុង Response
**លទ្ធផលដែលរំពឹងទុក (Spring Boot 3 ដោយគ្មានការកំណត់បន្ថែម)**
````
HTTP/1.1 500
Content-Type: application/json
````
````json
{
  "timestamp": "2026-12-01T08:51:30.120+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "path": "/api/person/create"
}
````
> 📝 Status គឺ **500** មិនមែន 400 ទេ ព្រោះ Code បោះ `RuntimeException` ធម្មតា ដែល Spring ចាត់ទុកជា Error របស់ Server។ ការប្រើ `@ControllerAdvice` ជាមួយ Exception ផ្ទាល់ខ្លួនអាចប្តូរវាទៅ `409 Conflict` បាន ប៉ុន្តែមិនមានក្នុង Code នេះទេ។ សារ Error ក៏ត្រូវបានលាក់ដោយ Default ដូចក្នុង 8.2។

#### ជំហានទី៤: មើលសារពិតប្រាកដក្នុង Console
````
ERROR ... o.a.c.c.C.[.[.[/].[dispatcherServlet] : Servlet.service() for servlet [dispatcherServlet]
in context with path [] threw exception [Request processing failed:
java.lang.RuntimeException: First Name is already exists with Sok in database] with root cause

java.lang.RuntimeException: First Name is already exists with Sok in database
	at com.example.person_demo.service.PersonService.create(PersonService.java:...)
	at com.example.person_demo.controller.PersonController.post(PersonController.java:...)
	...
````
ចំណុចសំខាន់៖
- សារ `First Name is already exists with Sok in database` ត្រូវនឹង Code ក្នុង `PersonService` ជំហាន ១ ដែលបោះ Exception ពេល `existsByFirstName(...)` ត្រឡប់ `true`។
- Stack Trace បង្ហាញ `PersonService.create(...)` ជាកន្លែងដែល Exception កើតឡើង។

> ✅ ក្នុង Console នឹងឃើញ `select ... from person where first_name=?` (ការពិនិត្យ `existsByFirstName`) ប៉ុន្តែ **មិនមាន** `insert into person` ឬ `insert into pass_port` ក្រោយវាទេ ព្រោះ Exception ត្រូវបានបោះមុន `personRepo.save(...)`។

#### ជំហានទី៥ *(ជម្រើស)*: ឱ្យ Response បង្ហាញសារ Error ផ្ទាល់
ជាមួយ `server.error.include-message=always` ក្នុង `application.properties` (ដូច 8.2 ជំហានទី៥)៖
````json
{
  "timestamp": "2026-12-01T08:51:30.120+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "message": "First Name is already exists with Sok in database",
  "path": "/api/person/create"
}
````

#### ជំហានទី៦: បញ្ជាក់ថា Database មិនមានទិន្នន័យថ្មី
````sql
SELECT COUNT(*) FROM person;     -- នៅតែ 1 (មិនមែន 2)
SELECT COUNT(*) FROM pass_port;  -- នៅតែ 1 (មិនមែន 2)
SELECT id, first_name, last_name FROM person;
````
| id | first_name | last_name |
| :--- | :--- | :--- |
| 1 | Sok | Dara |

> `last_name` នៅតែជា `Dara` (តម្លៃពីលើកទី១) មិនមែន `Chea` ពីលើកទី២ ទេ ដែលបញ្ជាក់ថា Request ទី២ មិនបានប៉ះពាល់ Database ឡើយ។

#### 🔬 ចំណាំអំពីការស្ទួន
- Service ពិនិត្យតែ `firstName` ដូច្នេះ `Sok Dara` និង `Sok Chea` ត្រូវបានចាត់ទុកជាស្ទួន។ ឈ្មោះ `sok` (អក្សរតូច) អាចមិនត្រូវបានចាត់ទុកជាស្ទួនទេ ព្រោះ `existsByFirstName` ប្រៀបធៀបតាមការកំណត់ Collation របស់ Database (MySQL ជាទូទៅមិនប្រកាន់អក្សរតូច/ធំ ប៉ុន្តែ PostgreSQL ប្រកាន់)។
- ការពិនិត្យនេះមិនការពារទាំងស្រុងពី Request ពីរដែលមកព្រមគ្នា (Race Condition)។ បើត្រូវការការធានាពិតប្រាកដ ត្រូវបន្ថែម `unique = true` លើ Column `first_name`។

### 🗃️ 8.4. ពិនិត្យទិន្នន័យក្នុង Database
````sql
SELECT * FROM person; -- មើល​table របស់​​ person
SELECT * FROM pass_port; -- មើល​table របស់​​ passPort
````
| person.id | first_name | last_name |
| :--- | :--- | :--- |
| 1 | Sok | Dara |

| pass_port.id | pass_port_no | create_at | person_id |
| :--- | :--- | :--- | :--- |
| 1 | P1234567 | 2026-11-29 10:00:00 | 1 |

> `pass_port.id` និង `person_id` មានតម្លៃដូចគ្នា ព្រោះប្រើ `@MapsId` (Shared Primary Key)។
