# Favilla — valori per App Store Connect

Non è una pagina del sito: `build.py` pubblica solo `templates/` e `assets/`. Qui c'è tutto ciò che va incollato in App Store Connect per l'invio della 1.1, più cosa fare prima dell'invio e il giorno del lancio. `scripts/check_copy.py` verifica che ogni URL qui sotto abbia una pagina dietro.

## URL

L'inglese è alla radice, le altre lingue in una sottocartella.

| Lingua | Privacy Policy URL | Support URL |
|---|---|---|
| English | https://andrearr18.github.io/Favilla-web/privacy.html | https://andrearr18.github.io/Favilla-web/support.html |
| Italiano | https://andrearr18.github.io/Favilla-web/it/privacy.html | https://andrearr18.github.io/Favilla-web/it/support.html |
| Français | https://andrearr18.github.io/Favilla-web/fr/privacy.html | https://andrearr18.github.io/Favilla-web/fr/support.html |
| Deutsch | https://andrearr18.github.io/Favilla-web/de/privacy.html | https://andrearr18.github.io/Favilla-web/de/support.html |
| Español | https://andrearr18.github.io/Favilla-web/es/privacy.html | https://andrearr18.github.io/Favilla-web/es/support.html |

- **Marketing URL** (facoltativo): https://andrearr18.github.io/Favilla-web/
- **Copyright:** `© 2026 Andrea Rinaldi`
- **Nell'app:** `LegalLinks.privacyPolicy` (repo iOS, `Library/Sources/About/LegalLinks.swift`) punta alla privacy in inglese (la pagina ha il selettore della lingua) e `LegalLinks.contactEmail` è lo stesso indirizzo di `config.json` → `contact_email`: se ne cambi uno, cambia anche l'altro.

## Titolare e stato di "trader" UE

Apple li chiede per lo stato di trader (Digital Services Act) e li mostra nella pagina dell'app. Sul sito compaiono solo il nome del titolare e l'email.

**Questo repo è pubblico:** indirizzo e telefono si scrivono solo in App Store Connect, mai in questo file né in `config.json`.

- Titolare: Andrea Rinaldi (già in `config.json` → `publisher_name`); va indicato anche in App Store Connect.
- Email: strofa.tarsali.3p@icloud.com (già in `config.json`).
- Indirizzo e telefono: solo in App Store Connect.

## App Privacy (etichetta)

- **Data Not Collected.**
- **Tracking: No.**
- Motivo: le registrazioni e i testi restano sul dispositivo o nel database privato iCloud dell'utente, a cui lo sviluppatore non ha accesso. Nessun SDK di terzi, nessuna analisi, nessun account, nessun server. L'identificativo dell'account iCloud che la 1.1 usa per non cancellare registrazioni resta sul dispositivo: non è un dato raccolto.

## Categoria ed età

- **Categoria: Libri**, non Kids (deciso il 22 dicembre 2026). Non c'è quindi nessuna fascia d'età da scegliere. Categoria secondaria facoltativa: Lifestyle.
- **Valutazione età:** **13+** sulla scheda pubblicata (23 dicembre 2026). Le favole seguono i finali originali (morti, lupi, streghe, punizioni) e otto citano vino, tabacco o ubriachezza: secondo le note del repo iOS la risposta "infrequente" su alcol e tabacco porta a 13+. Dettagli in "Valutazione età", `docs/app-store-metadata.md` del repo iOS.
- Nessuna pubblicità, nessuna analisi, nessun SDK di terzi, nessun dato raccolto dai bambini.
- Il controllo parentale (la somma di due numeri a due cifre) resta anche fuori da Kids: sta davanti a link esterni (la privacy policy), pulsante "Scrivici", condivisione e Impostazioni. La 1.1 non ha acquisti.
- Immagini delle favole generate con l'IA prima di essere incluse nell'app; si nascondono in Info › Illustrazioni. La voce non è mai sintetica né creata con l'IA.

## Note per il reviewer (da incollare, in inglese)

```
Favilla needs no login and has no account.

New in 1.1: the app also runs on iPad (one window), iCloud sync between
the user's own devices, and a new icon. No new permission. The microphone
is asked for at the first recording, not at launch.

How to record: open the Catalog tab, pick any tale, tap the microphone
button and read aloud; tap Finish to save it to Stories. You can also write your own text
from the + button in Catalog.

Microphone: used only while recording. The app declares the "audio"
background mode so a recording keeps going if the parent locks the screen
or leaves the app; iOS shows the microphone indicator and a Live Activity
with Pause and Finish.

Parental gate (sum of two two-digit numbers): About › Privacy › privacy
policy link; About › The stories › Write to us (opens a new email to the
developer); Share in the player; Record › microphone denied › Open
Settings.

AI-generated pictures: the illustrations in the catalog tales were
generated with AI before being included in the app, and this is disclosed
in About › Illustrations, where the "Show in stories" switch hides them.
The app generates nothing itself and sends nothing to AI services. The
voice is never synthetic and never made with AI: the audio is only what
the parent records.

Silent remote notifications and aps-environment are used only by CloudKit
to sync the user's private database between their own devices. The
developer receives no tokens and no data.
```

## Da verificare nella build dell'app

Il sito descrive come già presenti queste modifiche dell'app. Le prime tre sono su `main` del repo iOS; le ultime tre sono committate sul branch `about-stories-and-ai-art`, che il 23 dicembre 2026 **non era ancora unito a `main`**. Devono essere tutte nella build che si invia; se una manca, la pagina o la nota per il reviewer che la cita va cambiata prima dell'invio.

| Comportamento | File nell'app | Dove lo cita il sito |
|---|---|---|
| Controllo parentale prima di "Apri Impostazioni" quando il microfono è negato | `App/Sources/App/Recording/RecordingScreen.swift`, `AppTabViewStore*.swift` | supporto `faq_mic_a`, `faq_sum_a`; note per il reviewer |
| Limiti di 100 caratteri (titolo) e 20.000 (testo) | `Library/Sources/StoryCatalog/CreateStoryStore.swift` | supporto `faq_long_a` |
| Pulizia dei file audio orfani dopo una cancellazione su un altro dispositivo | `Favilla/FavillaApp.swift` | privacy `retain_p`, supporto `faq_delete_a` |
| Info › Illustrazioni: avviso sulle immagini generate con l'IA e interruttore "Mostra nelle storie" | `Library/Sources/About/IllustrationsScreen.swift`, `DesignSystem/Sources/DesignSystem/Illustrations/` | home `catalog.footnote`; privacy `pictures_p`, `data_r3a`; supporto `faq_ai_a`; note per il reviewer |
| Info › Le storie: pulsante "Scrivici" dietro il controllo parentale | `Library/Sources/About/StoriesInfoScreen.swift`, `StoriesInfoViewState.swift`, `LegalLinks.swift` | privacy `children_p`, `rights_p`; supporto `faq_mistake_a`, `faq_sum_a`; note per il reviewer |
| Favole con i finali originali, in tutte e 5 le lingue | `Models/Sources/StoredModels/Resources/catalog-seed.json` | home `app.catalog_b`; supporto `faq_endings_a` |

Novità della 1.1 (branch `release/1.1.0` del repo iOS):

| Comportamento | File nell'app | Dove lo cita il sito |
|---|---|---|
| App anche per iPad | `Favilla.xcodeproj` (`TARGETED_DEVICE_FAMILY = 1,2`) | home `hero.badge_label`; supporto `faq_download_a` |
| Sincronizzazione iCloud, che nella 1.0 non partiva. **Da provare tra due dispositivi veri**: se non funziona, togliere da `faq_sync_a` la frase sulla 1.1 | `Favilla/FavillaApp.swift`, `Storage/` | home `how.s2_b`; supporto `faq_sync_a` |
| Info › iCloud: stato della sincronizzazione | `Library/Sources/About/` | supporto `faq_sync_a` |
| Identificativo dell'account iCloud e nomi dei file da conservare, solo sul dispositivo | `App/Sources/App/CloudAccount.swift` | privacy `data_r4a`–`data_r4c` |

## Prima di inviare

1. `config.json` → `publisher_name` è compilato: controllare che coincida con il titolare in App Store Connect. La build mostra un segnaposto rosso se è vuoto, e rifiuta un `app_store_url` senza titolare ed email.
2. In App Store Connect: titolare, copyright, e indirizzo e telefono per lo stato di trader (solo lì, non in questo repo).
3. Far rileggere a un madrelingua i testi FR, DE ed ES di privacy e supporto.
4. Rileggere la privacy contro la build che si invia: se cambia un comportamento (acquisti, suoni per dormire, analisi), cambiano insieme la pagina, la data in testa e l'etichetta App Privacy.
5. L'app non è in Kids, ma riguarda dei bambini. Conviene una rilettura finale di un legale: queste pagine non sono un parere legale.
6. `python3 scripts/build.py --out _site && python3 scripts/check_site.py _site && python3 scripts/check_copy.py _site`, poi push su `main`.

## Lancio

La 1.0 è su App Store dal 23 dicembre 2026: https://apps.apple.com/it/app/favilla-favole-per-dormire/id6835366387

- Il link sta in `config.json` → `app_store_url`. `build.py` lo adatta alla lingua della pagina, per il pulsante della home e per la prima risposta del supporto (`support_page.faq_download_*`).
- La 1.1 non è ancora su App Store (28 dicembre 2026). Unire le pagine della 1.1 a `main` solo quando esce: il merge le pubblica subito. Se passa del tempo, aggiornare la data in testa alla privacy (`privacy_page.updated`).
- A ogni nuova versione: rileggere la privacy contro la build e, se cambia qualcosa, aggiornarne la data in testa.
