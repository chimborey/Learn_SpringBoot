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


@AllArgsConstructor // បង្កើត Constructor ដែលមាន Parameter គ្រប់ Field
@NoArgsConstructor  // បង្កើត Constructor ទទេ (JPA តម្រូវឱ្យមាន)
@Builder            // អនុញ្ញាតឱ្យបង្កើត Object ដោយប្រើ Builder Pattern
@Data               // បង្កើត Getter, Setter, toString, equals, hashCode ដោយស្វ័យប្រវត្តិ
@Entity             // ប្រាប់ JPA ថា Class នេះជា Entity ភ្ជាប់ទៅ Table មួយក្នុង Database
@Table(name = "person") // កំណត់ឈ្មោះ Table ក្នុង Database ថា "person"
public class PersonEntity {

    @Id // កំណត់ Field នេះជា Primary Key
    @GeneratedValue(strategy = GenerationType.IDENTITY) // ឱ្យ Database បង្កើតតម្លៃ ID ដោយស្វ័យប្រវត្តិ (Auto Increment)
    @Column(nullable = false) // Column នេះមិនអាចទទេ (NOT NULL)
    private Long id;

    @Column(name = "first_name", nullable = false) // ឈ្មោះ Column "first_name" ហើយតម្រូវឱ្យមានតម្លៃ
    private String firstName;

    @Column(name = "last_name") // ឈ្មោះ Column "last_name" (អាចទទេបាន)
    private String lastName;

    // ទំនាក់ទំនង One-to-One ទៅ PassPortEntity (ជា Inverse Side / ផ្នែកមិនមាន Foreign Key)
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

@AllArgsConstructor // បង្កើត Constructor ដែលមាន Parameter គ្រប់ Field
@NoArgsConstructor  // បង្កើត Constructor ទទេ
@Builder            // អនុញ្ញាតឱ្យប្រើ Builder Pattern
@Data               // បង្កើត Getter, Setter, toString, equals, hashCode
@Entity             // កំណត់ជា Entity របស់ JPA
@Table(name = "pass_port") // ភ្ជាប់ទៅ Table "pass_port" ក្នុង Database
public class PassPortEntity {

    @Id // Primary Key របស់ Table pass_port
    @GeneratedValue(strategy = GenerationType.IDENTITY) // Auto Increment ដោយ Database
    @Column(nullable = false)
    private Long id;

    @Column(name = "pass_port_no", nullable = false) // លេខលិខិតឆ្លងដែន (តម្រូវឱ្យមាន)
    private String passPortNo;

    @Column(name = "create_at", nullable = false) // កាលបរិច្ឆេទបង្កើត (តម្រូវឱ្យមាន)
    private LocalDateTime createAt;

    // ទំនាក់ទំនង One-to-One ត្រឡប់ទៅ Person (ជា Owning Side / ផ្នែកមាន Foreign Key)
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

    private Long id;                  // ID របស់ Person
    private String firstName;         // នាមខ្លួន
    private String lastName;          // នាមត្រកូល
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
    private String passPortNo;      // លេខលិខិតឆ្លងដែន
    private LocalDateTime createAt; // កាលបរិច្ឆេទបង្កើត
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
            passPort.setPerson(person); // ភ្ជាប់ PassPort ទៅ Person (កំណត់ Owning Side)
        }
        person.setPassPort(passPort); // ភ្ជាប់ Person ទៅ PassPort (កំណត់ Inverse Side)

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
**Request Body**
````json
{
  "firstName": "Sok",
  "lastName": "Dara"
}
````
**លទ្ធផល:** `400 Bad Request` ដោយសារ `@NotNull(message = "PassPort is required.")`

### 🔁 8.3. First Name ស្ទួន (Duplicate)
ផ្ញើ Request ដូចក្នុង 8.1 ម្តងទៀតជាមួយ `firstName` ដដែល។

**លទ្ធផល:** Exception `First Name is already exists with Sok in database`

### 🗃️ 8.4. ពិនិត្យទិន្នន័យក្នុង Database
````sql
SELECT * FROM person;
SELECT * FROM pass_port;
````
| person.id | first_name | last_name |
| :--- | :--- | :--- |
| 1 | Sok | Dara |

| pass_port.id | pass_port_no | create_at | person_id |
| :--- | :--- | :--- | :--- |
| 1 | P1234567 | 2026-11-29 10:00:00 | 1 |

> `pass_port.id` និង `person_id` មានតម្លៃដូចគ្នា ព្រោះប្រើ `@MapsId` (Shared Primary Key)។
