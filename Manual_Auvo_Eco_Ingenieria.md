# Manual de Usuario Auvo (2workers) - Eco Ingeniería CR
*Documentación Interna de Operaciones y Administración*

---

## 1. Introducción e Inicio de Sesión
Este documento es la guía oficial de uso de la plataforma **Auvo (2workers)** en **Eco Ingeniería CR**. Auvo es nuestra herramienta principal de gestión de servicios en campo (Field Service Management), utilizada para la asignación de tareas a técnicos, control de ubicación en tiempo real, registro de hojas de vida de equipos de aire acondicionado y solar, y emisión de reportes digitales (OS Digital) para clientes finales.

### Acceso a la Plataforma
* **Enlace web:** [https://2workers.me/](https://2workers.me/)
* **Credenciales de Administración:**
  * **Usuario:** `airecostarica@gmail.com`
  * **Contraseña:** `Pass.123`

![Inicio de sesión](assets/image12.png)
*Captura 1: Interfaz de Inicio de Sesión.*

---

## 2. Entorno Principal y Calendario
Al iniciar sesión, se ingresa directamente al **Calendario de Tareas**, el cual contiene todas las órdenes programadas en bloques de tiempo y asignadas por técnico o cuadrilla.

![Calendario de Tareas](assets/image26.png)
*Captura 2: Calendario de Tareas con estados de servicio.*

### Estados de Tarea y Códigos de Color
Las barras de tareas del calendario cuentan con colores que indican su estado operativo en tiempo real:

| Color | Estado | Descripción |
| :--- | :--- | :--- |
| **Rojo** | Abierto | Tarea creada y asignada. El técnico no ha iniciado traslado. |
| **Azul** | En Camino | El técnico se encuentra viajando al punto de servicio. |
| **Verde** | En Ejecución | El técnico se encuentra en el sitio realizando la tarea. |
| **Rosa** | Pausada | El trabajo está detenido provisionalmente (ej. por repuestos o almuerzo). |
| **Amarillo** | Con Pendientes | Tarea finalizada, pero quedan pendientes o visitas de seguimiento. |
| **Gris** | Sin Pendientes | Tarea finalizada al 100% de manera exitosa. |

> [!TIP]
> **Información rápida (Hover):** Al situar el ratón encima de una tarea en el calendario sin hacer clic, aparecerá un cuadro con detalles básicos del cliente, técnico asignado y horario.

![Información en hover](assets/image22.png)
*Captura 3: Detalle de tarea al posicionar el cursor.*

---

## 3. Paso 1: Verificación y Creación de Clientes
Antes de registrar un nuevo cliente, **verifique en el buscador de la base de datos si ya existe** para evitar registros duplicados.

### Ruta de Acceso
Navegue en el menú de la izquierda a: **Registros** > **Clientes y Proveedores** > **Clientes** y presione el botón verde **Adicionar Cliente**.

![Navegación Clientes](assets/image23.png)
*Captura 4: Ruta de acceso a Clientes.*

### Datos del Formulario
1. **Nombre y Apellido / Nombre Comercial:** Nombre oficial o del contacto comercial.
2. **Número de Teléfono:** Indispensable para que el técnico se comunique al llegar.
3. **Nombres de Clientes Corporativos:** Si el cliente pertenece a una empresa matriz o sucursal particular, añada la referencia entre paréntesis. Ejemplo: `Juan Pérez (Walmart Curridabat)`.

![Adicionar Cliente](assets/image1.png)
*Captura 5: Formulario de Adicionar Cliente.*

### Georreferenciación de Precisión (Latitud y Longitud)
Las coordenadas geográficas son obligatorias para evitar fallos de ubicación en el GPS de los técnicos.

**Cómo extraer coordenadas:**
1. Copie el enlace de dirección enviado por el cliente o desde el CRM.
2. Ábralo en el navegador y extraiga las coordenadas de la URL. Vienen después del carácter `@`. Ejemplo: `@9.932454,-84.079872` (Latitud: `9.932454`, Longitud: `-84.079872`).
3. Pegue los datos en el cuadro del mapa en Auvo.

![Extracción de coordenadas](assets/image25.png)
*Captura 6: Extracción de coordenadas desde URL de Google Maps/CRM.*

![Pegar Coordenadas](assets/image10.png)
*Captura 7: Pega de coordenadas de latitud/longitud en Auvo.*

### Dirección y Referencias Detalladas
En el campo de **Dirección**, ingrese la descripción escrita usando señas tradicionales costarricenses (número de casa, señas físicas del edificio y puntos de referencia cercanos). Al terminar, presione **Guardar**.

![Dirección y Referencias](assets/image8.png)
*Captura 8: Dirección detallada con referencias.*

![Guardar Cliente](assets/image15.png)
*Captura 9: Guardar datos de cliente.*

---

## 4. Paso 2: Creación de Equipos (Inventario del Cliente)
Asociar los equipos de aire acondicionado o paneles solares a sus respectivos clientes nos permite llevar una hoja de vida de servicio por unidad.

### Acceso a Equipos
Vaya al menú izquierdo: **Inventarios y Servicios** > **Equipos** > **Agregar Nuevo** (botón de suma verde).

![Inventario y Servicios](assets/image28.jpg)
*Captura 10: Menú de Inventarios y Servicios.*

![Adicionar Equipo](assets/image16.png)
*Captura 11: Añadir nuevo equipo.*

### Completar Datos del Equipo
1. **Asociar Cliente:** Busque y elija al cliente que registró en el paso anterior.
2. **Área Fisiológica / Ubicación del Equipo:** Defina con precisión dónde está colocado el equipo (ej. *Sala-Comedor*, *Habitación Principal*, *Cuarto de Niños*). Esto previene que los técnicos confundan los equipos en mantenimientos múltiples.
3. **Instalación Nueva (Datos del Suministro):** Escriba el tipo de equipo (marca, BTU, tecnología) y el **Número de Serie** correspondiente. Guarde para registrar los cambios.

![Buscar Cliente](assets/image20.png)
*Captura 12: Asociación de cliente propietario.*

![Elegir Área](assets/image17.png)
*Captura 13: Definición del área física del equipo.*

![Tipo de Equipo y Serie](assets/image27.png)
*Captura 14: Registro de marca, modelo y serie.*

![Guardar Equipo](assets/image5.png)
*Captura 15: Registro de equipo guardado con éxito.*

---

## 5. Paso 3: Creación y Programación de Tareas
Con el cliente y sus equipos debidamente ingresados, se crea la tarea operativa.

### Paso a Paso de Creación
1. En la barra superior o calendario, haga clic en **Adicionar Tarea**.
2. **Asignación General:**
   * **Colaborador:** Seleccione la cuadrilla o técnico responsable (*Grupo A*, *Grupo B*, *Grupo C* o *Principal*).
   * **Fecha y Hora:** Programe el día y la hora aproximada de la visita.
   * **Tipo de Tarea:** Especifique el tipo (ej. *Mantenimiento Preventivo*, *Instalación*, *Correctivo*).
   * **Formulario:** Seleccione el formulario digital específico que completará el técnico desde la app móvil.
   * **Descripción:** Copie la descripción comercial u orden de servicio (OS) generada por ventas.
   * **Check-in:** Defina el check-in como **Manual** obligatoriamente.

![Adicionar Tarea](assets/image24.png)
*Captura 16: Creación de tarea.*

![Datos Generales Tarea](assets/image2.png)
*Captura 17: Parámetros generales del servicio.*

![Seleccionar Formulario](assets/image4.png)
*Captura 18: Selección del formulario móvil.*

![Descripción y Check-in](assets/image18.png)
*Captura 19: Descripción y tipo de check-in manual.*

3. **Asignación de Ubicación y Equipo:**
   * Diríjase a la pestaña **Ubicación** y busque el nombre del cliente.
   * Diríjase a la pestaña **Equipos** y seleccione el equipo creado anteriormente. Presione **Guardar**.
4. **Verificación:** Revise en el resumen final que el técnico, el cliente, el equipo y las observaciones estén correctas.

![Pestaña Ubicación](assets/image3.png)
*Captura 20: Enlace de ubicación.*

![Pestaña Equipos](assets/image19.png)
*Captura 21: Enlace de equipo.*

![Resumen Tarea](assets/image9.png)
*Captura 22: Ficha final de tarea guardada.*

---

## 6. Paso 4: Monitoreo, Auditoría y Ubicación GPS

### Auditoría de Formularios
Para revisar lo que los técnicos están completando en tiempo real en campo, entre a la tarea y haga clic en **Más Información**.

> [!IMPORTANT]
> **Auditoría de Equipos:** En servicios con múltiples aires acondicionados, verifique que el técnico haya enlazado el checklist de servicio al equipo correcto, validando que el número de serie y área coincidan.

![Monitoreo de Formulario](assets/image14.png)
*Captura 23: Auditoría y revisión de datos de campo.*

### Validación de OS Digital
Cuando el técnico finaliza la tarea, se habilita el enlace de la **OS Digital**. Copie y abra este enlace en su navegador para validar la ortografía, firmas del cliente y calidad de fotos antes de enviar el reporte final.

![Enlace OS Digital](assets/image6.png)
*Captura 24: Acceso al informe del cliente (OS Digital).*

### Consulta de Equipos y Plantillas de Formulario
En la sección de administración puede filtrar equipos no completados o buscar las plantillas de formularios activos para realizar modificaciones en los campos requeridos.

![Equipos Pendientes](assets/image21.png)
*Captura 25: Búsqueda y estatus de equipos.*

![Gestor de Formularios](assets/image7.png)
*Captura 26: Buscador de formularios de trabajo.*

### Ubicación GPS en Tiempo Real
Si pierde contacto con alguna cuadrilla técnica, vaya a **Operación** > **Mapa** para ver su geolocalización.

> [!WARNING]
> Los teléfonos asignados a los técnicos deben contar con el **GPS y datos móviles activados en todo momento**.
> Un alfiler de **color verde** en el mapa indica que el técnico está físicamente en la ubicación asignada del cliente con check-in activo.

![Operación Mapa](assets/image13.png)
*Captura 27: Menú Operación - Mapa.*

![Rastreo GPS Mapa](assets/image11.png)
*Captura 28: Mapa de cuadrillas con GPS en tiempo real (Verde = En sitio).*

---
*Manual Interno - Eco Ingeniería CR, 2026. Todos los derechos reservados.*
