---
layout: post
title: "Umber Finch: il modulo di ispezione nascosto in Claude Desktop, cosa faceva e come tutelarsi (GDPR / Italia)"
date: 2026-12-29
---

> *Nota: questa guida ha scopo informativo e non costituisce consulenza legale o informatica professionale. Le valutazioni giuridiche dipendono dai fatti concreti e possono richiedere il parere di un professionista.*

## In sintesi

- **Che cosa è successo:** tra il 15 e il 27 dicembre 2026 Anthropic ha condotto un test antifrode tramite un modulo WebAssembly attivabile da remoto chiamato **Umber Finch**. Secondo Anthropic, il test raccoglieva identificativi e dati tecnici del dispositivo; non leggeva chat, documenti o testo digitato.
- **Chi era coinvolto:** secondo Anthropic, meno del 10% degli account Free, Pro, Max e Ultra che usavano Claude Desktop (inclusi eventuali account personali su dispositivi aziendali). Esclusi Team, Enterprise, API, Claude Code da terminale, installazioni di terze parti e Claude for Government. Anche le app iOS e Android avevano codice simile, ora disattivato.
- **A che versione aggiornare:** Claude Desktop **20.3155.2+** (stable), **20.9373.0+** (latest), **19.39161.8+** (staggered); aggiornamenti in arrivo per iOS e Android.
- **Che cosa chiedere:** una richiesta di accesso ex art. 15 GDPR ad Anthropic Ireland, Limited (`privacy@anthropic.com`), estesa sia a Claude Desktop sia alle app mobili, chiedendo conferma della raccolta, base giuridica e stato della cancellazione.
- **Che cosa resta non noto:** quali dati siano stati raccolti per singolo account, il periodo di conservazione effettivo, chi vi abbia avuto accesso, la base giuridica per ciascuna categoria di trattamento e come un utente possa verificare inclusione o cancellazione.

---

## Che cosa faceva Umber Finch

Il test antifrode di Anthropic si è svolto **dal 15 al 27 dicembre 2026**. Tale intervallo indica la finestra temporale del test, non necessariamente l'intero periodo in cui il modulo era incluso nell'applicazione: il ricercatore indipendente che lo ha documentato ha trovato il file anche nella build Windows `19.39161.4`, precedente alla `20.3155.1`.

Il componente, chiamato **Umber Finch**, era un modulo WebAssembly distribuito in forma cifrata (`umber-finch.bin`) e attivabile da remoto tramite un'autorizzazione del server Anthropic. Non si trattava quindi di semplice telemetria d'uso, ma di un sistema di ispezione remota del dispositivo.

### Capacità osservate vs. raccolta dichiarata da Anthropic

Nell'analisi offline del modulo Windows, i ricercatori hanno documentato **153 interrogazioni native del sistema e un report con 136 campi**, tra cui:

- identificativi persistenti (`MachineGuid`, `SQM MachineId`);
- CPU, GPU, memoria, dischi, scheda madre, BIOS, firmware e monitor;
- chiavi pubbliche TPM, Secure Boot, BitLocker e prodotti di sicurezza (es. Windows Defender);
- processi, moduli caricati, variabili d'ambiente, nomi utente e privilegi;
- configurazione di rete, DNS, proxy, file `hosts` e porte TCP in ascolto;
- indicatori di macchine virtuali, sandbox, debugging, hooking e iniezione di codice;
- stato della sessione, inattività e contatori di eventi di tastiera e mouse.

Su quest'ultimo punto: l'analisi ha rilevato **contatori di eventi su una finestra di cinque secondi nella finestra principale dell'app** (non in modo continuo), e non la registrazione dei tasti digitati o delle coordinate del puntatore. Non è corretto definirlo un keylogger sulla base delle evidenze disponibili.

Secondo la [nota ufficiale di Anthropic](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), i dati effettivamente raccolti (variabili per dispositivo) includevano: ID macchina, seriali hardware e chiavi pubbliche TPM; CPU, memoria, GPU e modello del disco; versione del sistema operativo, stato di cifratura del disco e antivirus; tipo di connessione e uso di VPN/proxy; fuso orario, lingua e Paese; presenza di accesso remoto o gestione aziendale/scolastica; presenza di determinati strumenti (ad esempio tool per mascherare il dispositivo). Anthropic dichiara che gli identificativi venivano sottoposti a hashing sul dispositivo prima dell'invio, salvo una chiave pubblica creata dall'app e sottoposta a hashing prima dell'archiviazione, e che **chat, documenti e contenuti digitati non sono stati raccolti**.

Va tuttavia precisato che, ai sensi del GDPR, **gli identificativi persistenti sottoposti a hashing possono comunque costituire dati personali**.

Inoltre, in una sessione reale osservata dai ricercatori, il server ha richiesto **26 controlli**; secondo quanto riportato da [Cryptopolitan](https://www.cryptopolitan.com/anthropic-removes-claude-desktop-scanner-leaving-data-questions-open/) (citando BleepingComputer), il client avrebbe trasmesso **20 campi**.

| Evidenza | Che cosa consente di affermare | Limiti probatori |
| :--- | :--- | :--- |
| 153 interrogazioni e 136 campi | Il modulo Windows poteva esaminare quelle informazioni. | Non dimostra che tutti i campi siano stati raccolti da ogni utente. |
| 26 controlli richiesti e 20 campi trasmessi (secondo i report) | Il meccanismo remoto è stato utilizzato in una sessione reale. | Il payload era cifrato; il contenuto completo non è verificabile dall'esterno senza accesso ai server Anthropic. |
| File `umber-finch.bin` nell'installazione | Il componente era distribuito nel client. | Non prova che il controllo sia stato attivato sull'account. |
| Dichiarazioni pubbliche di Anthropic | L'azienda afferma di aver coinvolto <10% degli account idonei e di stare cancellando i dati. | Sono affermazioni aziendali, non verificate in modo indipendente. |

### Profilo di trasparenza e questioni aperte

Anthropic ha dichiarato che il test mirava a individuare account creati in massa e rivendita degli accessi, e che la cancellazione dei dati è in corso (salvo obblighi legali di conservazione). Secondo quanto riportato da [Axios](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool), la privacy policy di Anthropic menziona la raccolta di informazioni sul dispositivo per la prevenzione delle frodi, ma non sembra descrivere specificamente questi controlli.

La rimozione del componente riguarda le versioni:
- **Stable:** `20.3155.2+`
- **Latest:** `20.9373.0+`
- **Staggered:** `19.39161.8+`

Per iOS e Android, Anthropic afferma che il codice simile è stato disattivato, che i relativi dati sono in corso di cancellazione e che futuri aggiornamenti delle app rimuoveranno il codice.

Restano aperte le seguenti domande:
- Quali dati sono stati effettivamente raccolti per ciascun account?
- Per quanto tempo sono stati conservati prima della cancellazione?
- Chi ha avuto accesso a tali dati?
- Quale base giuridica ha giustificato ciascuna categoria di trattamento?
- Come può un utente verificare se il proprio account sia stato incluso e se i propri dati siano stati cancellati?

---

## Fase 1: verificare e conservare eventuali evidenze locali

I ricercatori hanno individuato `umber-finch.bin` nella **directory di installazione** dell'app, mentre Anthropic descrive un file chiamato Umber Finch creato al **momento della richiesta di autorizzazione al server** (prima di qualsiasi raccolta). A causa di questa discrepanza, gli script seguenti cercano il pattern `umber-finch*` sia nei percorsi di installazione sia nelle cartelle dati utente di Claude.

*Nota importante:* nessuna fonte esaminata documenta la comparsa di `device_check_token` o delle altre stringhe nei log locali (`device_check_token` è documentato come endpoint API). Un risultato vuoto nei log non ha quindi valore conclusivo. I log possono inoltre contenere dati privati: **controllateli sempre prima di condividerli**.

Gli script seguenti sono **non testati** e operano in sola lettura sui file originali, scrivendo esclusivamente nella cartella di evidenza sul Desktop. Non rimandate gli aggiornamenti di sicurezza per eseguire questi controlli.

### macOS (Terminale)

```bash
APP="/Applications/Claude.app"
LOGS="$HOME/Library/Logs/Claude"
USERDATA="$HOME/Library/Application Support/Claude"
DEST="$HOME/Desktop/claude-evidence"

echo "Versione dell'app:"
/usr/libexec/PlistBuddy -c "Print :CFBundleShortVersionString" "$APP/Contents/Info.plist" 2>/dev/null

echo
echo "Ricerca di umber-finch* nell'app e nei dati utente:"
find "$APP/Contents/Resources" "$USERDATA" -maxdepth 4 -name "umber-finch*" -print 2>/dev/null

echo
echo "Ricerca stringhe nei log:"
if [ -d "$LOGS" ]; then
  grep -RniE "umber-finch|device_check_token|device_check" "$LOGS" 2>/dev/null
else
  echo "Cartella log non trovata: $LOGS"
fi

echo
echo "Copia evidenze e calcolo SHA-256:"
mkdir -p "$DEST"
[ -d "$LOGS" ] && ditto "$LOGS" "$DEST/Claude-Logs"
for f in $(find "$APP/Contents/Resources" "$USERDATA" -maxdepth 4 -name "umber-finch*" 2>/dev/null); do
  cp -p "$f" "$DEST/"
  shasum -a 256 "$f"
done
echo "Evidenze salvate in: $DEST"
```

### Windows (PowerShell)

```powershell
$LogDir = Join-Path $env:APPDATA "Claude\logs"
$UserData = Join-Path $env:APPDATA "Claude"
$SearchRoots = @(
    (Join-Path $env:LOCALAPPDATA "AnthropicClaude"),
    (Join-Path $env:LOCALAPPDATA "Programs\Claude"),
    (Join-Path $env:ProgramFiles "WindowsApps"),
    $UserData
) | Where-Object { Test-Path $_ }

Write-Output "Versione app (se rilevabile):"
Get-AppxPackage -Name "*Claude*" -ErrorAction SilentlyContinue | Select-Object Name, Version
$ExePaths = Get-ChildItem -Path $SearchRoots -Filter "Claude.exe" -File -Recurse -ErrorAction SilentlyContinue
foreach ($exe in $ExePaths) {
    Write-Output "$($exe.FullName): $($exe.VersionInfo.ProductVersion)"
}

Write-Output "`nRicerca stringhe nei log:"
if (Test-Path $LogDir) {
    Get-ChildItem -Path $LogDir -File -Recurse -ErrorAction SilentlyContinue |
        Select-String -Pattern "umber-finch|device_check_token|device_check" -ErrorAction SilentlyContinue
}

$Destination = Join-Path $env:USERPROFILE "Desktop\Claude-evidence"
New-Item -ItemType Directory -Force -Path $Destination | Out-Null
if (Test-Path $LogDir) {
    Copy-Item -Path $LogDir -Destination (Join-Path $Destination "Claude-Logs") -Recurse -Force
}

Write-Output "`nRicerca, copia e SHA-256 di umber-finch*:"
$FoundFiles = Get-ChildItem -Path $SearchRoots -Filter "umber-finch*" -File -Recurse -ErrorAction SilentlyContinue
foreach ($file in $FoundFiles) {
    $hash = (Get-FileHash -Path $file.FullName -Algorithm SHA256).Hash
    Write-Output "$($file.FullName) | SHA-256: $hash"
    Copy-Item -Path $file.FullName -Destination $Destination -Force
}
Write-Output "Evidenze salvate in: $Destination"
```

---

## Fase 2: richiesta di accesso ad Anthropic (Art. 15 GDPR)

Per gli utenti dello Spazio Economico Europeo (SEE), la privacy policy indica come titolare del trattamento **Anthropic Ireland, Limited** (Dublino). I contatti ufficiali sono:
- Richieste diritti GDPR: `privacy@anthropic.com`
- Responsabile della protezione dei dati (DPO): `dpo@anthropic.com`

Il termine di risposta previsto dall'**art. 12(3) GDPR** è di **un mese dal ricevimento** (prorogabile di ulteriori due mesi in caso di complessità o elevato numero di richieste, con comunicazione motivata entro il primo mese).

Inviate la richiesta dall'indirizzo email associato all'account Claude. Il paragrafo opzionale sull'**art. 18(1)(c) GDPR** va incluso **solo** se ritenete che i dati siano necessari per l'accertamento, l'esercizio o la difesa di un diritto in sede giudiziaria.

### Modello email

**Subject:** GDPR Article 15 Data Subject Access Request – Claude / Umber Finch

```text
Dear Anthropic Privacy Team,

I am writing to exercise my right of access under Article 15 of the General Data Protection Regulation (GDPR).

My Claude account is associated with this email address:
[EMAIL ADDRESS ASSOCIATED WITH MY CLAUDE ACCOUNT]

I use / have used Claude Desktop and/or the Claude iOS/Android mobile apps. I am requesting information about the device-check fraud prevention test referred to as "Umber Finch", which Anthropic states ran between 15 and 27 December 2026 (including any equivalent test code deployed in the iOS and Android apps).

Please confirm whether personal data relating to me, my account, or my devices were processed in connection with this test. If so, please provide:

1. The personal data relating to me that were processed, including any hashed identifiers, public keys, device-check reports, flags, or telemetry constituting my personal data.
2. The purposes of the processing and the categories of personal data involved (Art. 15(1)(a)–(b)).
3. The recipients or categories of recipients to whom the data were disclosed (Art. 15(1)(c)).
4. The envisaged retention period or the criteria used to determine it (Art. 15(1)(d)).
5. Information on the legal basis relied upon for each category of processing (pursuant to Articles 13(1)(c) and 5(2) GDPR).
6. Whether any automated decision-making, including profiling, account restrictions, or bans, was carried out in connection with this test, and meaningful information about the logic involved (Art. 15(1)(h)).
7. Appropriate safeguards relating to any transfers of my personal data outside the European Economic Area (Art. 15(2)).
8. Whether data relating to me have already been erased as part of Anthropic's announced deletion. If so, please specify the categories erased and the date of erasure.

[OPTIONAL – include ONLY if you need the data for a specific legal claim]
Pursuant to Article 18(1)(c) GDPR, I request the restriction of processing (preservation) of the personal data relating to this test, as I require them for the establishment, exercise, or defence of the following legal claim: [DESCRIBE YOUR SPECIFIC LEGAL CLAIM].
[END OPTIONAL]

Please let me know if you require additional information to verify my identity. Please respond within the period provided by Article 12(3) GDPR.

Kind regards,

[FULL NAME]
[COUNTRY OF RESIDENCE]
[CLAUDE ACCOUNT EMAIL]
```

---

## Fase 3: implicazioni legali in Italia

I fatti noti non consentono di affermare che una violazione del GDPR sia stata accertata. La valutazione dipende dai dati effettivamente raccolti, dalle basi giuridiche e dalle informative vigenti al momento del test.

### I principali profili normativi

- **Base giuridica (art. 6 GDPR):** Anthropic potrebbe invocare il legittimo interesse alla prevenzione delle frodi, che richiede tuttavia un bilanciamento documentato di necessità, proporzionalità e aspettative degli utenti.
- **Trasparenza e minimizzazione (artt. 5, 12, 13 GDPR):** la discrepanza tra le capacità del modulo, la portata dei controlli e le informazioni fornite agli utenti solleva interrogativi che andranno valutati sui fatti concreti.
- **Art. 122 Codice Privacy (direttiva ePrivacy):** disciplina l'archiviazione e l'accesso a informazioni già archiviate nell'apparecchio terminale dell'utente. Le [Linee guida EDPB 2/2023](https://edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf) sull'art. 5(3) ePrivacy chiariscono che un software distribuito che istruisce un dispositivo a inviare indietro informazioni archiviate configura un «accesso» (*gaining access*), inclusi valori in sola lettura ottenuti tramite API del sistema operativo, indipendentemente dal fatto che i dati siano personali. Le linee guida non stabiliscono se si applichi un'esenzione. La sola presenza del binario sul dispositivo non prova comunque l'avvenuto accesso.

### Risarcimento (Art. 82 GDPR e causa C-300/21)

La sentenza della Corte di giustizia UE nella causa **C-300/21 (*Österreichische Post*)** stabilisce che:
- la semplice violazione del GDPR non attribuisce automaticamente un diritto al risarcimento;
- occorre dimostrare una violazione, un danno materiale o immateriale effettivamente subito e un nesso causale;
- il danno immateriale non può essere escluso soltanto perché non raggiunge una soglia minima di gravità.

### Reclamo al Garante e meccanismo *one-stop-shop*

Gli utenti in Italia possono presentare un reclamo al [Garante per la protezione dei dati personali](https://www.garanteprivacy.it/) ai sensi dell'art. 77 GDPR. Tuttavia, poiché il titolare per il SEE è stabilito a Dublino, per i profili **GDPR** si applica il meccanismo dello sportello unico (*one-stop-shop*), per cui la **Data Protection Commission (DPC) irlandese** può agire come autorità capofila. Diversamente, l'**art. 122 del Codice Privacy** (ePrivacy) esula dal meccanismo *one-stop-shop*: il Garante italiano potrebbe quindi essere competente ad agire direttamente su tale profilo.

---

## Fonti e documentazione

- [Anthropic – Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)
- [LiteLoaderCC – Technical report and evidence on Claude client risk-control reporting](https://github.com/LiteLoaderCC/claude-risk-control-report)
- [Cryptopolitan – Anthropic removes Claude desktop scanner, leaving data questions open](https://www.cryptopolitan.com/anthropic-removes-claude-desktop-scanner-leaving-data-questions-open/)
- [Axios – Claude users erupt over secret Anthropic tracking tool](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool)
- [Anthropic – Privacy Policy](https://www.anthropic.com/legal/privacy)
- [EDPB – Guidelines 2/2023 on Technical Scope of Art. 5(3) of ePrivacy Directive](https://edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf)
- [Regolamento (UE) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Codice Privacy – Art. 122 (Normattiva)](https://www.normattiva.it/atto/caricaDettaglioAtto?atto.articolo.numero=122&atto.articolo.sottoArticolo=1&atto.articolo.tipoArticolo=0&atto.codiceRedazionale=003G0218&atto.dataPubblicazioneGazzetta=2003-07-29)
- [Corte di giustizia UE, C-300/21, Österreichische Post, 4 maggio 2023](https://curia.europa.eu/juris/document/document.jsf?docid=273284&doclang=EN)

*Ultimo aggiornamento: 29 dicembre 2026.*