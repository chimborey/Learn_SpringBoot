# 🔗 @OneToMany

---

@OneToMany គឺជា Annotation របស់ JPA (Jakarta Persistence) ដែលប្រើសម្រាប់កំណត់ ទំនាក់ទំនងមួយទល់នឹងច្រើន (One-to-Many Relationship) រវាង Entity ពីរ មានន័យថា ទិន្នន័យ ១ ជួរ (Row) នៅក្នុង Table ទីមួយ អាចភ្ជាប់ទៅកាន់ទិន្នន័យច្រើនជួរនៅក្នុង Table ទីពីរ ប៉ុន្តែទិន្នន័យ ១ ជួរក្នុង Table ទីពីរ ភ្ជាប់ទៅកាន់ទិន្នន័យតែ ១ ជួរប៉ុណ្ណោះនៅក្នុង Table ទីមួយ។ ទំនាក់ទំនងនេះត្រូវបានតភ្ជាប់តាមរយៈ **Foreign Key Primary Key** នៅផ្នែក "ច្រើន" ។

**ឧទាហរណ៍៖** Person ១ នាក់ អាចមាន Address ច្រើន ប៉ុន្តែ Address ១ ជាកម្មសិទ្ធិរបស់ Person តែ ១ នាក់។


````
Person (1) : (N) ──< Address
        @OneToMany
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
| `GET` | `/api/persons` | ទាញយកបញ្ជីឈ្មោះបុគ្គលទាំងអស់ (រួមទាំង Address) |
| `GET` | `/api/persons/{id}` | ទាញយកព័ត៌មានបុគ្គលតាមរយៈ ID |
| `POST` | `/api/persons` | បង្កើតព័ត៌មានបុគ្គលថ្មី (រួមទាំង Address ច្រើន) |
| `PUT` | `/api/persons/{id}` | កែប្រែព័ត៌មានបុគ្គល |
| `DELETE` | `/api/persons/{id}` | លុបព័ត៌មានបុគ្គល (Address ក៏ត្រូវលុបតាម) |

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

    // ទំនាក់ទំនង One-to-Many ទៅ AddressEntity ដោយ​ PersonEntity ជាអ្នកកាន់ primary key ចំណែក AddressEntity ជាអ្នកទទួល foriegn key
    // mappedBy = "person"      : ប្រាប់ថា Field "person" នៅក្នុង AddressEntity ជាអ្នកគ្រប់គ្រងទំនាក់ទំនង
    // cascade = CascadeType.ALL: ប្រតិបត្តិការលើ Person (save, update, delete) នឹងដំណើរការលើ Address ផងដែរ
    // orphanRemoval = true     : ប្រសិនបើ Address ត្រូវបានដកចេញពី List វានឹងត្រូវលុបចេញពី Database
    // fetch = FetchType.LAZY   : ទាញទិន្នន័យ Address តែនៅពេលដែលហៅប្រើប៉ុណ្ណោះ (ជាតម្លៃ Default របស់ @OneToMany)
    @OneToMany(mappedBy = "person", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    @Builder.Default // ធានាថា List មិនជា null ពេលប្រើ Builder
    private List<AddressEntity> addresses = new ArrayList<>();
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
@Builde
@Getter
@Setter
@Entity
@Table(name = "address")
public class AddressEntity {

    @Id // Primary Key របស់ Table address
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false)
    private Long id;
    @Column(name = "street", nullable = false)
    private String street;
    @Column(name = "city", nullable = false)
    private String city;

    // ទំនាក់ទំនង Many-to-One ត្រឡប់ទៅ Person
    // Address ច្រើន អាចជាកម្មសិទ្ធិរបស់ Person តែ ១ នាក់
    // fetch = FetchType.LAZY : ទាញ Person តែពេលហៅប្រើ (តម្លៃ Default របស់ @ManyToOne គឺ EAGER ដូច្នេះគួរកំណត់ LAZY)
    @ManyToOne(fetch = FetchType.LAZY)
    // @JoinColumn : កំណត់ Column "person_id" ជា Foreign Key ដែលភ្ជាប់ទៅ Table person
    @JoinColumn(name = "person_id", nullable = false)
    private PersonEntity person;
}
````
## 📨 4.DTO (Request / Response)
### 📥 4.1. PersonRequest
````java
package com.example.person_demo.dto.request;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.util.List;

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

    // @Valid    : ឱ្យ Validate Field ខាងក្នុងគ្រប់ Object AddressRequest ក្នុង List
    // @NotEmpty : List មិនអាច null ឬទទេ (ត្រូវមាន Address យ៉ាងតិច ១)
    @Valid
    @NotEmpty(message = "Addresses are required.")
    private List<AddressRequest> addresses;
}
````
### 📥 4.2. AddressRequest
````java
package com.example.person_demo.dto.request;

import jakarta.validation.constraints.NotBlank;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Data
public class AddressRequest implements Serializable { // DTO សម្រាប់ទទួលទិន្នន័យ Address ពី Client

    @NotBlank(message = "Street is required.")
    private String street;

    @NotBlank(message = "City is required.")
    private String city;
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
import java.util.List;

@AllArgsConstructor
@NoArgsConstructor
@Getter   // ប្រើតែ Getter ព្រោះ Response មិនត្រូវការកែប្រែតម្លៃ
@Builder
public class PersonResponse implements Serializable { // DTO សម្រាប់ផ្ញើទិន្នន័យ Person ត្រឡប់ទៅ Client

    private Long id;                       // ID របស់ Person
    private String firstName;  
    private String lastName;
    private List<AddressResponse> addresses; // បញ្ជី Address ទាំងអស់របស់ Person
}
````
### 📤 4.4. AddressResponse
````java
package com.example.person_demo.dto.response;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import java.io.Serializable;

@AllArgsConstructor
@NoArgsConstructor
@Getter
@Builder
public class AddressResponse implements Serializable { // DTO សម្រាប់ផ្ញើទិន្នន័យ Address ត្រឡប់ទៅ Client

    private Long id;        // ID របស់ Address
    private Long personId;  // ID របស់ Person ដែលជាម្ចាស់ Address
    private String street; 
    private String city;
}
````
## 🗄️ 5. Repository
````java
package com.example.person_demo.repository;

import com.example.person_demo.model.PersonEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository // ប្រាប់ Spring ថា Interface នេះជា Repository (Data Access Layer)
public interface PersonRepo extends JpaRepository<PersonEntity, Long> { // JpaRepository<Entity, ប្រភេទ ID>

    // ពិនិត្យថាមាន firstName នេះក្នុង Database ហើយឬនៅ (Spring Data JPA បង្កើត Query ដោយស្វ័យប្រវត្តិពីឈ្មោះ Method)
    boolean existsByFirstName(String firstName);
}
````
## ⚙️ 6. PersonService
````java
package com.example.person_demo.service;

import com.example.person_demo.dto.request.AddressRequest;
import com.example.person_demo.dto.request.PersonRequest;
import com.example.person_demo.dto.response.AddressResponse;
import com.example.person_demo.dto.response.PersonResponse;
import com.example.person_demo.model.AddressEntity;
import com.example.person_demo.model.PersonEntity;
import com.example.person_demo.repository.PersonRepo;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
@Transactional
@RequiredArgsConstructor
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
                .lastName(request.getLastName())
                .build();

        // ៣. បង្កើត AddressEntity ម្តងមួយៗ ហើយភ្ជាប់ទៅ Person
        List<AddressEntity>addressEntityList = new ArrayList();
        AddressEntity address = null;
        if(request.getAddresses != nulll){
          for (AddressRequest addressRequest : request.getAddresses()) {
            address = AddressEntity.builder()
                    .street(addressRequest.getStreet())
                    .city(addressRequest.getCity())
                    .build();
             address.setPerson(person);
             addressEntityList.add(address)
          }
        person.setAddresses(addressEntityList);
        }

        // ៤. រក្សាទុក Person ចូល Database (Address ក៏ត្រូវរក្សាទុកដែរ ដោយសារ CascadeType.ALL)
        PersonEntity savePerson = personRepo.save(person);

        // ៥. បម្លែង List<AddressEntity> ទៅជា List<AddressResponse>
        List<AddressResponse> addressResponsesList = new ArrayList();
        AddressResponse addressResponse = null;
        if(savePerson.getAddresses != null){
          for(AddressEntity addressEntity : savePerson.getAddresse){
            addressResponse = AddressResponse.builder
                              .street(addressEntity.getStreet())
                              .city(addressEntity.getCity())
                              .build;
           addressResponsesList.add(addressResponse);
          }
        }

        // ៦. បម្លែង PersonEntity ទៅជា PersonResponse ហើយបញ្ជូនត្រឡប់
        return PersonResponse.builder()
                .id(savePerson.getId())
                .firstName(savePerson.getFirstName())
                .lastName(savePerson.getLastName())
                .addresses(addressResponsesList)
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

@RestController
@RequestMapping(value = "/api/persons")
@RequiredArgsConstructor
public class PersonController {

    private final PersonService personService;

    // POST /api/persons : បង្កើត Person ថ្មីជាមួយ Address ច្រើន
    // @Valid       : Validate ទិន្នន័យ Request តាម Annotation (@NotBlank, @NotEmpty ...)
    // @RequestBody : បម្លែង JSON ពី Request Body ទៅជា Object PersonRequest
    @PostMapping
    public ResponseEntity<PersonResponse> post(@Valid @RequestBody PersonRequest request){
        PersonResponse response = personService.create(request); // ហៅ Service ដើម្បីដំណើរការ
        return ResponseEntity.ok(response);                      // ត្រឡប់ HTTP 200 OK ជាមួយទិន្នន័យ
    }
}
````
## 🧪 8. Test
សាកល្បង API ដោយប្រើ Postman ឬ curl។

### ✅ 8.1. បង្កើត Person ថ្មីជាមួយ Address ច្រើន (Success)
**Request**
````
POST http://localhost:8080/api/persons
Content-Type: application/json
````
````json
{
  "firstName": "Sok",
  "lastName": "Dara",
  "addresses": [
    { "street": "St. 271", "city": "Phnom Penh" },
    { "street": "National Road 6", "city": "Siem Reap" }
  ]
}
````
**curl**
````bash
curl -X POST http://localhost:8080/api/persons \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Dara","addresses":[{"street":"St. 271","city":"Phnom Penh"},{"street":"National Road 6","city":"Siem Reap"}]}'
````
**Response (200 OK)**
````json
{
  "id": 1,
  "firstName": "Sok",
  "lastName": "Dara",
  "addresses": [
    { "id": 1, "personId": 1, "street": "St. 271", "city": "Phnom Penh" },
    { "id": 2, "personId": 1, "street": "National Road 6", "city": "Siem Reap" }
  ]
}
````

### ⚠️ 8.2. Validation Error (ខ្វះ Address)
**Request Body**
````json
{
  "firstName": "Sok",
  "lastName": "Dara",
  "addresses": []
}
````
**លទ្ធផល:** `400 Bad Request` ដោយសារ `@NotEmpty(message = "Addresses are required.")`

### 🔁 8.3. First Name ស្ទួន (Duplicate)
ផ្ញើ Request ដូចក្នុង 8.1 ម្តងទៀតជាមួយ `firstName` ដដែល។

**លទ្ធផល:** Exception `First Name is already exists with Sok in database`

### 🗃️ 8.4. ពិនិត្យទិន្នន័យក្នុង Database
````sql
SELECT * FROM person;
SELECT * FROM address;
````
| person.id | first_name | last_name |
| :--- | :--- | :--- |
| 1 | Sok | Dara |

| address.id | street | city | person_id |
| :--- | :--- | :--- | :--- |
| 1 | St. 271 | Phnom Penh | 1 |
| 2 | National Road 6 | Siem Reap | 1 |

> Address ទាំងពីរមាន `person_id` ដូចគ្នា (Foreign Key ទៅ Person តែមួយ) ដែលបង្ហាញពីទំនាក់ទំនង One-to-Many។

## ⚖️ 9. ភាពខុសគ្នារវាង @OneToOne និង @OneToMany
| ចំណុច | @OneToOne | @OneToMany |
| :--- | :--- | :--- |
| ទំនាក់ទំនង | ១ ទល់ ១ | ១ ទល់ ច្រើន |
| Field ក្នុង Inverse Side | `PassPortEntity passPort` | `List<AddressEntity> addresses` |
| Owning Side | `@OneToOne` + `@JoinColumn` | `@ManyToOne` + `@JoinColumn` |
| Primary Key របស់ផ្នែកទីពីរ | អាចចែករំលែកជាមួយ Person (`@MapsId`) | មាន ID ផ្ទាល់ខ្លួន |
| Default Fetch | EAGER | LAZY |
