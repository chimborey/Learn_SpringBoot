# 📁 File Upload (Spring Boot): Upload / View / Delete

---

**File Upload** គឺការទទួលឯកសារ (រូបភាព, PDF) ពី Client តាម **`multipart/form-data`** រក្សាទុកក្នុង Server ហើយអាចបង្ហាញ ឬលុបវាវិញ។

ឯកសារនេះគឺ **Avatar របស់ User** (`POST /api/users` ជាមួយ `userName` និង `file`)។ Code មានការការពារសុវត្ថិភាពច្រើនជាន់ ដូចបង្ហាញខាងក្រោម។

````
Client ──(multipart: userName + file)──▶ UserController
                                            │
                                            ▼
                                       UserService ── ពិនិត្យ userName ស្ទួន
                                            │
                                            ▼
                                       FileService ── ពិនិត្យ → សរសេរ Temp → Move ទៅ Folder
                                            │
                                            ▼
                         Database រក្សាតែ "ឈ្មោះឯកសារ" (uuid.png) មិនមែនខ្លួនឯកសារទេ
````

## 📚 ពាក្យគន្លឹះ
| Icon | ពាក្យ | ន័យ |
| :---: | :--- | :--- |
| 📤 | **Multipart** | ទម្រង់ Request ដែលផ្ទុកទាំងអក្សរ (Field) និងឯកសារ (File) |
| 🧬 | **Magic Number** | Byte ដំបូងនៃឯកសារ ដែលបញ្ជាក់ប្រភេទពិត (PDF ចាប់ផ្តើមដោយ `%PDF-`) |
| 🚧 | **Path Traversal** | ការវាយប្រហារដោយប្រើ `../` ដើម្បីចូលទៅ Folder ក្រៅ |
| ⚛️ | **Atomic Move** | ផ្លាស់ទីឯកសារដោយ "ទាំងស្រុង ឬមិនទាន់" គ្មានឯកសារពាក់កណ្តាល |
| 🆔 | **UUID** | ឈ្មោះចៃដន្យមិនស្ទួន ជំនួសឈ្មោះដើមរបស់ User |

## 🛡️ ការការពារដែលមានក្នុង Code
| # | ការការពារ | ដោះស្រាយបញ្ហាអ្វី |
| :---: | :--- | :--- |
| 1 | ទំហំអតិបរមា **5MB** | ឯកសារធំពេក |
| 2 | **Whitelist** ប្រភេទ (`jpeg`, `png`, `pdf`) | ប្រភេទមិនអនុញ្ញាត |
| 3 | ពិនិត្យ **ខ្លឹមសារពិត** (Decode រូប / PDF Magic Number) | ឯកសារក្លែងក្លាយ (ឧ. `.exe` ប្តូរឈ្មោះជា `.png`) |
| 4 | កំណត់ **ទំហំរូប** ≤ 4096×4096 | Image Bomb (រូបតូចក្នុង File តែធំពេល Decode) |
| 5 | **Re-encode** រូប (`ImageIO.write`) | លុប Metadata/Code ដែលលាក់ក្នុងរូប |
| 6 | ប្តូរឈ្មោះជា **UUID** | ជាន់ឯកសារ, ឈ្មោះអាក្រក់ |
| 7 | `normalize()` + `startsWith(storageDir)` | **Path Traversal** (`../../`) |
| 8 | សរសេរ **Temp File** ហើយ **Atomic Move** | ឯកសារខូច/ពាក់កណ្តាល ពេលមានបញ្ហា |
| 9 | លុបឯកសារ ពេល Save DB បរាជ័យ | ឯកសារកំព្រា (Orphan) |
| 10 | Reject ឈ្មោះមាន `..` `/` `\` ពេលមើល/លុប | Path Traversal តាម URL |

---

## 📦 1. Dependency (pom.xml)
````xml
<!-- Web (Spring Boot 3.x: spring-boot-starter-web | Spring Boot 4.x: spring-boot-starter-webmvc) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- JPA + Database Driver (ឧ. PostgreSQL) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- Lombok (@RequiredArgsConstructor, @Builder ...) -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
````
> 📝 `MultipartFile` និង `ImageIO` មានស្រាប់ (មកពី Spring Web និង JDK) មិនចាំបាច់ដាក់ Library បន្ថែមទេ។

---

## ⚙️ 2. application.properties
````properties
# ================================== Size & Multipart ==================================
# បើកការទទួលឯកសារ (Multipart)
spring.servlet.multipart.enabled=true
# ទំហំអតិបរមារបស់ ឯកសារនីមួយៗ
spring.servlet.multipart.max-file-size=5MB
# ទំហំអតិបរមារបស់ Request ទាំងមូល (ឯកសារច្រើន + Field)
spring.servlet.multipart.max-request-size=10MB
# ឯកសារធំជាង 2MB ត្រូវសរសេរចូល Disk (តូចជាងនេះរក្សាក្នុង RAM)
spring.servlet.multipart.file-size-threshold=2MB
# ================================== Tomcat Multipart / Request Tuning ==================================
# Tomcat ព្រមអានចោលអតិបរមា 5MB ពេល Request ត្រូវបដិសេធ (កុំឱ្យ Connection ដាច់)
server.tomcat.max-swallow-size=5MB
# ទំហំ Header អតិបរមា
server.max-http-request-header-size=8KB
# ================================== Logging ==================================
# កម្រិត Log របស់ Package យើង
logging.level.com.example.FileUpload01_demo=INFO
# ================================== File Storage ==================================
# Folder រក្សាឯកសារ (Property ផ្ទាល់ខ្លួន អានដោយ FileConfig)
app.file.upload-dir=D:\\JavaSpring\\FileUpload\\FileUpload01_demo\\FileUpload01_demo\\src\\image
````

| Property | ន័យ |
| :--- | :--- |
| `multipart.enabled` | បើកការទទួល Multipart |
| `multipart.max-file-size` | ទំហំអតិបរមារបស់ **ឯកសារនីមួយៗ** |
| `multipart.max-request-size` | ទំហំអតិបរមារបស់ **Request ទាំងមូល** |
| `multipart.file-size-threshold` | ធំជាងនេះ Spring សរសេរចូល Disk ជំនួស RAM |
| `tomcat.max-swallow-size` | ចំនួន Byte ដែល Tomcat ព្រមអានចោល ពេល Request ត្រូវបដិសេធ (ឧ. ធំពេក) |
| `max-http-request-header-size` | ទំហំ Header អតិបរមា |
| `app.file.upload-dir` | **Folder រក្សាឯកសារ** (Property ផ្ទាល់ខ្លួន អាន ដោយ `FileConfig`) |

> ⚠️ **ចំណាំ៖** `\\` ក្នុង Path Windows ជា Escape របស់ `.properties` (`\\` = `\`)។ ប្រើ `/` ក៏បាន (`D:/JavaSpring/...`)។
> 💡 **Production** កុំដាក់ Path ពេញក្នុង Code។ ប្រើ Environment Variable៖ `app.file.upload-dir=${UPLOAD_DIR:./uploads}`
> 📝 ទំហំ 5MB ត្រូវបានកំណត់ ២ កន្លែង (`max-file-size` និង `MAX_FILE_SIZE` ក្នុង `FileService`)។ បើប្តូរ ត្រូវប្តូរទាំងពីរ។

---

## 🧱 3. Entity / DTO / Repository
> 📝 ផ្នែកនេះ **មិនមាន** ក្នុងឯកសារដែលអ្នកផ្តល់ឱ្យ។ ខ្ញុំ **សន្និដ្ឋាន** ពីរបៀបដែល `UserService` ហៅវា (`builder()`, `getUserName()`, `existsByUserName()`)។ សូមប្រៀបធៀបនឹង Code ពិតរបស់អ្នក។

### 🧱 Entity
````java
@Entity
@Table(name = "users")            // "user" ជាពាក្យរក្សាទុកក្នុង PostgreSQL ដូច្នេះប្រើ "users"
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class UsersEntity {

    // Primary Key (Auto Increment)
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // ឈ្មោះអ្នកប្រើ: មិនអាចទទេ និងមិនស្ទួន (Unique Constraint ក្នុង DB)
    @Column(nullable = false, unique = true)
    private String userName;

    // រក្សាតែ "ឈ្មោះឯកសារ" (ឧ. 3f2a...e1.png) មិនមែន Path ពេញ
    private String avatar;
}
````

### 📨 DTO
````java
// 📥 Request (Multipart Form: @ModelAttribute ត្រូវការ Setter)
@Getter
@Setter
@NoArgsConstructor
public class UsersRequest {
    // ឈ្មោះ Field ត្រូវត្រូវនឹងឈ្មោះក្នុង Form (-F "userName=...")
    private String userName;
}
````
````java
// 📤 Response
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class UserResponse {
    private Long id;
    private String userName;
    // ឈ្មោះឯកសារ Avatar (null បើមិនបានផ្ញើរូប)
    private String avatar;
}
````

### 🗄️ Repository
````java
public interface UserRepo extends JpaRepository<UsersEntity, Long> {
    // ពិនិត្យថាមាន userName នេះរួចហើយឬនៅ (Spring Data បង្កើត Query ឱ្យពីឈ្មោះ Method)
    boolean existsByUserName(String userName);
}
````

---

## 🔧 4. FileConfig
ពិនិត្យ និងបង្កើត Folder រក្សាឯកសារពេលចាប់ផ្តើម, ផ្តល់ `Path` ជា Bean (ឱ្យ `FileService` ប្រើ) និងបង្ហាញឯកសារតាម URL `/images/**`។

````java
package com.example.FileUpload01_demo.config;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.CacheControl;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.concurrent.TimeUnit;

@Configuration
public class FileConfig implements WebMvcConfigurer {

    // Path Folder រក្សាឯកសារ (Absolute + Normalize)
    private final Path uploadDir;

    // ទទួលតម្លៃ app.file.upload-dir ពី application.properties
    public FileConfig(@Value("${app.file.upload-dir}") String uploadDirProp) {
        // Property ត្រូវតែមានតម្លៃ (បើមិនដូច្នោះ App មិនចាប់ផ្តើម)
        if (uploadDirProp == null || uploadDirProp.isBlank()) {
            throw new IllegalStateException("Property 'app.file.upload-dir' must not be empty");
        }
        // បម្លែងជា Path ពេញ ហើយ normalize
        this.uploadDir = Paths.get(uploadDirProp).toAbsolutePath().normalize();
    }

    // ដំណើរការម្តងពេល Bean ត្រូវបានបង្កើត: ត្រៀម Folder
    @PostConstruct
    public void initUploadDir() {
        try {
            // បង្កើត Folder (រួមទាំង Parent) បើមិនទាន់មាន
            Files.createDirectories(this.uploadDir);
            if (!Files.isDirectory(this.uploadDir)) {
                throw new IllegalStateException("Upload path is not a directory: " + this.uploadDir);
            }
        } catch (IOException ex) {
            throw new IllegalStateException("Could not initialize upload directory: " + this.uploadDir, ex);
        }
    }

    // ផ្តល់ Path ជា Bean ឱ្យ FileService ប្រើ (Inject តាម Constructor)
    @Bean
    public Path fileStorageLocation() {
        return this.uploadDir;
    }

    // កំណត់ URL ដែលបង្ហាញឯកសារត្រង់ៗ
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // បម្លែងទៅ URI (file:///...)
        String location = uploadDir.toUri().toString();
        // Location ត្រូវបញ្ចប់ដោយ "/"
        if (!location.endsWith("/")) {
            location = location + "/";
        }

        // URL /images/** ➜ ឯកសារក្នុង Folder (Cache 7 ថ្ងៃ)
        registry.addResourceHandler("/images/**")
                .addResourceLocations(location)
                .setCacheControl(CacheControl.maxAge(7, TimeUnit.DAYS).cachePublic());
    }
}
````

| ផ្នែក | ការងារ |
| :--- | :--- |
| `@Value("${app.file.upload-dir}")` | អាន Path ពី `application.properties` |
| `@PostConstruct initUploadDir()` | បង្កើត Folder បើមិនទាន់មាន (Fail ភ្លាម បើបង្កើតមិនបាន) |
| `@Bean fileStorageLocation()` | ផ្តល់ `Path` ទៅ `FileService` |
| `addResourceHandlers` | Map `/images/**` ➜ Folder ក្នុង Disk (Cache 7 ថ្ងៃ) |

> 💡 ឯកសារអាចមើលបាន ២ ផ្លូវ៖ `GET /images/{file}` (Static Resource ត្រង់ៗ មាន Cache) និង `GET /api/users/avatar/{file}` (តាម Controller ដែលពិនិត្យឈ្មោះ)។ គួរជ្រើសយកតែមួយ ដើម្បីងាយគ្រប់គ្រង។

---

## ⚙️ 5. FileService
បេះដូងនៃ Upload: ពិនិត្យ ➜ សរសេរ Temp ➜ Move។

````java
package com.example.FileUpload01_demo.service;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.io.Resource;
import org.springframework.core.io.UrlResource;
import org.springframework.stereotype.Service;
import org.springframework.util.StringUtils;
import org.springframework.web.multipart.MultipartFile;

import javax.imageio.ImageIO;
import javax.imageio.ImageReader;
import javax.imageio.stream.ImageInputStream;
import java.awt.image.BufferedImage;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.Iterator;
import java.util.List;
import java.util.Locale;
import java.util.Objects;
import java.util.UUID;

@Service
public class FileService {

    // Logger សម្រាប់កត់ត្រា
    private static final Logger log = LoggerFactory.getLogger(FileService.class);
    // Whitelist: ប្រភេទឯកសារដែលអនុញ្ញាត
    private static final List<String> ALLOWED_TYPES = List.of(
            "image/jpeg",
            "image/jpg",
            "image/png",
            "application/pdf"
    );
    // Magic Number របស់ PDF (PDF ពិតចាប់ផ្តើមដោយ "%PDF-")
    private static final byte[] PDF_MAGIC = "%PDF-".getBytes(StandardCharsets.US_ASCII);
    // ទំហំអតិបរមា 5MB (គិតជា Byte)
    private static final long MAX_FILE_SIZE = 5L * 1024 * 1024; // 5MB
    // ទំហំរូបអតិបរមា (ការពារ Image Bomb)
    private static final int MAX_WIDTH = 4096;
    private static final int MAX_HEIGHT = 4096;

    // Folder រក្សាឯកសារ (ទទួលពី FileConfig)
    private final Path storageDir;

    // Constructor: ទទួល Path ពី Bean ក្នុង FileConfig ហើយ normalize (លុប ./ ../)
    public FileService(Path fileStorageLocation) {
        this.storageDir = fileStorageLocation.toAbsolutePath().normalize();
    }

    // ប្រភេទឯកសារដែលគាំទ្រ ព្រមទាំង Extension និង MIME ស្តង់ដារ
    private enum MediaKind {
        JPEG("jpg", "image/jpeg"),
        PNG("png", "image/png"),
        PDF("pdf", "application/pdf");

        private final String extension;
        private final String canonicalMime;

        MediaKind(String extension, String canonicalMime) {
            this.extension = extension;
            this.canonicalMime = canonicalMime;
        }

        // បម្លែង Content-Type ទៅ MediaKind (មិនស្គាល់ ➜ Error)
        static MediaKind fromContentType(String contentType) {
            String normalized = contentType.toLowerCase(Locale.ROOT).trim();
            return switch (normalized) {
                case "image/jpeg", "image/jpg" -> JPEG;
                case "image/png" -> PNG;
                case "application/pdf" -> PDF;
                default -> throw new IllegalArgumentException("Unsupported file type: " + contentType);
            };
        }
    }

    // ========================================= 1. Upload File =========================================
    // Return ឈ្មោះឯកសារដែលបានរក្សា (UUID.extension)
    public String file_upload(MultipartFile file) {
        // ១. ពិនិត្យ: ត្រូវមានឯកសារ
        if (file == null || file.isEmpty()) {
            throw new IllegalArgumentException("File must not be empty");
        }

        // ២. ពិនិត្យ: ទំហំមិនលើសកំណត់
        if (file.getSize() > MAX_FILE_SIZE) {
            throw new IllegalArgumentException("File size exceeds maximum limit");
        }

        // ៣. ពិនិត្យ: Content-Type ត្រូវនៅក្នុង Whitelist
        // (Client ក្លែងបាន ដូច្នេះត្រូវពិនិត្យខ្លឹមសារពិតខាងក្រោមផងដែរ)
        String contentType = file.getContentType();
        if (contentType == null || !ALLOWED_TYPES.contains(contentType.toLowerCase(Locale.ROOT))) {
            throw new IllegalArgumentException("Unsupported file type: " + contentType);
        }

        // បម្លែងទៅ MediaKind
        MediaKind kind = MediaKind.fromContentType(contentType);

        // ៤. ឈ្មោះដើម: សម្អាត Path ហើយបដិសេធ ".." (Path Traversal)
        String rawName = Objects.requireNonNull(file.getOriginalFilename(), "Filename is missing");
        String originalFileName = StringUtils.cleanPath(rawName);
        if (originalFileName.contains("..")) {
            throw new IllegalArgumentException("Invalid file path: " + originalFileName);
        }

        // ៥. ពិនិត្យខ្លឹមសារពិត: រូប = Decode ជា BufferedImage, PDF = ពិនិត្យ Magic Number
        BufferedImage cleanImage = null;
        if (kind == MediaKind.JPEG || kind == MediaKind.PNG) {
            cleanImage = readAndValidateImage(file, kind.canonicalMime);
        } else {
            validatePdfHeader(file);
        }

        // ៦. ប្តូរឈ្មោះជា UUID (មិនប្រើឈ្មោះរបស់ User)
        String uniqueFileName = UUID.randomUUID() + "." + kind.extension;
        // Temp File: សរសេរទុកមុន ហើយ Move ពេលជោគជ័យ (ការពារឯកសារពាក់កណ្តាល)
        Path tempFile = null;

        try {
            // ត្រូវប្រាកដថា Folder មាន ហើយយក Path ពិត
            Path realStorageDir = ensureStorageDir();
            // ទីតាំងចុងក្រោយរបស់ឯកសារ
            Path targetPath = realStorageDir.resolve(uniqueFileName).normalize();
            // ការពារ Path Traversal: ត្រូវនៅក្នុង Folder ប៉ុណ្ណោះ
            if (!targetPath.startsWith(realStorageDir) || targetPath.equals(realStorageDir)) {
                throw new SecurityException("Access denied outside storage directory");
            }

            // បង្កើត Temp File ក្នុង Folder ដូចគ្នា (ដើម្បីឱ្យ Atomic Move ដំណើរការ)
            tempFile = Files.createTempFile(realStorageDir, "upload-", ".tmp");
            // សរសេរខ្លឹមសារចូល Temp File
            try (OutputStream out = Files.newOutputStream(tempFile, StandardOpenOption.WRITE)) {
                if (kind == MediaKind.JPEG || kind == MediaKind.PNG) {
                    // Re-encode រូប (លុប Metadata/Code ដែលលាក់ក្នុងរូប)
                    boolean written = ImageIO.write(cleanImage, kind.extension, out);
                    if (!written) {
                        throw new IllegalStateException("No writer available for format: " + kind.extension);
                    }
                } else {
                    // PDF: ចម្លងដូចដើម (បន្ទាប់ពីពិនិត្យ Magic Number រួច)
                    try (InputStream in = file.getInputStream()) {
                        in.transferTo(out);
                    }
                }
            }

            // Move Temp ➜ ឈ្មោះចុងក្រោយ (Atomic)
            moveAtomicallyWithFallback(tempFile, targetPath);
            // Move ជោគជ័យ ➜ កំណត់ null ដើម្បីឱ្យ finally មិនលុប
            tempFile = null;

            log.info("Stored {} safely: {}", kind.name(), uniqueFileName);
            return uniqueFileName;
        } catch (IllegalArgumentException | SecurityException ex) {
        // កំហុសពី User/សុវត្ថិភាព: Throw ត្រឡប់ដូចដើម (មិនគ្របដោយ RuntimeException)
            throw ex;
        } catch (Exception ex) {
        // កំហុសផ្សេងៗ (IO ...) ➜ ចុះ Log ហើយ Throw RuntimeException
            log.error("Failed to upload file: {}", uniqueFileName, ex);
            throw new RuntimeException("Could not store file " + uniqueFileName, ex);
        } finally {
        // ជានិច្ចកាល: បើ Temp File នៅមាន (មានបញ្ហា) ➜ លុបចោល
            if (tempFile != null) {
                try {
                    Files.deleteIfExists(tempFile);
                } catch (IOException cleanupEx) {
                    log.warn("Failed to clean up temp file: {}", tempFile, cleanupEx);
                }
            }
        }
    }

    // ========================================= 2. Show on the Browser =========================================
    // Return Resource សម្រាប់បង្ហាញ (ឧ. ក្នុង Browser)
    public Resource loadFileResource(String fileName) throws NoSuchFileException {
        // រកឯកសារដោយសុវត្ថិភាព (ពិនិត្យឈ្មោះ, Path, ត្រូវមានពិត)
        Path targetPath = resolveSafeExistingFile(fileName);

        try {
            // បម្លែង Path ទៅ Resource
            Resource resource = new UrlResource(targetPath.toUri());
            // ត្រូវតែមាន និងអានបាន
            if (!resource.exists() || !resource.isReadable()) {
                throw new NoSuchFileException("File not found or not readable: " + fileName);
            }
            return resource;
        } catch (NoSuchFileException ex) {
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to load file resource: {}", fileName, ex);
            throw new RuntimeException("Could not load file " + fileName, ex);
        }
    }

    // ========================================= 3. Delete File =========================================
    // លុបឯកសារ; Return សារជោគជ័យ
    public String deleteFile(String fileName) throws NoSuchFileException {
        // រកឯកសារដោយសុវត្ថិភាព មុនលុប
        Path targetPath = resolveSafeExistingFile(fileName);

        try {
            // លុប (false = ឯកសារមិនមាន)
            boolean deleted = Files.deleteIfExists(targetPath);
            if (!deleted) {
                throw new NoSuchFileException("File not found: " + fileName);
            }
            log.info("Deleted file: {}", targetPath);
            return "File deleted successfully: " + targetPath.getFileName();
        } catch (NoSuchFileException ex) {
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to delete file: {}", fileName, ex);
            throw new RuntimeException("Could not delete file " + fileName, ex);
        }
    }

//    ========================================= 4. Validate File =========================================
    // ពិនិត្យ Byte ដំបូងត្រូវជា "%PDF-"
    private void validatePdfHeader(MultipartFile file) {
        try (InputStream in = file.getInputStream()) {
            // អាន Byte ដំបូង
            byte[] header = in.readNBytes(PDF_MAGIC.length);
            // ខ្លីពេក ➜ មិនមែន PDF
            if (header.length < PDF_MAGIC.length) {
                throw new IllegalArgumentException("Invalid PDF file");
            }
            // ប្រៀបធៀបម្តង Byte
            for (int i = 0; i < PDF_MAGIC.length; i++) {
                if (header[i] != PDF_MAGIC[i]) {
                    throw new IllegalArgumentException("Invalid PDF signature");
                }
            }
        } catch (IllegalArgumentException ex) {
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to validate PDF header", ex);
            throw new RuntimeException("Could not inspect uploaded PDF", ex);
        }
    }

//    ========================================= 5. Move Atomically With Fallback =========================================
    // Move ជា Atomic; បើប្រព័ន្ធមិនគាំទ្រ ➜ Move ធម្មតា
    private void moveAtomicallyWithFallback(Path source, Path target) throws IOException {
        try {
            // Atomic: ទាំងស្រុង ឬមិនទាន់ (គ្មានឯកសារពាក់កណ្តាល)
            Files.move(source, target, StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE);
        } catch (AtomicMoveNotSupportedException ex) {
        // Fallback: Move ធម្មតា
            log.debug("ATOMIC_MOVE not supported, falling back to REPLACE_EXISTING for {}", target);
            Files.move(source, target, StandardCopyOption.REPLACE_EXISTING);
        }
    }

//    ========================================= 6. Read and Validate Image =========================================
    // អាន និងផ្ទៀងផ្ទាត់រូប; Return BufferedImage ស្អាត
    private BufferedImage readAndValidateImage(MultipartFile file, String expectedMime) {
        try (InputStream in = file.getInputStream();
             ImageInputStream iis = ImageIO.createImageInputStream(in)) {

            // Stream មិនត្រឹមត្រូវ
            if (iis == null) {
                throw new IllegalArgumentException("Invalid image stream");
            }

            // រក Reader ដែលស្គាល់ទម្រង់រូបនេះ (គ្មាន ➜ មិនមែនរូប)
            Iterator<ImageReader> readers = ImageIO.getImageReaders(iis);
            if (!readers.hasNext()) {
                throw new IllegalArgumentException("Invalid image format");
            }

            // យក Reader ដំបូង
            ImageReader reader = readers.next();
            try {
                // ភ្ជាប់ Stream (seekForwardOnly, ignoreMetadata)
                reader.setInput(iis, true, true);
                // ទម្រង់ពិតរបស់រូប (ពីខ្លឹមសារ មិនមែនពី Header ដែលក្លែងបាន)
                String formatName = reader.getFormatName().toLowerCase(Locale.ROOT);
                // ទម្រង់ពិតត្រូវតែត្រូវនឹង Content-Type ដែលប្រកាស
                boolean matchesExpected = switch (expectedMime) {
                    case "image/jpeg" -> formatName.equals("jpeg") || formatName.equals("jpg");
                    case "image/png" -> formatName.equals("png");
                    default -> false;
                };
                // មិនត្រូវ ➜ ឯកសារក្លែងក្លាយ
                if (!matchesExpected) {
                    throw new IllegalArgumentException("File content does not match declared type: " + expectedMime);
                }

                // អានទំហំ (មិនទាន់ Decode ពេញ ➜ សន្សំ Memory)
                int width = reader.getWidth(0);
                int height = reader.getHeight(0);

                // ទំហំលើសកំណត់ ➜ ការពារ Image Bomb
                if (width <= 0 || height <= 0 || width > MAX_WIDTH || height > MAX_HEIGHT) {
                    throw new IllegalArgumentException(
                            "Image dimensions out of allowed range (" + width + "x" + height + ")"
                    );
                }

                // Decode រូបពេញ
                BufferedImage image = reader.read(0);
                if (image == null) {
                    throw new IllegalArgumentException("Could not decode image");
                }
                return image;
            } finally {
                // ដោះ Resource របស់ Reader (ធ្វើជានិច្ចក្នុង finally)
                reader.dispose();
            }
        } catch (IllegalArgumentException ex) {
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to validate image", ex);
            throw new RuntimeException("Could not inspect uploaded file", ex);
        }
    }

//    ========================================= 7. Ensure Storage Dir =========================================
    // បង្កើត Folder បើមិនទាន់មាន ហើយ Return Path ពិត (toRealPath)
    private Path ensureStorageDir() throws IOException {
        Files.createDirectories(storageDir);
        if (!Files.isDirectory(storageDir)) {
            throw new IOException("Storage path is not a directory: " + storageDir);
        }
        return storageDir.toRealPath();
    }

//    ========================================= 8. Resolve Safe Existing File =========================================
    // បកប្រែឈ្មោះឯកសារទៅ Path ដោយសុវត្ថិភាព (ត្រូវមានពិត ហើយនៅក្នុង Folder)
    private Path resolveSafeExistingFile(String fileName) throws NoSuchFileException {
        if (fileName == null || fileName.isBlank()) {
            throw new IllegalArgumentException("File name must not be empty");
        }

        // បដិសេធឈ្មោះដែលមាន ".." "/" "\" (Path Traversal)
        String cleanName = StringUtils.cleanPath(fileName);
        if (cleanName.contains("..") || cleanName.contains("/") || cleanName.contains("\\")) {
            throw new IllegalArgumentException("Invalid file name: " + fileName);
        }

        try {
            Path realStorageDir = ensureStorageDir();
            // Path បេក្ខជន ក្នុង Folder
            Path candidate = realStorageDir.resolve(cleanName).normalize();
            if (!candidate.startsWith(realStorageDir) || candidate.equals(realStorageDir)) {
                throw new SecurityException("Access denied outside storage directory");
            }

            // ត្រូវតែជាឯកសារធម្មតា (មិនតាម Symbolic Link)
            if (!Files.exists(candidate, LinkOption.NOFOLLOW_LINKS)
                    || !Files.isRegularFile(candidate, LinkOption.NOFOLLOW_LINKS)) {
                throw new NoSuchFileException("File not found: " + fileName);
            }

            // ពិនិត្យម្តងទៀតបន្ទាប់ពីដោះ Symlink ថានៅក្នុង Folder ដែរ
            Path realFile = candidate.toRealPath();
            if (!realFile.startsWith(realStorageDir) || realFile.equals(realStorageDir)) {
                throw new SecurityException("Access denied outside storage directory");
            }

            return realFile;
        } catch (NoSuchFileException | IllegalArgumentException | SecurityException ex) {
        // Throw ត្រឡប់ដូចដើម
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to resolve file path: {}", fileName, ex);
            throw new RuntimeException("Could not resolve file " + fileName, ex);
        }
    }
}
````

### 🔄 លំហូរ `file_upload()`
````
១. ពិនិត្យ  file មិនទទេ? ទំហំ ≤ 5MB? Content-Type ក្នុង Whitelist?
២. ពិនិត្យ  ឈ្មោះដើមមិនមាន ".."
៣. ពិនិត្យ  ខ្លឹមសារពិត:
            រូប  → Decode ដោយ ImageIO, ត្រូវនឹងប្រភេទ, ទំហំ ≤ 4096×4096
            PDF  → ចាប់ផ្តើមដោយ "%PDF-"
៤. បង្កើត  ឈ្មោះ UUID.extension
៥. សរសេរ   ទៅ Temp File ក្នុង Folder (រូប = Re-encode, PDF = Copy)
៦. Move    Temp ➜ ឈ្មោះចុងក្រោយ (Atomic)
៧. Return  ឈ្មោះឯកសារ
````

### 🧭 ម៉ូដែល Exception
| Exception | ពេលណា |
| :--- | :--- |
| `IllegalArgumentException` | ទិន្នន័យពី User មិនត្រឹមត្រូវ (គួរជា 400) |
| `SecurityException` | ព្យាយាមចូលក្រៅ Folder (គួរជា 403) |
| `NoSuchFileException` | រកឯកសារមិនឃើញ (គួរជា 404) |
| `RuntimeException` | កំហុសរបស់ Server (500) |

---

## ⚙️ 6. UserService
````java
package com.example.FileUpload01_demo.service;

import com.example.FileUpload01_demo.dto.UserResponse;
import com.example.FileUpload01_demo.dto.UsersRequest;
import com.example.FileUpload01_demo.model.UsersEntity;
import com.example.FileUpload01_demo.repository.UserRepo;
import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.multipart.MultipartFile;

@Service
@RequiredArgsConstructor
public class UserService {

    // Logger សម្រាប់កត់ត្រា
    private static final Logger log = LoggerFactory.getLogger(UserService.class);

    // Repository ទៅ Database
    private final UserRepo userRepo;
    // Service រក្សា/លុបឯកសារ
    private final FileService fileService;

    // បង្កើត User ថ្មី (+ Avatar ជាជម្រើស)
    public UserResponse create(UsersRequest request, MultipartFile file) {
        // ១. ពិនិត្យ userName ស្ទួន (មុនរក្សាឯកសារ ដើម្បីកុំឱ្យចំណាយទទេ)
        if (userRepo.existsByUserName(request.getUserName())) {
            throw new IllegalArgumentException("Username already exists: " + request.getUserName());
        }

        // ២. រក្សា Avatar (បើមាន): ឈ្មោះឯកសារ UUID ឬ null
        String storedAvatar = null;
        if (file != null && !file.isEmpty()) {
            storedAvatar = fileService.file_upload(file);
        }

        // ៣. រក្សា User ក្នុង DB
        try {
            // បង្កើត Entity ជាមួយ Builder
            UsersEntity usersEntity = UsersEntity.builder()
                    .userName(request.getUserName())
                    .avatar(storedAvatar)
                    .build();

            // រក្សាចូល DB (ទទួលបាន id)
            UsersEntity savedUser = userRepo.save(usersEntity);

            // បម្លែង Entity ➜ Response DTO
            return UserResponse.builder()
                    .id(savedUser.getId())
                    .userName(savedUser.getUserName())
                    .avatar(savedUser.getAvatar())
                    .build();
        } catch (Exception ex) {
        // ៤. រក្សា DB បរាជ័យ ➜ លុបឯកសារដែលទើបរក្សា (កុំឱ្យមានឯកសារកំព្រា)
            if (storedAvatar != null) {
                try {
                    fileService.deleteFile(storedAvatar);
                } catch (Exception cleanupEx) {
                    log.warn("Failed to clean up orphan avatar {} after save error", storedAvatar, cleanupEx);
                }
            }
            // Throw ត្រឡប់ឱ្យ Caller (Controller) ដោះស្រាយ
            throw ex;
        }
    }
}
````
> ⚠️ **ចំណាំ៖** ក្នុងឯកសារដែលអ្នកផ្ញើមក Class `UserService` **ខ្វះ `}` បិទ Class**។ ខ្ញុំបានបន្ថែម `}` មួយនៅចុងប៉ុណ្ណោះ (គ្មានកែអ្វីផ្សេង)។

### 🔄 លំហូរ `create()`
១. ពិនិត្យ `userName` ស្ទួន ➜ បើមាន Throw `IllegalArgumentException`
២. បើមានឯកសារ ➜ `fileService.file_upload()` ➜ ទទួលឈ្មោះ UUID
៣. រក្សា User ក្នុង DB ជាមួយឈ្មោះ Avatar
៤. បើរក្សា DB បរាជ័យ ➜ **លុបឯកសារវិញ** (កុំឱ្យមានឯកសារកំព្រា) ហើយ Throw Exception ត្រឡប់

---

## 🎮 7. UserController
````java
package com.example.FileUpload01_demo.controller;

import com.example.FileUpload01_demo.dto.UserResponse;
import com.example.FileUpload01_demo.dto.UsersRequest;
import com.example.FileUpload01_demo.service.FileService;
import com.example.FileUpload01_demo.service.UserService;
import lombok.RequiredArgsConstructor;
import org.springframework.core.io.Resource;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.nio.file.NoSuchFileException;

@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    // Service ដំណើរការ User
    private final UserService userService;
    // Service ឯកសារ (មើល/លុប Avatar)
    private final FileService fileService;

    // POST /api/users: ទទួល Multipart (userName + file)
    // @ModelAttribute = ចងទិន្នន័យ Form Field | @RequestPart = ទទួលឯកសារ (មិនបញ្ជូនក៏បាន)
    @PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<UserResponse> createUser(
            @ModelAttribute UsersRequest request,
            @RequestPart(value = "file", required = false) MultipartFile file) {
        // បង្កើត User
        UserResponse response = userService.create(request, file);
        // ត្រឡប់ 201 Created
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    // GET: មើល Avatar ({fileName:.+} រក្សា Extension ឧ. .png)
    @GetMapping("/avatar/{fileName:.+}")
    public ResponseEntity<Resource> viewAvatar(@PathVariable String fileName) throws NoSuchFileException {
        // ផ្ទុកឯកសារ (ឆ្លងកាត់ការពិនិត្យសុវត្ថិភាព)
        Resource resource = fileService.loadFileResource(fileName);
        // កំណត់ Content-Type តាម Extension
        MediaType mediaType = resolveMediaType(fileName);

        // ត្រឡប់ 200 ជាមួយ Content-Type ត្រឹមត្រូវ (Browser បង្ហាញរូបបាន)
        return ResponseEntity.ok()
                .contentType(mediaType)
                .body(resource);
    }

    // DELETE: លុប Avatar
    @DeleteMapping("/avatar/{fileName:.+}")
    public ResponseEntity<String> deleteAvatar(@PathVariable String fileName) throws NoSuchFileException {
        // លុបឯកសារ
        String message = fileService.deleteFile(fileName);
        return ResponseEntity.ok(message);
    }

    // កំណត់ MediaType ពីឈ្មោះឯកសារ (លំនាំដើម JPEG)
    private MediaType resolveMediaType(String fileName) {
        String lower = fileName.toLowerCase();
        if (lower.endsWith(".png")) {
            return MediaType.IMAGE_PNG;
        }
        if (lower.endsWith(".pdf")) {
            return MediaType.APPLICATION_PDF;
        }
        return MediaType.IMAGE_JPEG;
    }
}
````

| Annotation | ន័យ |
| :--- | :--- |
| `consumes = MULTIPART_FORM_DATA_VALUE` | Endpoint នេះទទួលតែ Multipart |
| `@ModelAttribute UsersRequest` | ចងទិន្នន័យ Form Field (`userName`) ទៅ Object |
| `@RequestPart("file")` | ទទួលឯកសារ (`required = false` = ជាជម្រើស) |
| `{fileName:.+}` | ឱ្យ Spring រក្សា `.png` ក្នុងឈ្មោះ (មិនកាត់ Extension) |

---

## 🚨 8. GlobalExceptionHandler (ជម្រើស ប៉ុន្តែគួរមាន)
> 📝 ក្នុង Code ដែលអ្នកផ្ញើ **មិនមាន** Handler ចាប់ Exception ដូច្នេះ `IllegalArgumentException`, `NoSuchFileException`, `SecurityException` នឹងត្រូវបានត្រឡប់ជា **500** ទាំងអស់។ Handler ខាងក្រោមជាឧទាហរណ៍ (ខ្ញុំបន្ថែម មិនមែនពី Code របស់អ្នក)។

````java
// ចាប់ Exception ពី Controller គ្រប់ទីកន្លែង ហើយត្រឡប់ Status ត្រឹមត្រូវ (ProblemDetail = RFC 9457)
@RestControllerAdvice
public class GlobalExceptionHandler {

    // ទិន្នន័យពី User មិនត្រឹមត្រូវ ➜ 400
    @ExceptionHandler(IllegalArgumentException.class)
    public ProblemDetail badRequest(IllegalArgumentException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, e.getMessage());
    }

    // រកឯកសារមិនឃើញ ➜ 404
    @ExceptionHandler(NoSuchFileException.class)
    public ProblemDetail notFound(NoSuchFileException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    // ព្យាយាមចូលក្រៅ Folder ➜ 403 (មិនបង្ហាញព័ត៌មានលម្អិត)
    @ExceptionHandler(SecurityException.class)
    public ProblemDetail forbidden(SecurityException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.FORBIDDEN, "Access denied");
    }
}
````

---

## 🗂️ 9. API Endpoints
| Method | URL | ការងារ | Body |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/users` | បង្កើត User (+ Avatar ជាជម្រើស) | `multipart/form-data`: `userName`, `file` |
| `GET` | `/api/users/avatar/{fileName}` | មើល Avatar | - |
| `DELETE` | `/api/users/avatar/{fileName}` | លុប Avatar | - |
| `GET` | `/images/{fileName}` | មើលរូបតាម Static Resource | - |

---

## 🧪 10. Test
> 📝 ខ្ញុំ **មិនបាន Run** គម្រោងនេះទេ ដូច្នេះលទ្ធផលខាងក្រោមជា **លទ្ធផលដែលរំពឹងទុក**។ Status Code នៃករណីបរាជ័យ ពឹងលើ `GlobalExceptionHandler` (ចំណុច 8)។ បើគ្មានវា ទាំងអស់ជា `500`។

### ✅ 10.1. បង្កើត User ជាមួយ Avatar
````bash
curl -X POST http://localhost:8080/api/users \
  -F "userName=sok" \
  -F "file=@avatar.png"
````
**Response `201 Created`:**
````json
{ "id": 1, "userName": "sok", "avatar": "3f2a9c1e-....png" }
````
ឯកសារត្រូវបានរក្សាក្នុង Folder `app.file.upload-dir` ដោយឈ្មោះ UUID។

### ✅ 10.2. បង្កើត User គ្មាន Avatar
````bash
curl -X POST http://localhost:8080/api/users -F "userName=dara"
````
**Response `201`:** `{ "id": 2, "userName": "dara", "avatar": null }`

### ✅ 10.3. មើល Avatar
````bash
curl -o out.png http://localhost:8080/api/users/avatar/3f2a9c1e-....png
````
ឬបើក URL ក្នុង Browser។ **Response `200`** `Content-Type: image/png`។

### ✅ 10.4. លុប Avatar
````bash
curl -X DELETE http://localhost:8080/api/users/avatar/3f2a9c1e-....png
````
**Response `200`:** `File deleted successfully: 3f2a9c1e-....png`

### ❌ 10.5. ករណីបរាជ័យ
| ករណី | សាកល្បង | លទ្ធផលរំពឹងទុក (មាន Handler) |
| :--- | :--- | :--- |
| `userName` ស្ទួន | POST `userName=sok` ម្តងទៀត | `400` `Username already exists: sok` |
| ឯកសារទទេ | `-F "file=@empty.png"` | `400` (ឯកសារទទេ) |
| ឯកសារធំជាង 5MB | `-F "file=@big.png"` | `413` (Spring បដិសេធមុនដល់ Controller) |
| ប្រភេទមិនអនុញ្ញាត | `-F "file=@note.txt"` | `400` `Unsupported file type: text/plain` |
| ឯកសារក្លែងក្លាយ | ប្តូរឈ្មោះ `fake.txt` ជា `fake.png` | `400` `Invalid image format` |
| PDF ក្លែងក្លាយ | `fake.pdf` ដែលមិនចាប់ផ្តើមដោយ `%PDF-` | `400` `Invalid PDF signature` |
| រូបធំជាង 4096×4096 | រូប 5000×5000 (ទំហំ File តូច) | `400` `Image dimensions out of allowed range` |
| មើលឯកសារមិនមាន | `/avatar/abc.png` | `404` |
| Path Traversal | `/avatar/..%2F..%2Fpom.xml` | បដិសេធ (`400`) ជាមួយឈ្មោះមាន `..` ឬ `/` |

> 💡 រកមើលក្នុង Folder `upload-dir` ក្រោយ Test ថាមិនមានឯកសារ `upload-*.tmp` ជាប់ (Temp File ត្រូវបានលុបជានិច្ច)។

---

## 💡 11. ចំណាំ និងការកែលម្អ
- 🗑️ **Re-encode រូប** លុប Metadata (EXIF, GPS) ជាអត្ថប្រយោជន៍ផ្នែកឯកជនភាព ប៉ុន្តែ JPEG ត្រូវ Compress ម្តងទៀត (គុណភាពអាចថយបន្តិច)។
- 🚫 **កុំទុកចិត្ត `Content-Type` ពី Client** (ក្លែងបាន)។ Code នេះពិនិត្យខ្លឹមសារពិតរួចហើយ ជាចំណុចល្អ។
- ⚖️ **Race Condition:** ពិនិត្យ `existsByUserName` រួចរក្សា មិនធានា Unique ពេលមាន Request ព្រមគ្នា។ គួរមាន **Unique Constraint** ក្នុង DB (`unique = true`) ហើយចាប់ `DataIntegrityViolationException`។
- ✅ **Validation:** បន្ថែម `@NotBlank` លើ `userName` និង `@Valid` ក្នុង Controller។
- 🧾 **ឈ្មោះ Method `file_upload`** ជា snake_case ។ ស្តង់ដារ Java ប្រើ camelCase (`uploadFile`)។
- 🛡️ **Header សុវត្ថិភាព:** ពេលបម្រើឯកសារ ដាក់ `X-Content-Type-Options: nosniff`។ សម្រាប់ PDF ពិចារណា `Content-Disposition`។
- ☁️ **ឯកសារច្រើន/ប្រើជាមួយ Server ច្រើនគ្រឿង:** Disk ក្នុងម៉ាស៊ីនមិនចែករំលែក។ ប្រើ **Object Storage** (S3, MinIO) ឬ Shared Volume។
- 🐳 **Docker:** ត្រូវ Mount Volume ទៅ `upload-dir` បើមិនដូច្នោះឯកសារបាត់ពេលលុប Container។
- 🦠 **Production:** ពិចារណាស្កេនមេរោគ (ClamAV) សម្រាប់ឯកសារដែលអ្នកប្រើផ្ទុកឡើង។
