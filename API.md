# Kiel uzi la API?

La ĉefa dokumentato de API estas disponebla ĉe https://api.eventaservo.org

Por uzi la API, oni bezonas kodon. Ĝi estas disponebla en via [persona paĝo](https://eventaservo.org/users/edit) de Eventa Servo. Aliĝu al Eventa Servo por krei API kodon.

## Listigi eventojn per API

Sendu _GET Request_ al ĉi tiu specifa adreso kun la necesaj informoj:

`https://eventaservo.org/api/v1/events.json?user_email=VIA_RETPOŜTADRESO&user_token=VIA_API_KODO&komenca_dato=DATO&fina_dato=DATO`

La komenca kaj fina datoj devas esti laŭ tiu formato: 
`JJJJ-MM-TT`

**Ekzemplo:**
Listigi ĉiuj eventoj inter la 1-a kaj la 31-a de januaro 2019.

`https://eventaservo.org/api/v1/events.json?user_email=VIA_RETPOŜTADRESO&user_token=VIA_API_KODO&komenca_dato=2019-01-01&fina_dato=2019-01-31`

### Filtri laŭ landoj

Oni povas elekti la landojn kiu volas listigi la eventoj. Simple aldonu la parametron:

`landa_kodo=fr`

La landkoda listo troviĝas en https://eo.wikipedia.org/wiki/ISO_3166-1.

### Filtri laŭ organizo

Aldonu la parametron `o=MALLONGA_ORGANIZA_NOMO` por listigi nur la eventojn de tiu organizo.

Ekzemplo: `o=UEA`

(La mallonga organiza nomo estas la nomo kiu apertas post `/o/` en la retadreso de organizo. Ekzemplo: `https://eventaservo.org/o/UEA`)

Oni povas filtri laŭ pluraj organizoj. Ekzemplo: `o=UEA,Tejo`

## UUID

Ĉiuj eventoj havas unikan UUID kodon. Oni povas elŝulti specifan eventon laŭ ĝia UUID kodo.

**Ekzemplo:**

`https://eventaservo.org/api/v1/events.json?user_email=VIA_RETPOŜTADRESO&user_token=VIA_API_KODO&uuid=aaf22941-0ed3-4197-99ce-708844adfee4`

Kiam oni uzas UUID kodon, ne devas aldoni aliajn parametrojn, kiel _komenca_dato_, _fina_dato_ aŭ _landa_kodo_.