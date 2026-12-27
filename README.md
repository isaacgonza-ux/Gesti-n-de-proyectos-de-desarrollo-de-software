# Sistema de Gestión de Proyectos 

Documento de proyecto que describe el diseño, arquitectura y planificación de un sistema de gestión de proyectos para empresas de desarrollo de software. El objetivo principal es automatizar la estimación de costos, tiempos y ganancias, además de centralizar la gestión de clientes, servicios, gastos y estadísticas del negocio, con apoyo de inteligencia artificial para tareas administrativas y de documentación.

# Contexto y problema
Un freelancer enfrenta dificultades para estimar con precisión los costos asociados a un proyecto, la duración del desarrollo y las ganancias esperadas. A esto se suma la carga laboral que recae sobre el programador, quien debe dedicar tiempo a tareas administrativas y de documentación fuera del código. El sistema busca resolver ambos problemas mediante cálculos automáticos y asistencia de IA.

# Alcance del sistema
El sistema contempla los siguientes módulos:

Usuarios: creación, edición, eliminación, visualización y desactivación de cuentas, con roles y permisos.

Proyectos: gestión completa de proyectos, incluyendo cálculo automático de costos, tiempo de desarrollo y ganancias.

Clientes: administración de clientes y asociación con uno o más proyectos, con historial.

Servicios: catálogo de servicios con precios base y funcionalidades adicionales.

Gastos: registro y categorización de costos operativos (fijos, variables, infraestructura) con control de recurrencia.

Colaboradores: registro de colaboradores externos y asignación a proyectos.

Estadísticas: panel con indicadores financieros, ranking de clientes, distribución de proyectos y filtros por fecha.

Inteligencia Artificial: asistencia para estimación de tiempos y costos (metodología PERT), redacción de historias de usuario y consultas estadísticas personalizadas mediante Text-to-SQL.

Monitoreo: métricas de rendimiento, logs de errores y alertas.

Exclusiones: el sistema no se conecta con sistemas externos, no procesa pagos, no gestiona calendarios de entregas ni envía correos o mensajes automáticos.

# Metodología y planificación
El proyecto se aborda con un enfoque híbrido tradicional + ágil, organizado en 10 sprints. El backlog prioriza las historias de usuario de mayor valor (cálculo de costos, tiempos y ganancias) en los primeros sprints, seguidas por autenticación, estadísticas, IA, monitoreo, pruebas, rate limiting, facturación y Text-to-SQL.

La estimación de tiempos utiliza la fórmula PERT:

Tiempo esperado: E = (O + 4M + P) / 6

Desviación estándar: σ = (P − O) / 6

Con factores de eficiencia para convertir horas a días laborables y un margen de calendario del 15% para contingencias.

# Arquitectura técnica
Patrón: Monolito modular con organización package by features, donde cada módulo de dominio gestiona de forma aislada su controlador, lógica de negocio, persistencia y DTOs. Esto garantiza alta cohesión, facilita las pruebas unitarias y simplifica el despliegue en un único artefacto ejecutable.

# Diagrama arquitectura App web 
<div align="center">
  <img width="900" alt="Diagrama de arquitectura Gestión Proyectos" src="https://github.com/user-attachments/assets/b0472bb2-3cdf-41ed-ac9d-9854539d7de9" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

# Diagrama arquitectura Text-to-sql 
<div align="center">
  <img width="900" alt="Diagrama de arquitectura IA" src="https://github.com/user-attachments/assets/a701d912-2d40-4e48-b0aa-6f64f263d2bb" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

# Diagrama arquitectura Cloud / Fue desplegado en AWS / Capa gratuita
<div align="center">
  <img width="900" alt="Diagrama de arquitectura de despliegue AWS" src="https://github.com/user-attachments/assets/163c9fb5-c58a-43f5-be1a-0ca0aa4145fe" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

# Diagramas UML:

# Entidad Relación

<div align="center">
  <img width="900" alt="Diagrama er" src="https://github.com/user-attachments/assets/9b2756bf-87da-47e7-befb-5b34b6cd0c42" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>

# Diagrama componentes
<div align="center">
  <img width="900" alt="Diagrama c" src="="https://github.com/user-attachments/assets/4143af50-7872-4608-9187-3d26ac41df9c" style="border: 1px solid #d0d7de; border-radius: 8px; max-width: 100%; height: auto;" />
</div>




# Stack tecnológico:

Frontend: React.js, HTML, CSS, JavaScript, react-pdf, react-icons.

Backend: Java 21, Spring Boot, Spring Security, JWT, OAuth2, Spring AI.

Base de datos: PostgreSQL (con extensión pgvector para RAG de metadatos).

Caché: Redis.

Monitoreo: Prometheus, Grafana, Actuator

Despliegue: AWS (CloudFront, S3, ALB, ECS Fargate, RDS, ElastiCache, ECR, NAT Gateway), GitHub Actions, CodePipeline, CodeDeploy, CloudWatch.

# Componentes clave del backend:


Backend principal con Spring Web, JPA/Hibernate, validación JSR-380 y Spring AI para integración con Gemini.

Estrategia de despliegue blue/green con compatibilidad de base de datos entre versiones concurrentes.

Seguridad y calidad
Autenticación con JWT y autorización basada en roles (RBAC).

Contraseñas almacenadas como hash con salt.

Rate limiting progresivo basado en score de riesgo (monitoreo, throttling, CAPTCHA, bloqueo).

Auditoría de acciones críticas sobre la base de datos.

Privacidad en el uso de IA: anonimización de datos sensibles antes de enviar al proveedor, límites de tokens y caché de respuestas.

Plan de pruebas que cubre pruebas unitarias (JUnit 5 + Mockito), integración (Testcontainers), rendimiento, usabilidad, seguridad (OWASP Top 10) y end-to-end.

Casos de prueba documentados para módulos de autenticación, PERT, servicios, proyectos, colaboradores, gastos, usuarios y JWT.

# Reglas de negocio destacadas
Cálculo de costos: costo de mano de obra = horas × tarifa; margen = 20%; precio final = valor neto × 1.19 (IVA).

Estados de proyecto: Sin empezar, En documentación, En desarrollo, En fase de pruebas, Completado, Cancelado, Suspendido, con reglas de transición y justificación obligatoria.

Ganancia: ingreso − gasto total − impuestos, con distinción entre ganancia estimada y real, y clasificación en Ganancia, Equilibrio o Pérdida.

 IA: la IA solo propone desglose de tareas y valores O, M, P; los cálculos finales los ejecuta Spring Boot de forma determinista. Las respuestas del LLM deben cumplir formato JSON estructurado, con reintentos y validación por esquema.

 Text-to-SQL: validación sintáctica con AST, solo consultas SELECT, verificación de tablas y columnas contra el diccionario de datos, ejecución de EXPLAIN en réplica de solo lectura y evaluación automatizada contra un Golden Dataset.

Gastos recurrentes: los gastos mensuales/anuales se proyectan automáticamente y los gastos con fecha de término finalizan solos.
