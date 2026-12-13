# 🐇 RabbitMQ Patterns — Producer/Consumer, Exchange, DLQ, File Event & Idempotency
---

## 📑 មាតិកា
🐇 [RabbitMQ Overview](#-rabbitmq-overview)
0. [ទិដ្ឋភាពរួម + Dependency + Config](#0-ទិដ្ឋភាពរួម)
1. [Producer & Consumer & Queues](#1-producer--consumer--queues)
2. [Exchange (Direct / Topic / Fanout)](#2-exchange)
3. [DLQ + Retry](#3-dlq--retry)
4. [File Upload Event](#4-file-upload-event)
5. [DB Commit vs Publish & Idempotency](#5-db-commit-vs-publish--idempotency)
6. [Concurrency, Prefetch & RabbitMQ UI Monitoring](#6-concurrency-prefetch--rabbitmq-ui-monitoring)
7. [⚠️ ចំណុចដែលរកឃើញក្នុង Code](#7-️-ចំណុចដែលរកឃើញក្នុង-code)
8. [វិធីកែ (ជម្រើសណែនាំ)](#8-វិធីកែ-ជម្រើសណែនាំ)
9. [Spring Boot 4 ខុសអ្វី?](#9-spring-boot-4-ខុសអ្វី)
10. [Troubleshooting](#10-troubleshooting)
11. [📌 សង្ខេប](#11--សង្ខេប)

---

## 🐇 RabbitMQ Overview

### 📘 RabbitMQ គឺអ្វី?
**RabbitMQ** ជា **Message Broker** (កម្មវិធីកណ្តាលសម្រាប់ផ្ញើ/ទទួលសារ) ប្រភពចំហ សរសេរដោយ Erlang។ វាប្រើពិធីការ **AMQP 0-9-1** ជាចម្បង (ក៏គាំទ្រ MQTT, STOMP តាម Plugin)។ តួនាទីរបស់វាគឺ **ផ្តាច់ទំនាក់ទំនងផ្ទាល់** រវាងអ្នកផ្ញើ (Producer) និងអ្នកទទួល (Consumer) ដោយឱ្យពួកគេទាក់ទងគ្នាតាមរយៈ Broker។

### 🏤 ប្រៀបធៀបជាមួយប្រៃសណីយ៍
| ជីវិតពិត | RabbitMQ |
| :--- | :--- |
| អ្នកផ្ញើសំបុត្រ | **Producer** |
| ការិយាល័យប្រៃសណីយ៍ដែលតម្រៀបសំបុត្រ | **Exchange** |
| ក្បួនតម្រៀប (ទៅតំបន់ណា) | **Binding + Routing Key** |
| ប្រអប់សំបុត្ររបស់អ្នកទទួល | **Queue** |
| អ្នកទទួលសំបុត្រ | **Consumer** |
| ចុះហត្ថលេខាទទួលបាន | **Acknowledgement (Ack)** |
| សំបុត្រដែលផ្ញើមិនដល់ ត្រឡប់មកការិយាល័យពិសេស | **Dead Letter Queue** |

### ❓ ហេតុអ្វីប្រើ Message Queue?
| | Synchronous (ហៅ API ផ្ទាល់) | Asynchronous (តាម RabbitMQ) |
| :--- | :--- | :--- |
| ការរង់ចាំ | Client រង់ចាំរហូតចប់ការងារទាំងអស់ | ឆ្លើយភ្លាម ការងារធ្វើក្រោយ |
| ប្រសិនបើ Service ផ្សេងគាំង | ❌ Request បរាជ័យទាំងមូល | ✅ សារនៅក្នុង Queue រង់ចាំ |
| បន្ទុកខ្ពស់ភ្លាមៗ | ❌ Server លើសបន្ទុក | ✅ Queue ស្រូបយក (Buffer) |
| ការរួមគ្នារវាង Service | ជាប់គ្នាតឹង (Tight coupling) | ផ្តាច់គ្នា (Loose coupling) |
| ការ Scale | ពិបាក | បន្ថែម Consumer បាន |

**ឧទាហរណ៍៖** Order ត្រូវបានបង្កើត ➜ API ឆ្លើយ `202 Accepted` ភ្លាម ➜ Email, Stock, Audit ធ្វើតាមក្រោយតាម Consumer ផ្សេងគ្នា។

### 🏗️ ស្ថាបត្យកម្ម
```
┌──────────┐   Connection (TCP)   ┌──────────────────── RabbitMQ Broker ───────────────────────┐   ┌────────────┐
│ Producer │ ══ Channel ═════════▶│  Virtual Host "/"                                          │   │  Consumer  │
└──────────┘                      │  ┌──────────┐  Binding   ┌─────────┐                       │   └─────▲──────┘
                                  │  │ Exchange │──(key)────▶│ Queue A │══ Channel ════════════╪═════════╝ (ស្តាប់ + Ack)
                                  │  │          │──(key)────▶│ Queue B │══▶ Consumer ផ្សេង
                                  │  └──────────┘            └─────────┘                       │
                                  └────────────────────────────────────────────────────────────┘
```
| ពាក្យ | ន័យ |
| :--- | :--- |
| **Broker** | Server RabbitMQ ទាំងមូល |
| **Virtual Host (vhost)** | "ផ្ទះ" ដាច់ដោយឡែក (Exchange/Queue/Permission ផ្ទាល់ខ្លួន) លំនាំដើម `/` — ប្រើបំបែក Environment ឬ Project |
| **Connection** | TCP Connection ១ ពី App ទៅ Broker (ថ្លៃ ➜ ចែករំលែក) |
| **Channel** | ផ្លូវស្រាលៗក្នុង Connection (Thread ម្នាក់ ១ Channel) — Spring គ្រប់គ្រងឱ្យ |
| **Exchange** | ទទួលសារពី Producer ហើយបញ្ជូនទៅ Queue (Producer មិនផ្ញើចូល Queue ផ្ទាល់) |
| **Binding** | ច្បាប់ភ្ជាប់ Exchange ➜ Queue (ជាមួយ Routing Key/Pattern) |
| **Queue** | ផ្ទុកសារតាមលំដាប់ FIFO រង់ចាំ Consumer |
| **Message** | `body` (Payload) + `properties` (content_type, delivery_mode, message_id ...) + `headers` |
| **Consumer** | ស្តាប់ Queue (Push Model: Broker រុញសារមក) |
| **Ack / Nack** | Consumer ប្រាប់ Broker ថាបានដំណើរការហើយ / បរាជ័យ |
| **DLX / DLQ** | Exchange / Queue សម្រាប់សារបរាជ័យ |

> 📝 **Default Exchange (`""`)៖** ជា Direct Exchange ពិសេសដែលមានស្រាប់។ ផ្ញើទៅវាជាមួយ Routing Key = **ឈ្មោះ Queue** ➜ សារចូល Queue នោះផ្ទាល់ (ឧ. `convertAndSend("", "my.queue", msg)`)។ ក្នុងផ្នែក 2 Fanout ប្រើ `""` ជា Key ដែលមិនសំខាន់។

### ✅ Acknowledgement (ការបញ្ជាក់)
| សកម្មភាព | ន័យ | លទ្ធផល |
| :--- | :--- | :--- |
| `ack` | ដំណើរការជោគជ័យ | Broker លុបសារចេញពី Queue |
| `nack` / `reject` + `requeue=true` | បរាជ័យ ដាក់ត្រឡប់ | សារត្រឡប់ចូល Queue (⚠️ អាច Loop មិនចេះចប់) |
| `nack` / `reject` + `requeue=false` | បរាជ័យ មិនដាក់ត្រឡប់ | លុប **ឬ** ទៅ DLX បើ Queue មាន DLX |
| Consumer **ដាច់** មុន Ack | មិនទាន់បាន Ack | Broker ផ្ញើសារដដែលឱ្យ Consumer ផ្សេង (ដូច្នេះត្រូវ Idempotent — ផ្នែក 5) |

នៅក្នុង Spring `acknowledge-mode: auto` = Method ចប់ដោយគ្មាន Exception ➜ `ack`, បោះ Exception ➜ `nack` (ដោយ `requeue` តាម `default-requeue-rejected`)។

### 🛡️ ដើម្បីកុំឱ្យសារបាត់ ត្រូវមាន ៤ ចំណុច
| # | ចំណុច | ក្នុង Code |
| :---: | :--- | :--- |
| 1 | **Durable Exchange** | `new DirectExchange(name, true, false)` ➜ `durable = true` |
| 2 | **Durable Queue** | `QueueBuilder.durable(...)` |
| 3 | **Persistent Message** | `RabbitTemplate` ផ្ញើ `delivery_mode = 2` តាមលំនាំដើម |
| 4 | **Publisher Confirm + Consumer Ack** | មិនទាន់មានក្នុងកំណត់ត្រា ➜ មើល `RabbitMQ_Production.md` |

> ⚠️ ១–៣ ការពារពេល **Broker Restart**។ ប៉ុន្តែគ្មាន Publisher Confirm ➜ Producer មិនដឹងថា Broker ទទួលសារពិតឬអត់ (ក្នុងកំណត់ត្រា `convertAndSend` ជា Fire-and-forget)។

### 🧱 ប្រភេទ Queue
| ប្រភេទ | លក្ខណៈ | ប្រើពេលណា |
| :--- | :--- | :--- |
| **Classic** | លំនាំដើម សាមញ្ញ (កំណត់ត្រានេះប្រើ) | Dev, ការងារតូច |
| **Quorum** | Replicate តាម Raft ➜ ធន់ពេល Node ដាច់, មាន `delivery-limit` | **Production** (ណែនាំ) |
| **Stream** | Log បន្ថែមតែម្ខាង អានឡើងវិញបាន (ដូច Kafka) | Event ច្រើនខ្លាំង, Replay |

### 📦 ការធានាការបញ្ជូន
| ប្រភេទ | ន័យ | RabbitMQ |
| :--- | :--- | :--- |
| At-most-once | យ៉ាងច្រើនម្តង (អាចបាត់) | `ack-mode: none` |
| **At-least-once** | យ៉ាងតិចម្តង (អាចស្ទួន) | ✅ លំនាំដើមជាមួយ Ack ➜ ត្រូវ **Idempotent** |
| Exactly-once | ម្តងគត់ | ❌ មិនមានដោយខ្លួនឯង ➜ ធ្វើតាម At-least-once + Idempotency |

### 🎯 ពេលណាគួរ / មិនគួរប្រើ
| ✅ គួរប្រើ | ❌ មិនសូវសមស្រប |
| :--- | :--- |
| Background Job (Email, Report, Resize រូប) | ត្រូវការ **Replay** ប្រវត្តិ Event ច្រើនឆ្នាំ ➜ Kafka |
| ចែក Event ទៅ Service ច្រើន (Fanout/Topic) | Throughput ខ្ពស់ខ្លាំង (រាប់លាន/វិនាទី) ➜ Kafka |
| ឱ្យ API ឆ្លើយលឿន ដោយធ្វើការងារក្រោយ | ត្រូវការចម្លើយភ្លាមៗ (Request/Response ធម្មតា ➜ REST) |
| Routing ស្មុគស្មាញ (Topic/Headers), DLQ, TTL, Priority | ត្រូវការលំដាប់សារតឹងរ៉ឹងលើ Consumer ច្រើន |

### 🔌 Port សំខាន់
| Port | ប្រើសម្រាប់ |
| :---: | :--- |
| `5672` | AMQP (App ភ្ជាប់) |
| `5671` | AMQP ជាមួយ TLS |
| `15672` | Management UI / HTTP API |
| `25672` | Erlang Clustering (កុំបើកទៅ Public) |

### 🧭 Overview ➜ ផ្នែកក្នុងឯកសារនេះ
| គំនិត | មើលផ្នែក |
| :--- | :--- |
| Producer / Exchange / Queue / Consumer | 1 |
| Direct / Topic / Fanout | 2 |
| Nack, DLX, DLQ, Retry | 3 |
| Event ក្រោយ DB Commit | 4 |
| At-least-once ➜ Idempotency | 5 |
| Concurrency, Prefetch, UI | 6 |
| Publisher Confirm, Quorum Queue, Outbox | `RabbitMQ_Production.md` |

---

## 0. ទិដ្ឋភាពរួម

### 🗺️ ផ្នែកនីមួយៗដោះស្រាយអ្វី?
| # | ប្រធានបទ | Package | សំណួរដែលវាឆ្លើយ |
| :---: | :--- | :--- | :--- |
| 1 | Producer / Consumer / Queue | `com.example.demo` | ផ្ញើសារ ១ ➜ ទទួលសារ ១ យ៉ាងដូចម្តេច? |
| 2 | Exchange | `com.example.demo` | ផ្ញើសារតែមួយទៅ Queue ច្រើន ឬជ្រើសតាមលក្ខខណ្ឌ? |
| 3 | DLQ + Retry | `com.example.demo` | សារដែលដំណើរការបរាជ័យ ទៅណា? |
| 4 | File Upload Event | `com.example.FileUpload01_demo` | ផ្ទុកឯកសារឡើង ➜ ធ្វើការងារផ្ទៃក្រោយដោយមិនបង្អាក់ API |
| 5 | Idempotency | `com.example.FileUpload01_demo` | សារមកស្ទួន តើមិនឱ្យដំណើរការពីរដងដោយរបៀបណា? |
| 6 | Concurrency / Prefetch | (yml) | ដំណើរការលឿន/ត្រឹមត្រូវ ដោយកំណត់ Consumer ប៉ុន្មាន? |

> 📝 ផ្នែក **1–3** ស្ថិតក្នុង Project `com.example.demo` (App តែមួយ) ហើយផ្នែក **4–6** ស្ថិតក្នុង Project `FileUpload01_demo` (App ផ្សេង)។ ប្រសិនបើអ្នករួមផ្នែក 1–3 ជាមួយគ្នា ត្រូវមើលផ្នែក 7 (Bean ឈ្មោះដូចគ្នា)។

### 🔄 លំហូរសារទូទៅ
```
Producer ──convertAndSend──▶ Exchange ──Binding(Routing Key)──▶ Queue ──▶ Consumer (@RabbitListener)
                                                                 │
                                                  បរាជ័យ (reject, requeue=false)
                                                                 ▼
                                                     DLX (Dead Letter Exchange) ──▶ DLQ
```

### 🧩 0.1. Dependency (`pom.xml`) — Spring Boot 3.x
កំណត់ត្រារបស់អ្នកប្រើ `Jackson2JsonMessageConverter` និង `org.springframework.retry` ដែលជា Style របស់ **Spring Boot 3.x / Spring AMQP 3.x** ដូច្នេះ Dependency គឺ៖
```xml
<!-- RabbitMQ: RabbitTemplate, @RabbitListener, RabbitAdmin (ប្រកាស Queue/Exchange ស្វ័យប្រវត្តិ) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>

<!-- Retry: org.springframework.retry.* (ជាធម្មតាមកជាមួយ spring-rabbit ដោយ Transitive) -->
<!-- បើ IDE រកមិនឃើញ Class ថែមដោយដៃ ៖ -->
<dependency>
    <groupId>org.springframework.retry</groupId>
    <artifactId>spring-retry</artifactId>
</dependency>

<!-- សម្រាប់ Controller សាកល្បង -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- សម្រាប់ផ្នែក 4–5: Database -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```
> 📝 **Spring Boot 4** លែងប្រើ Spring Retry ហើយប្តូរ Converter។ មើលផ្នែក 9។ កំណត់ត្រានេះមិនទាន់ត្រូវនឹង Boot 4 ដោយផ្ទាល់ទេ។

### 🧩 0.2. `application.properties` (ការភ្ជាប់ RabbitMQ)
```properties
# ===== RabbitMQ =====
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=guest
spring.rabbitmq.password=guest
# guest/guest ប្រើបានតែពី localhost ប៉ុណ្ណោះ — Production ត្រូវបង្កើត User ផ្ទាល់ខ្លួន (មើល RabbitMQ_Production.md)

# ===== Database (ផ្នែក 4–5) =====
spring.datasource.url=jdbc:postgresql://localhost:5432/filedb
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update

# ===== Listener (ផ្នែក 6 ក៏អាចដាក់ជា yml) =====
app.file.upload-dir=uploads
```

### 🐳 0.3. RabbitMQ + PostgreSQL ដោយ Docker Compose
```yaml
services:
  rabbitmq:
    image: rabbitmq:3-management     # មាន Management UI
    ports:
      - "5672:5672"                  # AMQP (App ភ្ជាប់)
      - "15672:15672"                # Management UI → http://localhost:15672 (guest/guest)
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: filedb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
```
```bash
docker compose up -d
docker compose ps
```

---

## 1. Producer & Consumer & Queues

### 📘 គំនិត
| ផ្នែក | តួនាទី | Class |
| :--- | :--- | :--- |
| **Producer** | បង្កើត Event ហើយផ្ញើទៅ Exchange | `OrderEventProducer` |
| **Exchange** | ទទួលសារ ហើយបញ្ជូនទៅ Queue តាម Binding | `DirectExchange order.exchange` |
| **Queue** | ផ្ទុកសារ រង់ចាំ Consumer | `order.created.queue` |
| **Consumer** | ស្តាប់ Queue ហើយដំណើរការសារ | `OrderNotificationConsumer` |

```
OrderController ─▶ OrderEventProducer ─▶ [order.exchange] ──key "order.created"──▶ (order.created.queue) ─▶ OrderNotificationConsumer
      (JSON ◀── Jackson2JsonMessageConverter ──▶ Object)
```

### 1.1. Config (`RabbitConfig.java`)
```java
package com.example.demo.config;

import org.springframework.amqp.core.*;
// Boot 3.x / Spring AMQP 3.x ប្រើ Jackson2JsonMessageConverter (Boot 4 ប្តូរទៅ JacksonJsonMessageConverter — មើលផ្នែក 9)
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

// Spring (RabbitAdmin) ប្រកាស Exchange / Queue / Binding ខាងក្រោមទៅ RabbitMQ ស្វ័យប្រវត្តិ ពេល App ភ្ជាប់ Broker លើកដំបូង
@Configuration
public class RabbitConfig {

    // ឈ្មោះ Exchange / Queue / Routing Key ដាក់ជា constant ដើម្បីប្រើឡើងវិញ (Producer, Consumer) មិនឱ្យវាយខុសអក្សរ
    public static final String ORDER_EXCHANGE = "order.exchange";
    public static final String ORDER_CREATED_QUEUE = "order.created.queue";
    public static final String ORDER_CREATED_ROUTING_KEY = "order.created";

    // Exchange ប្រភេទ Direct: បញ្ជូនសារទៅ Queue ដែល Routing Key ដូចគ្នាបេះបិទ
    // (name, durable=true រស់រានពេល Broker Restart, autoDelete=false មិនលុបពេលគ្មាន Queue ភ្ជាប់)
    @Bean
    public DirectExchange orderExchange() {
        return new DirectExchange(ORDER_EXCHANGE, true, false);
    }

    // Queue បែប durable: នៅក្រោយ Broker Restart (សារ persistent តាមលំនាំដើមរបស់ RabbitTemplate)
    @Bean
    public Queue orderCreatedQueue() {
        return QueueBuilder.durable(ORDER_CREATED_QUEUE).build();
    }

    // Binding: ភ្ជាប់ Queue ទៅ Exchange តាម Routing Key — បើគ្មាន Binding សារនឹងបាត់ (Exchange មិនដឹងបញ្ជូនទៅណា)
    // Spring ចាក់ Bean Queue / Exchange តាមឈ្មោះ Parameter
    @Bean
    public Binding orderCreatedBinding(Queue orderCreatedQueue, DirectExchange orderExchange) {
        return BindingBuilder.bind(orderCreatedQueue)
                .to(orderExchange)
                .with(ORDER_CREATED_ROUTING_KEY);
    }

    // ប្តូរ Object ↔ JSON (លំនាំដើមជា Java Serialization ដែលអានមិនបាន និងមិនសុវត្ថិភាព)
    // Spring Boot យក Bean នេះទៅប្រើក្នុង RabbitTemplate និង @RabbitListener ស្វ័យប្រវត្តិ
    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

### 1.2. Producer (`OrderEventProducer.java`)
```java
package com.example.demo.messaging;

import com.example.demo.config.RabbitConfig;
import lombok.RequiredArgsConstructor;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class OrderEventProducer {

    // RabbitTemplate = ឧបករណ៍ផ្ញើសារ (Spring Boot បង្កើតឱ្យ) — Inject តាម Constructor (@RequiredArgsConstructor)
    private final RabbitTemplate rabbitTemplate;

    public void sendOrderCreated(Long orderId, String orderCode) {
        // បង្កើត Event (payload) ដែលនឹងក្លាយជា JSON
        OrderCreatedEvent event = new OrderCreatedEvent(orderId, orderCode);
        // convertAndSend(exchange, routingKey, object): ប្តូរ Object ជា JSON រួចផ្ញើទៅ Exchange
        // Exchange បញ្ជូនទៅ Queue តាម Routing Key (Fire-and-forget: មិនរង់ចាំការបញ្ជាក់ពី Broker)
        rabbitTemplate.convertAndSend(
                RabbitConfig.ORDER_EXCHANGE,
                RabbitConfig.ORDER_CREATED_ROUTING_KEY,
                event
        );
    }

    // record = DTO មិនប្តូរតម្លៃ (Immutable); Jackson 2.12+ បម្លែង record បាន
    // Consumer ក្នុងឯកសារនេះប្រើ Type នេះដោយផ្ទាល់ (OrderEventProducer.OrderCreatedEvent)
    public record OrderCreatedEvent(Long orderId, String orderCode) {}
}
```

### 1.3. Consumer (`OrderNotificationConsumer.java`)
```java
package com.example.demo.messaging;

import com.example.demo.config.RabbitConfig;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Slf4j
@Component
public class OrderNotificationConsumer {

    // ស្តាប់ Queue នេះ: សារចូល ➜ Spring ហៅ Method ខាងក្រោម (JSON ➜ Object ដោយ MessageConverter)
    // ack-mode លំនាំដើម = AUTO: Method ចប់គ្មាន Exception ➜ ack
    // ⚠️ បោះ Exception ដោយគ្មាន DLQ/Retry ➜ សារ requeue ហើយ Loop ជាប់ (មើលផ្នែក 3)
    @RabbitListener(queues = RabbitConfig.ORDER_CREATED_QUEUE)
    public void handleOrderCreated(OrderEventProducer.OrderCreatedEvent event) {
        log.info("Processing order created event: orderId={}, code={}", event.orderId(), event.orderCode());
        // ផ្ញើ notification, email, ឬធ្វើ background task នៅទីនេះ
    }
}
```

### 🆕 1.4. Controller សម្រាប់សាកល្បង (`OrderController.java`)
កំណត់ត្រារបស់អ្នកមាន Producer ប៉ុន្តែគ្មានអ្វីហៅវា ដូច្នេះត្រូវការ Controller មួយ៖
```java
package com.example.demo.controller;

import com.example.demo.messaging.OrderEventProducer;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderEventProducer producer;

    // POST /api/orders/1?code=ORD-001  ➜ ផ្ញើ Event ទៅ RabbitMQ ហើយឆ្លើយភ្លាម (202 Accepted)
    @PostMapping("/{id}")
    public ResponseEntity<String> create(@PathVariable Long id, @RequestParam String code) {
        producer.sendOrderCreated(id, code);                       // ផ្ញើ Event (Asynchronous)
        return ResponseEntity.accepted().body("Order event sent: " + code);
    }
}
```

### 🧪 1.5. Test
```bash
curl -X POST "http://localhost:8080/api/orders/1?code=ORD-001"
```
**លទ្ធផលដែលរំពឹងទុក** (Log របស់ App)៖
```
Processing order created event: orderId=1, code=ORD-001
```
**ពិនិត្យក្នុង UI** (`http://localhost:15672` ➜ **Queues**)៖ `order.created.queue` មាន Column `Ready = 0`, `Unacked = 0` (Consumer ទទួលរួច)។ បើបិទ Consumer (ដក `@RabbitListener`) ហើយផ្ញើសារ ➜ `Ready` នឹងកើន។

---

## 2. Exchange

### 📘 ប្រៀបធៀប ៣ ប្រភេទក្នុងកំណត់ត្រា
| Exchange | ច្បាប់ Routing | Routing Key | ឧទាហរណ៍ក្នុង Code | ប្រើពេលណា |
| :--- | :--- | :--- | :--- | :--- |
| **Direct** | Key ត្រូវដូចគ្នាបេះបិទ | `email.send` | `app.direct.exchange` ➜ `app.direct.email.queue` | Task Queue (ផ្ញើ Email) |
| **Topic** | Key ត្រូវនឹង Pattern | `order.created` ត្រូវនឹង `order.#` | `app.topic.exchange` ➜ `app.topic.order.all.queue` | ចាត់ថ្នាក់ Event តាមប្រភេទ |
| **Fanout** | Broadcast ទៅគ្រប់ Queue | (មិនអើពើ) | `app.fanout.exchange` ➜ `notify` + `audit` | Event ដែលច្រើនអ្នកស្តាប់ |

### 🔎 Wildcard របស់ Topic
| Pattern | ន័យ | `order.created` | `order.item.added` | `payment.created` |
| :--- | :--- | :---: | :---: | :---: |
| `order.#` | `order.` តាមដោយ **សូន្យ ឬច្រើនពាក្យ** | ✅ | ✅ | ❌ |
| `order.*` | `order.` តាមដោយ **ពាក្យតែមួយ** | ✅ | ❌ | ❌ |
| `*.created` | ពាក្យមួយ ដែលបញ្ចប់ដោយ `.created` | ✅ | ❌ | ✅ |

```
Direct : [app.direct.exchange] ──email.send──▶ (app.direct.email.queue)
Topic  : [app.topic.exchange]  ──order.created ✓ order.#──▶ (app.topic.order.all.queue)
Fanout : [app.fanout.exchange] ──────────┬──▶ (app.fanout.notify.queue)
                                         └──▶ (app.fanout.audit.queue)
```

### 2.1. `ExchangeExamplesConfig.java`
```java
package com.example.demo.config;

import org.springframework.amqp.core.*;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ExchangeExamplesConfig {

    // 1. Direct
    public static final String DIRECT_EXCHANGE = "app.direct.exchange";
    public static final String DIRECT_QUEUE = "app.direct.email.queue";
    public static final String DIRECT_KEY = "email.send";

    // 2. Topic
    public static final String TOPIC_EXCHANGE = "app.topic.exchange";
    public static final String TOPIC_ALL_ORDER_QUEUE = "app.topic.order.all.queue";
    public static final String TOPIC_ORDER_PATTERN = "order.#";

    // 3. Fanout
    public static final String FANOUT_EXCHANGE = "app.fanout.exchange";
    public static final String FANOUT_NOTIFY_QUEUE = "app.fanout.notify.queue";
    public static final String FANOUT_AUDIT_QUEUE = "app.fanout.audit.queue";

    // Direct: Routing Key ត្រូវតែដូចគ្នាបេះបិទ (email.send = email.send) — ល្អសម្រាប់ Task Queue
    @Bean
    public DirectExchange appDirectExchange() {
        return new DirectExchange(DIRECT_EXCHANGE, true, false);
    }

    @Bean
    public Queue appDirectQueue() {
        return QueueBuilder.durable(DIRECT_QUEUE).build();
    }

    // Binding Queue ➜ Direct Exchange ជាមួយ Key "email.send"
    @Bean
    public Binding appDirectBinding() {
        return BindingBuilder.bind(appDirectQueue())
                .to(appDirectExchange())
                .with(DIRECT_KEY);
    }

    // Topic: Routing Key ជាពាក្យបំបែកដោយ '.' ហើយ Binding ប្រើ Pattern ('*' = ១ ពាក្យ, '#' = សូន្យ ឬច្រើនពាក្យ)
    @Bean
    public TopicExchange appTopicExchange() {
        return new TopicExchange(TOPIC_EXCHANGE, true, false);
    }

    @Bean
    public Queue appTopicOrderAllQueue() {
        return QueueBuilder.durable(TOPIC_ALL_ORDER_QUEUE).build();
    }

    // "order.#" ត្រូវនឹង: order.created, order.paid, order.item.added ... (តែមិនត្រូវ payment.created)
    @Bean
    public Binding appTopicOrderBinding() {
        return BindingBuilder.bind(appTopicOrderAllQueue())
                .to(appTopicExchange())
                .with(TOPIC_ORDER_PATTERN);
    }

    // Fanout: Broadcast ទៅគ្រប់ Queue ដែលភ្ជាប់ (មិនអើពើ Routing Key) — ល្អពេល Event មានអ្នកស្តាប់ច្រើន
    @Bean
    public FanoutExchange appFanoutExchange() {
        return new FanoutExchange(FANOUT_EXCHANGE, true, false);
    }

    @Bean
    public Queue appFanoutNotifyQueue() {
        return QueueBuilder.durable(FANOUT_NOTIFY_QUEUE).build();
    }

    @Bean
    public Queue appFanoutAuditQueue() {
        return QueueBuilder.durable(FANOUT_AUDIT_QUEUE).build();
    }

    // Fanout Binding មិនត្រូវការ .with(key) — Queue ទាំង ២ (notify, audit) ទទួលសារដូចគ្នា
    @Bean
    public Binding fanoutNotifyBinding() {
        return BindingBuilder.bind(appFanoutNotifyQueue()).to(appFanoutExchange());
    }

    @Bean
    public Binding fanoutAuditBinding() {
        return BindingBuilder.bind(appFanoutAuditQueue()).to(appFanoutExchange());
    }
}
```

### 2.2. `ExchangeDemoMessaging`
```java
package com.example.demo.messaging;

import com.example.demo.config.ExchangeExamplesConfig;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Component;

@Slf4j
@Component
@RequiredArgsConstructor
public class ExchangeDemoMessaging {

    private final RabbitTemplate rabbitTemplate;

    // ⚠️ Method នេះគ្មាន Caller ក្នុង Code ដូច្នេះត្រូវមាន Controller/Runner ហៅ (មើល 2.3)
    public void publishSamples() {
        // ផ្ញើទៅ Direct Queue តាម key "email.send"
        rabbitTemplate.convertAndSend(
                ExchangeExamplesConfig.DIRECT_EXCHANGE,
                ExchangeExamplesConfig.DIRECT_KEY,
                "Send welcome email to user@example.com"
        );

        // ផ្ញើទៅ Topic Exchange ដោយ key "order.created" ➜ ត្រូវនឹង "order.#"
        rabbitTemplate.convertAndSend(
                ExchangeExamplesConfig.TOPIC_EXCHANGE,
                "order.created",
                "Order #1001 created"
        );

        // ផ្ញើទៅ Fanout Exchange ➜ ចូលទាំង notify queue និង audit queue
        rabbitTemplate.convertAndSend(
                ExchangeExamplesConfig.FANOUT_EXCHANGE,
                "",
                "Payment received for Order #1001"
        );
    }

    // Listener ទទួល String: សារត្រូវបានផ្ញើជា JSON String (ដោយសារមាន Jackson converter) ហើយបម្លែងត្រឡប់ជា String
    @RabbitListener(queues = ExchangeExamplesConfig.DIRECT_QUEUE)
    public void listenDirect(String payload) {
        log.info("[DIRECT] {}", payload);
    }

    @RabbitListener(queues = ExchangeExamplesConfig.TOPIC_ALL_ORDER_QUEUE)
    public void listenTopic(String payload) {
        log.info("[TOPIC] {}", payload);
    }

    // Fanout: សារតែមួយ ➜ ចូលទាំង notify និង audit queue ➜ Listener ទាំងពីរ Log
    @RabbitListener(queues = ExchangeExamplesConfig.FANOUT_NOTIFY_QUEUE)
    public void listenFanoutNotify(String payload) {
        log.info("[FANOUT-NOTIFY] {}", payload);
    }

    @RabbitListener(queues = ExchangeExamplesConfig.FANOUT_AUDIT_QUEUE)
    public void listenFanoutAudit(String payload) {
        log.info("[FANOUT-AUDIT] {}", payload);
    }
}
```

### 🆕 2.3. Controller សម្រាប់សាកល្បង
`publishSamples()` គ្មាន Caller ក្នុង Code ដូច្នេះត្រូវការ Controller៖
```java
package com.example.demo.controller;

import com.example.demo.messaging.ExchangeDemoMessaging;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/demo")
@RequiredArgsConstructor
public class ExchangeDemoController {

    private final ExchangeDemoMessaging messaging;

    @PostMapping("/exchanges")
    public String publish() {
        messaging.publishSamples();          // ផ្ញើ ៣ សារ: Direct, Topic, Fanout
        return "Published 3 sample messages";
    }
}
```

### 🧪 2.4. Test
```bash
curl -X POST http://localhost:8080/api/demo/exchanges
```
**លទ្ធផលដែលរំពឹងទុក** (លំដាប់ Log អាចខុសគ្នា)៖
```
[DIRECT] Send welcome email to user@example.com
[TOPIC] Order #1001 created
[FANOUT-NOTIFY] Payment received for Order #1001
[FANOUT-AUDIT] Payment received for Order #1001
```
> 📝 **Fanout** ១ សារ ➜ **២ Log** ដោយសារមាន ២ Queue។ **Direct** និង **Topic** ១ សារ ➜ ១ Log។

> ⚠️ **កំណត់ចំណាំ៖** Listener ទទួល `String` ហើយ Producer ផ្ញើ `String` តាម `RabbitTemplate` ដែលប្រើ Jackson Converter ដូច្នេះ Body ក្លាយជា JSON String (មាន `"..."`) ហើយ Converter បម្លែងត្រឡប់ជា `String`។ ការផ្ញើតាមរយៈ Controller ដូចខាងលើ ដំណើរការបានល្អ។ ប៉ុន្តែបើអ្នក Publish ដោយដៃក្នុង RabbitMQ UI សូមកំណត់ Property `content_type = application/json` ហើយដាក់ Payload ក្នុងសញ្ញា Quote (`"hello"`) បើមិនដូច្នោះទេ Converter អាចមិនអានជា `String` (ខ្ញុំមិនបាន Run ដូច្នេះសូមសាកល្បង)។

---

## 3. DLQ + Retry

### 📘 DLQ គឺអ្វី?
**Dead Letter Queue** = Queue សម្រាប់ទុក "សារងាប់" ដែលមិនអាចដំណើរការបាន ដើម្បីកុំឱ្យវាបាត់ ឬ Loop មិនចេះចប់។ សារក្លាយជា "Dead Letter" នៅពេល៖
| ករណី | ពន្យល់ |
| :--- | :--- |
| Consumer **reject / nack** ដោយ `requeue=false` | ករណីក្នុងកំណត់ត្រា (តាម `RejectAndDontRequeueRecoverer`) |
| សារ **ផុត TTL** | `x-message-ttl` |
| Queue **ពេញ** | `x-max-length` |

### 🔄 លំហូរក្នុងកំណត់ត្រា
```
POST "fail-1"
   ▼
[order.exchange] ──order.notify──▶ (order.notify.queue)  ◀── x-dead-letter-exchange = order.dlx.exchange
                                         │
                                         ▼  Consumer បោះ Exception
                          ┌─ ព្យាយាមទី 1 (t = 0s)  ✗
                          │  រង់ចាំ 1s
                          ├─ ព្យាយាមទី 2 (t ≈ 1s)  ✗
                          │  រង់ចាំ 2s
                          └─ ព្យាយាមទី 3 (t ≈ 3s)  ✗ ➜ Recoverer: RejectAndDontRequeue
                                         │
                                         ▼  (requeue = false)
                          [order.dlx.exchange] ──order.notify.dead──▶ (order.notify.dlq)  ✅ សារស្ថិតនៅទីនេះ
```

### 🔢 គណនា Retry
| Property | តម្លៃ | ន័យ |
| :--- | :--- | :--- |
| `maxAttempts(3)` | 3 | **ព្យាយាមសរុប ៣ ដង** (មិនមែន Retry បន្ថែម ៣ ដង) |
| `backOffOptions(1000, 2.0, 10000)` | 1s, ×2, អតិបរមា 10s | រង់ចាំ 1s ➜ 2s ➜ 4s ➜ ... មិនលើស 10s |
| **ការរង់ចាំជាក់ស្តែង** | **1s + 2s = 3s** | ព្រោះមានតែ ៣ ដង ➜ មានចន្លោះ ២ ដង |

> ⚠️ Comment ក្នុងកំណត់ត្រា "Retry 3 ដង (1s -> 2s -> 4s)" មិនត្រឹមត្រូវទេ៖ ជាក់ស្តែងគឺ ៣ ដងសរុប ជាមួយការរង់ចាំ **1s និង 2s** ប៉ុណ្ណោះ (4s នឹងកើតឡើងលុះត្រាតែ `maxAttempts(4)` ឡើងទៅ)។

### 3.1. `DlqRabbitConfig.java`
```java
package com.example.demo.config;

import org.springframework.amqp.core.*;
import org.springframework.amqp.rabbit.config.SimpleRabbitListenerContainerFactory;
import org.springframework.amqp.rabbit.connection.ConnectionFactory;
import org.springframework.amqp.rabbit.retry.MessageRecoverer;
import org.springframework.amqp.rabbit.retry.RejectAndDontRequeueRecoverer;
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
// ⚠️ ត្រូវពិនិត្យ: Builder របស់ spring-retry ទទួល recoverer ប្រភេទ MethodInvocationRecoverer មិនមែន MessageRecoverer
// Builder សម្រាប់ AMQP គឺ org.springframework.amqp.rabbit.config.RetryInterceptorBuilder (មើលផ្នែក 8.1)
import org.springframework.retry.interceptor.RetryInterceptorBuilder;
import org.springframework.retry.interceptor.RetryOperationsInterceptor;

// ផ្នែក DLQ: សារបរាជ័យ ➜ Retry ក្នុង Memory ៣ ដង ➜ Reject (requeue=false) ➜ DLX ➜ DLQ
@Configuration
public class DlqRabbitConfig {

    public static final String MAIN_EXCHANGE = "order.exchange";
    public static final String MAIN_QUEUE = "order.notify.queue";
    public static final String MAIN_ROUTING_KEY = "order.notify";

    public static final String DEAD_LETTER_EXCHANGE = "order.dlx.exchange";
    public static final String DEAD_LETTER_QUEUE = "order.notify.dlq";
    public static final String DEAD_LETTER_ROUTING_KEY = "order.notify.dead";

    // MAIN_EXCHANGE = "order.exchange" ដូច RabbitConfig (ផ្នែក 1) — ឈ្មោះ Exchange ដូចគ្នា តែ Bean ឈ្មោះខុស ➜ ប្រកាសស្ទួនដោយ Argument ដូចគ្នា (មិន Error)
    @Bean
    public DirectExchange mainExchange() {
        return new DirectExchange(MAIN_EXCHANGE, true, false);
    }

    // DLX = Exchange ធម្មតាមួយ ដែលទទួលសារ "ងាប់" ពី Main Queue
    @Bean
    public DirectExchange deadLetterExchange() {
        return new DirectExchange(DEAD_LETTER_EXCHANGE, true, false);
    }

    // Main Queue កំណត់ឲ្យបញ្ជូនទៅ DLX ពេល message ត្រូវបាន reject/nack
    @Bean
    public Queue mainQueue() {
        return QueueBuilder.durable(MAIN_QUEUE)
                // x-dead-letter-exchange: សារ reject(requeue=false) / ផុត TTL / Queue ពេញ ➜ បញ្ជូនទៅ Exchange នេះ
                // ⚠️ ប្តូរ Argument លើ Queue ដែលមានស្រាប់មិនបាន (PRECONDITION_FAILED) — ត្រូវលុប Queue ចាស់ក្នុង UI
                .withArgument("x-dead-letter-exchange", DEAD_LETTER_EXCHANGE)
                // Routing Key ដែលប្រើពេលបញ្ជូនទៅ DLX (បើមិនដាក់ ប្រើ Key ដើមរបស់សារ)
                .withArgument("x-dead-letter-routing-key", DEAD_LETTER_ROUTING_KEY)
                .build();
    }

    // DLQ សម្រាប់រក្សាទុក message ដែល fail បន្ទាប់ពី retry អស់
    @Bean
    public Queue deadLetterQueue() {
        return QueueBuilder.durable(DEAD_LETTER_QUEUE).build();
    }

    @Bean
    public Binding mainBinding() {
        return BindingBuilder.bind(mainQueue())
                .to(mainExchange())
                .with(MAIN_ROUTING_KEY);
    }

    // DLX ➜ DLQ ដោយប្រើ Key "order.notify.dead"
    @Bean
    public Binding deadLetterBinding() {
        return BindingBuilder.bind(deadLetterQueue())
                .to(deadLetterExchange())
                .with(DEAD_LETTER_ROUTING_KEY);
    }

    // ⚠️ Bean ឈ្មោះ jsonMessageConverter ដូចគ្នាជាមួយ RabbitConfig (1.1) ➜ ក្នុង App តែមួយ Boot បោះ BeanDefinitionOverrideException — ទុកមួយ (ផ្នែក 8.2)
    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }

    // កំណត់ Retry 3 ដង (ចន្លោះ 1s -> 2s -> 4s) ហើយបើនៅតែ fail ➜ reject ទៅ DLQ
    @Bean
    public RetryOperationsInterceptor retryInterceptor() {
        // Recoverer: ធ្វើអ្វីពេល Retry អស់ — RejectAndDontRequeue ➜ បោះ AmqpRejectAndDontRequeueException ➜ Container reject(requeue=false) ➜ ទៅ DLX
        MessageRecoverer recoverer = new RejectAndDontRequeueRecoverer();
        // stateless = Retry ក្នុង Thread តែមួយ (Thread.sleep រវាងការព្យាយាម ➜ រារាំង Consumer Thread)
        return RetryInterceptorBuilder.stateless()
                // ព្យាយាមសរុប ៣ ដង (មិនមែន Retry បន្ថែម ៣): ទី១ ➜ រង់ចាំ 1s ➜ ទី២ ➜ រង់ចាំ 2s ➜ ទី៣ ➜ Recoverer
                .maxAttempts(3)
                // (initialInterval ms, multiplier, maxInterval ms): 1s, 2s, 4s ... កំណត់អតិបរមា 10s
                // ប៉ុន្តែ maxAttempts(3) ប្រើតែ 1s និង 2s
                .backOffOptions(1000, 2.0, 10000)
                .recoverer(recoverer)
                .build();
    }

    // ⚠️ Bean ឈ្មោះ rabbitListenerContainerFactory ជំនួស Factory លំនាំដើមរបស់ Boot សម្រាប់ @RabbitListener ទាំងអស់ក្នុង App (រួមទាំងផ្នែក 1, 2)
    // ហើយ spring.rabbitmq.listener.simple.* (ផ្នែក 6) មិនអនុវត្តលើ Factory នេះ (មើលផ្នែក 8.3)
    @Bean
    public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
            ConnectionFactory connectionFactory,
            MessageConverter jsonMessageConverter,
            RetryOperationsInterceptor retryInterceptor) {
        SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
        factory.setConnectionFactory(connectionFactory);
        factory.setMessageConverter(jsonMessageConverter);
        // ភ្ជាប់ Retry ទៅ Listener ទាំងអស់ដែលប្រើ Factory នេះ
        factory.setAdviceChain(retryInterceptor);
        return factory;
    }
}
```

### 3.2. `OrderNotifyRetryConsumer`
```java
package com.example.demo.messaging;

import com.example.demo.config.DlqRabbitConfig;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Slf4j
@Component
public class OrderNotifyRetryConsumer {

    // Queue នេះមាន DLX — សារបរាជ័យ ៣ ដង ➜ order.notify.dlq
    @RabbitListener(queues = DlqRabbitConfig.MAIN_QUEUE)
    public void handleNotify(String payload) {
        log.info("Trying to send notification for: {}", payload);
        // សាកល្បង: payload មាន "fail" ➜ បោះ Exception ➜ Interceptor Retry ➜ ចុងក្រោយ DLQ
        if (payload.contains("fail")) {
            // Exception ប្រភេទណាក៏ Retry (លំនាំដើម) — Production គួរ Retry តែ Transient Error (Network/Timeout) មិនមែន Validation
            throw new RuntimeException("Simulated temporary failure for: " + payload);
        }
        log.info("Notification sent successfully: {}", payload);
    }

    // ដក @RabbitListener លើ DLQ ចេញ ដើម្បីទុក message ឲ្យពិនិត្យក្នុង RabbitMQ UI មុន
}
```

### 🆕 3.3. Controller សម្រាប់សាកល្បង
```java
package com.example.demo.controller;

import com.example.demo.config.DlqRabbitConfig;
import lombok.RequiredArgsConstructor;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/demo")
@RequiredArgsConstructor
public class DlqDemoController {

    private final RabbitTemplate rabbitTemplate;

    // POST /api/demo/notify?message=hello    ➜ ជោគជ័យ
    // POST /api/demo/notify?message=fail-1   ➜ បរាជ័យ ៣ ដង ➜ DLQ
    @PostMapping("/notify")
    public String notify(@RequestParam String message) {
        rabbitTemplate.convertAndSend(
                DlqRabbitConfig.MAIN_EXCHANGE,        // order.exchange
                DlqRabbitConfig.MAIN_ROUTING_KEY,     // order.notify
                message);
        return "Sent: " + message;
    }
}
```

### 🧪 3.4. Test
```bash
curl -X POST "http://localhost:8080/api/demo/notify?message=hello"     # ជោគជ័យ
curl -X POST "http://localhost:8080/api/demo/notify?message=fail-1"    # បរាជ័យ
```
**លទ្ធផលដែលរំពឹងទុក**៖
```
Trying to send notification for: hello
Notification sent successfully: hello

Trying to send notification for: fail-1        ← t = 0s
Trying to send notification for: fail-1        ← t ≈ 1s
Trying to send notification for: fail-1        ← t ≈ 3s  (ហើយ Stack Trace ប្រភេទ Retry exhausted)
```
**ពិនិត្យក្នុង UI** ➜ **Queues** ➜ `order.notify.dlq`៖ `Ready = 1`។ ចុចឈ្មោះ Queue ➜ **Get messages** ➜ មើល Payload និង Header `x-death` (មានមូលហេតុ `rejected`)។

### 🔁 ផ្ញើសារ DLQ ឡើងវិញ (Replay)
| វិធី | របៀប |
| :--- | :--- |
| ដោយដៃក្នុង UI | **Get messages** ក្នុង DLQ ➜ Publish ទៅ `order.exchange` ជាមួយ Key `order.notify` ➜ Purge DLQ |
| Shovel Plugin | ផ្លាស់ទីសារទាំងអស់ពី DLQ ត្រឡប់ទៅ Queue ដើម |
| Listener ពិសេស | សរសេរ `@RabbitListener` លើ DLQ (កំណត់ត្រាបានដកចេញដើម្បីទុកឱ្យមើលក្នុង UI មុន) |

> 📝 **Get messages** ក្នុង UI ជាមួយ `Ack mode = Nack message requeue true` ទុកសារឱ្យនៅដដែល (មើលប៉ុណ្ណោះ)។

---

## 4. File Upload Event

### 📘 គោលបំណង
ពេលអ្នកប្រើផ្ទុកឯកសារ (Avatar) ឡើង API គួរឆ្លើយលឿន ហើយការងារបន្ទាប់ (Notification, Audit, Process ឯកសារ) ធ្វើដោយ Consumer ផ្ទៃក្រោយ។

```
POST /api/users (multipart)
   │ 1. FileService.upload() ──▶ រក្សាឯកសារលើ Disk
   │ 2. userRepository.save() ──▶ INSERT ក្នុង DB (ទាន់ Commit)
   │ 3. registerSynchronization(afterCommit)
   ▼
DB COMMIT ✅
   ▼ afterCommit()
FileEventProducer ──▶ [file.exchange] ──file.uploaded──▶ (file.uploaded.queue) ──▶ FileUploadedConsumer
                                                              │ បរាជ័យ ៣ ដង
                                                              ▼
                                                   [file.dlx.exchange] ──▶ (file.uploaded.dlq)
```

### 🧠 ហេតុអ្វី Publish នៅ `afterCommit`?
| បើ Publish **មុន** Commit | បើ Publish **ក្រោយ** Commit (កំណត់ត្រារបស់អ្នក ✅) |
| :--- | :--- |
| Consumer អាចទទួលសារ **មុន** Data ចូល DB | Consumer ឃើញ Data ក្នុង DB ជានិច្ច |
| DB Rollback ✗ ប៉ុន្តែសារបានផ្ញើហើយ (សារ "ភូតកុហក") | DB Rollback ➜ មិនមានសារផ្ញើទាល់តែសោះ |
| | ⚠️ ប៉ុន្តែបើ Publish បរាជ័យ ➜ **Event បាត់** (ក្រោម 4.4) |

### 4.1. `FileRabbitConfig`
```java
package com.example.FileUpload01_demo.config;

import org.springframework.amqp.core.*;
import org.springframework.amqp.rabbit.config.SimpleRabbitListenerContainerFactory;
import org.springframework.amqp.rabbit.connection.ConnectionFactory;
import org.springframework.amqp.rabbit.retry.MessageRecoverer;
import org.springframework.amqp.rabbit.retry.RejectAndDontRequeueRecoverer;
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
// ⚠️ ត្រូវពិនិត្យ: ដូចផ្នែក 3.1 — ប្រើ org.springframework.amqp.rabbit.config.RetryInterceptorBuilder (មើលផ្នែក 8.1)
import org.springframework.retry.interceptor.RetryInterceptorBuilder;
import org.springframework.retry.interceptor.RetryOperationsInterceptor;

@Configuration
public class FileRabbitConfig {

    // ២ ក្រុម: Main (file.exchange ➜ file.uploaded.queue) និង DLX (file.dlx.exchange ➜ file.uploaded.dlq)
    public static final String FILE_EXCHANGE = "file.exchange";
    public static final String FILE_UPLOADED_QUEUE = "file.uploaded.queue";
    public static final String FILE_UPLOADED_ROUTING_KEY = "file.uploaded";

    public static final String FILE_DLX_EXCHANGE = "file.dlx.exchange";
    public static final String FILE_UPLOADED_DLQ = "file.uploaded.dlq";
    public static final String FILE_UPLOADED_DLQ_KEY = "file.uploaded.dead";

    @Bean
    public DirectExchange fileExchange() {
        return new DirectExchange(FILE_EXCHANGE, true, false);
    }

    @Bean
    public DirectExchange fileDlxExchange() {
        return new DirectExchange(FILE_DLX_EXCHANGE, true, false);
    }

    @Bean
    public Queue fileUploadedQueue() {
        return QueueBuilder.durable(FILE_UPLOADED_QUEUE)
                // សារ reject(requeue=false) ➜ ទៅ file.dlx.exchange
                .withArgument("x-dead-letter-exchange", FILE_DLX_EXCHANGE)
                .withArgument("x-dead-letter-routing-key", FILE_UPLOADED_DLQ_KEY)
                .build();
    }

    // DLQ: រក្សាសារដែលបរាជ័យ — ពិនិត្យ / ផ្ញើឡើងវិញដោយដៃ ឬ Shovel
    @Bean
    public Queue fileUploadedDlq() {
        return QueueBuilder.durable(FILE_UPLOADED_DLQ).build();
    }

    @Bean
    public Binding fileUploadedBinding() {
        return BindingBuilder.bind(fileUploadedQueue())
                .to(fileExchange())
                .with(FILE_UPLOADED_ROUTING_KEY);
    }

    @Bean
    public Binding fileUploadedDlqBinding() {
        return BindingBuilder.bind(fileUploadedDlq())
                .to(fileDlxExchange())
                .with(FILE_UPLOADED_DLQ_KEY);
    }

    // FileUploadedEvent (record) ↔ JSON; Consumer ប្រើ Type ពី Parameter របស់ Method
    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }

    // Retry ៣ ដង (រង់ចាំ 1s, 2s) ដូចផ្នែក 3 — Recoverer = Reject ➜ DLQ
    @Bean
    public RetryOperationsInterceptor fileRetryInterceptor() {
        MessageRecoverer recoverer = new RejectAndDontRequeueRecoverer();
        return RetryInterceptorBuilder.stateless()
                .maxAttempts(3)
                .backOffOptions(1000, 2.0, 10000)
                .recoverer(recoverer)
                .build();
    }

    // ⚠️ Factory ផ្ទាល់ខ្លួន ➜ Property listener.simple.* របស់ Boot មិនអនុវត្ត (មើលផ្នែក 6 និង 8.3)
    @Bean
    public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
            ConnectionFactory connectionFactory,
            MessageConverter jsonMessageConverter,
            RetryOperationsInterceptor fileRetryInterceptor) {
        SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
        factory.setConnectionFactory(connectionFactory);
        factory.setMessageConverter(jsonMessageConverter);
        factory.setAdviceChain(fileRetryInterceptor);
        return factory;
    }
}
```

### 4.2. `FileUploadedEvent.java` && `FileEventProducer.java`
```java
package com.example.FileUpload01_demo.messaging;

import java.time.Instant;
import java.util.UUID;

// Event ប្រាប់ថា "ឯកសារបានផ្ទុកឡើង" — eventId (UUID) ប្រើការពារការដំណើរការស្ទួន (Idempotency)
public record FileUploadedEvent(
        // ID តែមួយគត់ក្នុង Event នីមួយៗ — សំខាន់បំផុតសម្រាប់ Idempotency
        String eventId,
        String fileName,
        Long userId,
        String userName,
        // ពេលវេលាកើតហេតុ (UTC); Instant ត្រូវការ jackson-datatype-jsr310 (ជាធម្មតាមកជាមួយ Boot)
        Instant occurredAt
) {
    // Factory Method: បង្កើត eventId ថ្មី + ពេលបច្ចុប្បន្ន ដូច្នេះអ្នកហៅមិនចាំបាច់ដាក់ដោយដៃ
    public static FileUploadedEvent of(String fileName, Long userId, String userName) {
        return new FileUploadedEvent(
                UUID.randomUUID().toString(),
                fileName,
                userId,
                userName,
                Instant.now()
        );
    }
}
```

```java
package com.example.FileUpload01_demo.messaging;

import com.example.FileUpload01_demo.config.FileRabbitConfig;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Component;

@Slf4j
@Component
@RequiredArgsConstructor
public class FileEventProducer {

    private final RabbitTemplate rabbitTemplate;

    // ហៅពី UserService ក្រោយ DB Commit
    public void publishFileUploaded(FileUploadedEvent event) {
        log.info("Publishing FileUploadedEvent: eventId={}, fileName={}, userId={}",
                event.eventId(), event.fileName(), event.userId());
        // ផ្ញើទៅ file.exchange ជាមួយ Key file.uploaded ➜ Binding ➜ file.uploaded.queue
        // ⚠️ Fire-and-forget: គ្មានការបញ្ជាក់ថា Broker ទទួលបាន (Publisher Confirm មិនបានបើក) — មើល RabbitMQ_Production.md
        rabbitTemplate.convertAndSend(
                FileRabbitConfig.FILE_EXCHANGE,
                FileRabbitConfig.FILE_UPLOADED_ROUTING_KEY,
                event
        );
    }
}
```

### 4.3. `FileService.java`
> 📝 នេះជាជំនាន់ **សាមញ្ញ** (ពិនិត្យ Extension + Content-Type)។ ជំនាន់ពេញលេញ (Magic Number, Temp File, Re-encode រូប) នៅក្នុង `FileUpload.md`។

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

    // បញ្ជីស (Allow-list) ប្រភេទឯកសារ — Extension និង Content-Type ត្រូវតែត្រូវទាំងពីរ
    private static final Set<String> ALLOWED_EXTENSIONS = Set.of("jpg", "jpeg", "png", "pdf");
    private static final Set<String> ALLOWED_CONTENT_TYPES = Set.of(
            "image/jpeg",
            "image/png",
            "application/pdf"
    );

    // Folder រក្សាទុកឯកសារ (Absolute + normalize)
    private final Path storageDir;

    // ${app.file.upload-dir:uploads}: អានពី properties បើគ្មានប្រើ "uploads"
    public FileService(@Value("${app.file.upload-dir:uploads}") String uploadDir) {
        this.storageDir = Paths.get(uploadDir).toAbsolutePath().normalize();
    }

    // ត្រឡប់ឈ្មោះឯកសារថ្មី (UUID) ដែលត្រូវរក្សាក្នុង DB
    public String upload(MultipartFile file) throws IOException {
        if (file == null || file.isEmpty()) {
            throw new IllegalArgumentException("File must not be empty");
        }

        // ពិនិត្យ Extension + Content-Type
        // ⚠️ Content-Type ដែល Client ផ្ញើអាចក្លែងបាន — ជំនាន់ពេញលេញ (FileUpload.md) ពិនិត្យ Magic Number ផងដែរ
        validateType(file);
        Files.createDirectories(storageDir);

        String ext = getExtension(file.getOriginalFilename());
        // ឈ្មោះថ្មីជា UUID: ការពារ Path Traversal និងឈ្មោះស្ទួន
        String fileName = UUID.randomUUID() + "." + ext;

        Path target = storageDir.resolve(fileName).normalize();
        // ការពារ Path Traversal: Path ចុងក្រោយត្រូវនៅក្នុង storageDir
        if (!target.startsWith(storageDir)) {
            throw new SecurityException("Invalid file path");
        }

        // ⚠️ InputStream មិនត្រូវបានបិទដោយ Code នេះ — គួរប្រើ try-with-resources
        Files.copy(file.getInputStream(), target, StandardCopyOption.REPLACE_EXISTING);
        return fileName;
    }

    // លុបឯកសារ — ពិនិត្យឈ្មោះដើម្បីការពារ Path Traversal ដូចគ្នា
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
}
```

### 4.4. `UserService`
```java
package com.example.FileUpload01_demo.service;

import com.example.FileUpload01_demo.dto.UserResponse;
import com.example.FileUpload01_demo.dto.UsersRequest;
import com.example.FileUpload01_demo.entity.User;
import com.example.FileUpload01_demo.messaging.FileEventProducer;
import com.example.FileUpload01_demo.messaging.FileUploadedEvent;
import com.example.FileUpload01_demo.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.support.TransactionSynchronization;
import org.springframework.transaction.support.TransactionSynchronizationManager;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;

@Slf4j
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;
    private final FileService fileService;
    private final FileEventProducer fileEventProducer;

    // @Transactional: save() និង registerSynchronization() ស្ថិតក្នុង Transaction តែមួយ
    @Transactional
    public UserResponse create(UsersRequest request, MultipartFile file) {
        String savedFileName = null;

        if (file != null && !file.isEmpty()) {
            try {
                // ១. រក្សាឯកសារលើ Disk មុន
                // ⚠️ Disk មិនចូលរួម DB Transaction — បើ Rollback ឯកសារនៅសល់ជាកាកសំណល់
                savedFileName = fileService.upload(file);
            } catch (IOException ex) {
                throw new RuntimeException("Failed to store uploaded file", ex);
            }
        }

        User user = new User();
        user.setUserName(request.getUserName());
        user.setAvatar(savedFileName);

        // ២. រក្សា User ក្នុង DB (ទាន់ Commit ទេ — Commit ពេល Method ចប់)
        User savedUser = userRepository.save(user);

        if (savedFileName != null) {
            // ៣. បង្កើត Event ដែលមាន eventId ថ្មី
            FileUploadedEvent event = FileUploadedEvent.of(
                    savedFileName,
                    savedUser.getId(),
                    savedUser.getUserName()
            );

            // Publish ទៅ RabbitMQ ក្រោយពេល DB transaction commit រួចរាល់
            // មាន Transaction សកម្ម? ➜ ពន្យារការ Publish ដល់ afterCommit
            // (ការពារ Consumer ទទួលសារមុន Data ចូល DB ឬ Publish ហើយ DB Rollback)
            if (TransactionSynchronizationManager.isSynchronizationActive()) {
                TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
                    // ដំណើរការតែក្រោយ DB Commit ជោគជ័យ
                    @Override
                    public void afterCommit() {
                        try {
                            fileEventProducer.publishFileUploaded(event);
                        } catch (Exception ex) {
                            // ⚠️ Publish បរាជ័យ (RabbitMQ ដាច់) ➜ Event បាត់ ព្រោះ DB Commit រួច
                            // ដំណោះស្រាយពេញលេញ: Transactional Outbox (មើល RabbitMQ_Production.md)
                            log.error("Failed to publish file uploaded event after commit: eventId={}",
                                    event.eventId(), ex);
                        }
                    }
                });
            } else {
                // គ្មាន Transaction សកម្ម ➜ Publish ភ្លាម
                fileEventProducer.publishFileUploaded(event);
            }
        }

        return UserResponse.fromEntity(savedUser);
    }

    // លុប User + ឯកសារ Avatar (ឯកសារលុបមុន DB: បើ DB Rollback ឯកសារបាត់ហើយ)
    @Transactional
    public void deleteByName(String userName) {
        userRepository.findByUserName(userName).ifPresent(user -> {
            if (user.getAvatar() != null && !user.getAvatar().isBlank()) {
                try {
                    fileService.delete(user.getAvatar());
                } catch (IOException ex) {
                    throw new RuntimeException("Failed to delete avatar file: " + user.getAvatar(), ex);
                }
            }
            userRepository.delete(user);
        });
    }
}
```

> 📝 `UserController`, `User` Entity, `UsersRequest`, `UserResponse` និង `UserRepository` ដូចក្នុង **`FileUpload.md`** មិនចាំបាច់កែអ្វីទេ។ មានតែ `UserService` ដែលហៅ `fileEventProducer` បន្ថែម។

### 4.5. `FileUploadedConsumer.java` (ជំនាន់ទី ១ — Memory)
```java
package com.example.FileUpload01_demo.messaging;

import com.example.FileUpload01_demo.config.FileRabbitConfig;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@Slf4j
@Component
public class FileUploadedConsumer {

    // ឧទាហរណ៍សាមញ្ញសម្រាប់ការពារ processing ស្ទួនតាម eventId
    // ⚠️ Memory ប៉ុណ្ណោះ: បាត់ពេល Restart, មិនចែកគ្នារវាង Instance ➜ ផ្នែក 5 ប្រើ Database
    private final Set<String> processedEventIds = ConcurrentHashMap.newKeySet();

    // RabbitMQ ធានា "At-least-once": សារអាចមកស្ទួន (Retry, Consumer ដាច់មុន ack ...) ➜ Consumer ត្រូវ Idempotent
    @RabbitListener(queues = FileRabbitConfig.FILE_UPLOADED_QUEUE)
    public void handleFileUploaded(FileUploadedEvent event) {
        // add() ត្រឡប់ false បើមាន eventId នេះរួចហើយ ➜ ស្ទួន ➜ រំលង (Atomic ដោយ ConcurrentHashMap)
        if (!processedEventIds.add(event.eventId())) {
            log.warn("Duplicate event skipped: eventId={}, fileName={}",
                    event.eventId(), event.fileName());
            return;
        }

        log.info("Processing file uploaded event in background: eventId={}, fileName={}, userId={}, userName={}",
                event.eventId(), event.fileName(), event.userId(), event.userName());

        // ធ្វើ task ផ្ទៃក្រោយនៅទីនេះ (ឧទាហរណ៍៖ ផ្ញើ notification, កត់ audit log, ឬ process ឯកសារ)
    }
}
```

### 🧪 4.6. Test
```bash
curl -X POST http://localhost:8080/api/users \
  -F "userName=dara" \
  -F "file=@./avatar.png"
```
**លទ្ធផលដែលរំពឹងទុក** (Log)៖
```
Publishing FileUploadedEvent: eventId=..., fileName=....png, userId=1
Processing file uploaded event in background: eventId=..., fileName=....png, userId=1, userName=dara
```
ផ្ញើ **ដោយគ្មានឯកសារ** (`-F "userName=dara2"`) ➜ **គ្មាន Event** ព្រោះ `savedFileName == null`។

---

## 5. DB Commit vs. Publish & Idempotency

### 📘 ហេតុអ្វីត្រូវ Idempotent?
RabbitMQ ធានាការបញ្ជូនបែប **At-least-once** (យ៉ាងតិចម្តង) មិនមែន Exactly-once ទេ។ សារអាចមកស្ទួន ពេល៖
| ស្ថានភាព | ហេតុផល |
| :--- | :--- |
| Consumer ដំណើរការរួច តែដាច់ មុន Ack | Broker ផ្ញើសារដដែលម្តងទៀត |
| Retry / Requeue | សារត្រូវបានដំណើរការម្តងទៀត |
| Producer ផ្ញើស្ទួន | ឧ. Retry ខាង Client |

**Idempotent** = ដំណើរការសារដដែលម្តងប៉ុន្មានក៏បាន ក៏លទ្ធផលដូចគ្នា។ វិធីធម្មតា៖ ប្រើ `eventId` តែមួយគត់ ហើយកត់ត្រា `eventId` ដែលបានដំណើរការ។

### 📊 ប្រៀបធៀប ២ ជំនាន់
| | ជំនាន់ទី ១ (4.5) | ជំនាន់ទី ២ (5.3) |
| :--- | :---: | :---: |
| ទីតាំងកត់ត្រា | `ConcurrentHashMap` ក្នុង Memory | Table `processed_events` |
| Restart App | ❌ បាត់ | ✅ នៅ |
| Instance ច្រើន | ❌ មិនចែកគ្នា | ✅ ចែកគ្នា (DB តែមួយ) |
| Thread ព្រមគ្នា | ✅ (Atomic `add`) | ✅ (Unique Constraint) |
| ស័ក្តិសមសម្រាប់ | Demo | ជិត Production |

### 5.1. `ProcessedEvent.java`
```java
package com.example.FileUpload01_demo.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.time.Instant;

@Entity
// Table កត់ត្រា eventId ដែលបានដំណើរការរួច
// Unique Constraint = ខ្សែការពារចុងក្រោយប្រឆាំងការដំណើរការស្ទួន (ទោះ Consumer ២ ដំណើរការព្រមគ្នា)
@Table(name = "processed_events", uniqueConstraints = {
        // ⚠️ ត្រូវពិនិត្យ: ជាមួយ Naming Strategy របស់ Boot (event_id) ករណីខ្លះ columnNames ត្រូវប្រើឈ្មោះ Column ជាក់ស្តែង — បើ Error "database column not found" ប្តូរទៅ "event_id"
        @UniqueConstraint(name = "uk_processed_event_id", columnNames = "eventId")
})
@Getter
@Setter
@NoArgsConstructor
public class ProcessedEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // unique = true ស្ទួនជាមួយ @UniqueConstraint ខាងលើ — ដាក់មួយក៏គ្រប់គ្រាន់ (អាចបង្កើត Unique ២)
    @Column(nullable = false, unique = true, length = 100)
    private String eventId;

    @Column(nullable = false)
    private Instant processedAt;

    public ProcessedEvent(String eventId, Instant processedAt) {
        this.eventId = eventId;
        this.processedAt = processedAt;
    }
}
```

### 5.2. `ProcessedEventRepository.java`
```java
package com.example.FileUpload01_demo.repository;

import com.example.FileUpload01_demo.entity.ProcessedEvent;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProcessedEventRepository extends JpaRepository<ProcessedEvent, Long> {
    // Spring Data បង្កើត Query ពីឈ្មោះ Method: ពិនិត្យថាមាន Row ដែល eventId ត្រូវគ្នាឬទេ
    boolean existsByEventId(String eventId);
}
```

### 5.3. `FileUploadedConsumer.java` (ជំនាន់ទី ២ — Database)
> 📝 កំណត់ត្រាដាក់ឈ្មោះចំណងជើងនេះថា `ProcessedEventRepository` ដូចគ្នានឹង 5.2 ប៉ុន្តែខាងក្នុងពិតជា **Consumer** ខ្ញុំបានកែចំណងជើងប៉ុណ្ណោះ។ ជំនាន់នេះ **ជំនួស** ជំនាន់ 4.5 (Class ឈ្មោះដូចគ្នា ត្រូវមានតែមួយ)។

```java
package com.example.FileUpload01_demo.messaging;

import com.example.FileUpload01_demo.config.FileRabbitConfig;
import com.example.FileUpload01_demo.entity.ProcessedEvent;
import com.example.FileUpload01_demo.repository.ProcessedEventRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;

@Slf4j
@Component
@RequiredArgsConstructor
public class FileUploadedConsumer {

    private final ProcessedEventRepository processedEventRepository;

    // ជំនាន់ទី ២: Idempotency ក្នុង Database — ធន់ពេល Restart និងចែកគ្នារវាង Instance ច្រើន
    @RabbitListener(queues = FileRabbitConfig.FILE_UPLOADED_QUEUE)
    // @Transactional: ProcessedEvent និង Business Logic ក្នុង Transaction តែមួយ — បើ Logic បរាជ័យ ➜ Rollback ➜ eventId មិនត្រូវកត់ ➜ Retry បាន
    @Transactional
    public void handleFileUploaded(FileUploadedEvent event) {
        // ជំហាន ១: ពិនិត្យលឿន — មាន eventId នេះរួចហើយ? ➜ រំលង (Ack សារដោយមិនធ្វើអ្វី)
        if (processedEventRepository.existsByEventId(event.eventId())) {
            log.warn("Duplicate event skipped: eventId={}, fileName={}",
                    event.eventId(), event.fileName());
            return;
        }

        try {
            // ជំហាន ២: កត់ eventId ភ្លាម (saveAndFlush ➜ INSERT ភ្លាម ដើម្បីឱ្យ Unique Constraint ដំណើរការនៅទីនេះ មិនមែនពេល Commit)
            processedEventRepository.saveAndFlush(
                    new ProcessedEvent(event.eventId(), Instant.now())
            );
        // ⚠️ ក្នុង @Transactional ដដែល Exception ពី JPA អាចធ្វើឱ្យ Transaction ត្រូវ Mark rollback-only ➜ ពេល Commit អាចបោះ UnexpectedRollbackException (ត្រូវសាកល្បង)
        // ជម្រើស: Insert ក្នុង Method @Transactional(REQUIRES_NEW) ឬ INSERT ... ON CONFLICT DO NOTHING
        } catch (DataIntegrityViolationException ex) {
            // ករណី thread/consumer ២ ទទួល eventId ដូចគ្នាស្ទើរតែព្រមគ្នា
            log.warn("Concurrent duplicate event blocked by unique constraint: eventId={}",
                    event.eventId());
            return;
        }

        // ជំហាន ៣: ធ្វើការងារពិត (ក្នុង Transaction ដដែល)
        log.info("Processing file uploaded event: eventId={}, fileName={}, userId={}, userName={}",
                event.eventId(), event.fileName(), event.userId(), event.userName());

        // ធ្វើ task ផ្ទៃក្រោយ (ផ្ញើ notification, log, process file) នៅទីនេះ
    }
}
```

### 🔄 លំហូរ Idempotency (ជំនាន់ទី ២)
```
សារមក (eventId = A)
   ├─ existsByEventId(A)? ── មាន ──▶ Log "Duplicate" ➜ return (Ack)
   └─ គ្មាន
        ├─ saveAndFlush(A) ── Unique Constraint បរាជ័យ ──▶ Log "Concurrent duplicate" ➜ return
        └─ ជោគជ័យ ➜ ធ្វើការងារ ➜ Commit (ProcessedEvent + Business ក្នុង Transaction តែមួយ)
```

### 🧪 5.4. Test (ផ្ញើសារស្ទួន)
១. ផ្ទុកឯកសារឡើងមួយដង (ដូច 4.6) ហើយ Copy `eventId` ពី Log។
២. ក្នុង RabbitMQ UI ➜ **Exchanges** ➜ `file.exchange` ➜ **Publish message** ➜ Routing key `file.uploaded` ➜ Properties `content_type = application/json` ➜ Payload (ប្រើ `eventId` ដូចដើម)៖
```json
{
  "eventId": "<eventId ដែល Copy>",
  "fileName": "test.png",
  "userId": 1,
  "userName": "dara",
  "occurredAt": "2026-12-13T10:00:00Z"
}
```
**លទ្ធផលដែលរំពឹងទុក**៖
```
Duplicate event skipped: eventId=<...>, fileName=test.png
```
និង Table `processed_events` មានតែ **១ ជួរ** ក្នុង `eventId` នោះ។

---

## 6. Concurrency, Prefetch & RabbitMQ UI Monitoring

### 6.1. `application.yml`
> 📝 កំណត់ត្រាដាក់ Block នេះក្នុង Fence `java` ប៉ុន្តែវាជា **YAML** ខ្ញុំបានកែ Fence ប៉ុណ្ណោះ។

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        # auto = Container Ack ស្វ័យប្រវត្តិពេល Method ចប់ដោយគ្មាន Exception (manual = Ack ដោយដៃ, none = មិន Ack)
        acknowledge-mode: auto
        # ចំនួន Consumer Thread ចាប់ផ្តើមក្នុង Listener នីមួយៗ (3 Thread អានស្របគ្នា)
        # ⚠️ ច្រើន Thread ➜ លំដាប់សារមិនធានា
        concurrency: 3
        # អតិបរមាដែល Container អាចបង្កើនទៅបាន ពេលសារច្រើន
        max-concurrency: 8
        # ចំនួនសារ Unacked ដែល Consumer ម្នាក់ទទួលទុកមុន: 1 = ចែកស្មើ (ល្អពេលការងារយឺត), ធំជាង = Throughput ខ្ពស់
        prefetch: 1
```

### 📘 ពន្យល់ Property
| Property | តម្លៃ | ន័យ | ឥទ្ធិពល |
| :--- | :---: | :--- | :--- |
| `acknowledge-mode` | `auto` | Container Ack ស្វ័យប្រវត្តិ ពេល Method ចប់ដោយគ្មាន Exception | `manual` = Ack ដោយដៃ, `none` = មិន Ack (សារអាចបាត់) |
| `concurrency` | `3` | Consumer Thread ចាប់ផ្តើម ៣ ក្នុង Listener នីមួយៗ | ច្រើន Thread = លឿន តែ **លំដាប់សារមិនធានា** |
| `max-concurrency` | `8` | អតិបរមាដែលអាចកើនទៅ | កើនតាមបរិមាណសារ |
| `prefetch` | `1` | ចំនួនសារ Unacked ដែល Consumer ម្នាក់ទទួលទុក | `1` = ចែកការងារស្មើ (ល្អពេលការងារយឺត) · ធំជាង = Throughput ខ្ពស់ |

### 🧮 Concurrency vs Prefetch (ឧទាហរណ៍)
```
concurrency=3, prefetch=1  ➜  Consumer 3 Thread × 1 សារ = ដំណើរការស្របគ្នាអតិបរមា ៣ សារ
concurrency=8, prefetch=1  ➜  អតិបរមា ៨ សារក្នុងពេលតែមួយ (ពេលបន្ទុកខ្ពស់)
```

### ⚠️ ការផ្សារភ្ជាប់ជាមួយ Factory ផ្ទាល់ខ្លួន (សំខាន់!)
ក្នុងផ្នែក 3 និង 4 អ្នកបានបង្កើត Bean ឈ្មោះ **`rabbitListenerContainerFactory`** ដោយខ្លួនឯង។ Spring Boot **ឈប់** បង្កើត Factory លំនាំដើម (ដែលអនុវត្ត `spring.rabbitmq.listener.simple.*`) ➜ Property ក្នុង 6.1 **ប្រហែលជាមិនមានប្រសិទ្ធភាព** លើ Listener ដែលប្រើ Factory ផ្ទាល់ខ្លួននេះ។ វិធីដោះស្រាយមានក្នុងផ្នែក 8។

### 🖥️ 6.2. ការមើលក្នុង RabbitMQ UI (`http://localhost:15672`)
| ផ្ទាំង | មើលអ្វី | ប្រាប់អ្នកអ្វី |
| :--- | :--- | :--- |
| **Overview** | Message rates (publish / deliver / ack) | ប្រព័ន្ធដំណើរការឬទេ |
| **Connections / Channels** | ចំនួនការភ្ជាប់ | Consumer ភ្ជាប់ឬទេ |
| **Exchanges** ➜ ចុចឈ្មោះ ➜ **Bindings** | Exchange ភ្ជាប់ទៅ Queue ណាខ្លះ + Routing Key | Binding ត្រូវឬទេ |
| **Queues** | `Ready` · `Unacked` · `Total` · `Consumers` | សារកកស្ទះ? Consumer មានទេ? |
| **Queues** ➜ ឈ្មោះ ➜ **Get messages** | មើល Payload/Header | ពិនិត្យសារក្នុង DLQ |
| **Queues** ➜ **Purge Messages** | លុបសារទាំងអស់ក្នុង Queue | សម្អាតពេល Test |

| Column | ន័យ | សញ្ញាមិនប្រក្រតី |
| :--- | :--- | :--- |
| `Ready` | សាររង់ចាំ Consumer | កើនជានិច្ច ➜ Consumer យឺត/គ្មាន |
| `Unacked` | ដឹកជញ្ជូនហើយ តែមិនទាន់ Ack | ខ្ពស់ជានិច្ច ➜ Consumer គាំង ឬ `prefetch` ធំពេក |
| `Consumers` | ចំនួន Consumer | `0` ➜ គ្មានអ្នកស្តាប់ |
| DLQ `Ready` | សារបរាជ័យ | `> 0` ➜ ត្រូវស៊ើបអង្កេត |

### 🖥️ ពាក្យបញ្ជា (ជម្រើស)
```bash
docker compose exec rabbitmq rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
docker compose exec rabbitmq rabbitmqctl list_exchanges name type
docker compose exec rabbitmq rabbitmqctl list_bindings
```

---

## 7. ⚠️ ចំណុចដែលរកឃើញក្នុង Code
ខ្ញុំ **មិនបានកែ** Code របស់អ្នកទេ។ នេះជាបញ្ជីរបស់អ្វីដែលខ្ញុំឃើញ (ខ្ញុំមិនបាន Compile ដូច្នេះចំណុចខ្លះជា "ត្រូវពិនិត្យ")៖

| # | ទីតាំង | បញ្ហា | កម្រិត | ដំណោះស្រាយ |
| :---: | :--- | :--- | :---: | :--- |
| 1 | 3.1 / 4.1 `import ...retry.interceptor.RetryInterceptorBuilder` | Builder នេះ (spring-retry) ទទួល `recoverer(MethodInvocationRecoverer)` ប៉ុន្តែ Code ដាក់ `MessageRecoverer` ➜ ទំនងជា **Compile Error**។ Builder សម្រាប់ AMQP ទទួល `MessageRecoverer` ត្រឹមត្រូវ | 🔴 | ប្តូរ Import (ផ្នែក 8.1) |
| 2 | 1.1 + 3.1 `jsonMessageConverter` | Bean ឈ្មោះដូចគ្នាក្នុង ២ Config ក្នុង **App តែមួយ** ➜ Boot បោះ `BeanDefinitionOverrideException` | 🔴 | ទុកមួយ (ផ្នែក 8.2) |
| 3 | 3.1 `rabbitListenerContainerFactory` | ជំនួស Factory លំនាំដើម ➜ **Listener ទាំងអស់** (ផ្នែក 1, 2) ក៏ប្រើ Retry ដែរ ហើយ Property `listener.simple.*` មិនអនុវត្ត | 🟠 | ប្រើ Configurer (ផ្នែក 8.3) |
| 4 | 3.1 / 4.1 Comment | "1s -> 2s -> 4s" មិនត្រឹមត្រូវ (ជាក់ស្តែង 1s, 2s) | 🟡 | ក្នុងឯកសារនេះបានពន្យល់ហើយ |
| 5 | 3.1 Stateless Retry | Retry ដោយ `Thread.sleep` ក្នុង Consumer Thread ➜ រារាំង Thread ពេលរង់ចាំ | 🟡 | សម្រាប់ Backoff វែង ប្រើ Retry Queue + TTL (មើល `RabbitMQ.md` ផ្នែក 12) |
| 6 | 4.4 `UserService` | ឯកសារចូល Disk **មុន** DB Commit ➜ បើ Rollback ឯកសារនៅសល់ | 🟡 | លុបឯកសារពេល Rollback (`afterCompletion`) |
| 7 | 4.4 `afterCommit` | Publish បរាជ័យ ➜ **Event បាត់** (DB Commit រួច) | 🟠 | Transactional Outbox (`RabbitMQ_Production.md`) |
| 8 | 4.3 `FileService` | ពិនិត្យតែ Extension + Content-Type (Client ក្លែងបាន); `getInputStream()` មិនបិទ | 🟡 | ប្រើជំនាន់ពេញលេញក្នុង `FileUpload.md` |
| 9 | 4.5 Idempotency ក្នុង Memory | បាត់ពេល Restart, មិនចែកគ្នារវាង Instance | 🟡 | ប្រើ 5.3 |
| 10 | 5.1 `@UniqueConstraint(columnNames = "eventId")` + `unique = true` | ស្ទួនគ្នា (អាចបង្កើត Unique ២); ឈ្មោះ Column ក្នុង `columnNames` អាចត្រូវតែជា `event_id` ជាមួយ Naming Strategy របស់ Boot | 🟡 | ដាក់មួយ ហើយពិនិត្យ Table ដែលបង្កើត |
| 11 | 5.3 `catch DataIntegrityViolationException` ក្នុង `@Transactional` | Transaction អាចត្រូវ Mark `rollback-only` ➜ `UnexpectedRollbackException` ពេល Commit | 🟠 | ប្រើ `REQUIRES_NEW` ឬ `INSERT ... ON CONFLICT DO NOTHING` (ត្រូវសាកល្បង) |
| 12 | កំណត់ត្រាទូទៅ | ចំណងជើង 5.3 ខុស, "4.4" ប្រើពីរដង, Block YAML ដាក់ Fence `java`, Fence ៤ Backtick បិទដោយ ៣ | 🟢 | កែក្នុងឯកសារនេះរួច |
| 13 | 4.1 / 3.1 | Error មួយប្រភេទ (ឧ. JSON ខូច ➜ Deserialize បរាជ័យ) ក៏ត្រូវ Retry ដែរ ទោះគ្មានប្រយោជន៍ | 🟡 | ប្រភេទ Exception ដែលមិនគួរ Retry ត្រូវកំណត់ (ផ្នែក 8.3) |

---

## 8. វិធីកែ (ជម្រើសណែនាំ)
> 📝 នេះជាជម្រើស មិនមែនជំនួស Code របស់អ្នកទេ។ ពិនិត្យ និងសាកល្បងមុនប្រើ។

### 8.1. Import ត្រឹមត្រូវ (Boot 3.x)
```java
// ❌ ដើម
import org.springframework.retry.interceptor.RetryInterceptorBuilder;

// ✅ Builder របស់ Spring AMQP (ទទួល MessageRecoverer)
import org.springframework.amqp.rabbit.config.RetryInterceptorBuilder;
```
Class `RetryOperationsInterceptor` នៅតែ `org.springframework.retry.interceptor.RetryOperationsInterceptor` ដដែល។ (ខ្ញុំបានផ្ទៀងផ្ទាត់ពី Javadoc ថា `recoverer(...)` របស់ AMQP Builder ទទួល `MessageRecoverer` ហើយរបស់ spring-retry ទទួល `MethodInvocationRecoverer`។ ខ្ញុំមិនបាន Compile។)

### 8.2. Converter តែមួយ
បង្កើត `jsonMessageConverter` **តែមួយកន្លែង** (ឧ. ក្នុង `RabbitConfig`) ហើយលុបចេញពី `DlqRabbitConfig`។ Config ផ្សេងទទួលវាតាម Parameter (`MessageConverter jsonMessageConverter`) ដូចដែលមានស្រាប់។

### 8.3. ប្រើ Configurer ដើម្បីរក្សា `application.yml`
```java
@Bean
public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
        SimpleRabbitListenerContainerFactoryConfigurer configurer,   // Boot ផ្តល់ឱ្យ: អនុវត្ត listener.simple.* រួចហើយ
        ConnectionFactory connectionFactory,
        RetryOperationsInterceptor retryInterceptor) {

    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    configurer.configure(factory, connectionFactory);   // ➜ concurrency, prefetch, ack-mode ពី yml + MessageConverter Bean
    factory.setAdviceChain(retryInterceptor);           // បន្ថែម Retry
    return factory;
}
```
> 📝 Boot ដាក់ `MessageConverter` Bean (Jackson) ទៅក្នុង Factory តាម Configurer ដូច្នេះមិនចាំបាច់ `setMessageConverter` ទេ (ខ្ញុំមិនបាន Run ដូច្នេះសូមសាកល្បង)។

**ជម្រើសសាមញ្ញជាង** (Boot 3.x) ដោយគ្មាន Bean ផ្ទាល់ខ្លួន ➜ ប្រើ Property៖
```yaml
spring:
  rabbitmq:
    listener:
      simple:
        acknowledge-mode: auto
        concurrency: 3
        max-concurrency: 8
        prefetch: 1
        retry:
          enabled: true
          initial-interval: 1s
          multiplier: 2.0
          max-attempts: 3
          max-interval: 10s
        default-requeue-rejected: false   # បរាជ័យ ➜ មិន Requeue ➜ ទៅ DLQ (Queue ត្រូវមាន x-dead-letter-exchange)
```

---

## 9. Spring Boot 4 ខុសអ្វី?
កំណត់ត្រារបស់អ្នកជា Style Boot 3.x។ បើប្តូរទៅ **Boot 4** (Spring AMQP 4)៖
| ប្រធានបទ | Boot 3.x (កំណត់ត្រា) | Boot 4 |
| :--- | :--- | :--- |
| JSON Converter | `Jackson2JsonMessageConverter` | `JacksonJsonMessageConverter` (`Jackson2...` Deprecated) |
| Retry | `spring-retry` (`RetryInterceptorBuilder`) | **Spring Retry ត្រូវបានដកចេញ** ➜ ប្រើ Retry ថ្មីរបស់ Spring Framework / `RabbitListenerRetrySettingsCustomizer` ឬ Retry Queue |
| Jackson | `com.fasterxml.jackson` | `tools.jackson` (Jackson 3) |

> ⚠️ ខ្ញុំមិនទាន់បានផ្ទៀងផ្ទាត់ឈ្មោះ Property Retry ពេញលេញរបស់ Boot 4 ទេ។ ផ្នែក Retry ក្នុង `RabbitMQ_Production.md` ប្រើ Quorum Queue + `delivery-limit` ដែលមិនពឹងលើ Spring Retry។

---

## 10. Troubleshooting
| បញ្ហា | មូលហេតុ | ដំណោះស្រាយ |
| :--- | :--- | :--- |
| `BeanDefinitionOverrideException: jsonMessageConverter` | Bean ឈ្មោះដូចគ្នា ២ កន្លែង | ទុក Bean តែមួយ (8.2) |
| Compile Error ត្រង់ `.recoverer(recoverer)` | Import `RetryInterceptorBuilder` ខុស Package | 8.1 |
| `PRECONDITION_FAILED - inequivalent arg 'x-dead-letter-exchange'` | បានប្តូរ Argument របស់ Queue ដែលមានស្រាប់ | លុប Queue ចាស់ក្នុង UI ហើយ Restart |
| សារវិលជុំមិនឈប់ (Log ដដែលៗ) | Listener បោះ Exception ដោយគ្មាន DLQ/Retry ➜ Requeue | កំណត់ `default-requeue-rejected=false` ឬមាន DLX + Reject |
| សារចូល Queue តែ `Consumers = 0` | Consumer មិនភ្ជាប់ / ឈ្មោះ Queue ខុស | ពិនិត្យ Log + UI ➜ Queues |
| សារបាត់ (មិនចូល Queue ណាមួយ) | គ្មាន Binding ឬ Routing Key ខុស | UI ➜ Exchanges ➜ Bindings |
| `MessageConversionException` | JSON មិនត្រូវនឹង Type ឬ `content_type` មិនមែន JSON | ពិនិត្យ Payload + Header |
| `Instant` Deserialize Error | ខ្វះ `jackson-datatype-jsr310` | ថែម Dependency (ជាធម្មតាមកជាមួយ Boot) |
| Event មិនត្រូវបាន Publish (ផ្នែក 4) | ហៅក្រៅ Transaction ឬ Publish បរាជ័យក្នុង `afterCommit` | ពិនិត្យ Log `Failed to publish file uploaded event` |
| `Duplicate entry` / Unique Violation ក្នុង Log | ការការពារ Idempotency ដំណើរការ ✅ | ធម្មតា |
| `Connection refused` ទៅ 5672 | RabbitMQ មិនទាន់ Run | `docker compose up -d` |

---

## 11. 📌 សង្ខេប
| ផ្នែក | ចំណុចសំខាន់ |
| :--- | :--- |
| 1 | Producer ➜ Exchange ➜ (Binding) ➜ Queue ➜ Consumer; JSON Converter ជំនួស Java Serialization |
| 2 | Direct = Key ដូចគ្នា · Topic = Pattern (`*`, `#`) · Fanout = Broadcast |
| 3 | DLQ = Queue សម្រាប់សារបរាជ័យ; `maxAttempts(3)` = ៣ ដងសរុប (រង់ចាំ 1s, 2s) |
| 4 | Publish **ក្រោយ Commit** ដើម្បី Consumer ឃើញ Data ពិត; ប៉ុន្តែអាចបាត់ Event ➜ Outbox |
| 5 | At-least-once ➜ Consumer ត្រូវ **Idempotent** (`eventId` + Unique Constraint) |
| 6 | `concurrency`, `prefetch`, `ack-mode`; Factory ផ្ទាល់ខ្លួនធ្វើឱ្យ Property មិនអនុវត្ត |
| 7–8 | មានចំណុច ៣ ដែលគួរកែមុនគេ: Import Retry, Bean ស្ទួន, Factory |

**បន្ទាប់ពីនេះ៖** Transactional Outbox, Publisher Confirms, Manual Ack, Quorum Queue → `RabbitMQ_Production.md`

> 📝 **កំណត់ចំណាំ៖** លទ្ធផល Test ទាំងអស់ជាលទ្ធផលដែលរំពឹងទុក ខ្ញុំមិនបាន Run គម្រោងនេះ។ ឈ្មោះ Property និង Class របស់ Spring AMQP / Boot អាចខុសគ្នាបន្តិចតាមកំណែ។
