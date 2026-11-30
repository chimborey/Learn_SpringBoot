# 🔐 Spring Security 6 + JWT Architecture

---

## 📖 1. Overview of Spring Security 6

**Spring Security 6** is a powerful, highly customizable authentication and access-control framework for Spring-based applications. In version 6, it completely eliminates the deprecated template-based configurations (`WebSecurityConfigurerAdapter`) in favor of a modern **Component-Based Configuration** model. This provides flexible architecture to manage authentication and authorization workflows, offering first-class native support for **Stateless JWT (JSON Web Tokens)** to protect distributed cloud systems and enterprise microservices.

---

## 📦 2. Project Dependencies

To implement this stateless security infrastructure, ensure the following core libraries are declared inside your `pom.xml` file:

```xml
<dependencies>
    <!-- Spring Security Core Starter -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- JSON Web Token (JJWT) API Layer -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.12.5</version>
    </dependency>

    <!-- JJWT Implementation Layer -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.12.5</version>
        <scope>runtime</scope>
    </dependency>

    <!-- JJWT Jackson JSON Parsing Extension Layer -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.12.5</version>
        <scope>runtime</scope>
    </dependency>

    <!-- Web, JPA, AOP (required by TenantAspect), Lombok and Database Driver -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-aop</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

---

## ⚙️ 3. Application Properties Configuration

Configure the following application configuration bindings within your `src/main/resources/application.properties` file:

```properties
# Secure Cryptographic Signing Key (Must be at least 256-bit or 64 characters long to comply with HMAC-SHA standards)
application.security.jwt.secret-key=5367566859703373367639792F423F452848284D6251655468576D5A71347437

# Access Token Validity Lifespan (Calculated in milliseconds: 1000ms * 60s * 30m = 30 Minutes)
application.security.jwt.expiration=1800000
```

---

## 🏗️ 4. Application Class Structure

The system follows a strict layered separation of concerns architecture, mapped across the following structural classes:

### 🛡️ 4.1. Security Components

*   🔑 **`TenantContext`**: ThreadLocal storage container ensuring strict isolation and binding the active tenant identifier to the current execution thread.
*   🧩 **`JwtProperties`**: Type-safe configuration object managing secret credentials extracted from the environment properties.
*   🎫 **`JwtService`**: Core token management module providing generation, signature building, and parsing functions.
*   👤 **`CustomUserDetailsService`**: Identity integration layer connecting Spring Security pipelines with database user entities.
*   🚫 **`JwtAuthenticationEntryPoint`**: Exception coordinator handling unauthenticated client anomalies with a standard `401 Unauthorized` JSON format.
*   ⛔ **`CustomAccessDeniedHandler`**: Authorization exception driver rejecting resource requests with a `403 Forbidden` JSON format when permission thresholds fail.
*   🔍 **`JwtAuthenticationFilter`**: Request interceptor filter processing incoming authorization signatures once per discrete server operation.
*   🎛️ **`SecurityConfig`**: Central command matrix establishing global stateless filtering rules, authentication providers, and public URI rules.

### 🗂️ 4.2. Core Domain Components

*   🧑 **`User` (Model / Entity)**: Persistent ORM schema model mapping user profiles and security roles inside the database layer.
*   📨 **`AuthRequest` / `RegisterRequest` (DTO)**: Secure inbound mapping structures receiving payload packets from frontend forms.
*   📤 **`AuthResponse` (DTO)**: Standardized outbound schema returning access keys and account states back to clients.
*   💾 **`UserRepository` (Repository)**: Data access layer providing abstract database operation mappings for user models.
*   ⚡ **`UserService` / `AuthService` (Service)**: Internal business logic container executing registration password hashing and credentials mapping.
*   🌐 **`AuthController` (Controller)**: REST API gateway routing public login requests and registration operations into downstream service layers.
*   🏢 **`TenantAspect` (AOP Component - For Option 1)**: Aspect-oriented cross-cutting filter automatically injecting tenant runtime constraints into active JPA repository transactions.
*   🔀 **`TenantRoutingDataSource` (Infrastructure Router - For Option 2)**: Dynamic multi-pool routing infrastructure switching underlying physical database connection pools based on current tenant assignments.

---

## 🛡️ 4.1. Security Components

Below is the complete implementation of the structural security foundation components:

### 🧩 4.1.1. JwtProperties.java

```java
package com.ey.springboot3security.config;

import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;

@Configuration // Marks this class as a configuration source for the Spring IoC container.
@ConfigurationProperties(prefix = "application.security.jwt") // Binds properties starting with this prefix to fields.
@Data // Lombok annotation that generates all Getters, Setters, toString, equals, and hashCode methods automatically.
public class JwtProperties {

    private String secretKey; // Holds the secure cryptographic token signing key value.
    private long expiration;  // Holds the token lifespan expiration duration in milliseconds.
}
```

### 🎫 4.1.2. JwtService.java

```java
package com.ey.springboot3security.service;

import com.ey.springboot3security.config.JwtProperties;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

@Service // Tells Spring to automatically detect and manage this class as a business logic bean.
@Slf4j // Injects an SLF4J 'log' instance from Lombok, removing the need to manually write LoggerFactory.getLogger().
@RequiredArgsConstructor // Automatically generates a constructor for all 'final' fields, replacing manual dependency injection code.
public class JwtService {

    private final JwtProperties jwtProperties;

    // 1. Converts the string secret key into a secure cryptographic SecretKey object.
    private SecretKey getSignInKey() {
        return Keys.hmacShaKeyFor(jwtProperties.getSecretKey().getBytes(StandardCharsets.UTF_8));
    }

    // 2. Standard entry point method to generate a token with default user authority claims.
    public String generateToken(UserDetails userDetails, String tenantId) {
        Map<String, Object> extraClaims = new HashMap<>();
        // Store roles as plain strings (e.g. "ROLE_ADMIN") so they serialize cleanly into the JWT payload.
        extraClaims.put("roles", userDetails.getAuthorities().stream()
                .map(authority -> authority.getAuthority())
                .toList());
        extraClaims.put("tenant_id", tenantId);
        return generateToken(extraClaims, userDetails);
    }

    // 3. Core method to compile claims, configuration inputs, and issue the signed JWT string wrapper.
    public String generateToken(Map<String, Object> extraClaims, UserDetails userDetails) {
        return Jwts.builder()
                .claims(extraClaims)
                .subject(userDetails.getUsername())
                .issuedAt(new Date(System.currentTimeMillis()))
                .expiration(new Date(System.currentTimeMillis() + jwtProperties.getExpiration()))
                .signWith(getSignInKey())
                .compact();
    }

    // 4. Decodes the payload metadata structure from the base64 token payload block.
    private Claims extractAllClaims(String token) {
        try {
            return Jwts.parser()
                    .verifyWith(getSignInKey())
                    .build()
                    .parseSignedClaims(token)
                    .getPayload();
        } catch (JwtException e) {
            log.error("Failed to extract claims from target JWT token: {}", e.getMessage());
            throw e;
        }
    }

    // 5. High-order abstract extraction framework parsing individual isolated target parameters.
    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    // 6. Resolves core username credentials from specified metadata structures.
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    // 7. Resolves token expiration timestamp elements.
    private Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    // 8. Checks the server calendar metrics against historical expiration records.
    public boolean isTokenExpired(String token) {
        try {
            return extractExpiration(token).before(new Date());
        } catch (Exception e) {
            return true;
        }
    }

    // 9. Top-tier validation method verifying token accuracy against standard interface constraints.
    public boolean validateToken(String token, UserDetails userDetails) {
        try {
            final String username = extractUsername(token);
            return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
        } catch (JwtException | IllegalArgumentException e) {
            log.error("Provided JWT token is either invalid or expired: {}", e.getMessage());
            return false;
        }
    }

    // 10. Extracts the tenant identifier claim from the token payload to enforce multi-tenancy isolation.
    public String extractTenantId(String token) {
        return extractClaim(token, claims -> claims.get("tenant_id", String.class));
    }
}
```

### 👤 4.1.3. CustomUserDetailsService.java

```java
package com.ey.springboot3security.service;

import com.ey.springboot3security.entity.User;
import com.ey.springboot3security.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import java.util.Collections;

@Service // Tells Spring to automatically discover, configure, and manage this class as a core security service bean.
@RequiredArgsConstructor // Automatically generates a constructor for the 'final' repository field, replacing manual dependency injection code.
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    // 1. Locates user account records by email from the database and maps them into Spring Security's UserDetails model.
    @Override
    public UserDetails loadUserByUsername(String usernameOrEmail) throws UsernameNotFoundException {
        User user = userRepository.findByEmail(usernameOrEmail)
                .orElseThrow(() -> new UsernameNotFoundException("Target profile not found under matching email: " + usernameOrEmail));

        SimpleGrantedAuthority authority = new SimpleGrantedAuthority("ROLE_" + user.getRole().name());

        return org.springframework.security.core.userdetails.User.builder()
                .username(user.getEmail())
                .password(user.getPassword())
                .authorities(Collections.singletonList(authority))
                .accountExpired(false)
                .accountLocked(false)
                .credentialsExpired(false)
                .disabled(false)
                .build();
    }
}
```

### 🚫 4.1.4. JwtAuthenticationEntryPoint.java

```java
package com.ey.springboot3security.security;

import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component // Tells Spring to automatically detect and manage this class as a reusable security exception handling component.
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {

    // 1. Intercepts unauthorized HTTP requests, configures a standard JSON response framework, and returns an HTTP 401 status payload.
    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException authException
    ) throws IOException, ServletException {

        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);

        final String jsonResponse = String.format(
                "{\"timestamp\": \"%s\", \"status\": %d, \"error\": \"Unauthorized\", \"message\": \"%s\", \"path\": \"%s\"}",
                java.time.Instant.now().toString(),
                HttpServletResponse.SC_UNAUTHORIZED,
                authException.getMessage(),
                request.getRequestURI()
        );

        response.getWriter().write(jsonResponse);
    }
}
```

### ⛔ 4.1.5. CustomAccessDeniedHandler.java

```java
package com.ey.springboot3security.security;

import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;
import java.io.IOException;

@Component // Tells Spring to automatically identify and manage this class as a reusable authorization exception configuration bean.
public class CustomAccessDeniedHandler implements AccessDeniedHandler {

    // 1. Intercepts authenticated requests that lack appropriate role privileges, builds a standardized error payload, and issues an HTTP 403 status response.
    @Override
    public void handle(HttpServletRequest request,
                       HttpServletResponse response,
                       AccessDeniedException accessDeniedException) throws IOException, ServletException {

        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        response.setStatus(HttpServletResponse.SC_FORBIDDEN);

        final String jsonResponse = String.format(
                "{\"timestamp\": \"%s\", \"status\": %d, \"error\": \"Forbidden\", \"message\": \"%s\", \"path\": \"%s\"}",
                java.time.Instant.now().toString(),
                HttpServletResponse.SC_FORBIDDEN,
                "Access Denied: Your account security role parameters are insufficient for this resource location.",
                request.getRequestURI()
        );

        response.getWriter().write(jsonResponse);
    }
}
```

### 🔍 4.1.6. JwtAuthenticationFilter.java

```java
package com.ey.springboot3security.security;

import com.ey.springboot3security.config.TenantContext;
import com.ey.springboot3security.service.JwtService;
import com.ey.springboot3security.service.CustomUserDetailsService;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import java.io.IOException;

@Component // Tells Spring to automatically detect and manage this filter class as a security pipeline middleware bean.
@RequiredArgsConstructor // Automatically generates a constructor for all 'final' fields, replacing manual dependency injection code.
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final CustomUserDetailsService userDetailsService;

    // 1. Intercepts incoming HTTP requests to extract, decode, and validate the JWT token, then registers authenticated identities inside the security context.
    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain
    ) throws ServletException, IOException {

        final String authHeader = request.getHeader("Authorization");

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        final String jwt = authHeader.substring(7);
        String userEmail = null;
        try {
            userEmail = jwtService.extractUsername(jwt);
        } catch (Exception e) {
            // Invalid, malformed, or expired token: leave the request unauthenticated so the
            // AuthenticationEntryPoint returns a clean 401 JSON response instead of a 500 error.
        }

        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userEmail);

            if (jwtService.validateToken(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                        userDetails,
                        null,
                        userDetails.getAuthorities()
                );
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);

                // 2. Extracts the tenant context bound inside the valid token payload block and activates isolation constraints.
                String tenantId = jwtService.extractTenantId(jwt);
                if (tenantId != null) {
                    TenantContext.setCurrentTenant(tenantId);
                }
            }
        }
        try {
            filterChain.doFilter(request, response);
        } finally {
            // 3. Crucial: Clear tenant routing scope resources back into memory pools immediately upon downstream transaction termination.
            TenantContext.clear();
        }
    }
}
```

### 🔑 4.1.7. TenantContext.java

```java
package com.ey.springboot3security.config;

/**
 * Context holder for the current tenant identifier using ThreadLocal to ensure thread isolation.
 */
public class TenantContext {

    private static final ThreadLocal<String> currentTenant = new ThreadLocal<>();

    public static void setCurrentTenant(String tenantId) {
        currentTenant.set(tenantId);
    }

    public static String getCurrentTenant() {
        return currentTenant.get();
    }

    public static void clear() {
        currentTenant.remove();
    }
}
```

### 🎛️ 4.1.8. SecurityConfig.java

```java
package com.ey.springboot3security.config;

import com.ey.springboot3security.security.CustomAccessDeniedHandler;
import com.ey.springboot3security.security.JwtAuthenticationEntryPoint;
import com.ey.springboot3security.security.JwtAuthenticationFilter;
import com.ey.springboot3security.service.CustomUserDetailsService;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration // Tells Spring that this class contains central configuration bean definitions for the system.
@EnableWebSecurity // Enables Spring Security’s web filtering and request interceptor pipelines.
@EnableMethodSecurity // Enables method-level security checking allowing annotations like @PreAuthorize on controller methods.
@RequiredArgsConstructor // Automatically generates a constructor for all final dependency fields, eliminating manual constructor code.
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthFilter;
    private final CustomUserDetailsService userDetailsService;
    private final JwtAuthenticationEntryPoint authenticationEntryPoint;
    private final CustomAccessDeniedHandler accessDeniedHandler;

    // 1. Configures and registers a BCrypt password encoder bean for secure cryptographic hashing of user passwords.
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // 2. Configures the DaoAuthenticationProvider by setting the custom user lookup service and the BCrypt encoder engine.
    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        authProvider.setUserDetailsService(userDetailsService);
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }

    // 3. Exposes the AuthenticationManager bean from the global configuration to process manual user login transactions.
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    // 4. Defines the primary firewall chain, enforces stateless sessions, manages public whitelists, and applies filter sequences.
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(
                                "/api/v1/auth/**",
                                "/v3/api-docs/**",
                                "/swagger-ui/**",
                                "/swagger-ui.html"
                        ).permitAll()
                        .anyRequest().authenticated()
                )
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                )
                .authenticationProvider(authenticationProvider())
                .exceptionHandling(exception -> exception
                        .authenticationEntryPoint(authenticationEntryPoint)
                        .accessDeniedHandler(accessDeniedHandler)
                )
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### 🏢 4.1.9. There are two approaches to implementing multi-tenancy

#### 🗄️ Option 1: Single Database (Shared Schema with tenant_id Column)

This strategy houses all tenant data within the same database tables. It uses Hibernate Filters combined with Aspect-Oriented Programming (AOP) to intercept database repositories and apply the `WHERE tenant_id = ...` condition dynamically.

> ⚠️ **Note:** If you use the first option, you must change your Entity as shown below.

##### 🏷️ Configure the Filter on your Entities

```java
package com.ey.springboot3security.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import org.hibernate.annotations.Filter;

@Entity
@Table(name = "products")
@Getter
@Setter
// The @FilterDef named "tenantFilter" must be declared only ONCE in the whole application
// (it is declared on the User entity below). Other entities only need the @Filter that reuses it.
// If you do not use the User entity, move this line here: @FilterDef(name = "tenantFilter", parameters = @ParamDef(name = "tenantId", type = String.class))
// Defines the raw engine SQL appending criteria applied down into runtime queries behind active scopes.
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private Double price;

    @Column(name = "tenant_id")
    private String tenantId;
}
```

##### 🤖 Create the Aspect to Automate Filter Activation

```java
package com.ey.springboot3security.config;

import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.hibernate.Session;
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

@Aspect // Tells Spring to treat this class as an aspect configuration block for cross-cutting infrastructure concerns.
@Component // Automatically detects and manages this aspect bean context inside the application container pipeline.
@Slf4j // Injects an SLF4J logger instance to trace framework operations.
public class TenantAspect {

    @PersistenceContext
    private EntityManager entityManager;

    // 1. Intercepts incoming transactions right before execution phases enter down into the target package repository scopes.
    @Before("execution(* com.ey.springboot3security.repository..*(..))")
    public void enableTenantFilter() {
        String currentTenant = TenantContext.getCurrentTenant();
        if (currentTenant != null) {
            Session session = entityManager.unwrap(Session.class);
            // 2. Activates the logical schema filtering constraint and binds the current isolated tenant reference parameter.
            session.enableFilter("tenantFilter").setParameter("tenantId", currentTenant);
        }
    }
}
```

---

#### 🗃️ Option 2: Multiple Databases (Database-per-tenant)

This strategy assigns a completely separate physical database connection to each individual tenant. It uses Spring's `AbstractRoutingDataSource` to inspect the `TenantContext` at runtime and switch connection pools on the fly.

##### 🔀 Create the Dynamic DataSource Router

```java
package com.ey.springboot3security.config;

import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;

/**
 * Dynamic DataSource router that selects the appropriate database connection based on the active TenantContext.
 */
public class TenantRoutingDataSource extends AbstractRoutingDataSource {

    // 1. Inspects internal thread context states to resolve lookups targeting independent underlying connection pools.
    @Override
    protected Object determineCurrentLookupKey() {
        return TenantContext.getCurrentTenant();
    }
}
```

##### 🔌 Configure and Register the Target Pools

```java
package com.ey.springboot3security.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.boot.jdbc.DataSourceBuilder;
import javax.sql.DataSource;
import java.util.HashMap;
import java.util.Map;

@Configuration // Tells Spring that this class contains central configuration bean definitions for the infrastructure layer.
public class DataSourceConfig {

    // 1. Assembles and exposes the multi-tenant runtime router object mapping out dynamic connection endpoints.
    @Bean
    public DataSource dataSource() {
        TenantRoutingDataSource routingDataSource = new TenantRoutingDataSource();
        Map<Object, Object> targetDataSources = new HashMap<>();

        // 2. Compiles connection metrics targeting the standalone database isolation layer assigned to Tenant A.
        DataSource tenantA = DataSourceBuilder.create()
                .url("jdbc:mysql://localhost:3306/db_tenant_a")
                .username("root")
                .password("password")
                .build();

        // 3. Compiles connection metrics targeting the standalone database isolation layer assigned to Tenant B.
        DataSource tenantB = DataSourceBuilder.create()
                .url("jdbc:mysql://localhost:3306/db_tenant_b")
                .username("root")
                .password("password")
                .build();

        // 4. Maps matching routing lookup registry targets against validated routing string constraints.
        targetDataSources.put("company_a", tenantA);
        targetDataSources.put("company_b", tenantB);

        routingDataSource.setTargetDataSources(targetDataSources);

        // 5. Configures fallback routing targets when requests happen outside active tenant context blocks (e.g., initial login).
        routingDataSource.setDefaultTargetDataSource(tenantA);

        routingDataSource.afterPropertiesSet();
        return routingDataSource;
    }
}
```

---

## 🗂️ 4.2. Core Domain Components

### 🎭 4.2.1. Role.java

```java
package com.ey.springboot3security.entity;

public enum Role {
    ADMIN,
    BUYER,
    USER
}
```

### 🧑 4.2.2. User.java (Entity)

```java
package com.ey.springboot3security.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity // Specifies that this class is an ORM entity mapped to a relational database table.
@Table(name = "users") // Defines the physical database table name associated with this entity.
@Data // Lombok annotation generating all getters, setters, toString, equals, and hashCode methods.
@Builder // Implements the builder pattern for clean, readable, and flexible object instantiation.
@NoArgsConstructor // Generates a default no-argument constructor required by JPA hibernate operations.
@AllArgsConstructor // Generates a full-argument constructor supporting the Lombok builder mechanics.
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;
}
```

### 🧑‍🤝‍🧑 4.2.2. User.java (Entity — Multi-tenant, Option 1)

> ⚠️ ***Note:*** If you choose the first option, you must use the entity like this.

```java
package com.ey.springboot3security.entity;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.hibernate.annotations.Filter;
import org.hibernate.annotations.FilterDef;
import org.hibernate.annotations.ParamDef;

// 1. Declares the operational scope and signature type mapping for the localized runtime filter parameters (declare ONCE per application).
@FilterDef(name = "tenantFilter", parameters = @ParamDef(name = "tenantId", type = String.class))
// 2. Defines the raw engine SQL appending criteria applied down into runtime queries behind active scopes.
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
@Entity // Specifies that this class is an ORM entity mapped to a relational database table.
@Table(name = "users") // Defines the physical database table name associated with this entity.
@Data // Lombok annotation generating all getters, setters, toString, equals, and hashCode methods.
@Builder // Implements the builder pattern for clean, readable, and flexible object instantiation.
@NoArgsConstructor // Generates a default no-argument constructor required by JPA hibernate operations.
@AllArgsConstructor // Generates a full-argument constructor supporting the Lombok builder mechanics.
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    @Column(name = "tenant_id")
    private String tenantId;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;
}
```

### 📨 4.2.3. AuthRequest.java

```java
package com.ey.springboot3security.dto;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data // Generates automatic getters, setters, and basic structural methods for handling request data.
@NoArgsConstructor // Generates default constructor for automatic framework JSON deserialization workflows.
@AllArgsConstructor // Generates all-args constructor supporting manual model testing and initialization.
public class AuthRequest {
    private String email;
    private String password;
}
```

### 📝 4.2.3. RegisterRequest.java

```java
package com.ey.springboot3security.dto;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data // Generates automatic getters, setters, and standard utility mapping functions.
@NoArgsConstructor // Provides default constructor ensuring smooth JSON-to-object structural mapping.
@AllArgsConstructor // Provides full argument constructor supporting testing sequences.
public class RegisterRequest {
    private String email;
    private String password;
    private String tenantId; // Tenant the user belongs to (e.g. "company_a"). Not needed if you don't use multi-tenancy.
    // NOTE: No 'role' field on purpose. Letting the client choose its own role would allow anyone to register as ADMIN.
}
```

### 📤 4.2.4. AuthResponse.java

```java
package com.ey.springboot3security.dto;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data // Generates data accessors and utility methods for returning API request payloads.
@Builder // Enables simple builder composition models for generating structured system responses.
@NoArgsConstructor // Generates standard clean constructor required for JSON serialization pipelines.
@AllArgsConstructor // Generates structured binding parameters constructor mapping response attributes.
public class AuthResponse {
    private String accessToken;
    private String email;
}
```

### 💾 4.2.5. UserRepository.java

```java
package com.ey.springboot3security.repository;

import com.ey.springboot3security.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository // Marks this interface as a data access mechanism component managed by the Spring IoC context.
public interface UserRepository extends JpaRepository<User, Long> {

    // 1. Performs an optimized SQL query search lookup seeking an existing user record using an email index parameter.
    Optional<User> findByEmail(String email);

    // 2. Evaluates the physical system record indexes verifying if an email record entry exists inside database allocations.
    boolean existsByEmail(String email);
}
```

### ⚡ 4.2.6. AuthService.java

```java
package com.ey.springboot3security.service;

import com.ey.springboot3security.dto.AuthRequest;
import com.ey.springboot3security.dto.AuthResponse;
import com.ey.springboot3security.dto.RegisterRequest;
import com.ey.springboot3security.entity.Role;
import com.ey.springboot3security.entity.User;
import com.ey.springboot3security.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service // Directs the Spring core framework to capture and process this class as a business operation layer bean.
@RequiredArgsConstructor // Leverages Lombok to generate final variable constructors automatically completing spring dependency graphs.
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;
    private final CustomUserDetailsService userDetailsService; // Injected to avoid manual instantiation using 'new'.

    // 1. Validates and registers new client credentials bound to a specific tenant scope, hashes raw passwords, and persists the model.
    public String register(RegisterRequest request) {
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException("Email record is already registered in our system.");
        }

        // Binds the tenant identifier to the user record during the registration process.
        User user = User.builder()
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword()))
                .role(Role.USER) // Always USER on public registration. Create ADMIN accounts manually in the database or via an admin-only endpoint.
                .tenantId(request.getTenantId()) // Requires a 'tenantId' field in both RegisterRequest and the multi-tenant User entity.
                .build();

        userRepository.save(user);
        return "User registration operation successfully processed.";
    }

    // 2. Leverages the Spring AuthenticationManager to verify account records, fetches tenant data, and generates a valid signed tenant-scoped JWT token.
    public AuthResponse login(AuthRequest request) {
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.getEmail(), request.getPassword())
        );

        User user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(() -> new UsernameNotFoundException("User profile registry not found under given parameters."));

        // Replaced manual 'new CustomUserDetailsService(userRepository)' with the spring-managed injected instance.
        var userDetails = userDetailsService.loadUserByUsername(user.getEmail());

        // Passes the extracted tenantId into the updated multi-tenant generateToken method.
        String jwtToken = jwtService.generateToken(userDetails, user.getTenantId());

        return AuthResponse.builder()
                .accessToken(jwtToken)
                .email(user.getEmail())
                .build();
    }
}
```

### 🌐 4.2.7. AuthController.java

```java
package com.ey.springboot3security.controller;

import com.ey.springboot3security.dto.AuthRequest;
import com.ey.springboot3security.dto.AuthResponse;
import com.ey.springboot3security.dto.RegisterRequest;
import com.ey.springboot3security.service.AuthService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController // Designates this class as a REST endpoint component converting downstream return payloads directly into HTTP JSON responses.
@RequestMapping("/api/v1/auth") // Establishes the absolute base URL directory prefix binding path rules for internal routing methods.
@RequiredArgsConstructor // Automatically creates constructor parameter structures injecting required upstream business logic dependencies.
public class AuthController {

    private final AuthService authService;

    // 1. Processes incoming registration payload data triggers and passes properties along to system persistence layer rules.
    @PostMapping("/register")
    public ResponseEntity<String> register(@RequestBody RegisterRequest request) {
        return ResponseEntity.ok(authService.register(request));
    }

    // 2. Maps inbound credential request contexts, handles credentials parsing verification, and responds with a fresh stateless access payload.
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@RequestBody AuthRequest request) {
        return ResponseEntity.ok(authService.login(request));
    }
}
```
