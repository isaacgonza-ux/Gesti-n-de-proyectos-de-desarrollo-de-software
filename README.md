

# Sistema de Gestión de Proyectos para Freelancers

Plataforma que automatiza la estimación de costos, tiempos y ganancias de un freelancer de desarrollo, centralizando clientes, servicios, gastos y estadísticas, con apoyo de inteligencia artificial para tareas administrativas y de documentación.

> **Nota:** el código fuente se encuentra en un repositorio privado. Este documento describe el diseño, la arquitectura y las funcionalidades del sistema, con demos en GIF de cada módulo.

**Demo en vivo:** [agrega aquí el enlace si está disponible] de momento no hay, los créditos de AWS  se agotaron
📬 **Contacto:**  isaac12625@gmail.com · www.linkedin.com/in/isaac-gonzález-564b83236

---

## Índice

- [El problema](#el-problema)
- [Stack tecnológico](#stack-tecnológico)
- [Funcionalidades y demos](#funcionalidades-y-demos)
- [Arquitectura](#arquitectura)
- [Decisiones técnicas destacadas](#decisiones-técnicas-destacadas)
- [Seguridad y calidad](#seguridad-y-calidad)
- [Despliegue en AWS](#despliegue-en-aws)
- [Alcance y exclusiones](#alcance-y-exclusiones)
- [Próximos pasos](#próximos-pasos)

---

## El problema

Un freelancer tiene dificultades para estimar con precisión los costos de un proyecto, la duración del desarrollo y las ganancias esperadas. A esto se suma la carga de tareas administrativas y de documentación que quedan fuera del código.

El sistema resuelve ambos problemas con cálculos automáticos y asistencia de IA: estima costos, tiempos y ganancias, y centraliza la gestión del negocio en un solo lugar.

---

## Stack tecnológico

- **Frontend:** React.js, HTML, CSS, JavaScript, react-pdf, react-icons.
- **Backend:** Java 21, Spring Boot, Spring Security, JWT, OAuth2, Spring AI.
- **Base de datos:** PostgreSQL con extensión pgvector (RAG de metadatos).
- **Caché:** Redis.
- **Monitoreo:** Prometheus, Grafana, Actuator.
- **Despliegue:** AWS (CloudFront, S3, ALB, ECS Fargate, RDS, ElastiCache, ECR, NAT Gateway), GitHub Actions, CodePipeline, CodeDeploy, CloudWatch.
- **Bucket4j** para rate limiting

---

## Funcionalidades y demos

### Estimación de servicios
Creación de un servicio de desarrollo que estima las horas de trabajo y recomienda el precio final según la tarifa por hora del freelancer.

<details>
  <summary><b>⚙️ Ver demo: Servicio</b></summary>
  <br>
  <img src="./servicio3-ezgif.com-video-to-gif-converter.gif" width="800" alt="Servicio" />
</details>

<br><br/>

### Creación de proyectos
Un proyecto reutiliza servicios previamente creados y estima costos, IVA, ganancias y tiempos de desarrollo.

<details>
  <summary><b>📁 Ver demo: Creación de un Proyecto</b></summary>
  <br>
  <img src="./proyecto-ezgif.com-video-to-gif-converter.gif" width="800" alt="Proyecto" />
</details>

<br><br/>

### Requerimientos a historias de usuario (IA)
La IA convierte apuntes de requerimientos en historias de usuario listas para trabajar.

<details>
  <summary><b>✅ Ver demo: Requerimientos a historias de usuario</b></summary>
  <br>
  <img src="./hist-ezgif.com-video-to-gif-converter.gif" width="800" alt="Historias de usuario" />
</details>

<br><br/>

### Estimación de tiempos de tareas (IA + PERT)
La IA propone el desglose de tareas y los valores optimista, más probable y pesimista (O, M, P) para la estimación PERT.

<details>
  <summary><b>✅ Ver demo: Estimación de tiempos de tareas</b></summary>
  <br>
  <img src="./tareaesti-ezgif.com-video-to-gif-converter.gif" width="800" alt="Estimación de tareas" />
</details>

<br><br/>

### Consultas en lenguaje natural (Text-to-SQL)
Consultas estadísticas personalizadas escritas en lenguaje natural y traducidas a SQL seguro.

<details>
  <summary><b>🗄️ Ver demo: Text to SQL</b></summary>
  <br>
  <img src="./texttosql-ezgif.com-video-to-gif-converter.gif" width="800" alt="Text to SQL" />
</details>

<br><br/>

### Monitoreo de salud del servidor
Métricas de rendimiento, logs de errores y alertas del sistema en ejecución.

<details>
  <summary><b>📡 Ver demo: Monitoreo de salud del servidor</b></summary>
  <br>
  <img src="./monitoreo-ezgif.com-video-to-gif-converter.gif" width="800" alt="Monitoreo" />
</details>

<br><br/>

### Estadísticas financieras
Métricas de rendimiento, logs de errores y alertas del sistema en ejecución.
<details>
  <summary><b>📊 Ver demo: Estadísticas</b></summary>
  <br>
  <img src="./estadis2-ezgif.com-video-to-gif-converter.gif" width="800" alt="Estadísticas" />
</details>

<br><br/>
---

## Arquitectura

El sistema sigue un **monolito modular** con organización *package by features*: cada módulo de dominio gestiona de forma aislada su controlador, lógica de negocio, persistencia y DTOs. Esto garantiza alta cohesión, facilita las pruebas unitarias y simplifica el despliegue en un único artefacto ejecutable.

### Arquitectura general de la aplicación

<div align="center">
  <img width="900" alt="Diagrama de arquitectura del sistema" src="https://github.com/user-attachments/assets/b0472bb2-3cdf-41ed-ac9d-9854539d7de9" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

### Arquitectura Text-to-SQL

<div align="center">
  <img width="900" alt="Diagrama de arquitectura IA" src="https://github.com/user-attachments/assets/a701d912-2d40-4e48-b0aa-6f64f263d2bb" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

### Modelo entidad-relación

<div align="center">
  <img width="700" alt="Diagrama entidad-relación" src="https://github.com/user-attachments/assets/9b2756bf-87da-47e7-befb-5b34b6cd0c42" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

### Diagrama de componentes

<div align="center">
  <img width="700" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/4143af50-7872-4608-9187-3d26ac41df9c" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

---

## Decisiones técnicas destacadas

- **Monolito modular en lugar de microservicios:** un único despliegue reduce la complejidad operativa para un proyecto individual, manteniendo módulos desacoplados y testeables.
- **Estimación con PERT:** el tiempo esperado se calcula como `E = (O + 4M + P) / 6` y la desviación estándar como `σ = (P − O) / 6`, con factores de eficiencia para horas a días y un margen de calendario del 15% para contingencias.
- **IA acotada y determinista:** el modelo solo propone desglose de tareas y valores O, M, P, y convierte requerimientos en historias de usuario. Los cálculos finales los ejecuta Spring Boot de forma determinista. Las respuestas del LLM se validan contra formato JSON estructurado, con reintentos y validación por esquema.
- **Text-to-SQL seguro:** validación sintáctica con AST, solo consultas `SELECT`, verificación de tablas y columnas contra el diccionario de datos, ejecución de `EXPLAIN` en una réplica de solo lectura y evaluación automatizada contra un Golden Dataset.
- **Despliegue blue/green:** Utilizando dos zonas de disponibilidad, para que en caso de fallar la nueva versión, se hace rollback, enrutando el tráfico a la zona con la versión estable.

---

## Seguridad y calidad

- Autenticación con JWT y autorización basada en roles (RBAC).
- Contraseñas almacenadas como hash con salt.
- Rate limiting progresivo basado en score de riesgo (throttling).
- Auditoría de acciones críticas sobre la base de datos.
- Plan de pruebas con pruebas unitarias (JUnit 5 + Mockito) y casos de prueba documentados para autenticación, PERT, servicios, proyectos, colaboradores, gastos, usuarios y JWT.

---

## Despliegue en AWS

El sistema fue desplegado en AWS sobre la capa gratuita, con frontend en CloudFront y S3, backend en ECS Fargate detrás de un ALB, base de datos en RDS y caché en ElastiCache. El pipeline de CI/CD usa GitHub Actions y CodePipeline / CodeDeploy, con observabilidad vía CloudWatch.

<div align="center">
  <img width="900" alt="Diagrama de despliegue en AWS" src="https://github.com/user-attachments/assets/163c9fb5-c58a-43f5-be1a-0ca0aa4145fe" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

---

## Alcance y exclusiones

El sistema contempla los módulos de **usuarios** (con roles y permisos), **proyectos** (costos, tiempos y ganancias automáticos), **clientes** (con historial), **servicios** (catálogo con precios base), **gastos** (fijos, variables e infraestructura con recurrencia), **colaboradores**, **estadísticas** (indicadores financieros, ranking de clientes y filtros por fecha), **inteligencia artificial** (PERT, historias de usuario y Text-to-SQL) y **monitoreo**.

**Exclusiones:** el sistema no se conecta con sistemas externos, no procesa pagos, no gestiona calendarios de entregas ni envía correos o mensajes automáticos.



---

📬 **Contacto:** isaac12625@gmail.com · www.linkedin.com/in/isaac-gonzález-564b83236 · https://portafolio-omega-lac.vercel.app/
