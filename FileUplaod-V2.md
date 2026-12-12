# 1. CustomerConfig.java
```java
package com.example.FileUpload01_demo.config;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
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
public class CustomerConfig implements WebMvcConfigurer {

    // Path ពេញលេញរបស់ folder រក្សាឯកសារ (បាន normalize ហើយ)
    private final Path uploadDir;

    // Constructor: អាន path ពី application.properties (default: "uploads") ហើយពិនិត្យកុំឲ្យទទេ
    public CustomerConfig(@Value("${app.file.upload-dir:uploads}") String uploadDirProp) {
        if (uploadDirProp == null || uploadDirProp.isBlank()) {
            throw new IllegalArgumentException("app.file.upload-dir must not be blank");
        }
        // ប្ដូរទៅជា absolute path និងលុប "./" ឬ "../"
        this.uploadDir = Paths.get(uploadDirProp).toAbsolutePath().normalize();
    }

    // ដំណើរការបន្ទាប់ពីបង្កើត bean រួច ដើម្បីបង្កើត folder រក្សាឯកសារឲ្យរួចជាស្រេច
    @PostConstruct
    public void initUploadDir() {
        try {
            // បង្កើត folder និង parent folder បើមិនទាន់មាន
            Files.createDirectories(this.uploadDir);
            // ធានាថា path នោះពិតជា folder (មិនមែន file ធម្មតា)
            if (!Files.isDirectory(this.uploadDir)) {
                throw new IllegalStateException("Upload path is not a directory: " + this.uploadDir);
            }
        } catch (IOException ex) {
            throw new IllegalStateException("Could not initialize upload directory: " + this.uploadDir, ex);
        }
    }

    // Map URL "/files/**" ឲ្យបង្ហាញឯកសារពី folder uploads ដោយផ្ទាល់ និងកំណត់ cache 30 ថ្ងៃ
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        String location = uploadDir.toUri().toString();
        // ត្រូវបញ្ចប់ដោយ "/" ដើម្បីឲ្យ Spring map folder ត្រឹមត្រូវ
        if (!location.endsWith("/")) {
            location = location + "/";
        }

        registry.addResourceHandler("/files/**")
                .addResourceLocations(location)
                .setCacheControl(CacheControl.maxAge(30, TimeUnit.DAYS).cachePublic());
    }
}
```
---
# 2. FileService.java
```java
package com.example.FileUpload01_demo.service;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.util.StringUtils;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.nio.file.*;
import java.util.Locale;
import java.util.Set;
import java.util.UUID;

@Service
public class FileService {

    // បញ្ជី Extension ដែលអនុញ្ញាត (Allow-list)
    private static final Set<String> ALLOWED_EXTENSIONS = Set.of("jpg", "jpeg", "png", "pdf");

    // បញ្ជី Content-Type (MIME) ដែលអនុញ្ញាត
    private static final Set<String> ALLOWED_CONTENT_TYPES = Set.of(
            "image/jpeg",
            "image/png",
            "application/pdf"
    );

    // Folder គោលដៅសម្រាប់រក្សាឯកសារ
    private final Path storageDir;

    // Constructor: ទទួល folder path ពី config ហើយធ្វើឲ្យស្អាត (absolute + normalize)
    public FileService(@Value("${app.file.upload-dir:uploads}") String uploadDir) {
        this.storageDir = Paths.get(uploadDir).toAbsolutePath().normalize();
    }

    // ==================== 1. Upload File ====================
    // ទទួល MultipartFile ផ្ទៀងផ្ទាត់ប្រភេទ ប្ដូរឈ្មោះជា UUID រួចរក្សាទុក និង return ឈ្មោះថ្មី
    public String upload(MultipartFile file) throws IOException {
        // 1.1 ពិនិត្យកុំឲ្យ file null ឬទទេ (0 bytes)
        if (file == null || file.isEmpty()) {
            throw new IllegalArgumentException("File must not be empty");
        }

        // 1.2 ពិនិត្យប្រភេទឯកសារ (Content-Type និង Extension)
        validateType(file);

        // 1.3 ធានាថា folder រក្សាទុកមានស្រាប់មុនពេល save
        Files.createDirectories(storageDir);

        // 1.4 យក extension ហើយបង្កើតឈ្មោះថ្មីជា UUID ដើម្បីកុំឲ្យជាន់ឈ្មោះគ្នា
        String ext = getExtension(file.getOriginalFilename());
        String fileName = UUID.randomUUID() + "." + ext;

        // 1.5 កំណត់ទីតាំង save ហើយឆែកការពារ Path Traversal (កុំឲ្យចេញក្រៅ storageDir)
        Path target = storageDir.resolve(fileName).normalize();
        if (!target.startsWith(storageDir)) {
            throw new SecurityException("Invalid file path");
        }

        // 1.6 ចម្លងឯកសារចូល folder (បើជាន់ឈ្មោះនឹងជំនួសពីលើ) ហើយ return ឈ្មោះ file
        Files.copy(file.getInputStream(), target, StandardCopyOption.REPLACE_EXISTING);
        return fileName;
    }

    // ==================== 4. Delete File ====================
    // ទទួលឈ្មោះ file (ឧ. uuid.jpg) ឆែកសុវត្ថិភាព path រួចលុបចេញពី folder
    public void delete(String fileName) throws IOException {
        // 4.1 ពិនិត្យឈ្មោះ file កុំឲ្យ null ឬទទេ
        if (fileName == null || fileName.isBlank()) {
            throw new IllegalArgumentException("File name must not be empty");
        }

        // 4.2 សម្អាតឈ្មោះ និងបដិសេធ ".." "/" "\" ដើម្បីការពារ Path Traversal
        String cleanName = StringUtils.cleanPath(fileName);
        if (cleanName.contains("..") || cleanName.contains("/") || cleanName.contains("\\")) {
            throw new SecurityException("Invalid file name");
        }

        // 4.3 ពិនិត្យ path ចុងក្រោយត្រូវតែស្ថិតក្នុង storageDir
        Path target = storageDir.resolve(cleanName).normalize();
        if (!target.startsWith(storageDir)) {
            throw new SecurityException("Invalid file path");
        }

        // 4.4 លុបឯកសារបើមាន (បើគ្មាន មិនបោះ error ទេ)
        Files.deleteIfExists(target);
    }

    // ==================== 2. កំណត់ Type (Validate Type) ====================
    // ផ្ទៀងផ្ទាត់ទាំង Content-Type និង Extension ឲ្យត្រូវនឹងបញ្ជីដែលអនុញ្ញាត
    private void validateType(MultipartFile file) {
        String contentType = file.getContentType();
        String ext = getExtension(file.getOriginalFilename());

        boolean validMime = contentType != null
                && ALLOWED_CONTENT_TYPES.contains(contentType.toLowerCase(Locale.ROOT));
        boolean validExt = ALLOWED_EXTENSIONS.contains(ext);

        // បើខ្វះ ឬមិនត្រូវទាំងពីរ ➜ បដិសេធ
        if (!validMime || !validExt) {
            throw new IllegalArgumentException("Unsupported file type");
        }
    }

    // ==================== Helper: ទាញ Extension ====================
    // យកផ្នែកក្រោយសញ្ញាចុច (.) នៃឈ្មោះឯកសារ ហើយប្ដូរជាអក្សរតូច
    private String getExtension(String filename) {
        if (filename == null || !filename.contains(".")) {
            return "";
        }
        return filename.substring(filename.lastIndexOf('.') + 1).toLowerCase(Locale.ROOT);
    }
}
```
