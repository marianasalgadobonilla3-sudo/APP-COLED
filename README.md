# COLED / 5S AZZORTI

MVP Django para digitalizar inspecciones COLED / 5S de Mejora Continua en AZZORTI Colombia. Permite crear inspecciones, responder preguntas, adjuntar evidencias, calcular la calificación validada contra Excel, usar IA opcional por evidencia, gestionar hallazgos, registrar acciones correctivas y consultar reportes ejecutivos.

## Stack

- Python 3.13
- Django 5
- SQLite para uso local
- Django Templates
- Tailwind CSS via CDN
- Phosphor Icons
- OpenAI opcional para análisis visual
- openpyxl para lectura de Excel

## Requisitos

- Python instalado y disponible como `python`
- Git opcional
- Archivos Excel fuente en `data/`
- Clave OpenAI opcional si se desea usar IA

## Instalacion local en Windows

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.fake .env
python manage.py migrate
python manage.py createsuperuser
```

## Configuración `.env`

Copiar `.env.fake` a `.env` y ajustar:

```env
SECRET_KEY=change-me
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
OPENAI_API_KEY=
OPENAI_MODEL=gpt-5.4-mini
```

No es obligatorio configurar `OPENAI_API_KEY`. Si queda vacía, el sistema funciona sin IA.

## Migraciones

```bash
python manage.py migrate
```

Para verificar que no hay migraciones pendientes:

```bash
python manage.py makemigrations --check --dry-run
python manage.py migrate --check
```

## Importar estructura COLED desde Excel

Ubicar los Excel en `data/` y ejecutar:

```bash
python manage.py import_coled_structure --structure "data/Inspección COLED - Mejora continua (1).xlsx" --notes "data/Inspecciones áreas 2026.xlsx"
```

El comando crea plantilla, secciones y preguntas detectadas. No crea preguntas inventadas.

## Validar scoring contra Excel

```bash
python manage.py validate_coled_scores --notes "data/Inspecciones áreas 2026.xlsx"
```

Fórmula validada:

```text
score_seccion = 5 - AVERAGE(respuestas numéricas aplicables)
final_score = AVERAGE(C, O, L, E, D)
```

## Datos demo

Despues de migrar e importar estructura, se pueden crear usuarios y datos de demo:

```bash
python manage.py seed_demo_data
```

Usuarios demo:

| Usuario | Contraseña | Rol |
|---|---|---|
| `admin.demo` | `AdminDemo123!` | Admin/Jefe |
| `inspector.demo` | `InspectorDemo123!` | Inspector |
| `area.demo` | `AreaDemo123!` | Área responsable |

Si aún no hay plantilla o preguntas, el comando crea usuarios/sede/áreas y muestra una advertencia para ejecutar `import_coled_structure`.

## Verificar estado del MVP

```bash
python manage.py check_mvp_ready
```

Revisa plantilla activa, secciones, preguntas, sedes, áreas, perfiles, static/media y configuración IA. La falta de `OPENAI_API_KEY` aparece como advertencia, no como error.

## Ejecutar servidor

```bash
python manage.py runserver
```

Abrir:

```text
http://127.0.0.1:8000/
```

## Roles y flujo de uso

Al ejecutar `python manage.py migrate`, la aplicacion crea automaticamente los grupos base de Django:

- `COLED Administradores`
- `COLED Jefes`
- `COLED Inspectores`
- `COLED Areas`

El rol operativo se guarda en `UserProfile` y se sincroniza con el grupo correspondiente. Si se crean usuarios desde `/admin/`, el formulario pide el rol COLED y el area cuando aplica.

### Inspector

- Entra al panel de inspector.
- Crea una inspección.
- Responde preguntas en tarjetas colapsables.
- Adjunta evidencia o toma foto desde celular.
- El sistema guarda cada pregunta automáticamente.
- Opcionalmente analiza una evidencia con IA sin presionar `Guardar avance`.
- Puede usar la sugerencia IA sin modificar el valor numerico.
- Finaliza la inspección.

### Admin/Jefe

- Consulta dashboard ejecutivo.
- Revisa inspecciones y detalles.
- Revisa hallazgos.
- Asigna área responsable.
- Define fecha límite.
- Consulta reportes.
- Exporta CSV.
- Cierra hallazgos solo si existe seguimiento o comentario administrativo.

### Área responsable

- Ve hallazgos asignados a su área.
- Registra comentarios correctivos.
- Adjunta evidencia correctiva.
- Cambia estado a En proceso o Corregido.
- No puede cerrar hallazgos.

## IA opcional

La IA no se ejecuta automáticamente. El inspector debe:

1. Adjuntar evidencia.
2. Presionar `Analizar con IA`.

La IA guarda clase, confianza, descripción y revisión manual requerida. No cambia scoring ni `numeric_value`.

## Prueba en celular o tablet

Para una prueba de campo, ejecutar el servidor en el equipo local y abrir la app desde el celular o tablet en la misma red.

Recomendaciones:

- Usar la misma red Wi-Fi para el computador y el dispositivo móvil.
- Si se requiere acceso desde otro dispositivo, ejecutar `python manage.py runserver 0.0.0.0:8000` y abrir `http://IP_DEL_COMPUTADOR:8000/`.
- Verificar que `ALLOWED_HOSTS` incluya la IP del computador si `DEBUG=False`.
- Probar la cámara real con el botón `Tomar foto`.
- Usar fotos normales de campo; si una foto supera el límite del navegador, la app mostrará un mensaje claro.
- Validar que el inspector pueda responder, tomar foto, analizar con IA y seguir sin usar `Guardar avance` constantemente.
- Hacer la prueba con buena señal Wi-Fi antes de llevarla a una zona con conectividad débil.

## Exportes CSV

Disponibles para admin:

- `/admin-panel/inspections/export/`
- `/admin-panel/findings/export/`
- `/admin-panel/reports/export/`

Los exportes respetan filtros cuando se envian por querystring.

## Integración SharePoint

La integración usa Microsoft Graph con autenticación de aplicación mediante client credentials. El archivo local de `Evidence.image` se conserva como respaldo; SharePoint no reemplaza todavía el almacenamiento local.

### Configuración inicial por TI

TI o un administrador del tenant debe registrar la aplicación en Microsoft Entra ID, otorgar consentimiento y entregar las credenciales de aplicación. Se recomienda usar permisos `Sites.Selected` y conceder acceso solo al sitio/biblioteca de COLED. Si se usan permisos amplios de Graph, requieren consentimiento administrativo y mayor control operativo.

Credenciales sensibles en variables de entorno:

```env
MS_TENANT_ID=
MS_CLIENT_ID=
MS_CLIENT_SECRET=
MS_GRAPH_BASE_URL=https://graph.microsoft.com/v1.0
```

Estos valores no se muestran en la UI y no deben guardarse en base de datos sin un mecanismo de cifrado seguro.

### Configuración operativa desde COLED

El jefe/admin puede cambiar el destino operativo desde:

```text
/admin-panel/sharepoint/config/
```

Campos configurables desde la aplicación:

- SharePoint habilitado.
- Modo de subida: `manual` o `auto`.
- Hostname de SharePoint.
- Ruta del sitio.
- Site ID.
- Drive ID.
- Biblioteca documental por nombre, si aplica.
- Carpeta raíz.
- Comportamiento de conflicto: `rename`, `replace` o `fail`.

La vista permite guardar configuración, probar conexión, resolver Site ID y resolver Drive ID. La autorización inicial de Microsoft 365 sigue dependiendo de TI o del administrador del tenant.

Variables de entorno operativas disponibles como fallback:

```env
SHAREPOINT_HOSTNAME=
SHAREPOINT_SITE_PATH=
SHAREPOINT_SITE_ID=
SHAREPOINT_DRIVE_ID=
SHAREPOINT_ROOT_FOLDER=COLED
SHAREPOINT_CONFLICT_BEHAVIOR=rename
SHAREPOINT_ENABLED=False
SHAREPOINT_UPLOAD_MODE=manual
```

Notas operativas:

- Con `SHAREPOINT_ENABLED=False` la aplicación sigue funcionando sin Microsoft Graph.
- La configuración guardada en base de datos tiene prioridad para campos operativos. Si un campo operativo está vacío, se usa el valor de `settings.py` / `.env` como fallback.
- `SHAREPOINT_UPLOAD_MODE=manual` permite subir o reintentar desde la UI.
- `SHAREPOINT_UPLOAD_MODE=auto` intenta subir después de guardar la evidencia local; si falla, la evidencia local se conserva y queda disponible para reintento manual.
- En producción se recomienda mover auto-upload y reintentos a una cola de tareas para evitar esperas largas en la respuesta web.
- La vista `/admin-panel/sharepoint/status/` muestra configuración sin exponer secretos, permite probar token/site/drive y reintentar hasta 20 evidencias pendientes o con error.

## Comandos útiles

```bash
python manage.py check
python manage.py test inspections
python manage.py seed_demo_data
python manage.py check_mvp_ready
python manage.py validate_coled_scores --notes "data/Inspecciones áreas 2026.xlsx"
```

## Solución de problemas comunes

### No aparece el botón de IA

Verificar que la respuesta tenga imagen guardada. Si no hay `OPENAI_API_KEY`, el flujo funciona pero no se obtiene análisis IA.

### No hay preguntas al crear inspección

Ejecutar `import_coled_structure` con el Excel de estructura COLED.

### El usuario de área no ve hallazgos

Confirmar que el perfil tenga un área asociada y que el admin haya asignado hallazgos a esa área.

### No se puede cerrar un hallazgo

Debe existir una `Correction` o el admin debe escribir un comentario administrativo de cierre.

### Caracteres raros en consola

Usar una terminal UTF-8 o PowerShell moderno. La app web renderiza las plantillas en UTF-8.

## Credito

Desarrollado por Ing. Mariana Salgado Bonilla.
