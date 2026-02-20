
## Sección A: Evidencia de Campo (Discovery)

### 1. El Problema

A partir de 10 encuestas realizadas, se identificó que una de las principales dificultades recurrentes es la **Gestión de Dinero**.

Algunos testimonios reales obtenidos:

> "No sé en qué gasto el dinero de un día a otro."

> "Se me olvidó en qué gasté mi dinero."

> "Compras simultáneas y pierdo la noción de lo que estoy gastando."

Estos comentarios evidencian una falta de control y seguimiento financiero personal, especialmente en gastos diarios.

---

### 2. Resultados de la Sonda

- Total de respuestas: 10
- Gestión de Dinero fue seleccionada por 3 personas (30%)
- Búsqueda de Información también obtuvo 3 respuestas (30%)
- El promedio de frecuencia del problema fue **3.5 / 5**, lo que indica que ocurre con regularidad.
- Las soluciones más solicitadas fueron:
  - Recordatorios de pagos
  - Alertas antes de vencimientos
  - Metas de ahorro
  - Administración organizada de gastos

Enlace al formulario:  
https://docs.google.com/forms/d/e/1FAIpQLSdgkYCW4hgpdcZ2ulLxyqmCcaRYphrB-3isqXSnflCA0uW6tQ/viewform?usp=header

---

## Sección B: Definición de Requisitos (Definition)

### 1. Historia de Usuario

**Como** estudiante que pierde control sobre sus gastos diarios,  
**quiero** registrar mis gastos y recibir alertas automáticas de pagos,  
**para** tener claridad sobre en qué gasto mi dinero y evitar desorden financiero.

---

### 2. Criterios de Aceptación

- El usuario debe poder registrar un gasto en menos de 10 segundos.
- El sistema debe enviar una alerta antes del vencimiento de un pago.
- El sistema debe mostrar el total gastado por categoría.
- La aplicación debe funcionar en dispositivos móviles (responsive).
- El tiempo de carga debe ser menor a 2 segundos.

---

### 3. Requisitos Funcionales

**RF-01 (Autenticación):**  
El sistema debe permitir el registro e inicio de sesión mediante correo electrónico y contraseña.

**RF-02 (Registro de Gastos):**  
El sistema debe permitir registrar gastos indicando monto, categoría y fecha.

**RF-03 (Almacenamiento):**  
El sistema debe guardar los registros en una base de datos asociada al usuario autenticado.

**RF-04 (Cálculo Automático):**  
El sistema debe calcular automáticamente la suma total de gastos por categoría y período de tiempo.

**RF-05 (Notificaciones):**  
El sistema debe generar alertas automáticas antes del vencimiento de pagos registrados.

**RF-06 (Metas de Ahorro):**  
El sistema debe permitir definir metas de ahorro y mostrar el progreso porcentual alcanzado.

---