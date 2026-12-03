# ⚡ Spring Boot + Redis (Cache, RedisTemplate, Pub/Sub)

---

**Redis** ជា **In-Memory Database** (រក្សាទិន្នន័យក្នុង RAM) ប្រភេទ **Key-Value**។ លឿនខ្លាំង ព្រោះមិនអាន Disk ដូច PostgreSQL។ ប្រើសម្រាប់ **Cache**, OTP, Session, Counter និង Pub/Sub។

````
Client ──▶ Spring Boot ──▶ Redis (RAM) ── មាន (Cache Hit) ──▶ ឆ្លើយភ្លាម ⚡
                              │
                              └─ គ្មាន (Cache Miss) ──▶ PostgreSQL ──▶ រក្សាក្នុង Redis ──▶ ឆ្លើយ
````

## 📚 ពាក្យគន្លឹះ
| Icon | ពាក្យ | ន័យ |
| :---: | :--- | :--- |
| ✅ | **Cache Hit** | រកឃើញក្នុង Redis មិនចាំបាច់ចុច Database |
| ❌ | **Cache Miss** | រកមិនឃើញ ត្រូវទៅ Database ហើយរក្សាទុកក្នុង Redis |
| ⏳ | **TTL** (Time To Live) | អាយុរបស់ Key ផុតកំណត់ហើយលុបដោយស្វ័យប្រវត្តិ |
| 🧹 | **Evict** | លុប Cache ចេញ |
| 🔄 | **Serializer** | ប្តូរ Object ទៅជា Byte/JSON ដើម្បីរក្សាក្នុង Redis |
| 📢 | **Pub/Sub** | ម្នាក់ផ្ញើសារទៅ Channel អ្នកស្តាប់ទាំងអស់ទទួលបាន |

## 🎯 ពីររបៀបប្រើ Redis ក្នុង Spring Boot
| របៀប | ប្រើពេលណា |
| :--- | :--- |
| 🏷️ **Annotation** (`@Cacheable`, `@CachePut`, `@CacheEvict`) | Cache លទ្ធផលរបស់ Method (ងាយស្រួលបំផុត) |
| 🛠️ **`RedisTemplate` / `StringRedisTemplate`** | គ្រប់គ្រងដោយដៃ ឧ. OTP, Counter, Pub/Sub |

---

## 📦 1. Dependency (pom.xml)
````xml
<!-- Redis -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<!-- Cache Annotation (@Cacheable ...) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
````
> 📝 ឯកសារនេះសរសេរសម្រាប់ **Spring Boot 4.x ឡើងទៅ** (Spring Framework 7, Spring Data Redis 4, **Jackson 3**)។
> - Jackson 3 ប្តូរ Package ពី `com.fasterxml.jackson` ទៅ `tools.jackson` (លើកលែង `jackson-annotations` នៅដដែល)។
> - Jackson 3 មាន Module `JavaTimeModule` (`LocalDateTime`) ស្រាប់ មិនចាំបាច់ Register ទៀតទេ។
> - Serializer ប្តូរឈ្មោះ៖ `GenericJackson2JsonRedisSerializer` ➜ **`GenericJacksonJsonRedisSerializer`** (ចាស់ត្រូវបាន Deprecate)។
> - ខ្ញុំមិនបាន Compile ជាមួយ Maven ទេ។ សូមឱ្យ IDE ជួយ Import (`Alt+Enter`) ហើយពិនិត្យ Javadoc របស់កំណែដែលអ្នកប្រើ។

## ⚙️ 2. application.properties
````properties
# ===== Redis =====
spring.data.redis.host=localhost
spring.data.redis.port=6379
# spring.data.redis.password=secret

# ===== Cache =====
spring.cache.type=redis
````
> 📝 Spring Boot 3.x/4.x ប្រើ `spring.data.redis.*` (កំណែ 2.x ចាស់ប្រើ `spring.redis.*`)។
> 📝 ក្នុង Docker Compose ត្រូវប្រើ `host=redis` (ឈ្មោះ Service) មិនមែន `localhost`។

## 🐳 3. Run Redis ដោយ Docker Compose
បន្ថែមទៅក្នុង `docker-compose.yml`៖
````yaml
services:
  redis:
    image: redis:7
    container_name: person-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]    # ត្រូវឆ្លើយ PONG
      interval: 5s
      timeout: 3s
      retries: 10

  app:
    depends_on:
      redis:
        condition: service_healthy
    environment:
      SPRING_DATA_REDIS_HOST: redis         # ឈ្មោះ Service មិនមែន localhost
      SPRING_DATA_REDIS_PORT: 6379
````
````bash
# បើក Redis តែមួយ (សម្រាប់ Develop)
docker compose up -d redis
````

---

## 🗂️ 4. API Endpoints
| Method | URL | ការងារ | របៀប |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/persons` | បង្កើត Person | DB |
| `GET` | `/api/persons/{id}` | ទាញ Person តាម ID | 🏷️ `@Cacheable` |
| `PUT` | `/api/persons/{id}` | កែ Person | 🏷️ `@CachePut` |
| `DELETE` | `/api/persons/{id}` | លុប Person | 🏷️ `@CacheEvict` |
| `POST` | `/api/otp?phone=` | បង្កើត OTP (ផុត ៥ នាទី) | 🛠️ `StringRedisTemplate` |
| `POST` | `/api/otp/verify?phone=&code=` | ផ្ទៀងផ្ទាត់ OTP | 🛠️ `StringRedisTemplate` |
| `POST` | `/api/news?message=` | ផ្ញើសារ | 📢 Pub/Sub |

---

## 🧱 5. Entity
(ដូចក្នុងឯកសារ Spring Data JPA)
````java
@Entity
@Table(name = "person")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class PersonEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)   // Auto Increment
    private Long id;

    private String firstName;
    private String lastName;
}
````

## 📨 6. DTO
````java
public record PersonRequest(String firstName, String lastName) {}
````

**Response DTO ដែលរក្សាក្នុង Cache** ប្រើ **Class ធម្មតា** (មិនមែន `record`)៖
````java
@Data
@Builder
@NoArgsConstructor     // Jackson ត្រូវការ Constructor ទទេ
@AllArgsConstructor
public class PersonResponse {
    private Long id;
    private String firstName;
    private String lastName;
}
````
> ⚠️ **ហេតុអ្វីមិនប្រើ `record` ឬ Entity?**
> - `record` ជា `final` ហើយ `DefaultTyping.NON_FINAL` រំលងព័ត៌មាន Type របស់ Class `final` ដូច្នេះពេលអានត្រឡប់មកជា `LinkedHashMap` បណ្តាលឱ្យ `ClassCastException`។ (បញ្ហាដូចគ្នាកើតលើ `List.of()` ផងដែរ ព្រោះវាជា Class `final`។)
> - កុំ Cache **Entity** ដោយផ្ទាល់ ព្រោះ Hibernate Proxy / Lazy Field អាចបង្កបញ្ហា Serialize។ Cache **DTO** ជំនួស។

## 🗄️ 7. Repository
````java
public interface PersonRepo extends JpaRepository<PersonEntity, Long> {
}
````

---

## 🔧 8. RedisConfig (ពេញលេញ)
`RedisConfig` ជា Class កំណត់ Redis ដោយខ្លួនឯង។ **មិនចាំបាច់ទេ** (Spring Boot មាន Auto-configuration) ប៉ុន្តែគួរសរសេរ ដើម្បីឱ្យ Value ក្នុង Redis ជា **JSON ដែលអានបាន**។

| | គ្មាន RedisConfig (លំនាំដើម) | មាន RedisConfig (JSON) |
| :--- | :--- | :--- |
| Value ក្នុង Redis | `\xac\xed\x00\x05sr...` | `{"id":1,"firstName":"Sok"}` |
| ត្រូវ `Serializable` | ✅ ត្រូវ | ❌ មិនចាំបាច់ |
| អានដោយភ្នែក | ❌ | ✅ |

### 📋 Bean ដែលអាចមាន
| # | Bean | ប្រើសម្រាប់ | ញឹកញាប់ |
| :---: | :--- | :--- | :---: |
| 1 | `RedisTemplate<String, Object>` | អានសរសេរ Redis ដោយផ្ទាល់ (Value ជា JSON) | ⭐⭐⭐ |
| 2 | `RedisCacheManager` | `@Cacheable`, `@CachePut`, `@CacheEvict` | ⭐⭐⭐ |
| 3 | `RedisConnectionFactory` | កំណត់ការតភ្ជាប់ (host, port, password) ដោយដៃ | ⭐⭐ |
| 4 | `StringRedisTemplate` | Spring Boot បង្កើតឱ្យស្រាប់ ជាធម្មតាមិនចាំបាច់សរសេរ | ⭐ |
| 5 | `RedisMessageListenerContainer` | **Pub/Sub** (ទទួលសារ) | ⭐⭐ |
| 6 | `CacheErrorHandler` | Redis ដាច់ ក៏ App មិនដួល (ទៅ Database ជំនួស) | ⭐ |
| 7 | JSON Serializer (Jackson 3) | បើក Default Typing ដើម្បីអាន Object ត្រឡប់មកបានត្រឹមត្រូវ | ⭐⭐ |

### 💻 Code
````java
@Configuration
@EnableCaching                                        // បើក @Cacheable ...
public class RedisConfig implements CachingConfigurer {   // implements ដើម្បី override errorHandler() (ចំណុច 6)

    @Value("${spring.data.redis.host}")
    private String host;

    @Value("${spring.data.redis.port}")
    private int port;

    // ===== 7. JSON Serializer (Jackson 3) =====
    // Jackson 3: LocalDateTime គាំទ្រស្រាប់ ហើយ WRITE_DATES_AS_TIMESTAMPS លំនាំដើមជា false
    //            (ទិន្នន័យថ្ងៃខែជា "2026-12-04T00:16:00" ដោយស្វ័យប្រវត្តិ)
    // GenericJacksonJsonRedisSerializer មិនបើក Default Typing ដោយស្វ័យប្រវត្តិទេ
    //            ត្រូវបើកដោយដៃ (បើមិនដូច្នោះ ពេលអានត្រឡប់មកជា LinkedHashMap)
    private GenericJacksonJsonRedisSerializer jsonSerializer() {
        return GenericJacksonJsonRedisSerializer.builder()
                .customize(mapper -> mapper
                        .activateDefaultTyping(
                                BasicPolymorphicTypeValidator.builder()
                                        .allowIfBaseType(Object.class)       // ⚠️ អនុញ្ញាតគ្រប់ Class (សម្រាប់រៀន)
                                        .build(),
                                DefaultTyping.NON_FINAL,
                                JsonTypeInfo.As.PROPERTY)                    // រក្សាឈ្មោះ Class ក្នុង "@class"
                        .findAndAddModules())
                .build();
    }

    // ===== 3. ConnectionFactory (កំណត់ការតភ្ជាប់ដោយដៃ) =====
    // ជាជម្រើស: បើលុបចេញ Spring Boot បង្កើតឱ្យដោយស្វ័យប្រវត្តិ
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        RedisStandaloneConfiguration cfg = new RedisStandaloneConfiguration(host, port);
        // cfg.setPassword("secret");        // បើ Redis មានលេខសម្ងាត់
        // cfg.setDatabase(0);               // Database Index
        return new LettuceConnectionFactory(cfg);
    }

    // ===== 1. RedisTemplate (ប្រើដោយផ្ទាល់ក្នុង Code) =====
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);

        // Key ជា String
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        // Value ជា JSON
        template.setValueSerializer(jsonSerializer());
        template.setHashValueSerializer(jsonSerializer());

        template.afterPropertiesSet();
        return template;
    }

    // ===== 2. CacheManager (សម្រាប់ @Cacheable) =====
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))                // Cache ផុតកំណត់ក្នុង ១០ នាទី
                .disableCachingNullValues()                      // មិនរក្សាតម្លៃ null
                .serializeKeysWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new StringRedisSerializer()))
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(jsonSerializer()));

        return RedisCacheManager.builder(factory)
                .cacheDefaults(config)
                .withCacheConfiguration("persons",               // កំណត់ TTL ខុសគ្នាតាមឈ្មោះ Cache
                        config.entryTtl(Duration.ofMinutes(30)))
                .build();
    }

    // ===== 5. Pub/Sub: Listener Container =====
    @Bean
    public RedisMessageListenerContainer listenerContainer(RedisConnectionFactory factory,
                                                           NewsListener listener) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(listener, new ChannelTopic("news"));   // ស្តាប់ Channel "news"
        return container;
    }

    // ===== 6. CacheErrorHandler =====
    // Redis ដាច់ → Log ហើយបន្តទៅ Database ជំនួសឱ្យ Throw Error
    @Override
    public CacheErrorHandler errorHandler() {
        return new SimpleCacheErrorHandler() {
            @Override
            public void handleCacheGetError(RuntimeException e, Cache cache, Object key) {
                System.err.println("⚠️ Redis GET error: " + e.getMessage());
            }
            @Override
            public void handleCachePutError(RuntimeException e, Cache cache, Object key, Object value) {
                System.err.println("⚠️ Redis PUT error: " + e.getMessage());
            }
        };
    }

    // ===== 4. StringRedisTemplate =====
    // Spring Boot បង្កើតឱ្យស្រាប់ → មិនចាំបាច់សរសេរ Bean
}
````

### 🔑 ពន្យល់ Serializer
| Class | ការងារ |
| :--- | :--- |
| `StringRedisSerializer` | ប្តូរ Key ជា String ធម្មតា |
| `GenericJacksonJsonRedisSerializer` | ប្តូរ Value ជា JSON (Jackson 3) ហើយរក្សា `"@class"` ដើម្បីអានត្រឡប់ជា Object ដើមវិញ (ត្រូវបើក Default Typing) |
| `JacksonJsonRedisSerializer<T>` | ជំនួសខាងលើ បើចង់បាន Serializer ចង្អុលប្រភេទតែមួយ (ឧ. `PersonResponse`) មិនចាំបាច់មាន `@class` |
| `entryTtl(...)` | កំណត់អាយុ Cache |
| `disableCachingNullValues()` | កុំ Cache តម្លៃ `null` |

> ⚠️ `allowIfBaseType(Object.class)` អនុញ្ញាតគ្រប់ Class (សមស្របសម្រាប់រៀន)។ លើ Production គួរកំណត់ឱ្យតូចជាងនេះ ឧ. `allowIfSubType("com.example.person_demo.")`។
>
> 📥 **Import ដែលត្រូវការ (Jackson 3 ប្រើ `tools.jackson`)**៖ `GenericJacksonJsonRedisSerializer` មកពី `org.springframework.data.redis.serializer`, `BasicPolymorphicTypeValidator` និង `DefaultTyping` មកពី Package `tools.jackson.databind...`, `JsonTypeInfo` មកពី `com.fasterxml.jackson.annotation` (Annotation នៅដដែល)។ ឱ្យ IDE ជួយ Import។
>
> 🔁 **បើចង់បន្តប្រើ Jackson 2 បណ្តោះអាសន្ន** (ពេល Migrate) អាចប្រើ `GenericJackson2JsonRedisSerializer` ចាស់ដែលត្រូវបាន Deprecate ដើម្បីអានទិន្នន័យចាស់ ប៉ុន្តែ Jackson 3 អាចសរសេរ JSON ខុសពី Jackson 2 បន្តិចបន្តួច។ ក្រោយប្តូរ Serializer គួរ `FLUSHALL` Cache ចាស់។

---

## ⚙️ 9. Service

### 🏷️ 9.1. របៀបទី ១: Annotation (`@Cacheable`)
````java
@Service
@RequiredArgsConstructor
public class PersonService {

    private final PersonRepo personRepo;

    // បង្កើត (មិនចាំបាច់ Cache)
    public PersonResponse create(PersonRequest request) {
        PersonEntity saved = personRepo.save(PersonEntity.builder()
                .firstName(request.firstName())
                .lastName(request.lastName())
                .build());
        return toResponse(saved);
    }

    // ===== @Cacheable: ដំបូងទៅ DB ហើយរក្សាក្នុង Redis, ពេលក្រោយយកពី Redis =====
    // Key ក្នុង Redis: "persons::1"
    @Cacheable(value = "persons", key = "#id")
    public PersonResponse getById(Long id) {
        System.out.println("🐢 Query Database id=" + id);          // បង្ហាញតែពេល Cache Miss
        PersonEntity person = personRepo.findById(id)
                .orElseThrow(() -> new RuntimeException("Person not found: " + id));
        return toResponse(person);
    }

    // ===== @CachePut: កែ DB ហើយ Update Cache ផងដែរ (តែងតែដំណើរការ Method) =====
    @CachePut(value = "persons", key = "#id")
    public PersonResponse update(Long id, PersonRequest request) {
        PersonEntity person = personRepo.findById(id)
                .orElseThrow(() -> new RuntimeException("Person not found: " + id));
        person.setFirstName(request.firstName());
        person.setLastName(request.lastName());
        return toResponse(personRepo.save(person));
    }

    // ===== @CacheEvict: លុប DB ហើយលុប Cache ផងដែរ =====
    @CacheEvict(value = "persons", key = "#id")
    public void delete(Long id) {
        personRepo.deleteById(id);
    }

    // បម្លែង Entity → DTO
    private PersonResponse toResponse(PersonEntity p) {
        return PersonResponse.builder()
                .id(p.getId())
                .firstName(p.getFirstName())
                .lastName(p.getLastName())
                .build();
    }
}
````

| Annotation | ការងារ | Method ដំណើរការទេ? |
| :--- | :--- | :--- |
| `@Cacheable` | មានក្នុង Cache → ត្រឡប់ភ្លាម, គ្មាន → ដំណើរការហើយរក្សាទុក | ⚡ រំលង បើ Cache Hit |
| `@CachePut` | ដំណើរការ Method ហើយ **Update** Cache | ✅ ដំណើរការជានិច្ច |
| `@CacheEvict` | លុប Cache (`allEntries = true` លុបទាំងអស់) | ✅ ដំណើរការជានិច្ច |

> ⚠️ **Self-invocation:** បើ Method ក្នុង Class ដូចគ្នាហៅ `getById()` ដោយផ្ទាល់ (`this.getById(1L)`) នោះ `@Cacheable` **មិនដំណើរការទេ** ព្រោះមិនឆ្លងកាត់ Proxy។ ត្រូវហៅពី Class ផ្សេង។

### 🛠️ 9.2. របៀបទី ២: `StringRedisTemplate` (OTP ផុតកំណត់)
````java
@Service
@RequiredArgsConstructor
public class OtpService {

    private final StringRedisTemplate redis;

    // បង្កើត OTP ៦ ខ្ទង់ រក្សាក្នុង Redis ផុតក្នុង ៥ នាទី
    public String generate(String phone) {
        String otp = String.format("%06d", new SecureRandom().nextInt(1_000_000));
        redis.opsForValue().set("otp:" + phone, otp, Duration.ofMinutes(5));   // Key: otp:012345678
        return otp;
    }

    // ផ្ទៀងផ្ទាត់ OTP
    public boolean verify(String phone, String code) {
        String saved = redis.opsForValue().get("otp:" + phone);
        if (saved != null && saved.equals(code)) {
            redis.delete("otp:" + phone);        // ប្រើបាន ១ ដងប៉ុណ្ណោះ
            return true;
        }
        return false;
    }
}
````
> 📝 ក្នុងគម្រោងពិត **មិនត្រូវ** ត្រឡប់ OTP ក្នុង Response ទេ (ត្រូវផ្ញើតាម SMS/Email)។ ឯកសារនេះត្រឡប់ដើម្បីងាយស្រួល Test ប៉ុណ្ណោះ។

### 🛠️ 9.3. `RedisTemplate<String, Object>` (រក្សា Object ជា JSON)
````java
@Service
@RequiredArgsConstructor
public class PersonCacheService {

    private final RedisTemplate<String, Object> redisTemplate;

    public void save(PersonResponse person) {
        redisTemplate.opsForValue().set("person:" + person.getId(), person, Duration.ofMinutes(10));
    }

    public PersonResponse find(Long id) {
        return (PersonResponse) redisTemplate.opsForValue().get("person:" + id);
    }
}
````

### 📢 9.4. Pub/Sub

**Publisher (អ្នកផ្ញើ)**
````java
@Service
@RequiredArgsConstructor
public class NewsPublisher {

    private final StringRedisTemplate redis;

    public void publish(String message) {
        redis.convertAndSend("news", message);     // ផ្ញើទៅ Channel "news"
    }
}
````

**Listener (អ្នកស្តាប់)**
````java
@Component
public class NewsListener implements MessageListener {

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String body = new String(message.getBody(), StandardCharsets.UTF_8);
        System.out.println("📢 Received: " + body);
    }
}
````

---

## 🎮 10. Controller
````java
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class PersonController {

    private final PersonService personService;
    private final OtpService otpService;
    private final NewsPublisher newsPublisher;

    // ===== Person (Cache) =====
    @PostMapping("/persons")
    public PersonResponse create(@RequestBody PersonRequest request) {
        return personService.create(request);
    }

    @GetMapping("/persons/{id}")
    public PersonResponse getById(@PathVariable Long id) {
        return personService.getById(id);
    }

    @PutMapping("/persons/{id}")
    public PersonResponse update(@PathVariable Long id, @RequestBody PersonRequest request) {
        return personService.update(id, request);
    }

    @DeleteMapping("/persons/{id}")
    public void delete(@PathVariable Long id) {
        personService.delete(id);
    }

    // ===== OTP =====
    @PostMapping("/otp")
    public String generateOtp(@RequestParam String phone) {
        return otpService.generate(phone);
    }

    @PostMapping("/otp/verify")
    public boolean verifyOtp(@RequestParam String phone, @RequestParam String code) {
        return otpService.verify(phone, code);
    }

    // ===== Pub/Sub =====
    @PostMapping("/news")
    public String publish(@RequestParam String message) {
        newsPublisher.publish(message);
        return "sent";
    }
}
````

---

## 🧪 11. Test
> 📝 ខ្ញុំមិនបាន Run គម្រោង Spring Boot និង Redis ក្នុងបរិយាកាសនេះទេ ដូច្នេះលទ្ធផលខាងក្រោមជា **លទ្ធផលដែលរំពឹងទុក**។ សូមសាកល្បងលើម៉ាស៊ីនរបស់អ្នក។

### ✅ 11.1. បង្កើត Person
````bash
curl -X POST http://localhost:8080/api/persons \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Dara"}'
````
````json
{ "id": 1, "firstName": "Sok", "lastName": "Dara" }
````

### ❌ 11.2. Cache Miss (ហៅលើកដំបូង)
````bash
curl http://localhost:8080/api/persons/1
````
**Console:** ឃើញ `🐢 Query Database id=1` (ព្រមទាំង SQL ប្រសិនបើបើក `show-sql`)។

### ✅ 11.3. Cache Hit (ហៅលើកទី ២)
````bash
curl http://localhost:8080/api/persons/1
````
**Console:** **មិនឃើញ** `🐢 Query Database` ទៀតទេ ព្រោះទិន្នន័យមកពី Redis។

### 🔍 11.4. មើលក្នុង Redis
````bash
docker compose exec redis redis-cli
````
````
127.0.0.1:6379> KEYS *
1) "persons::1"

127.0.0.1:6379> GET "persons::1"
"{\"@class\":\"com.example.person_demo.dto.PersonResponse\",\"id\":1,\"firstName\":\"Sok\",\"lastName\":\"Dara\"}"

127.0.0.1:6379> TTL "persons::1"
(integer) 1795
````
(ឈ្មោះ Package ក្នុង `@class` និងតម្លៃ TTL នឹងខុសតាមគម្រោងរបស់អ្នក។ TTL ឡើងចុះតាមពេល ហើយប្រមាណ ១៨០០ វិនាទី = ៣០ នាទី)

### 🔄 11.5. @CachePut (កែ)
````bash
curl -X PUT http://localhost:8080/api/persons/1 \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sok","lastName":"Vanna"}'

curl http://localhost:8080/api/persons/1
````
**លទ្ធផល:** `lastName` ជា `Vanna` ហើយ Console **មិនមាន** `🐢 Query Database` ព្រោះ Cache ត្រូវបាន Update ហើយ។

### 🧹 11.6. @CacheEvict (លុប)
````bash
curl -X DELETE http://localhost:8080/api/persons/1
````
ក្នុង `redis-cli` ៖ `KEYS *` ត្រឡប់ `(empty array)` (Cache ត្រូវបានលុប)។

### ⏳ 11.7. OTP
````bash
curl -X POST "http://localhost:8080/api/otp?phone=012345678"
# លទ្ធផលរំពឹង: 482910  (លេខចៃដន្យ)

curl -X POST "http://localhost:8080/api/otp/verify?phone=012345678&code=482910"
# លទ្ធផល: true

curl -X POST "http://localhost:8080/api/otp/verify?phone=012345678&code=482910"
# លទ្ធផល: false  (OTP ប្រើបាន ១ ដងប៉ុណ្ណោះ)
````
ពិនិត្យ TTL ក្នុង Redis (មុន Verify)៖
````
127.0.0.1:6379> TTL otp:012345678
(integer) 287
````

### 📢 11.8. Pub/Sub
````bash
curl -X POST "http://localhost:8080/api/news?message=Hello"
````
**Console:** `📢 Received: Hello`

---

## 🖥️ 12. ពាក្យបញ្ជា Redis CLI
| ពាក្យបញ្ជា | ការងារ |
| :--- | :--- |
| `SET name "Sok"` | រក្សាទុក |
| `GET name` | អាន |
| `SET otp 123456 EX 300` | រក្សាទុក ផុតក្នុង 300 វិនាទី |
| `TTL otp` | មើលពេលនៅសល់ (`-1` = មិនផុត, `-2` = មិនមាន) |
| `EXISTS name` | ពិនិត្យថាមាន Key ឬអត់ |
| `DEL name` | លុប |
| `KEYS *` | មើល Key ទាំងអស់ (⚠️ កុំប្រើលើ Production ប្រើ `SCAN` ជំនួស) |
| `FLUSHALL` | លុបទិន្នន័យទាំងអស់ (⚠️ គ្រោះថ្នាក់) |
| `SUBSCRIBE news` | ស្តាប់ Channel ដោយដៃ |
| `PUBLISH news "Hi"` | ផ្ញើសារដោយដៃ |

---

## 🛠️ 13. បញ្ហាដែលជួបញឹកញាប់
| បញ្ហា | មូលហេតុ | ដំណោះស្រាយ |
| :--- | :--- | :--- |
| `Unable to connect to Redis` / `Connection refused` | Redis មិនទាន់ Run ឬ Host ខុស | `docker compose up -d redis`; ក្នុង Container ប្រើ `host=redis` |
| `@Cacheable` មិនដំណើរការ | ភ្លេច `@EnableCaching` ឬហៅក្នុង Class ដូចគ្នា | បន្ថែម `@EnableCaching`; ហៅពី Class ផ្សេង |
| `ClassCastException: LinkedHashMap cannot be cast to ...` | ប្រើ `record`/Class `final` (រួមទាំង `List.of()`) ឬមិនបានបើក Default Typing (Jackson 3 មិនបើកស្រាប់) | ប្រើ Class ធម្មតា (មាន `@NoArgsConstructor`) និង `activateDefaultTyping` |
| `SerializationException` / `NotSerializableException` | ប្រើ JDK Serializer ជាមួយ Object ដែលមិន `Serializable` | សរសេរ `RedisConfig` ប្រើ JSON Serializer |
| Value ក្នុង Redis អានមិនបាន (`\xac\xed...`) | ប្រើ JDK Serializer លំនាំដើម | ប្រើ `GenericJacksonJsonRedisSerializer` |
| `package com.fasterxml.jackson.databind does not exist` | Spring Boot 4 ប្រើ Jackson 3 (`tools.jackson`) | ប្តូរ Import ទៅ `tools.jackson...` (`com.fasterxml.jackson.annotation` នៅដដែល) |
| `GenericJackson2JsonRedisSerializer` ជា Deprecated | ត្រូវបានជំនួសក្នុង Spring Data Redis 4 | ប្តូរទៅ `GenericJacksonJsonRedisSerializer` |
| ទិន្នន័យចាស់នៅតែបង្ហាញ ក្រោយកែក្នុង DB ដោយដៃ | Cache មិនដឹងថា DB ប្តូរ | `FLUSHALL` / `@CacheEvict` / រង់ចាំ TTL ផុត |
| Cache Entity មាន Error ជាមួយ Lazy Relation | Hibernate Proxy Serialize មិនបាន | Cache **DTO** មិនមែន Entity |

---

## 💡 14. ចំណាំបន្ថែម
- **កំណត់ TTL ជានិច្ច** ដើម្បីកុំឱ្យ RAM ពេញ និងទិន្នន័យចាស់មិនស្ថិតស្ថេរ។
- **Redis មិនជំនួស Database ទេ** វាជា Cache ដែលជួយឱ្យលឿន។ ប្រភពទិន្នន័យពិតនៅតែជា PostgreSQL។
- **ដាក់ Prefix ឱ្យ Key** ឧ. `otp:`, `person:` ដើម្បីងាយស្រួលគ្រប់គ្រង។
- **កុំប្រើ `KEYS *` លើ Production** ព្រោះវារារាំង Redis; ប្រើ `SCAN`។
- **ជា Default Redis មិនរក្សាទិន្នន័យជាអចិន្ត្រៃយ៍ទាំងស្រុងទេ** (មាន RDB/AOF ជា Option)។ កុំរក្សាទិន្នន័យសំខាន់តែមួយកន្លែងក្នុង Redis។
- **Production:** កំណត់ Password, កុំបើក Port 6379 ទៅខាងក្រៅ (លុប `ports:` ក្នុង Compose ហើយឱ្យតែ App ចូលតាម Network ខាងក្នុង)។
