## Objeto

El objeto del presente proyecto consiste en optimizar los procesos operativos de gestión de inventario y comercialización de productos de la tienda de mascotas MASCOTIN mediante la implementación de una solución tecnológica automatizada, con el propósito fundamental de mejorar la eficiencia operativa y reducir la carga administrativa manual que actualmente enfrenta este negocio de escala pequeña. La iniciativa busca transformar las metodologías tradicionales de control de stock y atención al cliente que emplea el administrador de MASCOTIN, automatizando procesos críticos como el seguimiento de inventario, la planificación estratégica de reposición de productos basada en patrones de demanda, y la gestión de transacciones comerciales, eliminando así las ineficiencias operativas y minimizando los errores asociados a los procedimientos manuales. El sistema está específicamente dirigido al administrador de MASCOTIN, proporcionándole herramientas avanzadas de gestión empresarial que le permitan tomar decisiones informadas sobre el inventario y optimizar los recursos disponibles, así como a los clientes habituales y potenciales de la tienda, quienes podrán acceder a una plataforma de compra digitalizada que facilite la adquisición de productos especializados para sus mascotas de manera eficiente, personalizada y conveniente.

---

## Alcance

El presente proyecto contempla el desarrollo del Sistema de Gestión Integral MASCOTIN (SGI MASCOTIN), una solución tecnológica empresarial diseñada específicamente para optimizar las operaciones comerciales de tiendas especializadas en productos para mascotas. El sistema se estructura como una plataforma dual compuesta por dos aplicaciones web interconectadas pero funcionalmente diferenciadas: la primera constituye un módulo administrativo integral que proporciona capacidades avanzadas de gestión de inventario y planificación automatizada de reposición de stock, destinado exclusivamente para el uso del administrador de la tienda; la segunda representa una plataforma de comercio electrónico orientada al cliente final, que facilita la selección y compra de productos, la generación y descarga de comprobantes de pago en formato digital, así como la gestión completa de perfiles personalizados de mascotas. El SGI MASCOTIN opera como un sistema autónomo y autocontenido, diseñado para funcionar de manera independiente sin requerir integraciones con sistemas externos, pasarelas de pago de terceros o plataformas de comercio electrónico adicionales, garantizando así un control total sobre los procesos operativos y la información empresarial crítica.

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
| IEEE830 | Estándar del Instituto de Ingenieros Eléctricos y Electrónicos para especificación de requisitos de software |
| RUP | Rational Unified Process - Metodología de desarrollo de software basada en casos de uso e iteraciones |
| OpenXava | Framework de desarrollo de aplicaciones empresariales Java basado en anotaciones y arquitectura MVC |
| UI | User Interface - Interfaz de usuario, elementos visuales e interactivos de una aplicación |
| UX | User Experience - Experiencia de usuario, percepción y respuesta del usuario al interactuar con un sistema |
| RF | Requisito Funcional - Especificación de una función o servicio que debe proporcionar el sistema |
| RNF | Requisito No Funcional - Restricción o criterio de calidad que debe cumplir el sistema |
| QA | Quality Assurance - Aseguramiento de la calidad, proceso sistemático de verificación y validación de software |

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


