# ADR-020 — El acta se genera con `POST novedad/generaracta` de `novedades_mid`

**Fecha**: 2026-10-09 · **Estado**: Aceptada (reemplaza en [ADR-016](ADR-016-generacion-de-actas-desacoplada.md) el servicio que implementa el puerto; el puerto sigue vigente)

**Actualización 2026-12-11**: el MF usa `NOVEDADES_MID_SERVICE` para generar las actas con
`POST /v1/novedad/generaracta`. Los párrafos sobre el generador local describen la etapa anterior.

## Contexto

[ADR-016](ADR-016-generacion-de-actas-desacoplada.md) puso la generación del acta detrás del
puerto `IActaGenerator` porque el servicio que la implementaba, **`actas_novedad_mid`** (FastAPI,
un endpoint por tipo de acta, `localhost:8080`), era temporal y su reemplazo estaba anunciado.

El reemplazo llegó el 2026-10-05: el generador pasó a **`novedades_mid`**, el mismo middleware que
el MF ya consume para registrar novedades, como un solo endpoint para las cinco actas:

```http
POST {mid}novedad/generaracta
{ "tipo_acta": "suspension" | "reinicio" | "adicion_prorroga" | "cesion" | "terminacion_liquidacion",
  "datos": { "contrato": { … }, … } }
```

`datos` es exactamente el body que recibía cada endpoint del FastAPI, y la respuesta 200 es la
misma (`{success, filename, file_base64, metadata}`). Cambian tres cosas:

1. **Un endpoint en vez de cinco**: el tipo de acta viaja en el cuerpo, con guion bajo.
2. **Tipos JSON estrictos** (Go): un tipo equivocado en cualquier campo —un documento numérico,
   un entero con decimales, una fecha con hora— invalida todo `datos` con un único 422
   `campo: "datos"`, `estructura inválida: …`. Los campos con nombre desconocido se ignoran en
   silencio.
3. **Formato de los errores**: los 422 traen `detail: [{campo, mensaje}]` (antes
   `[{loc, msg, type}]` de Pydantic); los 400 y 500, solo `{success, error}`.

Al tomar esta decisión, el endpoint vivía en la rama `feature/actas` de `novedades_mid` y aún no
estaba desplegado: el `novedades_mid` institucional respondía 404 a esa ruta.

## Decisión

### El cambio no sale de `infrastructure/`

Tal como lo previó ADR-016, se reescribe la implementación existente del puerto en vez de
agregar otra: `HttpActaMidService` y `acta-payload.mapper.ts` siguen siendo los dos únicos
archivos que conocen el generador.

| Archivo | Qué cambió |
|---|---|
| `infrastructure/mappers/acta-payload.mapper.ts` | La tabla de rutas por tipo pasa a ser `TIPO_ACTA` (`NoveltyType → tipo_acta`). `toActaPayload` no cambia: arma `datos` |
| `infrastructure/http-acta-mid.service.ts` | `POST {base}novedad/generaracta` con `{ tipo_acta, datos }`. La ruta vive aquí, que es quien arma URLs. Se conservan la verificación de `file_base64` y el timeout de 30 s |
| `shared/http/api-error.ts` | `describeApiError` lee `detail: [{campo, mensaje}]` y antepone el campo sin el prefijo `datos.` ("contrato.supervisor: es obligatorio"), porque muchos mensajes solo se entienden con él. El parser de Pydantic se retira con el FastAPI |

El puerto, su binding en `app.config.ts`, los casos de uso y la presentación no cambian.

### Base del servicio

La implementación usa `NOVEDADES_MID_SERVICE`, que termina en `/v1/`, y añade la ruta relativa
`novedad/generaracta`. El interceptor adjunta el token OAuth porque la llamada atraviesa el
gateway institucional. La base local usada durante el desarrollo quedó retirada.

### Los tipos se garantizan en el origen

Como un decimal tumba el acta entera, los dos campos enteros que podían llegar con decimales
se corrigen donde nacen:

- Los días de prórroga (adición/prórroga) y los días de pago al cedente (cesión) exigen un entero
  en el formulario (`SOLO_ENTEROS`): son datos jurídicos que también se registran en la novedad,
  así que redondearlos en silencio cambiaría lo que el usuario aprobó.
- El tamaño de letra se redondea en el mapper: es un ajuste de impresión y el control de la vista
  admite decimales.

El resto (documentos, número de contrato, vigencia, unidad ejecutora, fechas) ya llegaba con el
tipo correcto desde los mappers de contrato.

## Consecuencias

- (+) Un generador menos que operar: el acta sale del mismo middleware que registra la novedad, y
  al desplegarse hereda su despliegue, su CI y su autenticación.
- (+) El cambio de generador confirmó el puerto de ADR-016: tres archivos de infraestructura y
  sus pruebas, sin tocar casos de uso ni pantallas.
- (+) Los rechazos del generador llegan al usuario con su campo y su motivo, en vez del genérico
  "El servicio rechazó los datos enviados.".
- (−) Desde [ADR-018](ADR-018-acta-antes-de-la-novedad.md) la generación bloquea la creación:
  si `POST /v1/novedad/generaracta` falla en el gateway, no se registra la novedad.
- (−) Las pruebas desde `localhost` dependen de las restricciones de origen del gateway;
  puede ser necesario probar desde el dominio institucional.
- (−) Un nombre de campo mal escrito en el mapper no da error: el dato no llega y el acta imprime
  `________` (o la validación responde "es obligatorio"). Las pruebas de `acta-payload.mapper.spec.ts`
  fijan los nombres.
