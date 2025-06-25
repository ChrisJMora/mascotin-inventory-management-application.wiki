## Perspectiva del producto

SGI MASCOTIN constituye un sistema independiente y autónomo diseñado para operar de manera integral sin requerir conectividad con sistemas externos. Esta configuración responde a la realidad operativa de la organización, la cual no cuenta actualmente con infraestructura de sistemas preexistentes que demanden integración. Como estrategia de implementación inicial, se ha desarrollado una solución autocontenida que centraliza las funcionalidades críticas del negocio a través de sus dos aplicaciones principales: Gestión de Inventario y Compra de productos. Esta arquitectura autónoma garantiza la operatividad completa del sistema desde su puesta en marcha, eliminando dependencias tecnológicas externas y proporcionando a la empresa una plataforma robusta y funcional que satisface integralmente sus necesidades de gestión empresarial en esta fase inicial de digitalización.

---

## Funcionalidades del producto

### Aplicación de Gestión de Inventario

Esta aplicación proporciona al administrador las herramientas necesarias para mantener un control exhaustivo del inventario empresarial:

**Administración de Productos**: Permite crear, modificar, consultar y eliminar productos del catálogo, organizados en tres categorías principales: Alimentos, Accesorios e Insumos Veterinarios. Cada producto cuenta con información detallada que incluye datos comerciales, especificaciones técnicas y segmentación por características de mascotas.

**Planificación Inteligente de Reposición**: Genera automáticamente planes de reposición basados en análisis de demanda histórica, niveles de stock actuales y presupuestos disponibles. El sistema identifica productos críticos, calcula cantidades óptimas de reposición y proporciona alertas sobre excesos de inventario.

**Análisis y Reportes**: Ofrece capacidades de filtrado, ordenamiento y análisis de productos para facilitar la toma de decisiones operativas mediante evaluación de patrones de demanda y rendimiento comercial.

### Aplicación de Compra de Productos

Esta aplicación está orientada hacia los clientes finales, proporcionando una experiencia de compra personalizada:

**Módulo de Compras**: Facilita la selección de productos, gestión del carrito de compras y procesamiento de transacciones. Los clientes pueden completar sus compras y obtener comprobantes de pago en formato digital para su descarga.

**Gestión de Perfiles de Mascotas**: Permite a los clientes registrar y administrar información detallada de sus mascotas, incluyendo fotografías, datos de identificación y características específicas. Esta funcionalidad personaliza la experiencia de compra al mostrar productos relevantes según las necesidades particulares de cada mascota.

---

## Características de los usuarios

### Usuario Administrativo

| Campo             | Descripción                                                                                                                                                      |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Tipo de usuario** | Administrador de tienda de mascotas                                                                                                                              |
| **Formación**       | Nivel educativo medio o superior, idealmente con experiencia en administración o gestión empresarial                                                            |
| **Habilidades**     | - Manejo de herramientas básicas de administración y contabilidad  <br> - Experiencia previa en supervisión de inventarios y procesos de venta  <br> - Competencias para interpretar reportes financieros y estadísticas |
| **Actividades**     | - Gestión de inventarios (entrada, salida, actualización de productos)  <br> - Supervisión del proceso de ventas  <br> - Coordinación de abastecimiento con proveedores  <br> - Análisis de reportes de ventas y estado financiero |

### Usuario Cliente

| Campo             | Descripción                                                                                                                                                      |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Tipo de usuario** | Cliente habitual de tienda de mascotas                                                                                                                           |
| **Formación**       | Usuario general con educación básica, familiarizado con el uso de tecnología digital                                                                             |
| **Habilidades**     | - Competencia en navegación web y aplicaciones móviles  <br> - Conocimiento básico sobre cuidado y necesidades de mascotas  <br> - Capacidad de toma de decisiones de compra independiente |
| **Actividades**     | - Búsqueda y selección de productos para mascotas  <br> - Gestión de información personal y perfiles de mascotas  <br> - Realización de compras y seguimiento de transacciones  <br> - Consulta de catálogo de productos y comparación de opciones |

---

## Restricciones

### Restricciones de Integración

#### Conectividad con Sistemas Externos
El sistema MASCOTIN SGI opera como una solución completamente autónoma, sin capacidad de conectividad con plataformas externas o sistemas de terceros. Esta restricción implica que todas las funcionalidades deben ser desarrolladas internamente, eliminando dependencias de APIs, servicios web o integraciones con software complementario.

#### Procesamiento de Pagos
El sistema implementa un procesamiento interno de transacciones financieras sin integración con pasarelas de pago externas. Esta limitación requiere que todas las operaciones comerciales sean gestionadas mediante funcionalidades propias del sistema, sin conexión a servicios de procesamiento de pagos de terceros como PayPal, Stripe o similares.

#### Gestión Monetaria
La aplicación opera exclusivamente con dólares estadounidenses (USD) como moneda única para todas las transacciones. No se contempla soporte para múltiples divisas, conversiones de moneda o localización financiera internacional.

### Restricciones Tecnológicas

#### Plataforma de Desarrollo
El desarrollo del sistema está condicionado al uso del framework OpenXava, seleccionado por su capacidad de acelerar el tiempo de comercialización (Time To Market) y reducir la complejidad del desarrollo de aplicaciones empresariales.

#### Lenguaje de Programación
La implementación se realizará exclusivamente en lenguaje Java, utilizando específicamente la versión Java 11 como estándar de desarrollo. Esta restricción determina la arquitectura del sistema y las librerías disponibles para su construcción.

#### Infraestructura de Base de Datos
El sistema de gestión de base de datos estará limitado a MySQL como único motor de almacenamiento, requiriendo que toda la persistencia de datos sea diseñada considerando las capacidades y limitaciones específicas de esta tecnología.

### Restricciones de Infraestructura

#### Sistema Operativo
La operación del sistema está restringida exclusivamente al sistema operativo Windows, sin contemplar compatibilidad multiplataforma o soporte para sistemas operativos alternativos como Linux o macOS.

### Restricciones de Seguridad

#### Implementación de Seguridad Básica
El sistema debe cumplir con estándares mínimos de seguridad mediante la implementación obligatoria de herramientas de análisis estático de código. Estas herramientas deben identificar y reportar vulnerabilidades potenciales durante el proceso de desarrollo, garantizando que el código fuente cumpla con prácticas básicas de seguridad antes de su despliegue en producción.

#### Limitaciones de Seguridad Avanzada
Debido a las restricciones presupuestarias y de recursos, el sistema no implementará medidas de seguridad avanzadas como autenticación multifactor, cifrado de extremo a extremo o sistemas de detección de intrusos en tiempo real.

---