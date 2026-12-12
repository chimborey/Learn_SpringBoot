# 🔀 Many-to-Many (ប្រើ @OneToMany + @ManyToOne)

---

ទំនាក់ទំនង **ច្រើនទល់នឹងច្រើន (Many-to-Many)** មានន័យថា ទិន្នន័យ ១ ជួរក្នុង Table ទីមួយ អាចភ្ជាប់ទៅកាន់ទិន្នន័យច្រើនជួរក្នុង Table ទីពីរ ហើយផ្ទុយមកវិញក៏ដូចគ្នា។

ជំនួសឱ្យការប្រើ `@ManyToMany` ដោយផ្ទាល់ យើងបំបែកវាជា **ទំនាក់ទំនង One-to-Many ពីរ** តាមរយៈ **Entity កណ្តាល (Join Entity)**៖

````
Student (1) : (N) ──< Enrollment >── (N) : (1) Course
        @OneToMany                     @ManyToOne
```` 

- `StudentEntity` **@OneToMany** → `EnrollmentEntity`
- `CourseEntity` **@OneToMany** → `EnrollmentEntity`
- `EnrollmentEntity` **@ManyToOne** → `StudentEntity` និង `CourseEntity` (ជា Owning Side ដែលមាន Foreign Key ទាំងពីរ)

**ឧទាហរណ៍៖** Student ១ នាក់ អាចចុះឈ្មោះរៀន Course ច្រើន ហើយ Course ១ អាចមាន Student ច្រើននាក់។ Table កណ្តាល `enrollment` អាចផ្ទុកទិន្នន័យបន្ថែមបាន ដូចជា `enrolled_at`។

> 💡 **ហេតុអ្វីប្រើវិធីនេះ?** `@ManyToMany` ធម្មតាមិនអាចដាក់ Column បន្ថែម (ដូចជា កាលបរិច្ឆេទ, ស្ថានភាព) ក្នុង Table កណ្តាលបានទេ។ ការប្រើ Join Entity ផ្តល់ការគ្រប់គ្រងពេញលេញ។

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
| `GET` | `/api/students` | ទាញយកបញ្ជីសិស្សទាំងអស់ (រួមទាំង Course) |
| `GET` | `/api/students/{id}` | ទាញយកព័ត៌មានសិស្សតាមរយៈ ID |
| `POST` | `/api/students` | បង្កើតសិស្សថ្មី ហើយចុះឈ្មោះ Course ច្រើន |
| `PUT` | `/api/students/{id}` | កែប្រែព័ត៌មានសិស្ស ឬ Course ដែលបានចុះឈ្មោះ |
| `DELETE` | `/api/students/{id}` | លុបសិស្ស (Enrollment ក៏ត្រូវលុបតាម) |

## 🗂️ 3. Entity
### 🎓 3.1  StudentEntity
````java
package com.example.student_demo.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@AllArgsConstructor // បង្កើត Constructor ដែលមាន Parameter គ្រប់ Field
@NoArgsConstructor  // បង្កើត Constructor ទទេ (JPA តម្រូវឱ្យមាន)
@Builder            // អនុញ្ញាតឱ្យបង្កើត Object ដោយប្រើ Builder Pattern
@Getter
@Setter
// ចំណាំ: មិនប្រើ @Data ទេ ព្រោះ Entity ភ្ជាប់គ្នាពីរទិស (Bidirectional)
// toString/hashCode របស់ @Data អាចហៅគ្នាមិនចេះចប់ (StackOverflowError)
@Entity
@Table(name = "student") // ភ្ជាប់ទៅ Table "student"
public class StudentEntity {

    @Id // Primary Key
    @GeneratedValue(strategy = GenerationType.IDENTITY) // Auto Increment ដោយ Database
    @Column(nullable = false)
    private Long id;

    @Column(name = "name", nullable = false) // ឈ្មោះសិស្ស (តម្រូវឱ្យមាន)
    private String name;

    // ទំនាក់ទំនង One-to-Many ទៅ EnrollmentEntity (ជា Inverse Side / មិនមាន Foreign Key)
    // mappedBy = "student"      : Field "student" ក្នុង EnrollmentEntity ជាអ្នកគ្រប់គ្រងទំនាក់ទំនង
    // cascade = CascadeType.ALL : save/update/delete Student នឹងដំណើរការលើ Enrollment ផងដែរ
    // orphanRemoval = true      : Enrollment ដែលត្រូវដកចេញពី List នឹងត្រូវលុបពី Database
    @OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    @Builder.Default // ធានាថា List មិនជា null ពេលប្រើ Builder
    private List<EnrollmentEntity> enrollments = new ArrayList<>();

    // Helper Method: ចុះឈ្មោះសិស្សនេះចូល Course មួយ
    // បង្កើត Enrollment ហើយភ្ជាប់ទៅ Student (ចំណាំ: មិនបន្ថែមទៅ List របស់ Course ទេ
    // ដើម្បីជៀសវាងការទាញ Enrollment ទាំងអស់របស់ Course ពី Database)
    public void addCourse(CourseEntity course, LocalDateTime enrolledAt) {
        EnrollmentEntity enrollment = EnrollmentEntity.builder()
                .student(this)            // កំណត់ Student (Foreign Key student_id)
                .course(course)           // កំណត់ Course  (Foreign Key course_id)
                .enrolledAt(enrolledAt)   // កាលបរិច្ឆេទចុះឈ្មោះ
                .build();
        this.enrollments.add(enrollment); // ដាក់ចូល List របស់ Student
    }
}
````
### 📚 3.2  CourseEntity
````java
package com.example.student_demo.model;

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
@Table(name = "course") // ភ្ជាប់ទៅ Table "course"
public class CourseEntity {

    @Id // Primary Key
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(nullable = false)
    private Long id;

    @Column(name = "title", nullable = false) // ឈ្មោះមុខវិជ្ជា (តម្រូវឱ្យមាន)
    private String title;

    // ទំនាក់ទំនង One-to-Many ទៅ EnrollmentEntity (Inverse Side)
    // មិនប្រើ cascade ទេ ព្រោះ Course មានរួចស្រាប់ មិនគួរលុប Course ពេលលុប Enrollment
    @OneToMany(mappedBy = "course", fetch = FetchType.LAZY)
    @Builder.Default
    private List<EnrollmentEntity> enrollments = new ArrayList<>();
}
````
### 🔑 3.3  EnrollmentId (Composite Primary Key)
````java
package com.example.student_demo.model;

import jakarta.persistence.Column;
import jakarta.persistence.Embeddable;
import lombok.AllArgsConstructor;
import lombok.EqualsAndHashCode;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.io.Serializable;

@Embeddable // Class នេះអាចបង្កប់ជា Primary Key នៅក្នុង Entity ផ្សេង
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode // ចាំបាច់ត្រូវមាន equals/hashCode សម្រាប់ Composite Key
public class EnrollmentId implements Serializable { // ត្រូវ implements Serializable

    @Column(name = "student_id")
    private Long studentId; // ផ្នែកទី១ នៃ Primary Key

    @Column(name = "course_id")
    private Long courseId;  // ផ្នែកទី២ នៃ Primary Key
}
````
### 🔗 3.4  EnrollmentEntity (Join Entity)
````java
package com.example.student_demo.model;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.time.LocalDateTime;

@AllArgsConstructor
@NoArgsConstructor
@Builder
@Getter
@Setter
@Entity
@Table(name = "enrollment") // Table កណ្តាលរវាង student និង course
public class EnrollmentEntity {

    // @EmbeddedId : ប្រើ EnrollmentId ជា Composite Primary Key (student_id + course_id)
    @EmbeddedId
    @Builder.Default
    private EnrollmentId id = new EnrollmentId();

    // ទំនាក់ទំនង Many-to-One ទៅ Student (Owning Side / មាន Foreign Key student_id)
    // @MapsId("studentId") : យកតម្លៃ ID របស់ Student ទៅដាក់ក្នុង Field studentId នៃ EnrollmentId
    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("studentId")
    @JoinColumn(name = "student_id", nullable = false)
    private StudentEntity student;

    // ទំនាក់ទំនង Many-to-One ទៅ Course (Owning Side / មាន Foreign Key course_id)
    // @MapsId("courseId") : យកតម្លៃ ID របស់ Course ទៅដាក់ក្នុង Field courseId នៃ EnrollmentId
    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("courseId")
    @JoinColumn(name = "course_id", nullable = false)
    private CourseEntity course;

    // Column បន្ថែម ដែល @ManyToMany ធម្មតាមិនអាចមាន
    @Column(name = "enrolled_at", nullable = false) // កាលបរិច្ឆេទចុះឈ្មោះ
    private LocalDateTime enrolledAt;
}
````
## 📨 4.DTO (Request / Response)
### 📥 4.1. StudentRequest
````java
package com.example.student_demo.dto.request;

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
public class StudentRequest implements Serializable { // DTO សម្រាប់ទទួលទិន្នន័យ Student ពី Client

    // @NotBlank : មិនអនុញ្ញាតឱ្យទទេ, null ឬមានតែចន្លោះ (Space)
    @NotBlank(message = "Name is required.")
    private String name;

    // @NotEmpty : List មិនអាច null ឬទទេ (ត្រូវចុះឈ្មោះយ៉ាងតិច ១ Course)
    // ទទួលតែ ID របស់ Course ដែលមានរួចស្រាប់ក្នុង Database
    @NotEmpty(message = "Course IDs are required.")
    private List<Long> courseIds;
}
````
### 📤 4.2. StudentResponse
````java
package com.example.student_demo.dto.response;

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
public class StudentResponse implements Serializable { // DTO សម្រាប់ផ្ញើទិន្នន័យ Student ត្រឡប់ទៅ Client

    private Long id;                          // ID របស់ Student
    private String name;                      // ឈ្មោះសិស្ស
    private List<EnrollmentResponse> courses; // បញ្ជី Course ដែលបានចុះឈ្មោះ
}
````
### 📤 4.3. EnrollmentResponse
````java
package com.example.student_demo.dto.response;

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
public class EnrollmentResponse implements Serializable { // DTO សម្រាប់ផ្ញើទិន្នន័យ Enrollment

    private Long courseId;           // ID របស់ Course
    private String title;            // ឈ្មោះមុខវិជ្ជា
    private LocalDateTime enrolledAt; // កាលបរិច្ឆេទចុះឈ្មោះ
}
````
## 🗄️ 5. Repository
### 🎓 5.1. StudentRepo
````java
package com.example.student_demo.repository;

import com.example.student_demo.model.StudentEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository // ប្រាប់ Spring ថា Interface នេះជា Repository (Data Access Layer)
public interface StudentRepo extends JpaRepository<StudentEntity, Long> {

    // ពិនិត្យថាមានឈ្មោះសិស្សនេះក្នុង Database ហើយឬនៅ (Spring Data JPA បង្កើត Query ដោយស្វ័យប្រវត្តិ)
    boolean existsByName(String name);
}
````
### 📚 5.2. CourseRepo
````java
package com.example.student_demo.repository;

import com.example.student_demo.model.CourseEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CourseRepo extends JpaRepository<CourseEntity, Long> {
    // ប្រើ findAllById(Iterable<Long>) ដែលមានស្រាប់ក្នុង JpaRepository ដើម្បីទាញ Course ច្រើនតាម ID
}
````
## ⚙️ 6. StudentService
````java
package com.example.student_demo.service;

import com.example.student_demo.dto.request.StudentRequest;
import com.example.student_demo.dto.response.EnrollmentResponse;
import com.example.student_demo.dto.response.StudentResponse;
import com.example.student_demo.model.CourseEntity;
import com.example.student_demo.model.StudentEntity;
import com.example.student_demo.repository.CourseRepo;
import com.example.student_demo.repository.StudentRepo;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

@Service              // ប្រាប់ Spring ថា Class នេះជា Service (Business Logic Layer)
@Transactional        // រាល់ Method ដំណើរការក្នុង Transaction (បរាជ័យ = Rollback ទាំងអស់)
@RequiredArgsConstructor // បង្កើត Constructor សម្រាប់ Field ដែលជា final (Dependency Injection)
public class StudentService {

    private final StudentRepo studentRepo; // Inject StudentRepo
    private final CourseRepo courseRepo;   // Inject CourseRepo

    public StudentResponse create(StudentRequest request){

        // ១. ពិនិត្យថាឈ្មោះសិស្សមានក្នុង Database ហើយឬនៅ
        if (studentRepo.existsByName(request.getName())){
            throw new RuntimeException("Name is already exists with " + request.getName() + " in database");
        }

        // ២. ទាញ Course ទាំងអស់តាម ID (លុប ID ស្ទួនចេញដោយប្រើ Set)
        Set<Long> courseIds = new HashSet<>(request.getCourseIds());
        List<CourseEntity> courses = courseRepo.findAllById(courseIds);

        // ៣. ប្រសិនបើរកមិនឃើញ Course ណាមួយ ឱ្យបោះ Exception
        if (courses.size() != courseIds.size()){
            throw new RuntimeException("Some courses were not found in database");
        }

        // ៤. បង្កើត StudentEntity ពីទិន្នន័យ Request
        StudentEntity student = StudentEntity.builder()
                .name(request.getName())
                .build();

        // ៥. ចុះឈ្មោះសិស្សចូលគ្រប់ Course (បង្កើត Enrollment ម្តងមួយៗ)
        LocalDateTime now = LocalDateTime.now();
        for (CourseEntity course : courses) {
            student.addCourse(course, now); // Helper Method
        }

        // ៦. រក្សាទុក Student ចូល Database (Enrollment ក៏ត្រូវរក្សាទុកដែរ ដោយសារ CascadeType.ALL)
        StudentEntity saveStudent = studentRepo.save(student);

        // ៧. បម្លែង List<EnrollmentEntity> ទៅជា List<EnrollmentResponse>
        List<EnrollmentResponse> courseResponses = saveStudent.getEnrollments().stream()
                .map(enrollment -> EnrollmentResponse.builder()
                        .courseId(enrollment.getCourse().getId())
                        .title(enrollment.getCourse().getTitle())
                        .enrolledAt(enrollment.getEnrolledAt())
                        .build())
                .toList();

        // ៨. បម្លែង StudentEntity ទៅជា StudentResponse ហើយបញ្ជូនត្រឡប់
        return StudentResponse.builder()
                .id(saveStudent.getId())
                .name(saveStudent.getName())
                .courses(courseResponses)
                .build();
    }
}
````
## 🎮 7. StudentController
````java
package com.example.student_demo.controller;

import com.example.student_demo.dto.request.StudentRequest;
import com.example.student_demo.dto.response.StudentResponse;
import com.example.student_demo.service.StudentService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController                          // Controller សម្រាប់ REST API (ត្រឡប់ទិន្នន័យជា JSON)
@RequestMapping(value = "/api/students") // Path មូលដ្ឋានរបស់ API ទាំងអស់ក្នុង Controller នេះ
@RequiredArgsConstructor                 // Inject StudentService តាម Constructor
public class StudentController {

    private final StudentService studentService;

    // POST /api/students : បង្កើត Student ថ្មី ហើយចុះឈ្មោះ Course ច្រើន
    // @Valid       : Validate ទិន្នន័យ Request តាម Annotation (@NotBlank, @NotEmpty ...)
    // @RequestBody : បម្លែង JSON ពី Request Body ទៅជា Object StudentRequest
    @PostMapping
    public ResponseEntity<StudentResponse> post(@Valid @RequestBody StudentRequest request){
        StudentResponse response = studentService.create(request); // ហៅ Service ដើម្បីដំណើរការ
        return ResponseEntity.ok(response);                        // ត្រឡប់ HTTP 200 OK ជាមួយទិន្នន័យ
    }
}
````
## 🧪 8. Test
សាកល្បង API ដោយប្រើ Postman ឬ curl។

### 🛠️ 8.1. រៀបចំទិន្នន័យ Course ជាមុន
ដោយសារ API នេះទទួលតែ `courseIds` យើងត្រូវមាន Course ក្នុង Database ជាមុនសិន៖
````sql
INSERT INTO course (title) VALUES ('Java Spring Boot');
INSERT INTO course (title) VALUES ('Database Design');
INSERT INTO course (title) VALUES ('Web Development');
````

### ✅ 8.2. បង្កើត Student ហើយចុះឈ្មោះ Course ច្រើន (Success)
**Request**
````
POST http://localhost:8080/api/students
Content-Type: application/json
````
````json
{
  "name": "Sok Dara",
  "courseIds": [1, 2]
}
````
**curl**
````bash
curl -X POST http://localhost:8080/api/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Sok Dara","courseIds":[1,2]}'
````
**Response (200 OK)**
````json
{
  "id": 1,
  "name": "Sok Dara",
  "courses": [
    { "courseId": 1, "title": "Java Spring Boot", "enrolledAt": "2026-11-29T20:10:00" },
    { "courseId": 2, "title": "Database Design", "enrolledAt": "2026-11-29T20:10:00" }
  ]
}
````

### ⚠️ 8.3. Validation Error (ខ្វះ courseIds)
**Request Body**
````json
{
  "name": "Sok Dara",
  "courseIds": []
}
````
**លទ្ធផល:** `400 Bad Request` ដោយសារ `@NotEmpty(message = "Course IDs are required.")`

### 🔍 8.4. Course រកមិនឃើញ
**Request Body**
````json
{
  "name": "Chan Vuthy",
  "courseIds": [1, 99]
}
````
**លទ្ធផល:** Exception `Some courses were not found in database`

### 🔁 8.5. ឈ្មោះស្ទួន (Duplicate)
ផ្ញើ Request ដូចក្នុង 8.2 ម្តងទៀតជាមួយ `name` ដដែល។

**លទ្ធផល:** Exception `Name is already exists with Sok Dara in database`

### 🗃️ 8.6. ពិនិត្យទិន្នន័យក្នុង Database
````sql
SELECT * FROM student;
SELECT * FROM course;
SELECT * FROM enrollment;
````
| student.id | name |
| :--- | :--- |
| 1 | Sok Dara |

| course.id | title |
| :--- | :--- |
| 1 | Java Spring Boot |
| 2 | Database Design |
| 3 | Web Development |

| enrollment.student_id | enrollment.course_id | enrolled_at |
| :--- | :--- | :--- |
| 1 | 1 | 2026-11-29 20:10:00 |
| 1 | 2 | 2026-11-29 20:10:00 |

> Table `enrollment` ប្រើ `(student_id, course_id)` ជា Composite Primary Key ដូច្នេះសិស្សម្នាក់មិនអាចចុះឈ្មោះ Course ដដែលពីរដងបានទេ។

## ⚖️ 9. ប្រៀបធៀប @ManyToMany ធម្មតា និង Join Entity
| ចំណុច | @ManyToMany ធម្មតា | @OneToMany + @ManyToOne (Join Entity) |
| :--- | :--- | :--- |
| Table កណ្តាល | បង្កើតដោយស្វ័យប្រវត្តិ | បង្កើតជា Entity ដោយខ្លួនឯង |
| Column បន្ថែម (ឧ. `enrolled_at`) | មិនអាចមាន | អាចមានតាមចិត្ត |
| ការគ្រប់គ្រង | សាមញ្ញ ប៉ុន្តែមានដែនកំណត់ | ច្រើន Code ជាង ប៉ុន្តែបត់បែនជាង |
| Owning Side | ម្ខាងនៃ `@ManyToMany` | `@ManyToOne` ទាំងពីរក្នុង Join Entity |
| ស័ក្តិសមសម្រាប់ | ទំនាក់ទំនងសាមញ្ញ គ្មានទិន្នន័យបន្ថែម | ទំនាក់ទំនងដែលមានទិន្នន័យបន្ថែម (ស្ថានភាព, កាលបរិច្ឆេទ...) |

## Database Schema (ERD)
![Database ERD Diagram]("C:\Users\USER\OneDrive\New folder\Pictures\Screenshots\Screenshot 2026-12-08 180121.png")
