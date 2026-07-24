# API

> **Note / Noto:** The legacy API v1 is still available at `/api/v1/` but is considered deprecated. New integrations should use API v2. / La malnova API v1 estas ankoraŭ havebla ĉe `/api/v1/`, sed estas konsiderata heredaĵo. Novaj integraĵoj uzu API v2.

---

## Interactive Documentation / Interaga Dokumentaro

Full interactive docs (Redocly) are available at:
Plena interaga dokumentaro (Redocly) haveblas ĉe:

👉 **[https://eventaservo.org/docs/api/v2/](https://eventaservo.org/docs/api/v2/)**

---

## Overview / Superrigardo

| | |
|---|---|
| **Base URL / Baz-URL** | `https://eventaservo.org/api/v2` |
| **Format / Formato** | JSON |
| **Auth / Aŭtentigo** | JWT Bearer token (`Authorization: Bearer <token>`) |
| **Spec / Specifo** | `openapi/v2.yaml` in the [repository](https://github.com/eventaservo/eventaservo) / en la [deponejo](https://github.com/eventaservo/eventaservo) |

### Authentication / Aŭtentigo

**EN:** You need a JWT token to use the API. Generate or regenerate it in your [account settings](https://eventaservo.org/uzanto/redaktu). Send it as an HTTP header:

```
Authorization: Bearer <your_token>
```

Alternatively, use the `user_token` query parameter.

**EO:** Por uzi la API-on vi bezonas JWT-ĵetonon. Vi povas akiri aŭ regeneri vian ĵetonon en via [uzanta agordo](https://eventaservo.org/uzanto/redaktu). Sendu ĝin kiel HTTP-kaplino:

```
Authorization: Bearer <via_ĵetono>
```

Alternative, uzu la parametron `user_token`.

Missing, invalid, or expired tokens return `401 Unauthorized`. /
Se la ĵetono mankas, estas malvalida aŭ eksvalidiĝis, la API respondas kun `401 Unauthorized`.

---

## Endpoints / Finpunktoj

### List Events / Listigi Eventojn

```
GET /eventoj
```

**EN:** List events by date range, country, or organization. You can also fetch a single event by UUID.

**EO:** Listigas eventojn laŭ dato-periodo, lando aŭ organizo. Vi povas ankaŭ preni unuopan eventon per UUID.

#### Parameters / Parametroj

| Parameter / Parametro | Type / Tipo | Required / Deviga | Description / Priskribo |
|----------------------|-------------|-------------------|-------------------------|
| `komenca_dato` | `string` (YYYY-MM-DD) | Yes¹ / Jes¹ | Start date / Komenca dato |
| `fina_dato` | `string` (YYYY-MM-DD) | Yes¹ / Jes¹ | End date / Fina dato |
| `uuid` | `string` (UUID) | Yes¹ / Jes¹ | Specific event UUID |
| `landa_kodo` | `string` (2 chars) | No / Ne | Country code filter (e.g. `BR`, `FR`) |
| `o` | `string` | No / Ne | Organization short name (e.g. `UEA`) |
| `speco` | `string` | No / Ne | Event type (`kurso`, `Kunveno/Evento`, `Alia`, `Anonco`, `Konkurso`) |

¹ **EN:** Either `komenca_dato` + `fina_dato` **or** `uuid` is required. / **EO:** Necesas `komenca_dato` + `fina_dato` **aŭ** `uuid`.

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

#### Response 400 (missing parameters / mankas parametroj)

```json
{
  "eraro": "Mankas komenca_dato kaj fina_dato aŭ eventa UUID"
}
```

---

### List Organizations / Listigi Organizojn

```
GET /organizations
```

**EN:** List organizations and their details. **EO:** Listigas organizojn kaj iliajn detalojn.

#### Parameters / Parametroj

| Parameter / Parametro | Type / Tipo | Required / Deviga | Description / Priskribo |
|----------------------|-------------|-------------------|-------------------------|
| `country_code` | `string` (2 chars) | No / Ne | Country code filter (e.g. `BR`, `NL`) |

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

## Environments / Medioj

| Environment / Medio | URL |
|--------------------|-----|
| Production / Produktado | `https://eventaservo.org/api/v2` |
| Staging / Testado | `https://testservilo.eventaservo.org/api/v2` |

---

## Contact / Kontakto

**EN:** Questions, requests, or doubts? Get in touch. **EO:** Demandoj, petoj aŭ duboj? Kontaktu nin.

- **Email / Retpoŝto:** [fernando@eventaservo.org](mailto:fernando@eventaservo.org)
- **Repository / Deponejo:** [github.com/eventaservo/eventaservo](https://github.com/eventaservo/eventaservo)
