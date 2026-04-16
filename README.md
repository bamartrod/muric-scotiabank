# MURIC - Principal Backend Developer
**Cliente:** Scotiabank Colpatria (via NTT DATA)

### Descripción del Proyecto
Implementación del **Módulo Único de Reporte de Información de la Cartera de Crédito (MURIC)**. Una iniciativa regulatoria de la Superintendencia Financiera de Colombia para estandarizar el reporte de cartera, optimizar costos operativos y asegurar la integridad de los datos financieros.

### Detalles Técnicos y Arquitectura
El proyecto se construyó bajo una **Arquitectura Hexagonal**, garantizando que la lógica de negocio fuera independiente de los detalles de infraestructura (bases de datos, colas de mensajería, protocolos).

#### Componentes Clave:
- **Entradas (Entrypoints):** Implementación de controladores REST y **JMS Listeners** para procesamiento asíncrono de mensajes, utilizando `JmsTemplate` para la recepción selectiva y segmentación de datos.
- **Puertos y Adaptadores (Ports & Adapters):**
    - **SQL Adapter:** Implementación de persistencia dinámica y estrategias de nombrado físico para interactuar con el Core bancario.
    - **HTTP Adapter:** Integración con servicios externos mediante **OpenFeign**, utilizando MapStruct para un mapeo de datos eficiente y validaciones de esquema (Jakarta Validation).
    - **SFTP Adapter:** Automatización de transferencia de archivos masivos para reportes regulatorios usando JSch.
- **Seguridad:** Implementación de `@PreAuthorize` para el control de acceso fino en los puntos de entrada.
- **Calidad de Software:** Cobertura de pruebas unitarias superior al 80% mediante **JUnit 5 y Mockito**, cubriendo flujos exitosos (Happy Paths) y gestión exhaustiva de excepciones (Unhappy Paths) a través de un `ControllerAdvice` centralizado.

### Logros
- Reducción de tiempos de procesamiento de datos de cartera mediante la automatización de procesos Java.
- Garantía de cumplimiento del 100% de los requisitos de la Superfinanciera mediante un sistema de reporte auditable y desacoplado.
