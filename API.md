# API

La nuna versio de la API estas **v2**. Tiu ĉi dokumento priskribas la haveblajn rimedojn.

> **Noto:** La malnova API v1 estas ankoraŭ havebla ĉe `/api/v1/`, sed estas konsiderata heredaĵo. Novaj integraĵoj uzu API v2.

---

## Interaga Dokumentaro

Plena interaga dokumentaro (Redocly) haveblas ĉe:

👉 **[https://eventaservo.org/docs/api/v2/](https://eventaservo.org/docs/api/v2/)**

Tiu paĝo estas aŭtomate generita el la OpenAPI-specifo kaj permesas testi la finpunktojn rekte.

---

## Bazaj Informoj

- **Baz-URL:** `https://eventaservo.org/api/v2`
- **Formato:** JSON (ĉiam)
- **Aŭtentigo:** JWT-portilo (`Authorization: Bearer <token>`)
- **Malferma Specifo:** `openapi/v2.yaml` en la [kodo-deponejo](https://github.com/eventaservo/eventaservo)

### Aŭtentigo

Por uzi la API-on vi bezonas **JWT-ĵetonon**. Vi povas akiri aŭ regeneri vian ĵetonon en via [uzanta agordo](https://eventaservo.org/uzanto/redaktu).

La ĵetono devas esti sendita kiel HTTP-kaplino:

```
Authorization: Bearer <via_ĵetono>
```

Alternative, vi povas sendi ĝin kiel parametro `user_token`.

Se la ĵetono mankas, estas malvalida aŭ eksvalidiĝis, la API respondas kun `401 Unauthorized`.

---

## Finpunktoj

### Listigi Eventojn

```
GET /eventoj
```

Listigas eventojn laŭ dato-periodo, lando aŭ organizo. Vi povas ankaŭ preni unuopan eventon per UUID.

**Parametroj (query):**

| Parametro | Tipo | Deviga | Priskribo |
|-----------|------|--------|-----------|
| `komenca_dato` | `string` (YYYY-MM-DD) | Jes¹ | Komenca dato de la filtra periodo |
| `fina_dato` | `string` (YYYY-MM-DD) | Jes¹ | Fina dato de la filtra periodo |
| `uuid` | `string` (UUID) | Jes¹ | UUID de specifa evento |
| `landa_kodo` | `string` (2 literoj) | Ne | Filtrilo per lando (ekz. `BR`, `FR`) |
| `o` | `string` | Ne | Filtrilo per organiza mallonga nomo (ekz. `UEA`) |
| `speco` | `string` | Ne | Eventa speco (`kurso`, `Kunveno/Evento`, `Alia`, `Anonco`, `Konkurso`) |

¹ **Necesas** `komenca_dato` + `fina_dato` **aŭ** `uuid`.

**Respondo 200 OK:**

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

**Respondo 400 (mankas parametroj):**

```json
{
  "eraro": "Mankas komenca_dato kaj fina_dato aŭ eventa UUID"
}
```

---

### Listigi Organizojn

```
GET /organizations
```

Listigas organizojn kaj iliajn detalojn.

**Parametroj (query):**

| Parametro | Tipo | Deviga | Priskribo |
|-----------|------|--------|-----------|
| `country_code` | `string` (2 literoj) | Ne | Filtrilo per landa kodo (ekz. `BR`, `NL`) |

**Respondo 200 OK:**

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

## Medioj

| Medio | URL |
|-------|-----|
| Produktado | `https://eventaservo.org/api/v2` |
| Testado | `https://testservilo.eventaservo.org/api/v2` |

---

## Kontakto

Se vi havas demandojn, petojn aŭ dubojn, kontaktu nin:

- **Retpoŝto:** [fernando@eventaservo.org](mailto:fernando@eventaservo.org)
- **Deponejo:** [github.com/eventaservo/eventaservo](https://github.com/eventaservo/eventaservo)
