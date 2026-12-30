# Favilla — valori per App Store Connect

Non è una pagina del sito: `build.py` pubblica solo `templates/` e `assets/`. Qui c'è tutto ciò che va incollato in App Store Connect per l'invio della 1.2.0, più cosa fare prima dell'invio e il giorno del lancio. `scripts/check_copy.py` verifica che ogni URL qui sotto abbia una pagina dietro.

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
- Motivo: le registrazioni e i testi restano sul dispositivo o nel database privato iCloud dell'utente, a cui lo sviluppatore non ha accesso. Nessun SDK di terzi, nessuna analisi, nessun account, nessun server. L'identificativo dell'account iCloud che la 1.1 usa per non cancellare registrazioni resta sul dispositivo: non è un dato raccolto. Le voci importate dai messaggi di un parente sono copiate e convertite solo sul dispositivo.

## Categoria ed età

- **Categoria: Libri**, non Kids (deciso il 22 dicembre 2026). Non c'è quindi nessuna fascia d'età da scegliere. Categoria secondaria facoltativa: Lifestyle.
- **Valutazione età:** **13+** sulla scheda pubblicata (23 dicembre 2026). Le favole seguono i finali originali (morti, lupi, streghe, punizioni) e otto citano vino, tabacco o ubriachezza: secondo le note del repo iOS la risposta "infrequente" su alcol e tabacco porta a 13+. Dettagli in "Valutazione età", `docs/app-store-metadata.md` del repo iOS.
- Nessuna pubblicità, nessuna analisi, nessun SDK di terzi, nessun dato raccolto dai bambini.
- Il controllo parentale (la somma di due numeri a due cifre) resta anche fuori da Kids: sta davanti a link esterni (la privacy policy), pulsante "Scrivici", condivisione, "Manda a un parente" e Impostazioni. La 1.2.0 non ha acquisti.
- Immagini delle favole generate con l'IA prima di essere incluse nell'app; si nascondono in Info › Illustrazioni. La voce non è mai sintetica né creata con l'IA: è solo quella che registra il genitore o che importa dal messaggio di un parente.

## Note per il reviewer (da incollare, in inglese)

```
Favilla lets a parent record fairy tales in their own voice for a child to play back at bedtime.
No login or account is needed; there is no demo account. Everything is on-device, plus the user's own private iCloud (CloudKit private database).

How to try it:
1. First launch shows a four-page introduction; tap through it.
2. Tap "Record a new story" (or open a tale in the Catalog and tap "Record the story …"). Allow the microphone, record a few seconds, finish. The story appears in the Library tab and can be played back.

New in 1.2.0 (no new permission; the microphone is asked for at the first recording, not at launch):
- Family voices: Favilla opens audio files. To try it, share a Voice Memo to Favilla from the share sheet, or tap "Import a voice" at the top of the Stories tab. "Send to a relative", on a tale's page, shares only the tale's text, after the parental gate.
- Fix a recording: pause while recording, go back to a point and record from there; after Finish, "Fix a part" and "Trim".
- Tonight's line-up: with two or more stories saved, choose two or three in the first row of the Stories tab.
- Widgets, a Control Center control and three App Shortcuts. They only open the app at the right screen; none starts a recording by itself.

Why each capability:
- Microphone: to record the parent's voice. Audio is never sent anywhere except the user's private iCloud.
- Background audio (UIBackgroundModes: audio): a recording keeps going if the parent locks the phone or leaves the app; playback of a story continues with the screen locked, which is the bedtime use case.
- Live Activities: Pause/Finish controls for an active recording on the Lock Screen.
- Remote notifications (UIBackgroundModes: remote-notification): silent pushes for CloudKit sync only. No user-visible notifications.
- iCloud / CloudKit: syncs the parent's recordings between their own devices.
- App Group: a small file with story titles, durations and pictograms, read by the app's own widgets. It stays on the device.
- Document types (audio): so that a relative's voice message can be opened in Favilla. The file is copied and converted on the device.

Privacy and safety: no ads, analytics or third-party SDKs; no data is collected. Everything that leaves the app sits behind a parental gate (a two-digit addition): the privacy policy link (About → Privacy), the "Write to us" mail button (About → The stories), Share, "Send to a relative", and Open Settings when the microphone is denied. The app contains no in-app purchases in this version.
All audio is recorded by the parent, or by a relative whose recording the parent imports; there is no text-to-speech or generated audio.
The pictures in the catalog tales were generated with AI beforehand and ship inside the app: nothing is generated on the device or requested from a server. The app says so in About → Illustrations, where the parent can hide them.
Seed content: the catalog tales are retellings of public-domain works (Perrault, Grimm, Andersen, Aesop and others) that follow the original plots.
```

> **Da verificare prima di incollare le note:** "retellings of public-domain works" si appoggia alla verifica delle fonti di ogni favola (H3 in `app-store-readiness.md`): incollala dopo aver riletto i testi.
> La riga sul pulsante "Write to us" vale solo se `LegalLinks.contactEmail` è impostato (lo è dal 2026-12-22).

## Da verificare nella build dell'app

Il sito descrive come già presenti queste modifiche dell'app. Devono essere tutte nella build che si invia; se una manca, la pagina o la nota per il reviewer che la cita va cambiata prima dell'invio.

### Novità della 1.2.0 (branch `release/1.2.0` del repo iOS, funzioni su `main`)

| Comportamento | File nell'app | Dove lo cita il sito |
|---|---|---|
| Voci di famiglia: apertura di file audio (messaggi WhatsApp, Memo Vocali), limiti 60 min / 100 MB, conversione sul dispositivo | `App/Sources/App/Injection/AppTabView/AudioImporter.live.swift`, `App/Sources/App/AppTabViewStore+VoiceImport.swift`, `Favilla/Info.plist` (CFBundleDocumentTypes) | home `hero.lead`, `how.s1_b`, `app.stories_b`; supporto `faq_relative_a`, `faq_import_a`, `faq_where_a`, `faq_ai_a` |
| "Manda a un parente": condivide solo il testo, dietro controllo parentale | `Library/Sources/StoryCatalog/TextShare.swift` | home `how.s1_b`; supporto `faq_relative_a`, `faq_share_a`, `faq_sum_a`; note per il reviewer |
| Correggere una registrazione: "Registra da qui", "Correggi un punto", "Taglia", annullamento finché non si salva | `App/Sources/App/AppTabViewStore+Trimming.swift`, `App/Sources/App/Recording/TrimPanel.swift` | home `how.s1_b`; supporto `faq_fix_a` |
| Registrazione non salvata: recupero al lancio, massimo un'ora | `App/Sources/App/AppTabViewStore+UnsavedTake.swift`, `Record/Sources/Record/AudioRecorder/AudioRecorder.swift` (`maximumDuration = 60*60 - 1`) | home `how.s2_b`; supporto `faq_unsaved_a` |
| Scaletta della sera: 2-3 storie in fila, anche a telefono bloccato; in Info "Quando una storia finisce" (spento all'inizio) | `Library/Sources/StoriesList/LineUpScreen.swift`, `Library/Sources/Playback/PlaybackQueue.swift`, `Library/Sources/Playback/AutoplayPreference.swift` | home `how.s3_b`; supporto `faq_lineup_a` |
| Widget (Home e Lock Screen), pulsante nel Centro di Controllo, 3 comandi Siri; nessuno registra da solo | `FavillaWidgets/` (`RecordWidget.swift`, `TonightWidget.swift`, `ToReadWidget.swift`, `RecordControl.swift`), `Favilla/FavillaShortcuts.swift` | home sezione `quick.*`; supporto `faq_widget_a`; note per il reviewer |

### Già verificate nelle versioni precedenti

| Comportamento | File nell'app | Dove lo cita il sito |
|---|---|---|
| Controllo parentale prima di "Apri Impostazioni" quando il microfono è negato | `App/Sources/App/Recording/RecordingScreen.swift`, `AppTabViewStore*.swift` | supporto `faq_mic_a`, `faq_sum_a`; note per il reviewer |
| Limiti di 100 caratteri (titolo) e 20.000 (testo) | `Library/Sources/StoryCatalog/CreateStoryStore.swift` | supporto `faq_long_a` |
| Pulizia dei file audio orfani dopo una cancellazione su un altro dispositivo | `Favilla/FavillaApp.swift` | privacy `retain_p`, supporto `faq_delete_a` |
| Info › Illustrazioni: avviso sulle immagini generate con l'IA e interruttore "Mostra nelle storie" | `Library/Sources/About/IllustrationsScreen.swift`, `DesignSystem/Sources/DesignSystem/Illustrations/` | home `catalog.footnote`; privacy `pictures_p`, `data_r3a`; supporto `faq_ai_a`; note per il reviewer |
| Info › Le storie: pulsante "Scrivici" dietro il controllo parentale | `Library/Sources/About/StoriesInfoScreen.swift`, `StoriesInfoViewState.swift`, `LegalLinks.swift` | privacy `children_p`, `rights_p`; supporto `faq_mistake_a`, `faq_sum_a`; note per il reviewer |
| Favole con i finali originali, in tutte e 5 le lingue | `Models/Sources/StoredModels/Resources/catalog-seed.json` | home `app.catalog_b`; supporto `faq_endings_a` |
| App anche per iPad | `Favilla.xcodeproj` (`TARGETED_DEVICE_FAMILY = 1,2`) | home `hero.badge_label`; supporto `faq_download_a` |
| Sincronizzazione iCloud tra dispositivi del stesso account Apple | `Favilla/FavillaApp.swift`, `Storage/` | home `how.s2_b`; supporto `faq_sync_a` |

## Prima di inviare

1. `config.json` → `publisher_name` è compilato: controllare che coincida con il titolare in App Store Connect. La build mostra un segnaposto rosso se è vuoto, e rifiuta un `app_store_url` senza titolare ed email.
2. In App Store Connect: titolare, copyright, e indirizzo e telefono per lo stato di trader (solo lì, non in questo repo).
3. Far rileggere a un madrelingua i testi FR, DE ed ES di privacy e supporto.
4. Rileggere la privacy contro la build che si invia: se cambia un comportamento (acquisti, suoni per dormire, analisi), cambiano insieme la pagina, la data in testa e l'etichetta App Privacy. **Attenzione:** la privacy della 1.2.0 deve menzionare l'importazione di file audio dai messaggi dei parenti — `check_copy.py` attualmente blocca la parola "import" nelle chiavi `privacy_page.*` (regola pensi per la 1.0): va aggiornata insieme alla pagina privacy.
5. L'app non è in Kids, ma riguarda dei bambini. Conviene una rilettura finale di un legale: queste pagine non sono un parere legale.
6. `python3 scripts/build.py --out _site && python3 scripts/check_site.py _site && python3 scripts/check_copy.py _site`, poi push su `main`.

## Lancio

La 1.0 è su App Store dal 23 dicembre 2026: https://apps.apple.com/it/app/favilla-favole-per-dormire/id6835366387

- Il link sta in `config.json` → `app_store_url`. `build.py` lo adatta alla lingua della pagina, per il pulsante della home e per la prima risposta del supporto (`support_page.faq_download_*`).
- **La 1.2.0 non è ancora su App Store. Non unire questa PR a `main` finché la 1.2.0 non è approvata e pubblicata: il merge pubblica subito il sito.**
- A ogni nuova versione: rileggere la privacy contro la build e, se cambia qualcosa, aggiornarne la data in testa.
