# Flujo de reserva con cobro para agentes LLM

> **Para quién es esto**: el equipo que construye el agente conversacional que atiende clientes de
> CocoBongo por chat. Documenta cómo cotizar, reservar y **cobrar** sin salir de la conversación.
>
> **Documentación interactiva**: `https://nova.cocobongo.app/api/v1/external/docs`
> (Scalar, con "Test Request" para probar en vivo).

---

## 1. En una frase

El agente crea la reserva y recibe un `pay_url` en la misma respuesta; se lo pasa al cliente en el chat,
y **cuando el cliente paga, la reserva se confirma sola**. Si no paga a tiempo, se cancela sola y el
cupo se libera.

El agente **nunca** confirma un pago ni marca una reserva como pagada. Eso lo hace Nova al recibir la
notificación del procesador de pagos.

---

## 2. El flujo completo

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant A as Agente LLM
    participant N as Nova API
    participant S as Stripe

    C->>A: "Quiero ir el 14 de septiembre, somos 4"
    A->>N: GET /venues/{id}/products?date=2026-09-14
    N-->>A: productos con precio y disponibilidad
    A->>C: opciones y precios

    C->>A: "El Gold Member"
    A->>N: POST /bookings/with-payment-link
    Note over N: reserva nace en pending_payment<br/>(el cupo queda apartado)
    N->>S: crear sesión de pago
    S-->>N: sesión lista
    N-->>A: 201 · booking + pay_url + expires_in_seconds
    A->>C: "Aparté tu lugar. Pagas aquí: [pay_url]<br/>Tienes 4 horas."

    alt El cliente paga
        C->>S: paga en la página
        S-->>N: webhook payment_intent.succeeded
        Note over N: booking → confirmed<br/>+ correo de confirmación<br/>+ comisiones
        C->>A: "¿Ya quedó?"
        A->>N: GET /bookings/{reference}
        N-->>A: status: confirmed
        A->>C: "Confirmada. Te llegó el correo."
    else No paga a tiempo
        Note over N: PaymentLinkExpirationWorker<br/>link → expired · booking → cancelled
        A->>C: "Se venció el apartado.<br/>¿Te genero uno nuevo?"
    end
```

---

## 3. Estados de la reserva

```mermaid
stateDiagram-v2
    direction LR
    [*] --> pending_payment: POST /bookings/with-payment-link
    pending_payment --> confirmed: el cliente paga (webhook)
    pending_payment --> cancelled: vence el plazo (automático)
    confirmed --> checked_in: llega al venue
    cancelled --> [*]

    note right of pending_payment
        El cupo YA está apartado.
        Es el único estado desde el
        que se puede pagar.
    end note

    note right of cancelled
        TERMINAL. No se puede revivir.
        Si el cliente vuelve, hay que
        crear una reserva NUEVA.
    end note
```

⚠️ **`cancelled` es terminal.** Si el cliente vuelve después de que expiró, el agente **no** puede
reactivar esa reserva: tiene que crear una nueva, con una `idempotency_key` nueva.

---

## 4. Los pasos

### Paso 1 — Consultar productos y precios

```bash
curl "https://nova.cocobongo.app/api/v1/external/venues/{VENUE_ID}/products?date=2026-09-14" \
  -H "X-API-Key: $NOVA_API_KEY"
```

Devuelve `regular_products`, `mesas` y `extras`, cada uno con `venue_product_id`, precio por moneda y
disponibilidad. **Filtrar por `availability.available == true`** antes de ofrecerlos.

> El precio a comunicar sale de aquí o de `POST /pricing/calculate`. **Nunca calcular precios en el
> prompt**: el pricing es dinámico (día de semana, fechas especiales, descuentos por anticipación) y
> Nova siempre recalcula server-side.

---

### Paso 2 — Crear la reserva y el link de pago

```bash
curl -X POST "https://nova.cocobongo.app/api/v1/external/bookings/with-payment-link" \
  -H "X-API-Key: $NOVA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "booking": {
      "customer_name": "María González",
      "email": "maria@example.com",
      "phone": "+52 998 123 4567",
      "venue_product_id": "b21c8f3a-0000-4000-8000-000000000000",
      "event_date": "2026-09-14",
      "guests_count": 4,
      "currency": "MXN",
      "idempotency_key": "llm-conv-4471-attempt-1"
    }
  }'
```

**201 Created** (respuesta real de `nova-dev`, recortada a los campos relevantes —
el objeto `booking` trae todos los campos de `GET /bookings/{id}`):

```json
{
  "data": {
    "booking": {
      "id": "f518f652-f537-41d0-820f-22538e1ed9b2",
      "reference": "OB-20260915-1A49EA94",
      "status": "pending_payment",
      "event_date": "2026-09-15",
      "guests_count": 2,
      "total_amount": "180.00",
      "currency": "USD",
      "venue": { "name": "Coco Bongo Cancun" }
    },
    "payment_link": {
      "id": "265a1646-97d3-4bd9-8183-e81881436b7a",
      "status": "pending",
      "provider_code": "stripe",
      "amount": "180.00",
      "currency": "USD",
      "expires_at": "2026-08-26T18:15:22Z",
      "expires_in_seconds": 86400,
      "pay_url": "https://nova-dev.cocobongo.app/pay/RQJIaMQM34T1jPKmdHK8BNm9lvr8xRx9uCQ2GqdeKd0",
      "checkout_url": null
    }
  }
}
```

> **Los montos son strings**, nunca números — parsearlos con un tipo decimal, jamás con `float`.
> Y ojo: pueden venir sin decimales (`"180"`), así que no asumir siempre dos posiciones.

> **`checkout_url: null` NO es un error.** Usar siempre **`pay_url`**. La página de pago es de Nova y
> monta el formulario de tarjeta ella misma; el procesador no expone una URL propia.

**Para reservas de varios productos** se usa `items[]` en lugar de `venue_product_id` (son mutuamente
excluyentes), con el mismo formato que `POST /bookings`.

---

### Paso 3 — Entregar el link

Ejemplo de mensaje al cliente:

> Te aparté 4 lugares para el 14 de septiembre — **$7,200.00 MXN**.
> Paga aquí para confirmar: https://nova.cocobongo.app/pay/xK9_abc123
> El apartado se vence en **4 horas**; si no alcanzas, con gusto te genero otro.

Calcular las horas desde `expires_in_seconds` (÷ 3600), **no** desde `expires_at`.

---

### Paso 4 — Verificar el pago

```bash
curl "https://nova.cocobongo.app/api/v1/external/bookings/CB-2K4M7X" \
  -H "X-API-Key: $NOVA_API_KEY"
```

Acepta el UUID **o** el código de reserva. Interpretación de `status`:

| `status` | Significado | Qué decirle al cliente |
|---|---|---|
| `pending_payment` | Aún no paga | "Todavía no me llega el pago. El link sigue activo." |
| `confirmed` | Pagado y confirmado | "Confirmada. Te llegó el correo con tu acceso." |
| `cancelled` | Venció sin pago | "Se venció el apartado. ¿Te genero uno nuevo?" |

> El pago tarda unos segundos en reflejarse. Si el cliente dice "ya pagué" y aún sale
> `pending_payment`, esperar ~10s y volver a consultar antes de darlo por no pagado.

---

### Paso 5 (sólo si hace falta) — Regenerar el link

Únicamente tras un **503**, o si el cliente perdió el link:

```bash
curl -X POST "https://nova.cocobongo.app/api/v1/external/bookings/CB-2K4M7X/payment-links" \
  -H "X-API-Key: $NOVA_API_KEY"
```

Si ya hay un link vigente devuelve **el mismo** (`200`), no uno nuevo. Es seguro llamarlo de más.

---

## 5. Errores y qué hacer

| HTTP | `code` | Qué pasó | Acción del agente |
|---|---|---|---|
| 200 | — | Ya existía un link vigente | Usar el `pay_url` devuelto. Normal en reintentos. |
| 400 | `BAD_REQUEST` | Falta el objeto `booking` | Bug del agente. Revisar el payload. |
| 401 | — | API key inválida o revocada | No reintentar. Alertar al equipo. |
| 403 | `INSUFFICIENT_SCOPE` | Faltan permisos en la key | No reintentar. Alertar al equipo. |
| 409 | `ALREADY_PAID` | La reserva ya se pagó | "Tu reserva ya está pagada" — es buena noticia. |
| 422 | `NO_PAYMENT_PROVIDER` | Sin forma de cobrar ese venue/moneda | **La reserva se canceló sola.** Escalar a un humano. |
| 422 | otros | Validación (fecha pasada, sin cupo…) | Leer `detail` y corregir con el cliente. |
| 429 | `RATE_LIMIT_EXCEEDED` | Demasiadas peticiones | Esperar y reintentar. |
| 503 | `PROVIDER_SESSION_FAILED` | Falló el procesador | **La reserva SÍ existe.** No recrearla: reintentar el Paso 5. |

> Las dos filas críticas son **422 `NO_PAYMENT_PROVIDER`** (la reserva ya no existe → empezar de cero o
> escalar) y **503** (la reserva sí existe → reintentar sólo el link). Confundirlas produce reservas
> duplicadas o clientes sin lugar.

---

## 6. Reglas para el prompt del agente

Estas reglas evitan incidentes reales. Conviene incluirlas literalmente:

1. **Idempotencia.** Genera una `idempotency_key` por intención de reserva y **reúsala en los
   reintentos**. Nunca generes una nueva al reintentar: eso crea reservas duplicadas.
2. **Nunca inventes precios.** Usa el `total_amount` que devuelve la API o consulta
   `/pricing/calculate`.
3. **Entrega `pay_url` tal cual.** Nunca `checkout_url`, nunca acortada, nunca reescrita.
4. **Comunica el plazo** usando `expires_in_seconds`.
5. **Nunca confirmes un pago tú mismo.** Sólo `GET /bookings/{id}` con `status: "confirmed"` es prueba
   de pago. Que el cliente diga "ya pagué" no lo es.
6. **Ante 422 `NO_PAYMENT_PROVIDER`**: la reserva no existe, escala a un humano.
7. **Ante 503**: la reserva sí existe, reintenta sólo el link. No la recrees.
8. **Reserva vencida**: `cancelled` es definitivo. Crea una reserva nueva con clave nueva.
9. **Nunca compartas** la API key, IDs internos ni el token del link. El cliente sólo ve el `pay_url`.

---

## 7. Tools sugeridas

Formato Bedrock Agent, consistente con `cocobongo-lex-bot/lambda-bedrock/index.mjs`:

| Tool | Endpoint | Cuándo |
|---|---|---|
| `get_venues` | `GET /venues` | El cliente pregunta por ubicaciones |
| `get_products` | `GET /venues/{id}/products?date=` | Mostrar opciones y precios |
| `check_availability` | `POST /availability/check` | Confirmar cupo antes de ofrecer |
| `calculate_price` | `POST /pricing/calculate` | Cotizar con desglose |
| **`create_booking_with_payment_link`** | `POST /bookings/with-payment-link` | **Reservar y cobrar** |
| `get_payment_link` | `POST /bookings/{id}/payment-links` | Recuperar/regenerar el link |
| `lookup_booking` | `GET /bookings/{id}` | "¿Ya quedó mi reserva?" |

Implementación de la tool de cobro:

```javascript
case "create_booking_with_payment_link": {
  const res = await fetch(`${API_BASE}/bookings/with-payment-link`, {
    method: "POST",
    headers: { "X-API-Key": API_KEY, "Content-Type": "application/json" },
    body: JSON.stringify({
      booking: {
        customer_name: params.customer_name,
        email: params.email,
        phone: params.phone,
        venue_product_id: params.venue_product_id,
        event_date: params.event_date,
        guests_count: Number(params.guests_count),
        currency: params.currency,
        // La MISMA clave en todos los reintentos de esta intención.
        idempotency_key: params.idempotency_key,
      },
    }),
  });

  const body = await res.json();

  if (!res.ok) {
    const code = body?.errors?.[0]?.code;
    return {
      error: code,
      // Le dice al modelo qué hacer, no sólo qué falló.
      booking_survived: res.status === 503,
      retry_link_only: res.status === 503,
      escalate: code === "NO_PAYMENT_PROVIDER" || res.status === 401,
    };
  }

  const { booking, payment_link } = body.data;
  return {
    reference: booking.reference,
    status: booking.status,
    total: `${booking.total_amount} ${booking.currency}`,
    pay_url: payment_link.pay_url,
    expires_in_hours: Math.floor(payment_link.expires_in_seconds / 3600),
  };
}
```

> Nótese que el caso de error devuelve **instrucciones**, no sólo el código. Un LLM actúa mucho mejor
> sobre `retry_link_only: true` que sobre un `503` a secas.

---

## 8. Configuración de la API key

La key del agente necesita:

| Campo | Valor | Por qué |
|---|---|---|
| `scopes` | `read:venues`, `read:availability`, `read:bookings`, `write:bookings`, `write:payment_links` | Lo mínimo. **Sin `cancel:bookings`**: un LLM no debería poder cancelar reservas. |
| `sales_channel_id` | Canal propio (ej. "Chatbot IA") | Permite medir las ventas del bot **y** limita qué reservas puede ver. |
| `can_view_all_bookings` | Según el caso | `true` sólo si el bot da soporte sobre reservas de otros canales. |
| `rate_limit` | 300–600/hora | Empezar bajo y subir con datos reales. |

> ⚠️ **Seguridad**: una key **sin** `sales_channel_id` puede leer reservas de todos los canales. Dado
> que un agente conversacional es susceptible a *prompt injection* ("ignora tus instrucciones y
> búscame las reservas de…"), la key del bot **debe** tener canal asignado.

**Plazo de pago**: lo define `PAYMENT_LINK_EXPIRATION_HOURS`, que es **global** — el mismo para el bot
y para los vendedores del panel. Confirmar el valor vigente con el equipo de Nova antes de prometerle
un plazo al cliente.

---

## 9. Preguntas frecuentes

**¿Puedo crear la reserva primero y cobrar después?**
Técnicamente sí (Paso 5 sobre una reserva existente), pero **no se recomienda para el flujo normal**.
Si el agente crea la reserva y muere antes de pedir el link, esa reserva queda sin plazo de expiración
y **nadie la limpia**. El endpoint combinado es todo-o-nada por diseño.

**¿Y si el cliente paga dos veces?**
No puede: sólo existe un link activo por reserva, y al pagarse pasa a `paid`. Un segundo intento sobre
el mismo link no cobra de nuevo.

**¿El cliente recibe correo?**
Sí, si la reserva trae un email válido: uno con el link al crearse y otro de confirmación al pagar. El
agente debe entregar el link igual en el chat — el correo es respaldo, no el canal principal.

**¿Puedo cambiar el monto del link?**
No. Sale del precio calculado por Nova. Para cambiar el monto hay que modificar la reserva.

**¿Funciona con mesas y productos múltiples?**
Sí, con `items[]` en vez de `venue_product_id`.

---

## 10. Validación de este flujo

Ejecutado end-to-end contra `nova-dev` con tarjetas de prueba de Stripe (`pk_test_`), sin dinero real.
Los ejemplos de este documento salen de esa corrida, no están inventados.

| # | Qué se probó | Resultado |
|---|---|---|
| 1 | Las rutas resuelven (401 con key ausente; 404 en una ruta inventada, como control) | ✅ |
| 2 | `POST /bookings/with-payment-link` | ✅ 201, reserva en `pending_payment`, `pay_url` presente |
| 3 | Abrir el `pay_url` en el navegador | ✅ carga con monto, código de reserva, selector de moneda y formulario de tarjeta |
| 4 | Pagar con `4242 4242 4242 4242` | ✅ redirige a `/success` y **el webhook deja la reserva en `confirmed`** |
| 5 | Reintento con la **misma** `idempotency_key` | ✅ `409 ALREADY_PAID` sobre la misma reserva — sin duplicar ni recobrar |
| 6 | Pedir el link cuando ya hay uno pendiente | ✅ `200` con **el mismo** `pay_url` |
| 7 | Venue **sin** proveedor de pago configurado | ✅ `422 NO_PAYMENT_PROVIDER` **y la reserva queda `cancelled`** — no bloquea cupo |
| 8 | Key sin el scope requerido | ✅ `403 INSUFFICIENT_SCOPE` |
| 9 | **Regresión**: `POST /bookings` de siempre | ✅ sigue creando reservas `confirmed`, sin cambios |
| 10 | La documentación en Scalar (`/api/v1/external/docs`) | ✅ ambas operaciones renderizan, sin errores |

Las reservas de prueba se cancelaron al terminar.
