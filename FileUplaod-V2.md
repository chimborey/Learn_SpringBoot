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

    private static final Set<String> ALLOWED_EXTENSIONS = Set.of("jpg", "jpeg", "png", "pdf");
    private static final Set<String> ALLOWED_CONTENT_TYPES = Set.of(
            "image/jpeg",
            "image/png",
            "application/pdf"
    );

    private final Path storageDir;

    public FileService(@Value("${app.file.upload-dir:uploads}") String uploadDir) {
        this.storageDir = Paths.get(uploadDir).toAbsolutePath().normalize();
    }

    // 1. Upload + 3. កំណត់ Type
    public String upload(MultipartFile file) throws IOException {
        if (file == null || file.isEmpty()) {
            throw new IllegalArgumentException("File must not be empty");
        }

        validateType(file);

        Files.createDirectories(storageDir);
        String ext = getExtension(file.getOriginalFilename());
        String fileName = UUID.randomUUID() + "." + ext;

        Path target = storageDir.resolve(fileName).normalize();
        if (!target.startsWith(storageDir)) {
            throw new SecurityException("Invalid file path");
        }

        Files.copy(file.getInputStream(), target, StandardCopyOption.REPLACE_EXISTING);
        return fileName;
    }

    // 4. Delete File
    public void delete(String fileName) throws IOException {
        if (fileName == null || fileName.isBlank()) {
            throw new IllegalArgumentException("File name must not be empty");
        }

        String cleanName = StringUtils.cleanPath(fileName);
        if (cleanName.contains("..") || cleanName.contains("/") || cleanName.contains("\\")) {
            throw new SecurityException("Invalid file name");
        }

        Path target = storageDir.resolve(cleanName).normalize();
        if (!target.startsWith(storageDir)) {
            throw new SecurityException("Invalid file path");
        }

        Files.deleteIfExists(target);
    }

    private void validateType(MultipartFile file) {
        String contentType = file.getContentType();
        String ext = getExtension(file.getOriginalFilename());

        boolean validMime = contentType != null
                && ALLOWED_CONTENT_TYPES.contains(contentType.toLowerCase(Locale.ROOT));
        boolean validExt = ALLOWED_EXTENSIONS.contains(ext);

        if (!validMime || !validExt) {
            throw new IllegalArgumentException("Unsupported file type");
        }
    }

    private String getExtension(String filename) {
        if (filename == null || !filename.contains(".")) {
            return "";
        }
        return filename.substring(filename.lastIndexOf('.') + 1).toLowerCase(Locale.ROOT);
    }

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
}

```
