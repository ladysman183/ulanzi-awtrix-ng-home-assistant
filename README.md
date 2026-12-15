# Ulanzi TC001 + AWTRIX NG + Home Assistant

### 15 pacchetti pronti per trasformare l'orologio a pixel in un cruscotto della casa

<p align="center"><img src="orologio_smart.gif" width="600" alt="Orologio smart Ulanzi con Home Assistant"></p>

Iscritti YouTube, TikTok e Telegram con la festa arcobaleno, fotovoltaico, batteria, rete, euro risparmiati, meteo, spazzatura di domani, posta arrivata, lavatrice finita, robot, garage, piscina… tutto sul **Ulanzi TC001** con firmware **AWTRIX NG**, comandato da **Home Assistant** via MQTT.

Gratis, per la community di Home Assistant. 🇮🇹

> Le immagini sono anteprime indicative: sull'orologio il carattere è quello di AWTRIX NG.

---

## Indice

1. [Cosa c'è dentro](#cosa-cè-dentro)
2. [Cosa serve](#cosa-serve)
3. [Installazione passo passo](#installazione-passo-passo)
4. [Quando compare ogni schermata](#quando-compare-ogni-schermata)
5. [Problemi frequenti](#problemi-frequenti)
6. [Come funziona (per curiosi)](#come-funziona-per-curiosi)

---

## Cosa c'è dentro

| File | Cosa fa | Tipo |
|---|---|---|
| `youtube_ulanzi.yaml` | Iscritti YouTube + festa arcobaleno quando salgono | app + notifica |
| `youtube_extra_ulanzi.yaml` | Visualizzazioni totali (2.28M) + "nuovo video online" | app + notifica |
| `tiktok_ulanzi.yaml` | Follower TikTok + festa arcobaleno | app + notifica |
| `telegram_ulanzi.yaml` | Iscritti di un canale Telegram + festa | app + notifica |
| `energia_ulanzi.yaml` | Produzione solare, batteria, rete, batteria piena, salto di carica | 3 app + 2 notifiche |
| `grafico_fv_ulanzi.yaml` | Grafico a barre della produzione solare delle ultime ore | app |
| `risparmio_ulanzi.yaml` | Euro risparmiati oggi col sole + riepilogo alle 21:00 | app + notifica |
| `meteo_ulanzi.yaml` | Temperatura esterna con icona del cielo | app |
| `spazzatura_ulanzi.yaml` | Cosa va fuori domani, cassonetto colorato + promemoria | app + notifica |
| `posta_ulanzi.yaml` | Posta arrivata nella cassetta (sensore di movimento) | notifica + app |
| `elettrodomestici_ulanzi.yaml` | Lavatrice/asciugatrice/lavastoviglie finita + chi consuma adesso | notifica + app |
| `robot_ulanzi.yaml` | Robot: pulizia finita / robot bloccato | notifiche |
| `presenza_ulanzi.yaml` | Display acceso solo se c'è qualcuno nella stanza | automazione |
| `garage_ulanzi.yaml` | Movimento in garage di notte | notifica |
| `piscina_ulanzi.yaml` | Onde blu e temperatura quando la pompa è accesa | app |

**App** = resta nella rotazione dell'orologio. **Notifica** = compare sopra tutto, lampeggia e poi sparisce.

Ogni file è **indipendente**: metti solo quelli che ti servono.

---

## Cosa serve

- **Ulanzi TC001** (o altro orologio compatibile) con firmware **[AWTRIX NG](https://blueforcer.github.io/awtrix-ng/)**.
- **Home Assistant** con l'integrazione **MQTT** e un broker (es. l'add-on **Mosquitto**).
- L'orologio collegato allo stesso broker MQTT: interfaccia web dell'orologio → impostazioni MQTT (indirizzo di Home Assistant, utente e password).
- I **packages** attivi in `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

> ⚠️ Se in `configuration.yaml` c'è già una riga `homeassistant:`, aggiungi solo la riga `packages:` sotto quella. Non scrivere `homeassistant:` due volte.

> ⚠️ Questi file sono per **AWTRIX NG**, non per AWTRIX 3: i nomi dei comandi sono diversi (`textColor` al posto di `color`, `["pixel", …]` al posto di `{"dp": …}`). AWTRIX NG **rifiuta tutto il messaggio** se trova anche una sola chiave che non conosce.

---

## Installazione passo passo

### 1. Trova il prefisso MQTT del tuo orologio
Apri l'indirizzo dell'orologio nel browser (es. `http://192.168.1.50`) → **System** → MQTT. Il **prefisso** è la parola all'inizio dei topic, per esempio `awtrix_salotto`.

### 2. Crea la cartella `packages`
Con l'add-on **File editor** (o Studio Code Server), crea la cartella `/config/packages` se non c'è già.

### 3. Copia i file che vuoi
Per ogni file: crea un file nuovo in `packages` **con lo stesso nome**, incolla tutto il contenuto e salva.

### 4. Personalizza (in cima a ogni file c'è la lista "COSA CAMBIARE")
- **Il prefisso**: in ogni file sostituisci `awtrix` con il tuo prefisso. Nel File editor usa la lente 🔍 → sostituisci tutto. Attenzione a cambiare solo `awtrix/` nei topic.
- **Le entità**: i nomi tipo `sensor.fv_potenza` o `vacuum.robot` sono esempi. Trova i tuoi in **Strumenti per sviluppatori → Stati** e sostituiscili.
- **YouTube**: serve una chiave API gratuita (vedi sotto).

### 5. Controlla e riavvia
**Strumenti per sviluppatori → YAML → Verifica configurazione**. Se è tutto verde: **Riavvia**.
Il riavvio serve la prima volta: i file creano sensori e aiutanti nuovi. Dopo, per le modifiche alle sole automazioni basta **Ricarica automazioni**.

### 6. Prova subito
**Impostazioni → Automazioni** → apri un'automazione (es. "YouTube → Ulanzi: aggiorna app iscritti") → **⋮ → Esegui azioni**. L'app compare sull'orologio.

---

### Chiave API di YouTube (gratis)

1. Vai su [console.cloud.google.com](https://console.cloud.google.com) e crea un progetto, per esempio "HomeAssistant-YouTube".
2. **API e servizi → Libreria** → cerca **YouTube Data API v3** → **Abilita**.
3. **API e servizi → Credenziali → Crea credenziali → Chiave API**.
4. Per sicurezza modifica la chiave → **Restrizioni API** → solo "YouTube Data API v3".
5. In `secrets.yaml` aggiungi:

```yaml
youtube_canale_url: "https://www.googleapis.com/youtube/v3/channels?part=statistics&forHandle=%40TUOCANALE&key=LA_TUA_CHIAVE"
```

`%40` è la `@` del nome del canale: per `@MarioRossi` scrivi `%40MarioRossi`.

> 🔒 Non pubblicare mai la chiave API o le password: tienile solo in `secrets.yaml`.

---

## Quando compare ogni schermata

| Schermata | Quando compare | Da regolare |
|---|---|---|
| YouTube / TikTok / Telegram | sempre; la festa parte quando il numero sale | ogni quanto controlla (`scan_interval`) |
| Produzione solare | solo quando produce (sopra 10 W) | — |
| Grafico | di giorno; 23 barre, una ogni 15 minuti | — |
| Rete | sempre: rosso compri, verde vendi, grigio quasi zero | `inverti: true` se le frecce sono al contrario |
| Salto batteria | se la carica sale di 15 punti o più in un colpo | `>= 15` |
| Euro risparmiati | dalle 7 alle 22; riepilogo alle 21:00 | tariffa in `input_number.tariffa_energia` |
| Spazzatura | dalle 18:00 alle 9:00; promemoria alle 20:30 | orari e colori nel file |
| Lavatrice finita | prima sopra 100 W, poi sotto 5 W per 3 minuti | `above: 100`, `below: 5`, `for` |
| Chi consuma adesso | l'apparecchio più alto, se sopra 300 W | lista `prese`, `< 300` |
| Posta | quando scatta il sensore; l'app resta 12 ore o finché premi il tasto centrale | `lifetimeMs` |
| Presenza | spegne dopo 10 minuti senza nessuno | `for: "00:10:00"` |
| Garage | dalle 23 alle 6 | `after` / `before` |

---

## Problemi frequenti

**Il numero di YouTube non cambia mai**
YouTube arrotonda gli iscritti pubblici a 3 cifre: 1.033 risulta **1030**. Il contatore sale a scatti di 10 (sopra i 10.000 a scatti di 100). Lo Studio mostra il numero esatto solo a te. Per vedere se il sensore lavora guarda l'attributo `viewCount`: le visualizzazioni cambiano spesso.

**Sull'orologio è rimasto "UNAVAILABLE" o un messaggio vecchio**
Le app sono messaggi *retained*: restano salvati nel broker. Pubblica un payload **vuoto** con `retain: true` sullo stesso topic e l'app sparisce. Da Strumenti per sviluppatori → Azioni:
```yaml
action: mqtt.publish
data:
  topic: awtrix/cmd/apps/pushed/youtube
  payload: ""
  retain: true
```

**L'app non compare e nel log non c'è niente**
Quasi sempre è una chiave che AWTRIX NG non conosce: scarta tutto il messaggio. Fai una prova con un payload minimo, per esempio `{"text":"123","textColor":"#FFFFFF"}`. Se così funziona, il problema è nelle chiavi aggiunte.

**"Error adding entity … platform rest"**
Di solito il sensore è definito due volte (in `configuration.yaml` e in un package), oppure c'è un'entità vecchia con lo stesso nome. Cancella il doppione, e da Impostazioni → Entità elimina quella "non più fornita". Poi riavvia.

**TikTok non funziona più**
Il sensore legge la pagina pubblica "embed" del profilo, perché TikTok non ha un'API semplice per i follower. Se TikTok la cambia, il sensore diventa "non disponibile" e l'orologio resta fermo all'ultimo numero valido. Rifai la prova `curl` scritta in cima al file.

**Vedo un quadratino al posto di ° o €**
Sostituisci `"°"` con `"C"` e `"€"` con `"E"` nel file.

**Un'automazione dall'interfaccia "non si può eliminare"**
Le automazioni dei package si modificano solo nel file `.yaml`. Se ne vedi due con lo stesso nome, quella **senza** la striscia arancione è una copia salvata dall'interfaccia: elimina quella.

---

## Come funziona (per curiosi)

- Le **app** sono pubblicate su `PREFISSO/cmd/apps/pushed/NOME` con `retain: true`, così riappaiono anche dopo un riavvio dell'orologio. Un payload vuoto le cancella.
- Le **notifiche** vanno su `PREFISSO/cmd/notify`, senza retain.
- Le icone **non sono immagini**: sono disegnate pixel per pixel con i comandi `draw` di AWTRIX NG (`pixel`, `line`, `rect`, `rectFill`), quindi non serve caricare icone sull'orologio. I colori si cambiano direttamente nel file.
- Il display si accende e si spegne con `PREFISSO/cmd/display` → `{"power": true/false}`.
- Il tasto centrale dell'orologio arriva su `PREFISSO/state/buttons/select` (`"1"` quando lo premi).

Documentazione ufficiale di AWTRIX NG: <https://blueforcer.github.io/awtrix-ng/>

---

## Autore

Fatto da **Ladysman183**: se ti è utile, passa a trovarmi!

- 🎬 YouTube: [@Ladysman183](https://www.youtube.com/@Ladysman183)
- 🎵 TikTok: [@ladysman183](https://www.tiktok.com/@ladysman183)
- 🌡️ Card temperature di casa: [ha-card-temperature](https://github.com/ladysman183/ha-card-temperature)
- 📬 Card cassetta della posta: [ha-card-posta](https://github.com/ladysman183/ha-card-posta)
- 💻 Altri progetti Home Assistant (card Raccolta Rifiuti, Contatore Acqua Smart…): [github.com/ladysman183](https://github.com/ladysman183)
- ☕ Tutti i link: [linktr.ee/ladysman183](https://linktr.ee/ladysman183)

Se hai migliorato qualcosa, apri una *issue* o una *pull request*. ⭐ Una stella al repository aiuta altri a trovarlo!

---

## English (short)

15 ready-to-use Home Assistant **packages** for the **Ulanzi TC001** running **AWTRIX NG** (not AWTRIX 3). They cover:

- YouTube, TikTok and Telegram counters, with a rainbow celebration when they go up
- solar production, home battery and grid
- money saved today
- weather and tomorrow's waste collection
- mail arrived, washing machine done, robot vacuum, garage motion, pool pump
- display that turns on only when someone is in the room

Setup:

1. Copy the files you want into `/config/packages`.
2. Replace the `awtrix` MQTT prefix with yours.
3. Replace the example entities with your own (each file starts with a "COSA CAMBIARE" / "what to change" list).
4. Check the configuration and restart.

Icons are drawn with AWTRIX NG `draw` commands, so nothing needs to be uploaded to the clock.

## Licenza

MIT: usa, modifica e condividi liberamente, citando l'autore.
