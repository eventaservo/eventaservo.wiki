# API

> **Note:** The legacy API v1 is still available at `/api/v1/` but is considered deprecated. New integrations should use API v2.

---

## Interactive Documentation

Full interactive docs (Redocly) are available at:

👉 **[https://eventaservo.org/docs/api/v2/](https://eventaservo.org/docs/api/v2/)**

---

## Overview

| | |
|---|---|
| **Base URL** | `https://eventaservo.org/api/v2` |
| **Format** | JSON |
| **Auth** | JWT Bearer token (`Authorization: Bearer <token>`) |
| **Spec** | `openapi/v2.yaml` in the [repository](https://github.com/eventaservo/eventaservo) |

### Authentication

You need a JWT token to use the API. Generate or regenerate it in your [account settings](https://eventaservo.org/uzanto/redaktu). Send it as an HTTP header:

```
Authorization: Bearer <your_token>
```

Alternatively, use the `user_token` query parameter.

Missing, invalid, or expired tokens return `401 Unauthorized`.

---

## Endpoints

### List Events

```
GET /eventoj
```

List events by date range, country, or organization. You can also fetch a single event by UUID.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `komenca_dato` | `string` (YYYY-MM-DD) | Yes¹ | Start date |
| `fina_dato` | `string` (YYYY-MM-DD) | Yes¹ | End date |
| `uuid` | `string` (UUID) | Yes¹ | Specific event UUID |
| `landa_kodo` | `string` (2 chars) | No | Country code filter (e.g. `BR`, `FR`) |
| `o` | `string` | No | Organization short name (e.g. `UEA`) |
| `speco` | `string` | No | Event type (`kurso`, `Kunveno/Evento`, `Alia`, `Anonco`, `Konkurso`) |

¹ Either `komenca_dato` + `fina_dato` **or** `uuid` is required.

#### Response 200 OK

```json
[
  {
    "uuid": "206da237-65ee-4b86-96f6-5bd4cc3bd210",
    "kodo": "ab6712d",
    "titolo": "1-a Universala Kongreso",
    "priskribo": "La unua Universala Kongreso de Esperanto!",
    "enhavo": "Detalaj informoj pri la evento",
    "komenca_dato": "1905-08-05",
    "fina_dato": "1905-08-12",
    "retpagho": "https://uea.org",
    "retposhtadreso": "kontakto@uea.org",
    "organizoj": ["UEA"],
    "specoj": ["Kongreso"],
    "nuligita": true,
    "nuligkialo": null,
    "reta": true,
    "loko": {
      "adreso": "Stratnomo",
      "urbo": "Bulonjo ĉe maro",
      "lando": "Francio",
      "landokodo": "FR",
      "kontinento": "Eŭropo",
      "latitudo": 50.725231,
      "longitudo": 1.613334
    },
    "administranto": "Universala Esperanto-Asocio"
  }
]
```

#### Response 400 (missing parameters)

```json
{
  "eraro": "Mankas komenca_dato kaj fina_dato aŭ eventa UUID"
}
```

---

### List Organizations

```
GET /organizations
```

List organizations and their details.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `country_code` | `string` (2 chars) | No | Country code filter (e.g. `BR`, `NL`) |

#### Response 200 OK

```json
[
  {
    "name": "Universala Esperanto Asocio",
    "short_name": "UEA",
    "address": "Nieuwe Binnenweg 176, 3015 BJ Rotterdam",
    "city": "Rotterdam",
    "country": "Nederlando",
    "country_code": "NL",
    "contact": {
      "email": "uea@uea.org",
      "phone": "+31 10 436 1044",
      "url": "https://uea.org",
      "youtube": "https://www.youtube.com/user/UEAviva"
    },
    "updated_at": "2024-08-31T16:54:32.114Z"
  }
]
```

---

## Environments

| Environment | URL |
|-------------|-----|
| Production | `https://eventaservo.org/api/v2` |
| Staging | `https://testservilo.eventaservo.org/api/v2` |

---

## Contact

Questions, requests, or doubts? Get in touch.

- **Email:** [fernando@eventaservo.org](mailto:fernando@eventaservo.org)
- **Repository:** [github.com/eventaservo/eventaservo](https://github.com/eventaservo/eventaservo)
