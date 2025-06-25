## Objeto

El objeto del presente proyecto consiste en optimizar los procesos operativos de gestión de inventario y comercialización de productos de la tienda de mascotas MASCOTIN mediante la implementación de una solución tecnológica automatizada, con el propósito fundamental de mejorar la eficiencia operativa y reducir la carga administrativa manual que actualmente enfrenta este negocio de escala pequeña. La iniciativa busca transformar las metodologías tradicionales de control de stock y atención al cliente que emplea el administrador de MASCOTIN, automatizando procesos críticos como el seguimiento de inventario, la planificación estratégica de reposición de productos basada en patrones de demanda, y la gestión de transacciones comerciales, eliminando así las ineficiencias operativas y minimizando los errores asociados a los procedimientos manuales. El sistema está específicamente dirigido al administrador de MASCOTIN, proporcionándole herramientas avanzadas de gestión empresarial que le permitan tomar decisiones informadas sobre el inventario y optimizar los recursos disponibles, así como a los clientes habituales y potenciales de la tienda, quienes podrán acceder a una plataforma de compra digitalizada que facilite la adquisición de productos especializados para sus mascotas de manera eficiente, personalizada y conveniente.

---

## Alcance

El presente proyecto contempla el desarrollo del Sistema de Gestión Integral MASCOTIN (SGI MASCOTIN), una solución tecnológica empresarial diseñada específicamente para optimizar las operaciones comerciales de tiendas especializadas en productos para mascotas. El sistema se estructura como una plataforma dual compuesta por dos aplicaciones web interconectadas pero funcionalmente diferenciadas: la primera constituye un módulo administrativo integral que proporciona capacidades avanzadas de gestión de inventario y planificación automatizada de reposición de stock, destinado exclusivamente para el uso del administrador de la tienda; la segunda representa una plataforma de comercio electrónico orientada al cliente final, que facilita la selección y compra de productos, la generación y descarga de comprobantes de pago en formato digital, así como la gestión completa de perfiles personalizados de mascotas. El SGI MASCOTIN opera como un sistema autónomo y autocontenido, diseñado para funcionar de manera independiente sin requerir integraciones con sistemas externos, pasarelas de pago de terceros o plataformas de comercio electrónico adicionales, garantizando así un control total sobre los procesos operativos y la información empresarial crítica.

### Roles del Sistema

El sistema está diseñado para atender dos roles principales de usuarios. El **Administrador** cuenta con acceso completo a las funcionalidades de gestión operativa, mientras que el **Cliente** dispone de herramientas específicas para la adquisición de productos y gestión de información personal.

### Estructura del Inventario

El inventario se organiza en tres categorías principales que abarcan la totalidad de productos disponibles en la tienda de mascotas:

- **Alimentos**: Productos nutricionales para el consumo de las mascotas
- **Accesorios**: Artículos complementarios para el cuidado y entretenimiento
- **Insumos Veterinarios**: Productos farmacéuticos y de salud animal

#### Subcategorización de Accesorios

Los accesorios se clasifican en tres tipos específicos:

- **Juguetes**: Artículos de entretenimiento y estimulación
- **Artículos de aseo**: Productos para higiene y cuidado personal
- **Ropa**: Prendas y accesorios de vestimenta para mascotas

#### Subcategorización de Insumos Veterinarios

Los insumos veterinarios se clasifican en tres tipos específicos según su función terapéutica:

- **Antiparasitarios**: Productos destinados a la prevención y tratamiento de parásitos internos y externos
- **Vitaminas**: Suplementos nutricionales para el fortalecimiento del sistema inmunológico y salud general
- **Probióticos**: Microorganismos beneficiosos para el equilibrio de la flora intestinal y digestión

### Atributos Comunes de Productos

Todos los productos del sistema comparten un conjunto estandarizado de atributos básicos:

- **Código de producto (SKU)**: Identificador único alfanumérico
- **Nombre**: Denominación comercial del producto
- **Precio de venta**: Valor unitario expresado en dólares estadounidenses (USD)
- **Descuento**: Valor decimal que se almacena en formato 0.00-1.00 y se presenta como porcentaje (ejemplo: 0.15 se muestra como 15%)
- **Costo de compra**: Valor de adquisición unitario en dólares estadounidenses (USD)
- **Fabricante**: Empresa productora del artículo
- **Marca**: Identificación comercial asociada al fabricante correspondiente
- **Categoría**: Clasificación principal (Alimento, Accesorio, Insumo Veterinario)

#### Información de Segmentación por Mascota

Cada producto incluye especificaciones dirigidas a características específicas de las mascotas:

- **Especie**: Perro, Gato, Ave o Todas las especies
- **Edad**: Cachorro, Adulto o Todas las edades
- **Raza**: Clasificación por tamaño según tabla de referencia o Todas las razas

##### Tabla de Referencia de Clasificación por Tamaño de Raza

| Clasificación | Rango de Peso |
|---------------|---------------|
| Pequeña | 0 - 10 kg |
| Mediana | 10 - 25 kg |
| Grande | Más de 25 kg |

### Atributos Específicos por Categoría

#### Alimentos

Los productos alimenticios incorporan atributos especializados adicionales:

- **Tipo**: Clasificación nutricional (Básica o Premium)
- **Información del contenedor**:
  - **Tipo**: Rígido, Flexible o Especializado (Véase Anexo 1)
  - **Contenido NETO**: Cantidad expresada en kilogramos (kg)

#### Accesorios

Los accesorios incluyen únicamente la siguiente especificación adicional:

- **Tipo**: Juguete, Artículo de Aseo o Ropa

#### Insumos Veterinarios

Los productos veterinarios requieren atributos específicos para su correcta identificación:

- **Tipo**: Antiparasitario, Vitaminas o Probióticos
- **Información del contenedor**:
  - **Tipo**: Farmacéutico, Sólidos o Especializados
  - **Contenido NETO**: Cantidad expresada en las siguientes unidades:
    - Gramos (gr)
    - Mililitros (ml)
    - Miligramos (mg)
    - Unidades (u)
    - Comprimidos (comp)
    - Dosis

### Funcionalidades del Aplicativo de Gestión de Inventario

El sistema de gestión administrativa proporciona las siguientes capacidades operativas:

- **Operaciones CRUD**: Crear, Modificar, Visualizar y Eliminar productos del inventario
- **Plan de reposición**: Generación automatizada basada en análisis de demanda y costos
- **Sistema de filtrado y ordenamiento**: Clasificación de productos según criterios específicos
- **Análisis de demanda**: Evaluación de unidades vendidas en períodos de 30 días

El sistema no incluye gestión de proveedores, enfocándose exclusivamente en la administración directa del inventario.

#### Proceso del Plan de Reposición

##### Inicialización del Sistema
- Crear lista vacía para plan de reposición
- Inicializar contador de costo total en 0 (USD)
- Definir presupuesto máximo disponible en dólares estadounidenses

##### Análisis de Productos
Para cada producto en inventario se ejecutan los siguientes cálculos:
- Calcular ventas diarias promedio (ventas últimos 30 días ÷ 30)
- Determinar stock óptimo (ventas diarias × 7 días)
- Calcular stock de seguridad (ventas diarias × 2 días)

##### Evaluación de Necesidad de Reposición
- Identificar productos con stock bajo (< 25% del stock óptimo)
- Excluir productos sin ventas en los últimos 30 días
- Calcular cantidad base a reponer: (stock óptimo + stock seguridad) - stock actual

##### Ajuste por Demanda
- **Alta demanda** (>10 unidades/día): Aumentar cantidad 20%
- **Baja demanda** (<1 unidad/día): Reducir cantidad 50%
- Redondear cantidad resultante a número entero

##### Verificación de Presupuesto
- Calcular costo estimado (cantidad × costo unitario promedio)
- Si costo total + costo estimado ≤ presupuesto: Incluir producto en plan
- Si excede presupuesto y es producto de alta demanda: Notificar como producto crítico

##### Detección de Excesos
- Identificar productos con stock > 2 × stock óptimo
- Generar alerta de exceso de inventario para optimización

##### Generación del Plan Final
El sistema produce:
- Lista detallada de productos a reponer con cantidades y costos en USD
- Resumen de presupuesto utilizado vs disponible
- Alertas de productos críticos no reponibles por limitación presupuestaria
- Alertas de excesos de stock para revisión administrativa

### Funcionalidades del Aplicativo de Compra

La plataforma de compras ofrece dos módulos principales de funcionalidad:

#### Módulo de Compras

1. **Selección y gestión de productos**: Capacidad CRUD completa para el carrito de compras
2. **Proceso de compra**: Finalización de transacciones en dólares estadounidenses (USD)
3. **Comprobante de pago**: Visualización y descarga en formato PDF

### Módulo de Gestión de Mascotas

Los clientes disponen de funcionalidades CRUD completas para la administración de perfiles de sus mascotas, permitiendo personalizar la experiencia de compra según las características específicas de cada animal.

#### Información de Perfil de Mascota

Cada perfil de mascota registrado en el sistema incluye los siguientes datos:

- *Foto*: Imagen opcional de la mascota para personalización del perfil
- *Nombre*: Denominación específica de la mascota
- *Especie*: Clasificación según las opciones predefinidas (Perro, Gato, Ave)
- *Raza*: Categorización por tamaño basada en la tabla de referencia establecida (Pequeña, Mediana, Grande)
- *Edad*: Información sobre la etapa de vida de la mascota (Cachorro, Adulto)

### Limitaciones del Sistema

El sistema opera de manera independiente sin contemplar las siguientes integraciones:

- **Plataformas externas**: No incluye conectividad con sistemas de terceros
- **Pasarelas de pago**: Procesamiento interno de transacciones sin servicios externos
- **Múltiples monedas**: Opera exclusivamente con dólares estadounidenses (USD)

---

## Actores

| Nombre | Rol | Categoría Profesional | Responsabilidades | Información de Contacto | Aprobación |
|--------|-----|----------------------|-------------------|------------------------|------------|
| David Sebastián Guamán Valdivieso | Equipo de Desarrollo | Programador Java con experiencia en OpenXava | Implementar los módulos del sistema en OpenXava; Asegurar que se ejecuten las funcionalidades planteadas desde el comienzo | david.guaman@udla.edu.ec | Aprobado |
| Christian David Jácome Mora | Equipo de Desarrollo | Técnico en QA / Verificador funcional de software | Ejecutar pruebas funcionales y de regresión; Reportar errores y validar correcciones | christian.jacome.mora@udla.edu.ec | Aprobado |
| Mateo Xavier Jaramillo Costa | Product Owner | Especialista en análisis de requerimientos | Recolectar, analizar y documentar los requisitos; Validar requisitos con el cliente | mateo.jaramillo.costa@udla.edu.ec | Aprobado |
| David Andrés Navarrete Baraja | Scrum Master | Experiencia en Administración de Proyectos y Gestión de Equipos de Trabajo | Supervisar el desarrollo y resolver incidencias técnicas; Revisar entregables y prototipos | david.navarrete.baraja@udla.edu.ec | Aprobado |

---

## Definiciones, acrónimos y abreviaturas

| Término/Acrónimo | Definición |
|------------------|------------|
| SKU | Stock Keeping Unit - Unidad de Mantenimiento de Inventario, código único de identificación de producto |
| CRUD | Create, Read, Update, Delete - Operaciones básicas de gestión de datos (Crear, Leer, Actualizar, Eliminar) |
| PDF | Portable Document Format - Formato de documento portátil para intercambio de documentos |
| NETO | Cantidad real de producto excluyendo el peso del empaque |
| USD | United States Dollar - Dólar estadounidense, moneda oficial del sistema |
| kg | Kilogramos - Unidad de medida de masa |
| gr | Gramos - Unidad de medida de masa |
| ml | Mililitros - Unidad de medida de volumen |
| mg | Miligramos - Unidad de medida de masa para productos farmacéuticos |
| u | Unidades - Cantidad discreta de productos |
| comp | Comprimidos - Unidad de medida para tabletas farmacéuticas |

---

## Referencias

| Referencia | Título | Ruta | Fecha | Autor |
|------------|--------|------|-------|-------|
| 1 | E-Commerce [Internet] | https://search-ebscohost-com.bibliotecavirtual.udla.edu.ec/login.aspx?direct=true&db=nlebk&AN=1696723&lang=es&site=eds-live | 2015 | S. K. Mourya, Shalu Gupta |
| 2 | Rapid Java Web Development | https://books.google.es/books?hl=es&lr=&id=ZC6yU-EEWZwC&oi=fnd&pg=PA1&dq=openxava&ots=CjcnftASbH&sig=KcyHQXvdd-SoN_mOcITh0PFyDgE#v=onepage&q=openxava&f=false | 2011 | Javier Paniza |
| 3 | Comercio electrónico en Ecuador | https://www.eumed.net/rev/oel/2018/09/comercio-electronico-ecuador.html //hdl.handle.net/20.500.11763/oel1809comercio-electronico-ecuador | 2018 | Pedro Santiago Jurado Mesías |

---

## Anexos

### Anexo 1: Contenedores para Alimentos

#### Rígidos
- **Latas metálicas**: Para alimentos húmedos con conservación prolongada
- **Contenedores de plástico**: Para snacks y alimentos especializados
- **Sacos de polipropileno**: Para grandes volúmenes de alimento seco

#### Flexibles
- **Bolsas de papel laminado**: Para alimentos secos con recubrimiento preservante
- **Pouches sellados**: Para porciones individuales de alimento húmedo
- **Bolsas resellables**: Con cierre hermético tipo zip

#### Especializados
- **Dispensadores**: Para dosificación controlada de alimentos líquidos
- **Envases tetra pack**: Para productos líquidos especiales
- **Contenedores biodegradables**: Alternativas ecológicas compostables

### Anexo 2: Contenedores para Insumos Veterinarios

#### Farmacéuticos
- **Viales de vidrio**: Para medicamentos inyectables y vacunas estériles
- **Ampollas**: Para dosis únicas de medicamentos líquidos
- **Frascos gotero**: Para medicamentos oftálmicos y nasales

#### Sólidos
- **Frascos de polietileno**: Para tabletas y cápsulas con tapas de seguridad
- **Blísters**: Empaques termoformados para preservación individual
- **Sobres de aluminio**: Para polvos con protección contra humedad

#### Especializados
- **Frascos ámbar**: Para productos fotosensibles con protección UV
- **Aerosoles presurizados**: Para sprays antisépticos de aplicación tópica
- **Envases dosificadores**: Para antiparasitarios con aplicadores precisos

---