# 🐳 Docker: Dockerfile & Docker Compose

---

**Docker** ជាឧបករណ៍ដែលវេចខ្ចប់ Application ជាមួយអ្វីៗដែលវាត្រូវការ (JDK, Library, Configuration) ក្នុង **Container** មួយ ដើម្បីឱ្យវាដំណើរការដូចគ្នាលើគ្រប់កុំព្យូទ័រ។ **"ដំណើរការលើម៉ាស៊ីនខ្ញុំ" លែងជាបញ្ហាទៀតហើយ។**

ឯកសារនេះបង្ហាញរបៀប Run **Spring Boot + PostgreSQL** (គម្រោង `person_demo` ពីឯកសារមុនៗ) ដោយប្រើ **Dockerfile** និង **Docker Compose**។

````
Source Code ──(Dockerfile)──▶ Image ──(docker run)──▶ Container
                                 │
        Spring Boot + PostgreSQL ─┴─(docker-compose.yml)─▶ Container ច្រើនដំណើរការជាមួយគ្នា
````

## 📚 ពាក្យគន្លឹះ
| Icon | ពាក្យ | ន័យ |
| :---: | :--- | :--- |
| 📄 | **Dockerfile** | ឯកសារសរសេរជំហានសម្រាប់បង្កើត Image |
| 📦 | **Image** | ពុម្ពសម្រាប់ Read-only (ដូច Class) |
| 🏃 | **Container** | Image ដែលកំពុងដំណើរការ (ដូច Object) |
| 🗂️ | **Volume** | កន្លែងរក្សាទុកទិន្នន័យ ដែលមិនបាត់ពេលលុប Container |
| 🌐 | **Network** | បណ្តាញដែល Container ទាក់ទងគ្នា (តាមឈ្មោះ Service) |
| 🧩 | **Docker Compose** | ឧបករណ៍គ្រប់គ្រង Container ច្រើនតាមរយៈឯកសារ YAML តែមួយ |

---

## 📦 1. តម្រូវការ
- ដំឡើង **Docker Desktop** (Windows / Mac) ឬ **Docker Engine** (Linux)
- ពិនិត្យកំណែ៖
````bash
docker --version
docker compose version
````
> 💡 ប្រើ `docker compose` (មានដកឃ្លា ជាកំណែថ្មី)។ `docker-compose` (មានសញ្ញា `-`) ជាកំណែចាស់។

## 🗂️ 2. រចនាសម្ព័ន្ធគម្រោង
````
person_demo/
├── src/
├── pom.xml
├── Dockerfile            ← សរសេរក្នុងចំណុច 3
├── .dockerignore         ← ចំណុច 4
├── docker-compose.yml    ← ចំណុច 5
└── .env                  ← ចំណុច 6 (កុំ Commit ទៅ Git)
````

---

## 📄 3. Dockerfile
**Multi-stage Build** ប្រើពីរដំណាក់កាល៖ Stage ទី១ **Build** ជាមួយ Maven និង JDK, Stage ទី២ **Run** ជាមួយ JRE តូចៗ។ លទ្ធផលគឺ Image តូចជាង ព្រោះមិនមាន Maven និង Source Code។

````dockerfile
# ===== Stage 1: Build =====
# ប្រើ Maven + JDK ដើម្បី Build ជា JAR (JDK ត្រូវតែត្រូវនឹង java.version ក្នុង pom.xml)
FROM maven:3.9-eclipse-temurin-21 AS build

# កំណត់ Folder ធ្វើការក្នុង Container
WORKDIR /app

# ចម្លង pom.xml មុន ហើយ Download Dependency
# (Docker Cache ស្រទាប់នេះ: បើ pom.xml មិនប្តូរ មិនចាំបាច់ Download ម្តងទៀត ធ្វើឱ្យ Build លឿន)
COPY pom.xml .
RUN mvn dependency:go-offline -B

# ចម្លង Source Code ហើយ Build JAR (រំលង Test ដើម្បីលឿន)
COPY src ./src
RUN mvn package -DskipTests -B

# ===== Stage 2: Run =====
# ប្រើតែ JRE (តូចជាង JDK) សម្រាប់ដំណើរការ
FROM eclipse-temurin:21-jre

WORKDIR /app

# បង្កើត User ធម្មតា ដើម្បីកុំឱ្យ Application ដំណើរការជា root (សុវត្ថិភាព)
RUN addgroup --system spring && adduser --system --ingroup spring spring
USER spring

# ចម្លងតែ JAR ពី Stage Build
COPY --from=build /app/target/*.jar app.jar

# ប្រាប់ថា Application ប្រើ Port 8080 (គ្រាន់តែជាឯកសារ មិនបើក Port ទេ)
EXPOSE 8080

# ពាក្យបញ្ជាដែលដំណើរការពេល Container ចាប់ផ្តើម
ENTRYPOINT ["java", "-jar", "app.jar"]
````

### 🔤 ពាក្យបញ្ជាក្នុង Dockerfile
| ពាក្យបញ្ជា | ន័យ |
| :--- | :--- |
| `FROM` | Image មូលដ្ឋាន (`AS build` ដាក់ឈ្មោះ Stage) |
| `WORKDIR` | កំណត់ Folder ធ្វើការ |
| `COPY` | ចម្លងឯកសារពីម៉ាស៊ីនទៅ Image (`--from=` ចម្លងពី Stage ផ្សេង) |
| `RUN` | ដំណើរការពាក្យបញ្ជាពេល **Build** Image |
| `EXPOSE` | កត់ត្រា Port ដែល Application ប្រើ |
| `ENV` | កំណត់ Environment Variable |
| `USER` | ប្តូរ User ដែលដំណើរការ |
| `ENTRYPOINT` | ពាក្យបញ្ជាសំខាន់ពេល **Run** Container |
| `CMD` | Argument លំនាំដើមសម្រាប់ `ENTRYPOINT` (អាចត្រូវបានជំនួសពេល Run) |

### 🔨 Build និង Run ដោយគ្មាន Compose (ជម្រើស)
````bash
# Build Image ឈ្មោះ person-demo
docker build -t person-demo .

# Run Container (Map Port 8080)
docker run -p 8080:8080 person-demo
````
> ⚠️ Application នឹង **បរាជ័យ** ភ្ជាប់ Database ព្រោះគ្មាន PostgreSQL។ នេះជាមូលហេតុដែលយើងត្រូវការ **Docker Compose** (ចំណុច 5)។

---

## 🚫 4. .dockerignore
ការពារមិនឱ្យឯកសារមិនចាំបាច់ត្រូវបានចម្លងចូល Image (ធ្វើឱ្យ Build លឿន និងសុវត្ថិភាព)។
````
target/
.git/
.idea/
*.iml
.vscode/
.env
Dockerfile
docker-compose.yml
````

---

## 🧩 5. docker-compose.yml
ដំណើរការ **PostgreSQL** និង **Spring Boot** ជាមួយគ្នា ដោយពាក្យបញ្ជាតែមួយ។

````yaml
services:

  # ===== Database =====
  db:
    image: postgres:16                 # Image ផ្លូវការរបស់ PostgreSQL
    container_name: person-db
    restart: unless-stopped            # ចាប់ផ្តើមឡើងវិញស្វ័យប្រវត្តិ លើកលែងតែបិទដោយដៃ
    environment:
      POSTGRES_DB: person_db           # ឈ្មោះ Database ដែលត្រូវបង្កើត
      POSTGRES_USER: ${DB_USER}        # យកតម្លៃពីឯកសារ .env
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"                    # Host:Container (ប្តូរ Host Port បើ 5432 ជាប់រវល់ ឧ. "5433:5432")
    volumes:
      - pgdata:/var/lib/postgresql/data   # រក្សាទិន្នន័យ មិនបាត់ពេលលុប Container
    healthcheck:                       # ពិនិត្យថា Database ត្រៀមរួចរាល់
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d person_db"]
      interval: 5s
      timeout: 5s
      retries: 10

  # ===== Spring Boot App =====
  app:
    build: .                           # Build ពី Dockerfile ក្នុង Folder បច្ចុប្បន្ន
    container_name: person-app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy     # រង់ចាំរហូតដល់ Database ត្រៀមរួច (មិនមែនតែចាប់ផ្តើម)
    ports:
      - "8080:8080"                    # Host:Container
    environment:
      # ប្រើឈ្មោះ Service "db" ជំនួស "localhost" (ក្នុង Container "localhost" គឺជាខ្លួនវាផ្ទាល់)
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/person_db
      SPRING_DATASOURCE_USERNAME: ${DB_USER}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      SPRING_JPA_SHOW_SQL: "true"

# Volume ដែលមានឈ្មោះ (Docker គ្រប់គ្រងទីតាំង)
volumes:
  pgdata:
````

### 🔑 Key ដែលប្រើញឹកញាប់ក្នុង Compose
| Key | ន័យ |
| :--- | :--- |
| `services` | បញ្ជី Container (Service) ទាំងអស់ |
| `image` | ប្រើ Image ដែលមានស្រាប់ពី Docker Hub |
| `build` | Build Image ពី Dockerfile |
| `ports` | `"Host:Container"` បើក Port ទៅកាន់ម៉ាស៊ីនរបស់អ្នក |
| `environment` | កំណត់ Environment Variable |
| `volumes` | រក្សាទុកទិន្នន័យ ឬភ្ជាប់ Folder |
| `depends_on` | លំដាប់ចាប់ផ្តើម (`condition: service_healthy` រង់ចាំ Healthcheck) |
| `healthcheck` | ពាក្យបញ្ជាពិនិត្យថា Service ត្រៀមរួចរាល់ |
| `restart` | គោលការណ៍ចាប់ផ្តើមឡើងវិញ |

> 📝 ដោយសារ Container ក្នុង Compose ដូចគ្នា **ចែករំលែក Network តែមួយ** ពួកគេទាក់ទងគ្នាតាម **ឈ្មោះ Service** (`db`) ហើយប្រើ **Container Port** (5432) មិនមែន Host Port ទេ។
>
> 📝 មិនចាំបាច់សរសេរ `version:` នៅខាងលើ `docker-compose.yml` ទេ ព្រោះ Compose កំណែថ្មីមិនប្រើវាហើយ (សរសេរក៏បាន តែនឹងមានការព្រមាន)។

### 🔄 Spring Boot អាន Environment Variable យ៉ាងដូចម្តេច?
Spring Boot ប្តូរ `SPRING_DATASOURCE_URL` ទៅជា `spring.datasource.url` ដោយស្វ័យប្រវត្តិ (Relaxed Binding) ហើយ Environment Variable **ត្រូវបានអាទិភាពលើ** `application.properties`។ ដូច្នេះមិនចាំបាច់កែឯកសារ `application.properties` ទេ។

| Environment Variable | ត្រូវនឹង Property |
| :--- | :--- |
| `SPRING_DATASOURCE_URL` | `spring.datasource.url` |
| `SPRING_DATASOURCE_USERNAME` | `spring.datasource.username` |
| `SPRING_DATASOURCE_PASSWORD` | `spring.datasource.password` |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `spring.jpa.hibernate.ddl-auto` |
| `SPRING_JPA_SHOW_SQL` | `spring.jpa.show-sql` |

> 📦 ត្រូវមាន **PostgreSQL Driver** ក្នុង `pom.xml` (`org.postgresql:postgresql`, scope `runtime`) ដូចក្នុងឯកសារ Spring Data JPA។

---

## 🔐 6. ឯកសារ .env
Compose អានឯកសារ `.env` ក្នុង Folder តែមួយដោយស្វ័យប្រវត្តិ ហើយជំនួស `${DB_USER}` និង `${DB_PASSWORD}`។
````properties
DB_USER=postgres
DB_PASSWORD=change_me_please
````
> 🔒 **កុំ Commit `.env` ទៅ Git!** បន្ថែម `.env` ក្នុង `.gitignore` ហើយផ្តល់ឯកសារគំរូ `.env.example` (គ្មានលេខសម្ងាត់ពិត) ជំនួស។ ប្តូរ `change_me_please` ជាលេខសម្ងាត់ពិតរបស់អ្នក។

---

## ▶️ 7. ពាក្យបញ្ជា Docker Compose
| ពាក្យបញ្ជា | ការងារ |
| :--- | :--- |
| `docker compose up -d --build` | Build Image ហើយចាប់ផ្តើមគ្រប់ Service នៅ Background |
| `docker compose ps` | មើលស្ថានភាព Container |
| `docker compose logs -f app` | មើល Log របស់ Spring Boot (`-f` តាមដានជាបន្តបន្ទាប់) |
| `docker compose logs db` | មើល Log របស់ Database |
| `docker compose restart app` | ចាប់ផ្តើម `app` ឡើងវិញ |
| `docker compose stop` | បញ្ឈប់ (រក្សា Container និងទិន្នន័យ) |
| `docker compose down` | បញ្ឈប់ និងលុប Container (**រក្សា** Volume ទិន្នន័យ) |
| `docker compose down -v` | លុប Container **និង Volume** (⚠️ ទិន្នន័យ Database បាត់) |
| `docker compose exec db psql -U postgres -d person_db` | បើក PostgreSQL Shell ក្នុង Container |
| `docker compose build --no-cache` | Build ថ្មីទាំងស្រុង មិនប្រើ Cache |

### 🚀 ជំហានដំណើរការ
````bash
# 1. ចូលទៅ Folder គម្រោង
cd person_demo

# 2. Build និងចាប់ផ្តើម
docker compose up -d --build

# 3. មើល Log រហូតឃើញ "Started PersonDemoApplication"
docker compose logs -f app
````
(ចុច `Ctrl + C` ដើម្បីឈប់មើល Log ដោយមិនបិទ Container)

---

## 🧪 8. Test
> 📝 ខ្ញុំមិនបានដំណើរការ Docker ក្នុងបរិយាកាសនេះទេ ដូច្នេះលទ្ធផលខាងក្រោមជា **លទ្ធផលដែលរំពឹងទុក**។ ឈ្មោះ Class ក្នុង Log អាចខុសតាមគម្រោងរបស់អ្នក។

### ✅ 8.1. ពិនិត្យ Container
````bash
docker compose ps
````
រំពឹងថាឃើញ `person-db` (ស្ថានភាព `healthy`) និង `person-app` (`running` / `Up`)។

### ✅ 8.2. ហៅ API
ប្រើ Endpoint ពីឯកសារ Spring Data JPA៖
````bash
curl -X POST http://localhost:8080/api/persons \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Dara"}'
````
````json
{ "id": 1, "firstName": "Sok", "lastName": "Dara" }
````

### ✅ 8.3. ពិនិត្យទិន្នន័យក្នុង Database
````bash
docker compose exec db psql -U postgres -d person_db -c "SELECT * FROM person;"
````
| id | first_name | last_name |
| :--- | :--- | :--- |
| 1 | Sok | Dara |

### 💾 8.4. សាកល្បងថាទិន្នន័យមិនបាត់ (Volume)
````bash
docker compose down          # លុប Container
docker compose up -d         # ចាប់ផ្តើមឡើងវិញ
curl http://localhost:8080/api/persons
````
**លទ្ធផល:** នៅតែឃើញ Sok Dara ព្រោះទិន្នន័យស្ថិតក្នុង Volume `pgdata`។

### 🗑️ 8.5. សាកល្បងលុបទិន្នន័យ
````bash
docker compose down -v       # ⚠️ លុប Volume ផងដែរ
docker compose up -d
curl http://localhost:8080/api/persons
````
**លទ្ធផល:** `[]` (Database ថ្មី គ្មានទិន្នន័យ)

---

## 🛠️ 9. បញ្ហាដែលជួបញឹកញាប់
| បញ្ហា | មូលហេតុ | ដំណោះស្រាយ |
| :--- | :--- | :--- |
| `Connection refused` ទៅ `localhost:5432` ក្នុង App | ក្នុង Container `localhost` គឺជាខ្លួនវាផ្ទាល់ | ប្រើឈ្មោះ Service: `jdbc:postgresql://db:5432/...` |
| `port is already allocated` / `address already in use` | Port ជាប់រវល់ (ឧ. PostgreSQL ក្នុងម៉ាស៊ីន) | ប្តូរ Host Port ឧ. `"5433:5432"` ឬបិទ Service ចាស់ |
| App ចាប់ផ្តើមមុន Database ហើយ Error | ខ្វះការរង់ចាំ | ប្រើ `healthcheck` + `depends_on: condition: service_healthy` |
| កែ Code ហើយមិនឃើញផលប្តូរ | Image ចាស់ត្រូវបានប្រើ | `docker compose up -d --build` |
| `password authentication failed` | `.env` ប្តូរ ប៉ុន្តែ Volume ចាស់នៅរក្សាលេខសម្ងាត់ដើម | `docker compose down -v` ហើយចាប់ផ្តើមថ្មី (ទិន្នន័យបាត់) |
| `Variable is not set` ព្រមាន | គ្មានឯកសារ `.env` ឬ Variable ខ្វះ | បង្កើត `.env` ក្នុង Folder តែមួយនឹង `docker-compose.yml` |
| Build យឺត ទាញ Dependency រាល់ដង | `pom.xml` ត្រូវបានចម្លងក្រោយ `src` | រក្សាលំដាប់ `COPY pom.xml` មុន `COPY src` (ដូច Dockerfile ខាងលើ) |
| Image ធំពេក | ប្រើ JDK/Maven ក្នុង Stage ចុងក្រោយ | ប្រើ Multi-stage Build ជាមួយ JRE (ដូចខាងលើ) |

---

## 💡 10. ចំណាំបន្ថែម
- **កុំដាក់ពាក្យសម្ងាត់ក្នុង Dockerfile ឬ Image**។ ប្រើ Environment Variable/`.env` ឬ Docker Secrets សម្រាប់ Production។
- **`ddl-auto: update` សម្រាប់ Develop ប៉ុណ្ណោះ**។ លើ Production ប្រើ `validate` ឬ `none` ជាមួយ Flyway/Liquibase។
- **ប្តូរ Java Version**: ត្រូវតែផ្លាស់ប្តូរទាំង `java.version` ក្នុង `pom.xml` និង Tag របស់ Image (`-21-` ក្នុង Build Stage, `:21-jre` ក្នុង Run Stage) ឱ្យត្រូវគ្នា។
- **`EXPOSE` មិនបើក Port ទេ**។ ត្រូវប្រើ `ports:` ក្នុង Compose ឬ `-p` ក្នុង `docker run`។
- **Database មិនចាំបាច់បើក Port ទៅខាងក្រៅទេ** បើ App តែមួយគត់ប្រើវា។ អ្នកអាចលុប `ports:` របស់ `db` ដើម្បីសុវត្ថិភាព ហើយប្រើ `docker compose exec db psql` ជំនួស។
- **មិនចង់ Build JAR ក្នុង Docker?** Build JAR ដោយ `mvn package` លើម៉ាស៊ីនអ្នក ហើយ `COPY target/*.jar` ក្នុង Dockerfile តែ Multi-stage ធានាថា Build ដូចគ្នាគ្រប់ទីកន្លែង។
