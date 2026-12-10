# 1. Dependency
```java
# ================================== Size & Multipart ==================================
spring.servlet.multipart.enabled=true
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=10MB
spring.servlet.multipart.file-size-threshold=2MB
# ================================== Tomcat Multipart / Request Tuning ==================================
server.tomcat.max-swallow-size=5MB
server.max-http-request-header-size=8KB
# ================================== Logging ==================================
logging.level.com.example.FileUpload01_demo=INFO
# ================================== File Storage ==================================
app.file.upload-dir=D:\\JavaSpring\\FileUpload\\FileUpload01_demo\\FileUpload01_demo\\src\\image
```
---
# 2. Fileservice
```java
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

    private static final Logger log = LoggerFactory.getLogger(FileService.class);
    private static final List<String> ALLOWED_TYPES = List.of(
            "image/jpeg",
            "image/jpg",
            "image/png",
            "application/pdf"
    );
    private static final byte[] PDF_MAGIC = "%PDF-".getBytes(StandardCharsets.US_ASCII);
    private static final long MAX_FILE_SIZE = 5L * 1024 * 1024; // 5MB
    private static final int MAX_WIDTH = 4096;
    private static final int MAX_HEIGHT = 4096;

    private final Path storageDir;

    public FileService(Path fileStorageLocation) {
        this.storageDir = fileStorageLocation.toAbsolutePath().normalize();
    }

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
    public String file_upload(MultipartFile file) {
        if (file == null || file.isEmpty()) {
            throw new IllegalArgumentException("File must not be empty");
        }

        if (file.getSize() > MAX_FILE_SIZE) {
            throw new IllegalArgumentException("File size exceeds maximum limit");
        }

        String contentType = file.getContentType();
        if (contentType == null || !ALLOWED_TYPES.contains(contentType.toLowerCase(Locale.ROOT))) {
            throw new IllegalArgumentException("Unsupported file type: " + contentType);
        }

        MediaKind kind = MediaKind.fromContentType(contentType);

        String rawName = Objects.requireNonNull(file.getOriginalFilename(), "Filename is missing");
        String originalFileName = StringUtils.cleanPath(rawName);
        if (originalFileName.contains("..")) {
            throw new IllegalArgumentException("Invalid file path: " + originalFileName);
        }

        BufferedImage cleanImage = null;
        if (kind == MediaKind.JPEG || kind == MediaKind.PNG) {
            cleanImage = readAndValidateImage(file, kind.canonicalMime);
        } else {
            validatePdfHeader(file);
        }

        String uniqueFileName = UUID.randomUUID() + "." + kind.extension;
        Path tempFile = null;

        try {
            Path realStorageDir = ensureStorageDir();
            Path targetPath = realStorageDir.resolve(uniqueFileName).normalize();
            if (!targetPath.startsWith(realStorageDir) || targetPath.equals(realStorageDir)) {
                throw new SecurityException("Access denied outside storage directory");
            }

            tempFile = Files.createTempFile(realStorageDir, "upload-", ".tmp");
            try (OutputStream out = Files.newOutputStream(tempFile, StandardOpenOption.WRITE)) {
                if (kind == MediaKind.JPEG || kind == MediaKind.PNG) {
                    boolean written = ImageIO.write(cleanImage, kind.extension, out);
                    if (!written) {
                        throw new IllegalStateException("No writer available for format: " + kind.extension);
                    }
                } else {
                    try (InputStream in = file.getInputStream()) {
                        in.transferTo(out);
                    }
                }
            }

            moveAtomicallyWithFallback(tempFile, targetPath);
            tempFile = null;

            log.info("Stored {} safely: {}", kind.name(), uniqueFileName);
            return uniqueFileName;
        } catch (IllegalArgumentException | SecurityException ex) {
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to upload file: {}", uniqueFileName, ex);
            throw new RuntimeException("Could not store file " + uniqueFileName, ex);
        } finally {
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
    public Resource loadFileResource(String fileName) throws NoSuchFileException {
        Path targetPath = resolveSafeExistingFile(fileName);

        try {
            Resource resource = new UrlResource(targetPath.toUri());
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
    public String deleteFile(String fileName) throws NoSuchFileException {
        Path targetPath = resolveSafeExistingFile(fileName);

        try {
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
    private void validatePdfHeader(MultipartFile file) {
        try (InputStream in = file.getInputStream()) {
            byte[] header = in.readNBytes(PDF_MAGIC.length);
            if (header.length < PDF_MAGIC.length) {
                throw new IllegalArgumentException("Invalid PDF file");
            }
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
    private void moveAtomicallyWithFallback(Path source, Path target) throws IOException {
        try {
            Files.move(source, target, StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE);
        } catch (AtomicMoveNotSupportedException ex) {
            log.debug("ATOMIC_MOVE not supported, falling back to REPLACE_EXISTING for {}", target);
            Files.move(source, target, StandardCopyOption.REPLACE_EXISTING);
        }
    }

//    ========================================= 6. Read and Validate Image =========================================
    private BufferedImage readAndValidateImage(MultipartFile file, String expectedMime) {
        try (InputStream in = file.getInputStream();
             ImageInputStream iis = ImageIO.createImageInputStream(in)) {

            if (iis == null) {
                throw new IllegalArgumentException("Invalid image stream");
            }

            Iterator<ImageReader> readers = ImageIO.getImageReaders(iis);
            if (!readers.hasNext()) {
                throw new IllegalArgumentException("Invalid image format");
            }

            ImageReader reader = readers.next();
            try {
                reader.setInput(iis, true, true);
                String formatName = reader.getFormatName().toLowerCase(Locale.ROOT);
                boolean matchesExpected = switch (expectedMime) {
                    case "image/jpeg" -> formatName.equals("jpeg") || formatName.equals("jpg");
                    case "image/png" -> formatName.equals("png");
                    default -> false;
                };
                if (!matchesExpected) {
                    throw new IllegalArgumentException("File content does not match declared type: " + expectedMime);
                }

                int width = reader.getWidth(0);
                int height = reader.getHeight(0);

                if (width <= 0 || height <= 0 || width > MAX_WIDTH || height > MAX_HEIGHT) {
                    throw new IllegalArgumentException(
                            "Image dimensions out of allowed range (" + width + "x" + height + ")"
                    );
                }

                BufferedImage image = reader.read(0);
                if (image == null) {
                    throw new IllegalArgumentException("Could not decode image");
                }
                return image;
            } finally {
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
    private Path ensureStorageDir() throws IOException {
        Files.createDirectories(storageDir);
        if (!Files.isDirectory(storageDir)) {
            throw new IOException("Storage path is not a directory: " + storageDir);
        }
        return storageDir.toRealPath();
    }

//    ========================================= 8. Resolve Safe Existing File =========================================
    private Path resolveSafeExistingFile(String fileName) throws NoSuchFileException {
        if (fileName == null || fileName.isBlank()) {
            throw new IllegalArgumentException("File name must not be empty");
        }

        String cleanName = StringUtils.cleanPath(fileName);
        if (cleanName.contains("..") || cleanName.contains("/") || cleanName.contains("\\")) {
            throw new IllegalArgumentException("Invalid file name: " + fileName);
        }

        try {
            Path realStorageDir = ensureStorageDir();
            Path candidate = realStorageDir.resolve(cleanName).normalize();
            if (!candidate.startsWith(realStorageDir) || candidate.equals(realStorageDir)) {
                throw new SecurityException("Access denied outside storage directory");
            }

            if (!Files.exists(candidate, LinkOption.NOFOLLOW_LINKS)
                    || !Files.isRegularFile(candidate, LinkOption.NOFOLLOW_LINKS)) {
                throw new NoSuchFileException("File not found: " + fileName);
            }

            Path realFile = candidate.toRealPath();
            if (!realFile.startsWith(realStorageDir) || realFile.equals(realStorageDir)) {
                throw new SecurityException("Access denied outside storage directory");
            }

            return realFile;
        } catch (NoSuchFileException | IllegalArgumentException | SecurityException ex) {
            throw ex;
        } catch (Exception ex) {
            log.error("Failed to resolve file path: {}", fileName, ex);
            throw new RuntimeException("Could not resolve file " + fileName, ex);
        }
    }
}
```
---
# 3. FileConfig
```java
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

    private final Path uploadDir;

    public FileConfig(@Value("${app.file.upload-dir}") String uploadDirProp) {
        if (uploadDirProp == null || uploadDirProp.isBlank()) {
            throw new IllegalStateException("Property 'app.file.upload-dir' must not be empty");
        }
        this.uploadDir = Paths.get(uploadDirProp).toAbsolutePath().normalize();
    }

    @PostConstruct
    public void initUploadDir() {
        try {
            Files.createDirectories(this.uploadDir);
            if (!Files.isDirectory(this.uploadDir)) {
                throw new IllegalStateException("Upload path is not a directory: " + this.uploadDir);
            }
        } catch (IOException ex) {
            throw new IllegalStateException("Could not initialize upload directory: " + this.uploadDir, ex);
        }
    }

    @Bean
    public Path fileStorageLocation() {
        return this.uploadDir;
    }

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        String location = uploadDir.toUri().toString();
        if (!location.endsWith("/")) {
            location = location + "/";
        }

        registry.addResourceHandler("/images/**")
                .addResourceLocations(location)
                .setCacheControl(CacheControl.maxAge(7, TimeUnit.DAYS).cachePublic());
    }
}
```
---
# 4. UserService
```java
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

    private static final Logger log = LoggerFactory.getLogger(UserService.class);

    private final UserRepo userRepo;
    private final FileService fileService;

    public UserResponse create(UsersRequest request, MultipartFile file) {
        if (userRepo.existsByUserName(request.getUserName())) {
            throw new IllegalArgumentException("Username already exists: " + request.getUserName());
        }

        String storedAvatar = null;
        if (file != null && !file.isEmpty()) {
            storedAvatar = fileService.file_upload(file);
        }

        try {
            UsersEntity usersEntity = UsersEntity.builder()
                    .userName(request.getUserName())
                    .avatar(storedAvatar)
                    .build();

            UsersEntity savedUser = userRepo.save(usersEntity);

            return UserResponse.builder()
                    .id(savedUser.getId())
                    .userName(savedUser.getUserName())
                    .avatar(savedUser.getAvatar())
                    .build();
        } catch (Exception ex) {
            if (storedAvatar != null) {
                try {
                    fileService.deleteFile(storedAvatar);
                } catch (Exception cleanupEx) {
                    log.warn("Failed to clean up orphan avatar {} after save error", storedAvatar, cleanupEx);
                }
            }
            throw ex;
        }
    }
```
---
# 5. UserController
```java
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

    private final UserService userService;
    private final FileService fileService;

    @PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<UserResponse> createUser(
            @ModelAttribute UsersRequest request,
            @RequestPart(value = "file", required = false) MultipartFile file) {
        UserResponse response = userService.create(request, file);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }

    @GetMapping("/avatar/{fileName:.+}")
    public ResponseEntity<Resource> viewAvatar(@PathVariable String fileName) throws NoSuchFileException {
        Resource resource = fileService.loadFileResource(fileName);
        MediaType mediaType = resolveMediaType(fileName);

        return ResponseEntity.ok()
                .contentType(mediaType)
                .body(resource);
    }

    @DeleteMapping("/avatar/{fileName:.+}")
    public ResponseEntity<String> deleteAvatar(@PathVariable String fileName) throws NoSuchFileException {
        String message = fileService.deleteFile(fileName);
        return ResponseEntity.ok(message);
    }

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
```
