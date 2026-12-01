# Checkpoint 4 · Integraciones avanzadas e interconexión de sistemas

**Proyecto integrador:** asistente de IA para **Hierbas Blends** (blends de hierbas para mate y té).
**Autor:** Matías Medrano

## Archivos del repositorio

| Archivo | Qué es |
|---|---|
| `checkpoint4_matias_medrano.json` | **Entregable del checkpoint.** Workflow de correo entrante integrado con Airtable (CRM), Gmail y Slack mediante OAuth2. |
| `hb_manager_modulo3.json` | Workflow del Módulo 3 (chat Manager-Worker con memoria de largo plazo en Airtable), del que parte este checkpoint. Se incluye como referencia. |
| `capturas/` | Evidencias de cada prueba. |

### Por qué son dos workflows
El proyecto parte del workflow del Módulo 3 y le suma un **agente de correo**. En vez de agregar un segundo trigger dentro del mismo lienzo, la rama de correo se separó en su propio workflow, pensando en producción:
- **Se activan por separado:** se puede pausar el correo sin apagar el chat de la fundadora, y al revés.
- **Fallas aisladas:** un error o un cambio en la rama de correo no afecta al chat.
- **Ejecuciones claras:** cada workflow tiene su propio historial en *Executions*, y los dos reportan al mismo *Error workflow* de alertas.

Los dos usan las **mismas credenciales OAuth2** y la **misma base de Airtable**, que es la fuente única de verdad: el chat consulta y edita los pedidos, y el agente de correo mantiene al día la ficha de cada cliente.

---

## 1. Las 3 conexiones (OAuth2)

![Credenciales OAuth2 activas](capturas/01_credenciales_oauth2.png)

| Rol | Herramienta | Credencial en n8n | Mínimo privilegio aplicado |
|---|---|---|---|
| CRM / fuente de verdad del cliente | **Airtable** (base *Pedidos y Clientes - Hierbas Blends*) | `Airtable OAuth` (Airtable OAuth2 API) | Solo 3 scopes: `data.records:read`, `data.records:write`, `schema.bases:read`. Acceso concedido a **una sola base**. |
| Casilla de correo | **Gmail** (casilla del negocio) | `Gmail Hierbas Blends` (Gmail OAuth2 API) | El flujo solo **lee** mails entrantes y **crea borradores**: nunca envía. |
| Canal del equipo | **Slack** (canal `#n8n`) | `Slack account` (Slack OAuth2 API) | La app está invitada a **un solo canal** y el nodo hace una sola operación: *Send message*. La credencial OAuth2 de n8n pide una lista fija de permisos, así que el mínimo privilegio se aplica en el alcance (un canal) y en la operación. |

**¿Por qué OAuth2 y no tokens fijos?** Con OAuth2, n8n nunca guarda contraseñas: el servicio entrega un acceso que **vence y se renueva solo**, con permisos visibles y acotados, que se puede **revocar** desde el panel del servicio sin tocar la cuenta. Los nodos de memoria del Módulo 3 también se migraron de *Personal Access Token* a OAuth2, así todo el workflow usa el mismo esquema.

---

## 2. Flujo de la rama de correo

```
[Mail entrante] (Gmail Trigger)
      │
      ▼
① [Es automático?] ── true ──▶ [Ignorar automático] (corta el bucle)
      │ false
      ▼
[Agente de correo] (clasifica + redacta borrador · Claude Haiku 4.5 + Structured Output)
      │
      ▼
④ [Limpiar payload] (Set: deja solo 8 campos) → [Email válido?] ── false ──▶ [Descartar sin email]
      │ true
      ▼
② [Buscar cliente] (Airtable Search por email) → [Cliente existe?]
                                                  ├─ true  → [Actualizar cliente] (agrega nota)
                                                  └─ false → [Crear cliente] (marca "Revisar")
      │
      ▼
③ [Crear borrador] (Gmail · Create Draft · Human-in-the-loop)
      │
      ▼
[Preparar aviso] (Set: mensaje corto) → [Avisar en Slack]
```

![Lienzo completo ejecutado](capturas/07_lienzo_completo.png)

---

## 3. Los 4 nodos clave de la rúbrica

### ① IF anti auto-reply: corta el bucle infinito
Nodo **Es automático?**, ubicado inmediatamente después del trigger. Hay 9 condiciones combinadas con **OR**, *Ignore Case* activado y operador *contains*:
- **Asunto:** `auto-reply`, `automatic reply`, `out of office`, `undeliverable`, `respuesta automática`, `fuera de la oficina`.
- **Remitente:** `no-reply`, `noreply`, `mailer-daemon`.

Si el mail es automático, el flujo termina en *Ignorar automático* sin llamar a la IA. Así no se responde a un auto-reply, que a su vez generaría otro, en un bucle infinito.

| Mail automático → true | Mail real → false |
|---|---|
| ![IF true](capturas/02a_if_true.png) | ![IF false](capturas/02b_if_false.png) |

### ② Look up antes del Create: evita el Error 409 (duplicados)
1. **Buscar cliente**: busca en *Clientes* con `LOWER(TRIM({Email})) = '<email normalizado>'`. Tiene *Always Output Data* activado, para que el flujo siga aunque no encuentre a nadie.
2. **Cliente existe?**: verifica si el resultado trae `id`.
3. Si **existe** → **Actualizar cliente**: solo agrega una línea a *Notas*, sin pisar ningún otro dato.
4. Si **no existe** → **Crear cliente**: carga Nombre, Email y Notas, y marca *Revisar* para que la fundadora complete el resto.

**Prueba:** el mismo mail se procesó dos veces. La primera vez pasó por *Crear*, la segunda por *Actualizar*, y en Airtable queda **un solo registro**.

| 1.ª ejecución: Crear | 2.ª ejecución: Actualizar | Registro único en Airtable |
|---|---|---|
| ![Crear](capturas/03a_crear_cliente.png) | ![Actualizar](capturas/03b_actualizar_cliente.png) | ![Airtable](capturas/03c_airtable_registro.png) |

### ③ Create Draft: guardrail Human-in-the-loop
El nodo **Crear borrador** usa la operación **Create Draft** (nunca *Send*). La respuesta redactada por la IA queda en *Borradores* de la casilla del negocio, y una persona la revisa y la envía.

El agente tiene prohibido inventar precios, stock, plazos o envíos. Donde falta un dato, deja un **marcador** como `[PRECIO 100 g]` o `[CONFIRMAR ENVÍO A PARANÁ]`, para que la fundadora lo complete antes de enviar.

![Borrador en Gmail](capturas/04_borrador_gmail.png)

### ④ Set de limpieza: evita el Error 400 (payload mal formado)
- **Limpiar payload** (Set, sin *Include Other Input Fields*): del mail crudo (headers, HTML, imágenes en base64) deja solo **8 campos**: `email`, `nombre`, `asunto`, `cuerpo`, `thread_id`, `categoria`, `resumen` y `borrador`. El email se normaliza (minúsculas, sin espacios) y el cuerpo se recorta a 1500 caracteres.
- **Email válido?**: valida el email con una regex antes de tocar el CRM. Si no hay email válido, el flujo no llega a Airtable y se evita el 400.
- **Preparar aviso** (Set): antes de Slack arma un mensaje corto con nombre, email, categoría, resumen (máx. 300 caracteres) y estado del CRM. **Nunca** manda el cuerpo del mail ni adjuntos al canal.

| Salida de *Limpiar payload* | Aviso en Slack |
|---|---|
| ![Set limpieza](capturas/05_set_limpieza.png) | ![Slack](capturas/06_aviso_slack.png) |

---

## 4. Test de regresión
Se ejecutó cada nodo de la rama con **Execute step**, desde *Mail entrante* hasta *Avisar en Slack*, primero con un mail de prueba ficticio y después con un mail real. Todos los nodos quedaron en verde (ver captura del lienzo completo).

## 5. Cómo importarlo
1. En n8n: **Workflows → Import from file** → `checkpoint4_matias_medrano.json`.
2. Asignar credenciales propias de **Gmail OAuth2**, **Airtable OAuth2**, **Slack OAuth2** y **Anthropic**.
3. Elegir el canal de Slack en *Avisar en Slack* y, en *Settings → Error workflow*, el workflow de alertas propio.

El workflow de correo es autónomo: no depende de `hb_manager_modulo3.json`. Ese segundo archivo llama a sub-workflows del Módulo 2 (Consultor, Editor, Comprobantes) que no forman parte de este checkpoint.

## 6. Configuración para producción
- **Trigger:** revisa la casilla cada 5 minutos y procesa solo mails no leídos y no enviados por la propia casilla.
- **Reintentos:** los nodos que llaman a servicios externos (IA, Airtable, Gmail, Slack) reintentan hasta 3 veces antes de fallar. Si fallan, el *Error workflow* avisa por Telegram.
- **Hilo de Gmail:** el borrador se crea dentro de la conversación original (*Thread ID*), así la fundadora responde en el mismo hilo.

## 7. Notas
- Los workflows se entregan **desactivados** y sin datos pineados. Los datos de prueba se borraron de Airtable y Gmail.
- El chat del Módulo 3 no se modificó, salvo la migración de sus credenciales de Airtable a OAuth2.
- **Próxima mejora:** darle al Agente de correo una herramienta de solo lectura sobre la tabla *Productos* para que complete los precios vigentes en el borrador.
