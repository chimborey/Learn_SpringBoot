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
