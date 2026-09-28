# Guía de verificación de requisitos — OdontoSoft

Cómo comprobar, uno por uno, los **10 RN**, los **59 RF** y los **14 RNF**, de dos formas:

- **Manual:** usando la aplicación, Thunder Client y MongoDB Compass.
- **En el código:** encontrando dónde está implementado el requisito y confirmando que hace lo que dice.

Orden de trabajo recomendado: **RN primero** (son las más críticas y las que más se prueban a fondo), luego **RF por módulo**, y al final **RNF**.

> **Aviso importante.** Esta guía usa los nombres de rutas, carpetas y colecciones que aparecen en el README y en los documentos del proyecto. Yo no he visto tu código real, así que algunos nombres pueden ser distintos en tu repositorio. Por eso la guía incluye una función de búsqueda (sección 0.4) que no depende de nombres de carpetas, y te enseña a copiar las peticiones reales desde el navegador (sección 0.3) en vez de adivinar el formato de cada endpoint.

---

## Contenido

0. Preparación (una sola vez)
1. Reglas de negocio (RN-01 a RN-10)
2. Requisitos funcionales por módulo (RF-01 a RF-59)
3. Requisitos no funcionales (RNF-01 a RNF-14)
4. Matriz de verificación y registro de defectos
5. Plan de trabajo sugerido

---

## 0. Preparación (una sola vez)

### 0.1. Qué necesitas

| Herramienta | Para qué | Dónde |
|---|---|---|
| Navegador con DevTools (F12) | Probar la interfaz y copiar peticiones | Chrome o Edge |
| Thunder Client | Llamar al API con distintos tokens | Extensión de VS Code (funciona en Codespaces) |
| MongoDB Compass o `mongosh` | Ver que los datos quedaron como deben | Compass en tu equipo, o `mongosh` en Codespaces |
| Terminal de Codespaces | Buscar en el código | Ya la tienes |
| Cypress | Correr las pruebas automáticas que ya existen | `npx cypress run` |

### 0.2. Datos y usuarios de prueba

**Cuidado con la base de datos.** Si el `.env` de tu Codespace apunta al mismo clúster de Atlas que producción, todo lo que pruebes queda en esa base. Para no ensuciarla:

1. Nombra todo lo que crees con el prefijo `PRUEBA_VERIF` (por ejemplo, paciente `PRUEBA_VERIF Ana`). Tus pruebas E2E ya usan `PRUEBA_E2E`; es la misma idea.
2. No hagas la prueba de límite de intentos (RNF-03) contra producción; hazla en local.
3. Al terminar, limpia los registros de prueba desde Compass.

**Crea tres usuarios**, uno por rol (desde el módulo de usuarios como ADMIN o directamente en Compass):

| Usuario | Rol |
|---|---|
| `admin.prueba@odontosoft.co` | ADMIN |
| `odontologo.prueba@odontosoft.co` | ODONTOLOGO |
| `recepcion.prueba@odontosoft.co` | RECEPCIONISTA |

### 0.3. La técnica clave: "Copy as cURL"

Casi todas las pruebas de RN y de permisos necesitan llamar al API directamente, y no sabes el formato exacto del cuerpo de cada petición. No lo adivines: cópialo.

1. Abre la aplicación en el navegador y entra con el usuario que corresponda.
2. Abre DevTools (`F12`) y ve a la pestaña **Network**.
3. Haz la acción normal en la pantalla (por ejemplo, guardar una cita).
4. En la lista de peticiones, haz clic derecho sobre la que acaba de salir → **Copy → Copy as cURL (bash)**.
5. Pégala en la terminal. Ahora puedes **cambiar el token** (`Authorization: Bearer ...`) o **cambiar los datos** y repetirla.

Así pruebas exactamente lo que la interfaz enviaría, pero saltándote los botones ocultos. Eso es lo que demuestra que la regla está protegida en el **backend** y no solo en la pantalla.

**Para obtener el token de cada rol**: entra con ese usuario, en Network abre la petición de login y copia el campo `token` de la respuesta. Sirve por 8 horas.

### 0.4. Función de búsqueda en el código

Pega esto una vez en la terminal de Codespaces (dura mientras la terminal esté abierta):

```bash
cd /workspaces/odontosoft-v2

buscar() {
  grep -rnE --include=*.js --include=*.ts --include=*.html \
    --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.angular \
    "$1" backend frontend/src 2>/dev/null
}
```

Uso: `buscar "jwt.sign"` muestra archivo y número de línea de cada coincidencia.

**Lista todas las rutas reales del API** (te sirve para saber los nombres exactos):

```bash
buscar "router\.(get|post|put|patch|delete)\("
```

**Cómo verificar un requisito en el código** (siempre igual):

1. **Buscar** con `buscar "palabra"` la función o ruta que lo implementa.
2. **Leer** esa función (`code archivo.js:línea`) y comprobar que hace lo que dice el requisito.
3. **Anotar** `archivo:línea` como evidencia.

Si `buscar` no devuelve nada, no significa que falte el requisito: puede que use otro nombre. Prueba con sinónimos en español e inglés antes de concluir que no existe.

### 0.5. Cómo guardar la evidencia

- **Una captura por prueba**, con el código del requisito en el nombre: `RN-05_sobrepago.png`, `RF-11_busqueda_tildes.png`, `RNF-03_limite_login.png`.
- Guárdalas en `docs/screenshots/`.
- Que la captura muestre **lo que hiciste** y **lo que respondió el sistema** (el mensaje de error, el código HTTP o el registro en Compass).
- El estado de un requisito solo pasa a ✅ **cuando la captura existe**.

---

## 1. Reglas de negocio (RN-01 a RN-10)

Estas son las restricciones que el sistema no debe dejar romper. Cada una se prueba intentando **romperla a propósito**.

### RN-01 — Un odontólogo no puede tener dos citas superpuestas

**Manual**

1. Entra como recepcionista. Crea una cita para el odontólogo de prueba: **hoy o mañana, 10:00, 45 minutos**. Debe guardarse.
2. Crea otra para el **mismo odontólogo a las 10:30**. **Debe rechazarla** con un mensaje de conflicto.
3. Crea otra para el mismo odontólogo a las **10:45**. **Debe aceptarla**: la cita anterior termina justo a las 10:45, y citas contiguas son válidas (caso borde).
4. Crea otra a las 10:00 para un **odontólogo distinto** (si tienes dos). Debe aceptarla.

**En el código**

```bash
buscar "conflicto|superpos|solap"
```

Confirma que la condición de comparación usa `<` y `>` estrictos (`inicioNueva < finCita && finNueva > inicioCita`). Si usa `<=` o `>=`, el paso 3 fallará.

**Evidencia:** captura del rechazo del paso 2 y de la aceptación del paso 3.

---

### RN-02 — Los pacientes no se eliminan físicamente

**Manual**

1. Crea un paciente `PRUEBA_VERIF Ana`. Anota su número de documento.
2. Desactívalo desde la aplicación (el botón que hoy llamas eliminar o desactivar).
3. En la lista normal ya no debería aparecer entre los activos.
4. En **Compass** → base `odontosoft` → colección de pacientes → filtra por su documento: `{ numDocumento: "..." }`. **El documento debe seguir existiendo** con `estado: "INACTIVO"`.

**En el código**

```bash
buscar "findByIdAndDelete|deleteOne|deleteMany|\.remove\("
```

No debe haber ninguna coincidencia dentro del controlador o servicio de **pacientes**. Si hay, la regla se está violando.

**Evidencia:** captura de Compass con el paciente en estado INACTIVO.

---

### RN-03 — El odontograma nace con 32 dientes sanos

**Manual**

1. Como odontólogo, crea la historia clínica de un paciente nuevo.
2. Abre el odontograma. Deben verse **32 dientes**, todos en estado sano.
3. En Compass, abre el documento de la historia (o del odontograma) y cuenta: el arreglo de dientes debe tener **32 elementos**, con códigos 11–18, 21–28, 31–38 y 41–48.

**En el código**

```bash
buscar "SANO|odontograma"
```

Busca la función que crea el odontograma inicial y comprueba que recorre los cuatro cuadrantes.

**Evidencia:** captura del odontograma en pantalla y del arreglo en Compass.

---

### RN-04 — Las facturas no se eliminan, se anulan

**Manual**

1. Crea una factura de prueba.
2. Anúlala como ADMIN. La aplicación debe pedirte un **motivo**.
3. En Compass, busca la factura: debe seguir existiendo con `estado: "ANULADA"` y con **motivo, usuario y fecha de anulación**.
4. Intenta eliminarla por API: `DELETE /api/facturas/:id`. Debe responder **404 o 405** (la ruta no existe).
5. Intenta anularla como **recepcionista** o como odontólogo. Debe responder **403**.

**En el código**

```bash
buscar "anular|ANULADA"
buscar "router\.delete"
```

Ningún `router.delete` debe apuntar a facturas.

**Evidencia:** captura de Compass y del 403 del paso 5.

---

### RN-05 — La suma de pagos no puede superar el total

**Manual**

1. Crea una factura de **$300.000**.
2. Registra un pago de **$150.000**. Debe aceptarlo; el saldo queda en $150.000.
3. Registra un pago de **$200.000**. **Debe rechazarlo** (supera el saldo).
4. Registra un pago de **$150.000**. Debe aceptarlo y la factura pasa a **PAGADA**.
5. Intenta registrar otro pago de $1.000. Debe rechazarlo (ya está pagada).

**En el código**

```bash
buscar "saldoPendiente|saldo"
```

Busca la comparación `monto > saldoPendiente` y confirma que lanza error antes de guardar el pago.

**Evidencia:** captura del rechazo del paso 3 y del estado PAGADA del paso 4.

---

### RN-06 — Todo movimiento de inventario queda registrado

**Manual**

1. Crea el material `PRUEBA_VERIF Guantes` con stock 20 y stock mínimo 5.
2. Registra una **entrada de 10**. El stock debe quedar en 30.
3. Registra una **salida de 8**. El stock debe quedar en 22.
4. Abre el historial del material: deben verse **dos movimientos**, cada uno con usuario, fecha, motivo, stock anterior y stock nuevo.
5. Intenta una **salida de 100**. Debe rechazarla y el stock **no** debe cambiar.

**En el código**

```bash
buscar "stockAnterior|stockNuevo|movimiento"
```

Confirma que cada movimiento se guarda con esos campos y que no existe una ruta para editar ni borrar movimientos.

**Evidencia:** captura del historial con los dos movimientos.

---

### RN-07 — Citas solo dentro del horario del consultorio

**Manual**

1. Intenta crear una cita a las **20:00**. Debe rechazarla.
2. Intenta una a las **06:30**. Debe rechazarla.
3. Intenta una a las **18:45 con duración de 30 minutos** (termina 19:15, fuera de horario). Debe rechazarla.
4. Una a las **18:00 con 45 minutos** (termina 18:45). Debe aceptarla.

Horario por defecto: 7:00 a. m. a 7:00 p. m.

**En el código**

```bash
buscar "07:00|19:00|horario"
```

**Evidencia:** captura de los rechazos.

---

### RN-08 — Recordatorios 24 horas antes de la cita

Esta es la más difícil de probar porque depende del tiempo. No esperes 24 horas: fuerza la condición.

**Manual**

1. Crea una cita para el paciente de prueba con **fecha y hora exactamente 24 horas después de este momento** (por ejemplo, si son las 15:10 de hoy, mañana a las 15:30). Que el paciente tenga correo.
2. La tarea programada corre **cada hora**. Tienes dos formas de no esperar:
   - Si tu proyecto tiene un script o endpoint para ejecutarla a mano, úsalo.
   - Si no, cambia **temporalmente** la expresión de node-cron a `* * * * *` (cada minuto), reinicia el backend y vuelve a dejarla como estaba al terminar.
3. Revisa la consola del backend: debe aparecer el envío.
4. En Compass, en la colección de recordatorios, debe haber un registro con estado `ENVIADO`, canal, destinatario y hora.
5. Deja pasar otro ciclo: **no debe enviar un segundo recordatorio** para la misma cita.
6. Como el correo va por Ethereal, abre el enlace de vista previa que imprime la consola para ver el mensaje con nombre, fecha y hora rellenados.

**En el código**

```bash
buscar "node-cron|cron\.schedule"
buscar "recordatorioEnviado"
```

Confirma la ventana de tiempo (24 h) y la marca que evita duplicados.

**Evidencia:** captura del registro en Compass y de la vista previa de Ethereal.

---

### RN-09 — Solo el odontólogo accede a la historia clínica

**Manual (interfaz)**

1. Entra como **recepcionista**. El menú no debe mostrar historia clínica.
2. Entra como **odontólogo**. Debe verla y poder editar.

**Manual (API), la prueba que realmente importa**

1. Con el **token de recepcionista**, llama a `GET /api/historias-clinicas/:pacienteId`. Debe responder **403**.
2. Con el **token de admin**, la misma llamada: debe permitir **solo lectura**, según la matriz del Doc 3.
3. Con el token de admin, intenta `POST` de una evolución. Debe responder **403** (el administrador no registra procedimientos).

**En el código**

```bash
buscar "verificarRol\(\[.*ODONTOLOGO"
buscar "historia"
```

Revisa las rutas de historia clínica y confirma qué roles tiene cada una.

**Evidencia:** captura de los 403 en Thunder Client.

---

### RN-10 — Solo el ADMIN desactiva evoluciones clínicas

**Manual**

1. Como odontólogo, registra una evolución en un paciente de prueba.
2. Con el **token de odontólogo**, intenta desactivarla. Debe responder **403**.
3. Con el **token de admin**, desactívala. Debe permitirlo.
4. En Compass, la evolución **debe seguir existiendo**, marcada como inactiva.
5. Intenta borrarla por API: no debe existir la ruta.

**En el código**

```bash
buscar "evolucion"
```

Confirma que la ruta de desactivar exige `ADMIN` y que no hay eliminación física.

**Evidencia:** captura de los dos resultados (403 y permitido).

---

## 2. Requisitos funcionales por módulo (RF-01 a RF-59)

Cada tabla tiene la prueba manual y qué buscar en el código. Usa la técnica de la sección 0.3 para todo lo que se llame por API.

> Los patrones de búsqueda son puntos de partida. Si un `buscar` no devuelve nada, prueba con sinónimos antes de dar el requisito por incumplido.

### M1 — Autenticación (RF-01 a RF-08)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-01 | Inicia sesión con un usuario válido. Debe entrar y la respuesta debe traer un `token`. | `buscar "jwt\.sign"` |
| RF-02 | Inicia sesión y guarda el token. Cierra sesión. Con el **mismo token** llama a `GET /api/pacientes`: debe responder 401. | `buscar "blacklist\|listaNegra\|logout"` |
| RF-03 | En Compass, abre un usuario: el campo de contraseña debe ser un hash que empieza con `$2a$` o `$2b$`, nunca la contraseña en texto. | `buscar "bcrypt"` |
| RF-04 | Llama a `GET /api/pacientes` **sin** token: debe responder 401. | `buscar "jwt\.verify"` |
| RF-05 | Con un token al que le cambiaste el último carácter, llama a cualquier ruta protegida: debe responder 401. | Mismo middleware de RF-04 |
| RF-06 | Con el token de recepcionista, llama a una ruta solo de ADMIN (por ejemplo, generar RIPS): debe responder 403. | `buscar "verificarRol"` |
| RF-07 | Haz un login correcto y uno fallido. En Compass, en la colección de auditoría o logs, deben aparecer ambos con correo, IP, fecha y resultado. | `buscar "auditor\|registrarIntento"` |
| RF-08 | Inicia sesión y **recarga la página** (F5): debe seguir dentro. Luego borra el token desde DevTools → Application → Storage: debe pedirte entrar de nuevo. | `buscar "localStorage\|sessionStorage"` |

### M2 — Pacientes (RF-09 a RF-16)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-09 | Crea un paciente con todos los campos. Debe guardarse; luego revísalo en Compass. | `buscar "tipoDocumento"` en el modelo |
| RF-10 | Con más de 10 pacientes, revisa que la lista tenga páginas. En Network, la respuesta debe traer total y página. | `buscar "skip\|limit"` |
| RF-11 | Con un paciente llamado María: busca `maria`, `MARIA` y `María`; los tres deben encontrarla. Busca los últimos 4 dígitos de su documento: debe encontrarla. | `buscar "normaliz\|RegExp\|\$regex"` |
| RF-12 | Abre el detalle de un paciente: deben verse todos sus datos. | `buscar "findById"` en pacientes |
| RF-13 | Edita el teléfono y guarda. Recarga y verifica. | `buscar "findByIdAndUpdate\|updateOne"` en pacientes |
| RF-14 | Ver RN-02. | Ver RN-02 |
| RF-15 | Crea un segundo paciente con el mismo tipo y número de documento. Debe rechazarlo. | `buscar "unique"` en modelos |
| RF-16 | En Compass, un paciente recién creado debe tener quién lo creó y `updatedAt`. Edítalo y comprueba que `updatedAt` cambia. | `buscar "timestamps\|creadoPor\|createdBy"` |

### M3 — Citas y agenda (RF-17 a RF-24)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-17 | Crea una cita con paciente, odontólogo, fecha, hora, duración y motivo. Debe guardarse. | `buscar "duracion"` |
| RF-18 | Abre la agenda de un día con varias citas: deben estar ordenadas por hora. | `buscar "sort"` en citas |
| RF-19 | Ver RN-01. | Ver RN-01 |
| RF-20 | Pasa una cita por PROGRAMADA → CONFIRMADA → EN_ATENCION → FINALIZADA. Crea otra y márcala CANCELADA, y otra NO_ASISTIO. | `buscar "EN_ATENCION"` (el enum de estados) |
| RF-21 | Mueve una cita a otra hora y a otro odontólogo. | `buscar "reasignar\|reprogramar"` |
| RF-22 | Cancela una cita: debe pedir motivo y guardarlo (revisa en Compass). | `buscar "motivoCancelacion"` |
| RF-23 | Ver RN-07. | Ver RN-07 |
| RF-24 | Al entrar al panel principal, deben verse las citas de hoy. Crea una para hoy y comprueba que aparece. | `buscar "hoy\|dashboard"` |

### M4 — Historia clínica y odontograma (RF-25 a RF-32)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-25 | Crea la historia de un paciente. Intenta crear una segunda para el mismo: debe rechazarla (es única). | `buscar "unique"` en el modelo de historia |
| RF-26 | Registra antecedentes, alergias y medicamentos. Recarga y verifica que persisten. | `buscar "alergias"` |
| RF-27 | Ver RN-03. | Ver RN-03 |
| RF-28 | Agrega tres evoluciones con fecha, diente, procedimiento y descripción. Deben quedar guardadas. | `buscar "evolucion"` |
| RF-29 | Adjunta una imagen y un PDF a una evolución. Deben poder abrirse después. | `buscar "multer"` |
| RF-30 | Sube una foto grande (más de 3000 px de ancho). Revisa el archivo guardado: debe medir **1600 px o menos** y pesar menos que el original. | `buscar "sharp"` |
| RF-31 | Con 3 evoluciones de fechas distintas, el historial debe mostrar la más reciente primero. | `buscar "sort.*fecha"` |
| RF-32 | Ver RN-10. | Ver RN-10 |

### M5 — Facturación y pagos (RF-33 a RF-40)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-33 | Crea una factura con dos ítems (consulta $80.000 y limpieza $150.000). | `buscar "items"` |
| RF-34 | El total debe ser **$230.000** (servicios sin IVA). Si tu sistema permite ítems con IVA, agrega uno de $50.000 con IVA y comprueba que suma $9.500. Verifica también el saldo pendiente inicial. | `buscar "iva\|subtotal"` |
| RF-35 | Registra pagos con cada método: efectivo, tarjeta, transferencia y PSE. Todos deben quedar en el historial de la factura. | `buscar "EFECTIVO\|TARJETA"` |
| RF-36 | Verifica los tres estados: PENDIENTE (recién creada), PAGADA (tras pagar todo) y ANULADA. | `buscar "PENDIENTE"` |
| RF-37 | Ver RN-04. | Ver RN-04 |
| RF-38 | Ver RN-04, paso 4. | Ver RN-04 |
| RF-39 | Ver RN-05. | Ver RN-05 |
| RF-40 | Descarga el PDF de una factura y ábrelo: deben verse consultorio, paciente, ítems, pagos y saldo. | `buscar "pdfkit\|PDFDocument"` |

### M6 — Inventario (RF-41 a RF-45)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-41 | Ver RN-06, paso 1. | `buscar "stockMinimo"` |
| RF-42 | Ver RN-06, pasos 2 a 4. | Ver RN-06 |
| RF-43 | Deja un material con stock por debajo del mínimo: debe aparecer en la lista de alertas y en el aviso del inventario. | `buscar "stockMinimo"` (consulta con `$lte` o `<=`) |
| RF-44 | Abre el historial de un material con varios movimientos. | `buscar "movimientos"` |
| RF-45 | Ver RN-06, paso 5. | Ver RN-06 |

> **Pendiente conocido:** el odontólogo debe poder consultar inventario según la matriz de roles, pero hoy recibe "Error al cargar el inventario". Al probar RF-41 a RF-45, repítelo con el token de odontólogo y registra el defecto (ver sección 4).

### M7 — Recordatorios (RF-46 a RF-49)

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-46 | Edita la plantilla de correo, incluyendo las variables (nombre, fecha, hora). Guarda. | `buscar "plantilla"` |
| RF-47 | Ver RN-08. | Ver RN-08 |
| RF-48 | Después de un envío, revisa en Compass: estado, canal, destinatario y hora. Fuerza un error (por ejemplo, correo inválido) y verifica que queda como ERROR. | `buscar "ENVIADO\|ERROR"` |
| RF-49 | Abre el historial de recordatorios y filtra por estado ERROR: solo deben verse esos. | `buscar "recordatorio"` en rutas |

### M8 — Reportes (RF-50 a RF-55)

La forma de comprobar un reporte es **calcular el resultado por otro camino y comparar**.

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-50 | Suma a mano los pagos del mes (desde Compass o desde la lista de facturas) y compara con el reporte de ingresos. Deben coincidir. | `buscar "aggregate"` |
| RF-51 | Cuenta en Compass los pacientes creados en cada uno de los últimos meses y compara con el reporte. | `buscar "\$group"` |
| RF-52 | Cuenta los procedimientos de las evoluciones y compara el orden del reporte. | `buscar "\$sort"` |
| RF-53 | Crea dos facturas con saldo distinto: el reporte debe listarlas de mayor a menor. | `buscar "saldoPendiente"` en reportes |
| RF-54 | Cuenta citas finalizadas y no asistidas del último mes; calcula el porcentaje y compara. | `buscar "asistencia"` |
| RF-55 | Exporta un reporte a Excel y a PDF. Abre ambos archivos: los datos deben coincidir con la pantalla. | `buscar "exceljs\|ExcelJS"` |

Para comprobar RF-50 desde `mongosh` (ajusta nombres con `show collections` y revisa los campos reales de tu esquema):

```javascript
db.pagos.aggregate([
  { $match: { fecha: { $gte: ISODate("2026-09-01"), $lt: ISODate("2026-10-01") } } },
  { $group: { _id: null, total: { $sum: "$monto" } } }
])
```

### M9 — RIPS (RF-56 a RF-59)

Necesitas un **mes ya cerrado** con atenciones finalizadas. Si no hay datos, créalos directamente en Compass con fechas del mes anterior.

| RF | Prueba manual | Qué buscar en el código |
|---|---|---|
| RF-56 | Genera el RIPS de un mes cerrado. Abre el JSON: debe ser válido (pégalo en un validador JSON) y tener la lista de usuarios con sus consultas o procedimientos. | `buscar "rips"` |
| RF-57 | Deja una atención **sin código CUPS**. Al generar, debe reportarla como incompleta y **seguir generando** las completas. | `buscar "CUPS\|camposFaltantes"` |
| RF-58 | Descarga el archivo: debe llamarse con el período (por ejemplo `RIPS_2026_08.json`) y abrirse bien. | `buscar "download\|res\.attachment"` |
| RF-59 | Revisa el histórico: debe mostrar período, cantidad de atenciones, usuario y fecha de cada archivo generado. | `buscar "rips_generados\|RipsGenerado"` |
| — | Intenta generar el RIPS del **mes en curso**: debe rechazarlo. | `buscar "mes en curso\|cerrado"` |

---

## 3. Requisitos no funcionales (RNF-01 a RNF-14)

### Seguridad

**RNF-01 — Contraseñas con bcrypt, factor 10 o más**

1. En Compass, abre un usuario y mira el hash: `$2b$10$...`. El número entre los dos `$` es el factor de trabajo. Debe ser **10 o más**.
2. En el código: `buscar "bcrypt\.hash|genSalt"` y confirma el número de rondas.

**RNF-02 — JWT firmado que expira a las 8 horas**

1. Copia un token y decodifica su contenido **sin subirlo a ningún sitio**:

```bash
node -e "console.log(JSON.parse(Buffer.from(process.argv[1].split('.')[1],'base64url').toString()))" PEGA_AQUI_EL_TOKEN
```

2. Resta `exp - iat`: debe dar **28800** (8 horas en segundos).
3. En el código: `buscar "expiresIn"`.

**RNF-03 — Límite de 10 intentos de login por IP en 15 minutos**

> Hazlo **en local**, no en producción: te bloqueará durante 15 minutos.

```bash
for i in $(seq 1 11); do
  curl -s -o /dev/null -w "intento $i: %{http_code}\n" \
    -X POST http://localhost:3000/api/auth/login \
    -H "Content-Type: application/json" \
    -d '{"email":"x@x.com","password":"incorrecta"}'
done
```

Debe mostrar **401** en los primeros 10 y **429** en el 11.º. En el código: `buscar "rateLimit|rate-limit"`.

**RNF-04 — Control de acceso por rol en frontend y backend**

1. **Backend:** repite con cada token una misma ruta restringida (ver RN-09 y RN-10). Debe responder 403 para el rol incorrecto.
2. **Frontend:** entra con cada rol y comprueba que el menú solo muestra lo que le corresponde.
3. En el código: `buscar "verificarRol"` (backend) y `buscar "RoleGuard|canActivate|appHasRole"` (frontend).
4. Comprueba que **ambos lados coinciden**: el bug del inventario del odontólogo es justo un caso donde no coincidían.

**RNF-05 — Las acciones críticas registran usuario y hora**

1. Crea un paciente, edítalo, anula una factura y registra un movimiento de inventario.
2. En Compass, cada registro debe tener quién lo hizo y cuándo (o debe haber un log de auditoría).
3. En el código: `buscar "req\.usuario|creadoPor|registradoPor"`.

### Usabilidad

**RNF-06 — Interfaz responsive**

1. Abre la aplicación en el navegador, `F12`, y activa la vista de dispositivos (`Ctrl + Shift + M`).
2. Prueba con anchos de **1280 px, 768 px y 375 px**.
3. En cada uno, recorre login, agenda, odontograma y facturación: nada debe salirse de la pantalla ni quedar ilegible.
4. Si puedes, ábrela también desde un celular real.

**RNF-07 — Todos los textos en español**

1. Recorre **todas** las pantallas, incluidos mensajes de error, botones y validaciones.
2. Busca textos en inglés en las plantillas:

```bash
buscar "Submit|Cancel|Save|Delete|Loading|Error|Search|Name|Password"
```

Revisa cada coincidencia: algunas serán nombres de variables (no importa), otras serán textos visibles (sí importa).

### Rendimiento

**RNF-08 — Consultas en 2 segundos o menos**

1. Abre DevTools → **Network**.
2. Navega por listados: pacientes, citas, facturas, reportes.
3. En cada petición mira la columna **Time**: debe ser de 2 s o menos.
4. **Importante:** el plan gratuito de Render duerme el servicio tras inactividad, y la primera petición puede tardar 30 a 60 segundos. Haz una petición de calentamiento y **mide desde la segunda**. Anota esa aclaración en tu evidencia.

**RNF-09 — Imágenes optimizadas (WebP, máximo 1600 px)**

1. Ver RF-30.
2. Comprueba además el formato del archivo guardado: `file ruta/al/archivo` debe indicar `Web/P`.
3. En el código: `buscar "sharp|webp|resize"`.

### Mantenibilidad

**RNF-10 — Arquitectura por capas**

1. Mira el árbol de carpetas del backend: rutas, controladores, servicios y modelos separados.
2. Comprueba que los controladores **no** hablan directo con la base de datos:

```bash
grep -rn "require.*models" backend --include=*.js --exclude-dir=node_modules | grep -i controller
```

Idealmente no devuelve nada (los controladores llaman a servicios, y los servicios a modelos). Si devuelve líneas, anótalas como observación.

**RNF-11 — Commits con código de requisito**

```bash
git log --oneline | grep -cE "RF-|RN-|RNF-"
git log --oneline | head -30
```

Muestra cuántos commits mencionan un requisito. Guarda una captura de un tramo del historial como evidencia.

### Disponibilidad, portabilidad y escalabilidad

**RNF-12 — En la nube (Render y Atlas)**

1. Abre desde **otra red** (datos del celular) la URL de producción: `https://odontosoft-frontend-3925.onrender.com`. Debe cargar.
2. Haz una petición al API: `https://odontosoft-backend-dwes.onrender.com/api`. Debe responder.
3. Captura el panel de Render (servicios activos) y el clúster de Atlas.

**RNF-13 — Aplicación web multiplataforma**

1. Ábrela en Chrome, Edge y Firefox, y en un celular. Sin instalar nada.
2. Haz un flujo completo en cada uno (login, crear paciente, agendar).

**RNF-14 — Escalabilidad a un segundo odontólogo**

1. Crea un segundo usuario con rol ODONTOLOGO **sin tocar código**.
2. Verifica que aparece en el selector de odontólogo al crear una cita.
3. Agenda una cita para cada uno a la misma hora: ambas deben aceptarse (RN-01 solo bloquea el mismo odontólogo).
4. Verifica que cada uno ve sus propias citas.

---

## 4. Matriz de verificación y registro de defectos

### 4.1. Matriz

Crea una hoja de cálculo (o una tabla en Markdown) con estas columnas, **una fila por requisito** (83 en total):

| Código | Tipo | Cómo se probó | Esperado | Obtenido | Evidencia | Código (`archivo:línea`) | Estado |
|---|---|---|---|---|---|---|:---:|
| RN-05 | RN | Pago de $200.000 con saldo de $150.000 | Rechazado | Rechazado con mensaje de saldo | `RN-05_sobrepago.png` | `pagos.service.js:42` | ✅ |
| RF-11 | RF | Buscar `maria` con paciente `María` | La encuentra | La encuentra | `RF-11_tildes.png` | `pacientes.service.js:88` | ✅ |

**Estados posibles:** ✅ cumplido con evidencia · ❌ defecto encontrado · ⏳ pendiente.

Los ejemplos de arriba muestran el formato: los números de línea y los archivos son inventados; reemplázalos con los tuyos.

### 4.2. Registro de defectos

Cada ❌ de la matriz genera una fila aquí:

| N.º | Requisito | Qué pasó | Causa | Corrección | Prueba de nuevo |
|---|---|---|---|---|:---:|
| D-01 | Matriz de roles (M6) | El odontólogo recibe "Error al cargar el inventario"; el admin lo ve bien | Por confirmar: el rol no está permitido en la ruta del backend o en el guard del frontend | Agregar `ODONTOLOGO` a los roles permitidos de la ruta de consulta | ⏳ |

Diagnosticar D-01: en DevTools → Network, abre la petición de inventario con el usuario odontólogo y mira el código de respuesta. **403** apunta al middleware del backend; **200** con error en pantalla apunta al frontend.

Un defecto encontrado, corregido y vuelto a probar **demuestra que la verificación sirvió**; no lo escondas.

---

## 5. Plan de trabajo sugerido

| Sesión | Qué hacer | Resultado |
|:---:|---|---|
| 1 | Sección 0 completa: usuarios de prueba, tokens, función `buscar` | Entorno listo |
| 2 | RN-01 a RN-05 | 5 filas de la matriz con evidencia |
| 3 | RN-06 a RN-10 | Las 10 RN cerradas |
| 4 | RF de M1, M2 y M3 | 24 RF |
| 5 | RF de M4, M5 y M6 | 21 RF |
| 6 | RF de M7, M8 y M9 | 14 RF |
| 7 | RNF completos (RNF-03 al final, en local) | 14 RNF |
| 8 | Corregir defectos, repetir las pruebas fallidas y limpiar los datos `PRUEBA_VERIF` | Matriz completa |

**Cuando termines**, y solo entonces, puedes afirmar en la presentación que los requisitos están implementados y verificados. Hasta ese momento, lo honesto es decir cuántos llevas comprobados.
