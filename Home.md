# Gestor de Inventario para Tienda de Mascotas

## Descripción del Proyecto

Sistema de gestión de inventario desarrollado en OpenXava para una tienda de mascotas, que permite administrar productos divididos en tres categorías principales: Comida, Accesorios y Juguetes, e Insumos Veterinarios.

## Modelo de Datos

### Entidad Base: Producto
- **Nombre**: String (obligatorio)
- **Precio de venta por unidad**: BigDecimal (obligatorio)
- **Descuento**: BigDecimal (0-100%)
- **Stock**: Integer (obligatorio, >= 0)
- **Fabricante**: String
- **Marca**: String
- **Categoría**: Enum (Comida, Accesorios_Juguetes, Insumos_Veterinarios)

### Especialización: Comida
- **Edad de la mascota**: Enum (Cachorro, Adulto)
- **Tipo**: Enum (Básica, Premium)
- **Raza**: Enum (Pequeña, Mediana, Grande)

### Especialización: Accesorios y Juguetes
- **Tipo**: Enum (Juguete, Ropa, Artículo_Aseo_Limpieza)

### Especialización: Insumos Veterinarios
- **Tipo**: Enum (Antiparasitario, Vitamina, Probiótico)

## Requisitos Funcionales

### RF-001: Gestión de Productos (CRUD)
El sistema debe permitir al administrador crear, leer, actualizar y eliminar productos del inventario.

**Criterios de Aceptación:**
- Crear nuevos productos con toda la información requerida
- Visualizar lista completa de productos
- Editar información de productos existentes
- Eliminar productos del sistema
- Validar datos obligatorios antes de guardar
- Manejar especialización según categoría del producto

### RF-002: Filtrado de Inventario
El sistema debe permitir filtrar productos por múltiples criterios.

**Atributos de Filtrado:**
- **Categoría**: Comida, Accesorios y Juguetes, Insumos Veterinarios
- **Marca**: Filtro por marca específica
- **Fabricante**: Filtro por fabricante
- **Rango de precio**: Precio mínimo y máximo
- **Stock bajo**: Productos con stock menor a un umbral definido
- **Stock alto**: Productos con exceso de stock
- **Descuento**: Productos con descuentos aplicados

**Filtros Específicos por Categoría:**
- **Comida**: Edad de mascota, Tipo de comida, Raza objetivo
- **Accesorios**: Tipo de accesorio
- **Insumos Veterinarios**: Tipo de insumo

### RF-003: Ordenamiento de Inventario
El sistema debe permitir ordenar la lista de productos por diferentes criterios.

**Atributos de Ordenamiento:**
- **Nombre**: Alfabético ascendente/descendente
- **Precio**: Menor a mayor / Mayor a menor
- **Stock**: Menor a mayor / Mayor a menor
- **Marca**: Alfabético ascendente/descendente
- **Categoría**: Agrupado por categoría
- **Descuento**: Mayor a menor descuento

### RF-004: Plan de Reposición de Stock
El sistema debe generar automáticamente un plan de reposición basado en análisis de ventas y stock actual.

**Proceso del Plan de Reposición:**

1. **Inicialización del Sistema**
   - Crear lista vacía para plan de reposición
   - Inicializar contador de costo total en 0
   - Definir presupuesto máximo disponible

2. **Análisis de Productos**
   Para cada producto en inventario:
   - Calcular ventas diarias promedio (ventas últimos 30 días ÷ 30)
   - Determinar stock óptimo (ventas diarias × 7 días)
   - Calcular stock de seguridad (ventas diarias × 2 días)

3. **Evaluación de Necesidad de Reposición**
   - Identificar productos con stock bajo (< 25% del stock óptimo)
   - Excluir productos sin ventas en 30 días
   - Calcular cantidad base a reponer: (stock óptimo + stock seguridad) - stock actual

4. **Ajuste por Demanda**
   - **Alta demanda** (>10 unidades/día): Aumentar cantidad 20%
   - **Baja demanda** (<1 unidad/día): Reducir cantidad 50%
   - Redondear cantidad a número entero

5. **Verificación de Presupuesto**
   - Calcular costo estimado (cantidad × costo unitario promedio)
   - Si costo total + costo estimado ≤ presupuesto: Incluir en plan
   - Si excede presupuesto y es alta demanda: Notificar producto crítico

6. **Detección de Excesos**
   - Identificar productos con stock > 2 × stock óptimo
   - Generar alerta de exceso de inventario

7. **Generación del Plan Final**
   - Lista de productos a reponer con cantidades y costos
   - Resumen de presupuesto utilizado
   - Alertas de productos críticos no reponibles
   - Alertas de excesos de stock

## Historias de Usuario

### HU-001: Crear Producto
**Como** administrador de la tienda  
**Quiero** agregar nuevos productos al inventario  
**Para** mantener actualizado el catálogo de productos disponibles  

**Criterios de Aceptación:**
- Puedo seleccionar la categoría del producto
- El formulario se adapta según la categoría seleccionada
- Todos los campos obligatorios deben ser completados
- El sistema valida que el precio sea mayor a 0
- El stock inicial debe ser mayor o igual a 0

### HU-002: Visualizar Inventario
**Como** administrador de la tienda  
**Quiero** ver una lista de todos los productos  
**Para** conocer el estado actual del inventario  

**Criterios de Aceptación:**
- Veo todos los productos en una tabla organizada
- Puedo ver información clave: nombre, precio, stock, categoría
- La lista se carga de manera eficiente
- Puedo navegar entre páginas si hay muchos productos

### HU-003: Editar Producto
**Como** administrador de la tienda  
**Quiero** modificar la información de productos existentes  
**Para** mantener actualizados precios, stock y descripciones  

**Criterios de Aceptación:**
- Puedo buscar y seleccionar el producto a editar
- El formulario se precarga con la información actual
- Puedo modificar cualquier campo editable
- Los cambios se guardan correctamente
- Se mantiene la integridad de los datos

### HU-004: Eliminar Producto
**Como** administrador de la tienda  
**Quiero** eliminar productos descontinuados  
**Para** mantener limpio el inventario  

**Criterios de Aceptación:**
- Puedo seleccionar productos para eliminar
- El sistema me pide confirmación antes de eliminar
- Solo puedo eliminar productos con stock 0
- La eliminación es permanente

### HU-005: Filtrar Productos
**Como** administrador de la tienda  
**Quiero** filtrar productos por diferentes criterios  
**Para** encontrar rápidamente productos específicos  

**Criterios de Aceptación:**
- Puedo filtrar por categoría, marca, fabricante
- Puedo establecer rangos de precio
- Puedo filtrar por nivel de stock
- Los filtros se pueden combinar
- Los resultados se actualizan automáticamente

### HU-006: Ordenar Inventario
**Como** administrador de la tienda  
**Quiero** ordenar la lista de productos  
**Para** analizar el inventario de manera organizada  

**Criterios de Aceptación:**
- Puedo ordenar por nombre, precio, stock
- Puedo elegir orden ascendente o descendente
- El ordenamiento es estable y consistente
- Se mantienen los filtros aplicados

### HU-007: Generar Plan de Reposición
**Como** administrador de la tienda  
**Quiero** generar automáticamente un plan de reposición  
**Para** mantener stock adecuado sin exceder el presupuesto  

**Criterios de Aceptación:**
- Puedo configurar el presupuesto disponible
- El sistema analiza ventas históricas de 30 días
- Recibo una lista priorizada de productos a reponer
- Se incluyen cantidades sugeridas y costos estimados
- Recibo alertas de productos críticos no reponibles

### HU-008: Visualizar Alertas de Stock
**Como** administrador de la tienda  
**Quiero** recibir alertas sobre problemas de stock  
**Para** tomar decisiones informadas sobre el inventario  

**Criterios de Aceptación:**
- Veo alertas de productos con stock bajo
- Veo alertas de productos con exceso de stock
- Las alertas incluyen información relevante para la decisión
- Puedo acceder rápidamente a los productos alertados

## Roles de Usuario

### Administrador de Tienda
- **Responsabilidades**: Gestión completa del inventario
- **Permisos**: CRUD completo sobre productos, generación de planes de reposición
- **Funcionalidades**: Todas las funcionalidades del sistema

## Consideraciones Técnicas

### Validaciones de Negocio
- Precio debe ser mayor a 0
- Stock no puede ser negativo
- Descuento debe estar entre 0 y 100%
- Campos obligatorios según categoría

## Criterios de Éxito

1. **Funcionalidad**: Todas las operaciones CRUD funcionan correctamente
2. **Usabilidad**: Interfaz intuitiva y responsive
3. **Rendimiento**: Tiempo de respuesta < 2 segundos para operaciones comunes