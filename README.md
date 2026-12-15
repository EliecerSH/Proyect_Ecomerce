# Pedidos360 / NexusTech — Plataforma E-Commerce de Microservicios

Plataforma de comercio electrónico de tecnología (notebooks, smartphones, componentes, gaming) construida con **arquitectura de microservicios orientada a eventos** y desplegada en **AWS (EC2)**.

- **Frontend:** SPA en React 18 + Vite, con login de Microsoft Entra ID (Azure AD / MSAL).
- **Backend:** 8 microservicios en Java 17 + Spring Boot 4.1.
- **Mensajería:** RabbitMQ para tareas y Kafka para eventos.
- **Datos:** PostgreSQL 16, Amazon DynamoDB y un servidor de imágenes Nginx.
- **Pagos:** WebPay Plus (Transbank), con detección de fraude.
- **CI/CD:** GitHub Actions → Amazon ECR → despliegue en EC2 vía AWS SSM.

> Este README da la vista general del sistema. Cada stack tiene además su propio README con más detalle (ver [Documentación adicional](#-documentación-adicional)).

---

## 📋 Tabla de contenidos

1. [Estructura del repositorio](#-estructura-del-repositorio)
2. [Arquitectura](#-arquitectura)
3. [Microservicios](#-microservicios)
4. [Mensajería: RabbitMQ y Kafka](#-mensajería-rabbitmq-y-kafka)
5. [Flujo de compra completo](#-flujo-de-compra-completo)
6. [Seguridad y autenticación](#-seguridad-y-autenticación)
7. [Stack tecnológico](#-stack-tecnológico)
8. [Puesta en marcha](#-puesta-en-marcha)
9. [Variables de entorno](#-variables-de-entorno)
10. [CI/CD](#-cicd)
11. [Pruebas](#-pruebas)
12. [Observaciones y pendientes](#-observaciones-y-pendientes)
13. [Documentación adicional](#-documentación-adicional)

---

## 📁 Estructura del repositorio

El proyecto se divide en **5 stacks**. Cada uno se despliega en **su propia EC2**, con su `docker-compose.yml`, su `.env.example` y su workflow de GitHub Actions.

```
.
├── Frontend_dev/        # SPA React + Vite servida por Nginx (puerto 80)
├── Backend_dev/         # ms-usuarios (8081), ms-productos (8082), ms-carrito (8083)
├── Backend_dev02/       # ms-ordenes (8084), ms-notificaciones (8085), ms-auditoria (8086), RabbitMQ
├── Backend_dev03/       # ms-pagos (8087), ms-recomendaciones (8088), Kafka, Kafka UI
│   └── docs/            # RABBITMQ_VS_KAFKA.md, MEJORAS.md
└── Data_dev/            # PostgreSQL 16 (5432) + servidor de imágenes Nginx (8090)
```

| Stack | Contenido | Puertos |
|---|---|---|
| **Frontend_dev** | React 18, Vite 5, MSAL, Nginx | 80 |
| **Backend_dev** | ms-usuarios, ms-productos, ms-carrito | 8081, 8082, 8083 |
| **Backend_dev02** | ms-ordenes, ms-notificaciones, ms-auditoria, RabbitMQ | 8084, 8085, 8086, 5672, 15672 |
| **Backend_dev03** | ms-pagos, ms-recomendaciones, Kafka (KRaft), Kafka UI | 8087, 8088, 9092, 8089 |
| **Data_dev** | PostgreSQL 16, image-server (Nginx) | 5432, 8090 |

Todos los contenedores usan la red Docker externa **`ecommerce-network`**.

---

## 🏛 Arquitectura

```mermaid
flowchart TB
    User([Usuario / Navegador])
    AAD[Microsoft Entra ID]
    WP[WebPay Plus - Transbank]
    DDB[(Amazon DynamoDB)]

    subgraph FE[EC2 Frontend_dev]
        SPA[React + MSAL :80]
    end

    subgraph B1[EC2 Backend_dev]
        USU[ms-usuarios :8081]
        PRO[ms-productos :8082]
        CAR[ms-carrito :8083]
    end

    subgraph B2[EC2 Backend_dev02]
        ORD[ms-ordenes :8084]
        NOT[ms-notificaciones :8085]
        AUD[ms-auditoria :8086]
        RMQ[(RabbitMQ :5672)]
    end

    subgraph B3[EC2 Backend_dev03]
        PAG[ms-pagos :8087]
        REC[ms-recomendaciones :8088]
        KAF[(Kafka :9092)]
    end

    subgraph D[EC2 Data_dev]
        PG[(PostgreSQL :5432)]
        IMG[image-server :8090]
    end

    User --> SPA
    SPA <-->|OAuth2 / OIDC| AAD
    SPA -->|REST + Bearer JWT| USU & PRO & CAR & ORD & AUD & PAG & REC
    SPA -->|imágenes| IMG

    CAR -->|REST: precio y stock| PRO
    ORD -->|REST: precio y stock| PRO
    PAG -->|REST: orden del usuario| ORD
    REC -->|REST: catálogo público| PRO
    PAG <-->|create / commit| WP

    ORD -->|orden.creada| RMQ
    RMQ -->|stock.queue| PRO
    RMQ -->|notificaciones.queue| NOT

    PAG -->|pagos.intentos / resultados / alertas-fraude| KAF
    KAF -->|pagos.resultados| ORD & REC
    PRO & ORD & PAG -.->|auditoria.eventos| KAF
    KAF -.->|auditoria.eventos| AUD

    USU & PRO & CAR & ORD & AUD & PAG --> PG
    REC --> DDB
```

**Principios de diseño**

- **Un dueño por dato:** cada servicio gestiona sus tablas. La comunicación entre servicios se hace por REST (consultas) o por eventos (cambios de estado).
- **El backend decide los montos.** ms-ordenes toma precio y stock de ms-productos, ignorando el precio que envía el navegador. ms-pagos obtiene el monto desde ms-ordenes.
- **Dos brokers, cada uno para lo suyo:** RabbitMQ para tareas que se ejecutan una vez (descontar stock, enviar correo) y Kafka para eventos que varios consumidores leen o que conviene poder releer (pagos, auditoría, interacciones). La justificación está en [`Backend_dev03/docs/RABBITMQ_VS_KAFKA.md`](Backend_dev03/docs/RABBITMQ_VS_KAFKA.md).

---

## 🧩 Microservicios

| Servicio | Puerto | Base path | Persistencia | Mensajería | Responsabilidad |
|---|---|---|---|---|---|
| **ms-usuarios** | 8081 | `/api/v1/usuarios` | PostgreSQL (`usuarios`) | — | Perfil y datos de despacho, ligados al `oid` de Azure |
| **ms-productos** | 8082 | `/api/v1/productos` | PostgreSQL (`productos`) | Consume RabbitMQ (stock). Publica Kafka (auditoría) | Catálogo, CRUD (Admin), descuento de stock |
| **ms-carrito** | 8083 | `/api/v1/carrito` | PostgreSQL (`carritos`, `carrito_items`) | — | Carrito por usuario. Valida contra ms-productos con circuit breaker (Resilience4j) |
| **ms-ordenes** | 8084 | `/api/v1/ordenes` | PostgreSQL | Publica RabbitMQ (`orden.creada`). Consume Kafka (`pagos.resultados`). Publica Kafka (auditoría) | Órdenes y su ciclo de estados |
| **ms-notificaciones** | 8085 | `/api/v1/notificaciones` | — | Consume RabbitMQ | Correo de confirmación por SMTP (con modo simulado) |
| **ms-auditoria** | 8086 | `/api/v1/auditoria` | PostgreSQL (`RegistroAuditoria`) | Consume Kafka (`auditoria.eventos`) | Traza de todos los eventos del sistema (solo Admin) |
| **ms-pagos** | 8087 | `/api/pagos` | PostgreSQL (schema `pagos`) | Kafka: produce y consume | WebPay Plus y antifraude (velocity check) |
| **ms-recomendaciones** | 8088 | `/api/v1/recomendaciones` | Amazon DynamoDB (tabla única) | Kafka: produce y consume | Recomendaciones personalizadas, populares y similares |

### Endpoints principales

<details>
<summary><b>ms-usuarios</b> — <code>/api/v1/usuarios</code></summary>

| Método | Ruta | Acceso |
|---|---|---|
| GET | `/me` | User/Admin. Devuelve los claims del JWT |
| GET | `/me/perfil` | User/Admin. Perfil buscado por `oid` de Azure |
| POST | `/` | User/Admin. Registra el perfil (el rol siempre queda `User`) |
| GET / PUT / DELETE | `/{id}` | Admin o dueño del perfil |
| GET | `/` | Admin |
</details>

<details>
<summary><b>ms-productos</b> — <code>/api/v1/productos</code></summary>

| Método | Ruta | Acceso |
|---|---|---|
| GET | `/`, `/{id}`, `/categoria/{categoria}` | Público |
| POST | `/` | Admin |
| PUT / DELETE | `/{id}` | Admin |
</details>

<details>
<summary><b>ms-carrito</b> — <code>/api/v1/carrito</code> (User/Admin)</summary>

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Obtiene el carrito, o lo crea si no existe |
| POST | `/items` | Agrega un producto o suma unidades |
| DELETE | `/items/{productoId}` | Quita un ítem |
| DELETE | `/` | Vacía el carrito |
</details>

<details>
<summary><b>ms-ordenes</b> — <code>/api/v1/ordenes</code> (User/Admin)</summary>

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/` | Crea una orden (precios validados contra ms-productos) |
| GET | `/` | Órdenes del usuario autenticado |
| GET | `/{id}` | Detalle de una orden |
| DELETE | `/{id}` | Elimina una orden pendiente |

Estados: `PENDIENTE_PAGO` → `PAGADA` \| `PAGO_RECHAZADO`. Sin pasarela de pago (`PAGO_REQUERIDO=false`) la orden pasa directo a `PROCESADA`.
</details>

<details>
<summary><b>ms-notificaciones</b>, <b>ms-auditoria</b></summary>

| Servicio | Método | Ruta | Acceso |
|---|---|---|---|
| ms-notificaciones | POST | `/api/v1/notificaciones/test-email` | Desactivado por defecto (`NOTIFICACIONES_TEST_ENDPOINT=true` para la demo) |
| ms-auditoria | GET | `/api/v1/auditoria` | Admin. Devuelve los últimos 500 eventos |
</details>

<details>
<summary><b>ms-pagos</b> — <code>/api/pagos</code></summary>

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/iniciar` | User/Admin | `{orderId}` → `{orderId, url, token}` de WebPay |
| GET/POST | `/retorno` | Pública | `return_url` de WebPay: hace `commit` y redirige a `FRONTEND_URL/pedidos?paymentStatus=…` |
| GET | `/orden/{orderId}` | Dueño o Admin | Estado del pago |

Respuestas de `/iniciar`: `429` (bloqueo antifraude), `403` (orden ajena), `404`, `409` (orden ya pagada) y `503` (ms-ordenes o Kafka caídos).
</details>

<details>
<summary><b>ms-recomendaciones</b> — <code>/api/v1/recomendaciones</code></summary>

| Método | Ruta | Acceso |
|---|---|---|
| GET | `/me?limit=8` | User/Admin |
| GET | `/populares?limit=8` | Público |
| GET | `/productos/{id}/similares?limit=4` | Público |
| POST | `/interacciones` `{productoId, accion}` | User/Admin (responde 202) |
| POST | `/admin/simular?cantidad=200&usuarios=10` | Admin |
</details>

Todos los servicios exponen `GET /actuator/health`.

---

## 📨 Mensajería: RabbitMQ y Kafka

### RabbitMQ (EC2 Backend_dev02) — tareas

Exchange `pedidos360.exchange` (tipo *topic*), routing key `pedidos360.orden.creada`:

| Cola | Productor | Consumidor | Acción |
|---|---|---|---|
| `pedidos360.stock.queue` | ms-ordenes | ms-productos | Descuenta el stock en una transacción. Hace 3 reintentos y luego descarta el mensaje sin reencolarlo |
| `pedidos360.notificaciones.queue` | ms-ordenes | ms-notificaciones | Envía el correo de confirmación |

### Kafka (EC2 Backend_dev03) — eventos

Kafka 4.1 en modo KRaft (sin Zookeeper). El contenedor `kafka-init` crea los tópicos con 3 particiones, más un `.DLT` por tópico. `auto.create.topics` está desactivado.

| Tópico | Key | Productor | Consumer groups |
|---|---|---|---|
| `pagos.intentos` | clientId | ms-pagos | `ms-pagos-antifraude` |
| `pagos.resultados` | orderId | ms-pagos | `ms-ordenes`, `ms-recomendaciones` |
| `pagos.alertas-fraude` | clientId | ms-pagos | (monitoreo en Kafka UI) |
| `recomendaciones.interacciones` | usuarioId | ms-recomendaciones | `ms-recomendaciones` |
| `auditoria.eventos` | id de la entidad | ms-productos, ms-ordenes, ms-pagos | `ms-auditoria` |
| `*.DLT` | — | DefaultErrorHandler | Mensajes que fallaron 3 veces |

Los eventos de auditoría llevan los headers `tipo-evento` (por ejemplo `pedidos360.producto.modificado`), `event-id` (para evitar duplicados) y `origen`. Se publican **después del commit**, así que nunca se audita un cambio que se revirtió.

---

## 🛒 Flujo de compra completo

```mermaid
sequenceDiagram
    actor U as Usuario
    participant FE as Frontend
    participant ORD as ms-ordenes
    participant PAG as ms-pagos
    participant K as Kafka
    participant WP as WebPay
    participant R as RabbitMQ
    participant PRO as ms-productos
    participant NOT as ms-notificaciones

    U->>FE: "Pagar con WebPay"
    FE->>ORD: POST /ordenes (queda PENDIENTE_PAGO)
    FE->>PAG: POST /pagos/iniciar {orderId}
    PAG->>ORD: GET orden (con el token del usuario)
    PAG->>K: pagos.intentos (velocity check)
    PAG->>WP: create transaction
    FE->>WP: POST token_ws (redirección del navegador)
    WP->>PAG: /api/pagos/retorno
    PAG->>WP: commit
    PAG->>K: pagos.resultados
    K->>ORD: AUTHORIZED → PAGADA
    ORD->>R: orden.creada
    R->>PRO: descontar stock
    R->>NOT: enviar correo
    PAG-->>FE: redirige a /pedidos?paymentStatus=AUTHORIZED
```

1. El frontend crea la orden, que queda en `PENDIENTE_PAGO`.
2. ms-pagos lee la orden **con el token del usuario**, así que el monto y el dueño los decide el backend.
3. **Control antifraude:** si el cliente está bloqueado, responde `429`. Si no, publica el intento y crea la transacción en WebPay.
4. WebPay redirige a `/api/pagos/retorno`. ms-pagos hace el `commit` y publica el resultado.
5. ms-ordenes consume el resultado. Si es `AUTHORIZED`, pasa la orden a `PAGADA` y **solo entonces** publica `orden.creada` (stock y correo). Un rechazo deja la orden en `PAGO_RECHAZADO`, y el pago se puede reintentar.
6. ms-recomendaciones registra cada producto pagado como `COMPRA`.
7. Cada paso queda registrado en `auditoria.eventos`.

### Antifraude (velocity check)

- **3 intentos en 10 s → bloqueo de 30 min.** Se configura con `FRAUD_MAX_ATTEMPTS`, `FRAUD_WINDOW_SECONDS` y `FRAUD_BLOCK_MINUTES`.
- El conteo se hace con un bloqueo de fila en PostgreSQL (`SELECT … FOR UPDATE`), así que es seguro ante concurrencia y con varias réplicas.
- Es idempotente por `transactionId`. Al aplicar un bloqueo se publica `BLOQUEO_APLICADO` en `pagos.alertas-fraude`.

### Recomendaciones

- Pesos de cada interacción: `VISTA = 1`, `CARRITO = 3`, `COMPRA = 5`. El peso se reduce a la mitad cada 7 días.
- **Personalizada:** 55 % afinidad por categoría + 25 % interés en el producto + 20 % popularidad. Excluye lo ya comprado y lo que no tiene stock.
- **Similares:** co-ocurrencia ("otros clientes también lo vieron") + misma categoría.
- **DynamoDB (tabla única `pedidos360-recomendaciones`):** cada interacción se escribe con `TransactWriteItems` y deduplicación por `EVT#{eventId}`. Los datos antiguos se borran por TTL. Las credenciales vienen del rol de la EC2 (`LabInstanceProfile`), sin llaves en el código.

---

## 🔒 Seguridad y autenticación

- **Microsoft Entra ID (Azure AD)** con OAuth 2.0 / OIDC. El frontend usa MSAL (`acquireTokenSilent`, con popup como respaldo) y envía `Authorization: Bearer <token>`.
- Cada microservicio es un **OAuth2 Resource Server** que valida el JWT (tenant y client ID). El claim `roles` se convierte en `ROLE_Admin` / `ROLE_User` y se aplica con `@PreAuthorize`.
- **Roles:**
  - **User:** catálogo, carrito, órdenes, pagos y perfil propio.
  - **Admin:** además, CRUD de productos, listado de usuarios, auditoría y simulación de recomendaciones.
- La identidad del usuario se obtiene del claim `oid` (o `sub` si no viene). El rol nunca viene del cliente.
- En el frontend, `RoleContext` y `AdminRoute` ocultan y protegen `/admin` y `/auditoria`.
- CORS se configura con `CORS_ALLOWED_ORIGINS` en cada servicio.

---

## 🛠 Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | React 18.2, Vite 5, React Router 6, @azure/msal-browser 3 / msal-react 2, Nginx Alpine |
| Backend | Java 17, Spring Boot 4.1.1, Spring Data JPA / Hibernate, Spring Security (OAuth2 Resource Server), Bean Validation |
| Resiliencia | Resilience4j (circuit breaker en ms-carrito), DLT en Kafka, reintentos limitados en RabbitMQ |
| Mensajería | RabbitMQ 4 (management), Apache Kafka 4.1 (KRaft), Kafka UI (kafbat) |
| Datos | PostgreSQL 16, Amazon DynamoDB (AWS SDK v2), DynamoDB Local para desarrollo |
| Pagos | Transbank SDK Java 6.2.1 (WebPay Plus) |
| Correo | JavaMailSender (SMTP / Gmail) |
| Infraestructura | Docker, Docker Compose, AWS EC2, ECR, SSM, IAM (`LabInstanceProfile`), API Gateway |
| CI/CD | GitHub Actions |

---

## 🚀 Puesta en marcha

### Requisitos

- Docker y Docker Compose v2
- Java 17 y Maven (o el `mvnw` incluido) para compilar o probar fuera de Docker
- Node.js 18 o superior para el frontend en modo desarrollo
- Una app registrada en Microsoft Entra ID con los roles `Admin` y `User` y el scope `api://<CLIENT_ID>/write-read`

### Orden de arranque

Los stacks dependen unos de otros, así que conviene levantarlos en este orden:

```bash
# 0) Red compartida (una vez por máquina)
docker network create ecommerce-network || true

# 1) Datos: PostgreSQL + servidor de imágenes
cd Data_dev && cp .env.example .env && docker compose up -d

# 2) Kafka, pagos y recomendaciones
#    (en un PC sin AWS, sumar el override de DynamoDB Local)
cd ../Backend_dev03 && cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build

# 3) Órdenes, notificaciones, auditoría y RabbitMQ
cd ../Backend_dev02 && cp .env.example .env && docker compose up -d

# 4) Usuarios, productos y carrito
cd ../Backend_dev && cp .env.example .env && docker compose up -d

# 5) Frontend (modo desarrollo)
cd ../Frontend_dev && cp .env.example .env && npm install && npm run dev   # http://localhost:5173
```

> **Nota:** los `docker-compose.yml` de **Backend_dev**, **Backend_dev02** y **Frontend_dev** usan imágenes `${ECR_REGISTRY}/…:latest` y no tienen la sección `build:`. Para correrlos en local hay que construir antes las imágenes (`docker build -t local/ms-usuarios:latest ./ms-usuarios`, etc.) y definir `ECR_REGISTRY=local`, o bien descargarlas desde ECR. Backend_dev03 sí incluye `build:`.

### Despliegue en AWS (resumen)

- **Una EC2 por stack**, con Amazon Linux 2023, Docker y el rol IAM `LabInstanceProfile`. Backend_dev03 necesita al menos una t3.medium.
- Entre servicios se usan las **IPs privadas** de las EC2 (misma VPC).
- **Security Groups:**
  - 5432 en Data_dev, abierto a las EC2 de backend.
  - 9092 en Backend_dev03, abierto a Backend_dev y Backend_dev02.
  - 8082 en Backend_dev, abierto a Backend_dev02 y Backend_dev03.
  - 8084 en Backend_dev02, abierto a Backend_dev03.
  - 8089 (Kafka UI) solo desde tu IP.
- Si el frontend se sirve por HTTPS, conviene exponer los servicios por **API Gateway** para evitar *mixed content*. `TRANSBANK_RETURN_URL` debe apuntar a la ruta pública `/api/pagos/retorno` (método ANY, sin authorizer).

La guía paso a paso está en [`Backend_dev03/README.md`](Backend_dev03/README.md#3-despliegue-en-aws-academy-ec2).

---

## ⚙️ Variables de entorno

Cada stack trae su `.env.example`. Las variables compartidas o más importantes son:

| Variable | Stacks | Descripción |
|---|---|---|
| `POSTGRES_DATABASE` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | Data_dev, backends | Credenciales de PostgreSQL |
| `DATASOURCE_URL` | Backends | `jdbc:postgresql://<IP_DATA_DEV>:5432/<BD>`. Debe ser **la misma** en los 3 backends |
| `AZURE_ISSUER_URI` / `AZURE_TENANT_ID` / `AZURE_CLIENT_ID` | Backends | Validación del JWT de Entra ID |
| `CORS_ALLOWED_ORIGINS` | Backends | Origen(es) del frontend, separados por coma |
| `PRODUCTOS_SERVICE_URL` | Backend_dev, 02, 03 | URL de ms-productos **incluyendo** `/api/v1/productos` |
| `ORDENES_SERVICE_URL` | Backend_dev03 | URL de ms-ordenes **incluyendo** `/api/v1/ordenes` |
| `RABBITMQ_HOST` / `_PORT` / `_USERNAME` / `_PASSWORD` | Backend_dev, 02 | Broker RabbitMQ |
| `KAFKA_BOOTSTRAP_SERVERS` | Backend_dev, 02 | `<IP privada Backend_dev03>:9092` |
| `KAFKA_ADVERTISED_HOST` | Backend_dev03 | IP privada de la EC2 donde corre Kafka |
| `PAGO_REQUERIDO` | Backend_dev02 | `true` para exigir el pago con WebPay antes de confirmar la orden |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | Backend_dev02 | Envío de correos |
| `TRANSBANK_*`, `FRONTEND_URL` | Backend_dev03 | WebPay (por defecto, ambiente de integración) y URL de retorno |
| `FRAUD_MAX_ATTEMPTS` / `FRAUD_WINDOW_SECONDS` / `FRAUD_BLOCK_MINUTES` | Backend_dev03 | Umbral del antifraude (3 / 10 / 30) |
| `AWS_REGION` / `DYNAMODB_TABLE` | Backend_dev03 | DynamoDB (`us-east-1` / `pedidos360-recomendaciones`) |
| `VITE_AZURE_*`, `VITE_MS_*_URL` | Frontend_dev | Configuración de MSAL y URLs de cada microservicio. Se fijan al hacer el build |

> No subas archivos `.env` ni llaves de producción al repositorio. En CI se usan *GitHub Secrets*.

---

## 🔄 CI/CD

Cada stack tiene un workflow en `.github/workflows/` que se ejecuta con cada **push a la rama `deploy`**:

1. Se autentica en AWS con las credenciales temporales de AWS Academy (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_SESSION_TOKEN`).
2. Backend_dev03 además ejecuta `mvn test` antes de construir.
3. Construye las imágenes Docker, las etiqueta con el SHA del commit y `latest`, y las sube a **ECR**.
4. Despliega en la EC2 (`EC2_INSTANCE_ID`) mediante **SSM**: genera el `.env`, hace `docker compose pull` y `docker compose up -d`.

> En AWS Academy las credenciales expiran con cada sesión del laboratorio. Hay que actualizar los 3 secrets `AWS_*` antes de cada push a `deploy`.

---

## 🧪 Pruebas

```bash
# Tests unitarios (antifraude, motor de recomendaciones, claves DynamoDB)
cd Backend_dev03/ms-pagos && ./mvnw test
cd Backend_dev03/ms-recomendaciones && ./mvnw test

# Salud de los servicios
curl http://<IP>:8087/actuator/health

# Tópicos y eventos de Kafka (o Kafka UI en http://<IP>:8089)
docker exec ecommerce-kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:29092 --list
```

**Tarjetas de prueba de WebPay (ambiente de integración):**

| Dato | Valor |
|---|---|
| VISA (aprobada) | `4051 8856 0044 6623`, CVV `123`, cualquier fecha futura |
| Mastercard (rechazada) | `5186 0595 5959 0568`, CVV `123` |
| RUT / clave en el simulador | `11.111.111-1` / `123` |

**Para probar el antifraude:** crear 3 pedidos y pagarlos en menos de 10 s. El siguiente intento debe responder HTTP 429.

La guía completa para la evaluación está en [`Backend_dev03/README.md`](Backend_dev03/README.md#4-guía-de-prueba-para-la-evaluación).

---

## 📝 Observaciones y pendientes

Encontré estos puntos al revisar el código:

- **Cobertura de tests:** solo `ms-pagos` y `ms-recomendaciones` tienen tests reales. Los servicios de Backend_dev y Backend_dev02 solo tienen el test de arranque (`contextLoads`), y sus workflows no ejecutan `mvn test`.
- **`vite.config.js` usa `base: './'`:** al recargar una ruta profunda (por ejemplo `/producto/5`) la página puede quedar en blanco. Si el frontend se sirve en la raíz del dominio, conviene cambiarlo a `base: '/'`.
- **ms-usuarios tiene logs muy verbosos:** `show-sql: true` y `org.springframework.security: DEBUG`. Conviene bajarlos en producción.
- **Esquema de base de datos:** todos los servicios usan `ddl-auto: update`. Para producción convendría migrar a Flyway o Liquibase.
- **Kafka con un solo broker** (`replication-factor 1`), por costo en AWS Academy. En producción se recomiendan 3 brokers.
- **README de Backend_dev02 desactualizado:** menciona Spring Boot 3.4.x, pero los `pom.xml` usan 4.1.1. Además, el diagrama del README del frontend todavía muestra la auditoría vía RabbitMQ, cuando ya pasó a Kafka.
- **Backend_dev no tiene README propio.** Este documento cubre sus servicios.
- **Limpieza pendiente:** después de migrar la auditoría a Kafka, hay que borrar una vez la cola antigua `pedidos360.auditoria.queue` en RabbitMQ.

El historial de mejoras ya aplicadas está en [`Backend_dev03/docs/MEJORAS.md`](Backend_dev03/docs/MEJORAS.md).

---

## 📚 Documentación adicional

| Documento | Contenido |
|---|---|
| [`Frontend_dev/README.md`](Frontend_dev/README.md) | SPA: estructura, rutas, MSAL, build con Docker |
| [`Backend_dev02/README.md`](Backend_dev02/README.md) | ms-ordenes, ms-notificaciones, ms-auditoria |
| [`Backend_dev03/README.md`](Backend_dev03/README.md) | Kafka, ms-pagos, ms-recomendaciones, despliegue en AWS y guía de evaluación |
| [`Backend_dev03/ms-pagos/README.md`](Backend_dev03/ms-pagos/README.md) | API de pagos, payloads Kafka, antifraude |
| [`Backend_dev03/ms-recomendaciones/README.md`](Backend_dev03/ms-recomendaciones/README.md) | Algoritmo y modelo DynamoDB |
| [`Backend_dev03/docs/RABBITMQ_VS_KAFKA.md`](Backend_dev03/docs/RABBITMQ_VS_KAFKA.md) | Qué va por cada broker y por qué |
| [`Backend_dev03/docs/MEJORAS.md`](Backend_dev03/docs/MEJORAS.md) | Observaciones atendidas y mejoras aplicadas |
