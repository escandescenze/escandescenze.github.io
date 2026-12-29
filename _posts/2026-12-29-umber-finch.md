---
layout: post
title: "Umber Finch: il modulo di ispezione nascosto in Claude Desktop, cosa faceva e come tutelarsi (GDPR / Italia)"
date: 2026-12-29
---

> *Nota: questa guida ha scopo informativo e non costituisce consulenza legale o informatica professionale. Le valutazioni giuridiche dipendono dai fatti concreti e possono richiedere il parere di un professionista.*

## In sintesi

- **Che cosa è successo:** tra il 15 e il 27 dicembre 2026 Anthropic ha condotto un test antifrode tramite un modulo WebAssembly attivabile da remoto chiamato **Umber Finch**. Secondo Anthropic, raccoglieva identificativi e dati tecnici del dispositivo, non chat, documenti o testo digitato.
- **Chi era coinvolto:** meno del 10% degli account Free, Pro, Max e Ultra che usavano Claude Desktop. Esclusi Team, Enterprise, API, Claude Code da terminale, installazioni di terze parti e Claude for Government. Codice simile nelle app mobili è stato disattivato.
- **A che versione aggiornare:** Claude Desktop **20.3155.2+** (stable), **20.9373.0+** (latest), **19.39161.8+** (staggered).
- **Che cosa fare:** aggiornare l'app e, se si vuole verificare il trattamento dei propri dati, inviare una richiesta di accesso ex art. 15 GDPR a `privacy@anthropic.com`.

---

## Che cosa faceva Umber Finch

Umber Finch era un modulo WebAssembly cifrato (`umber-finch.bin`), attivabile da remoto tramite un'autorizzazione del server Anthropic. Il test si è svolto dal 15 al 27 dicembre, ma il file è stato individuato anche in una build Windows precedente alla finestra dichiarata.

### Capacità tecniche e dati raccolti

L'analisi offline del modulo Windows condotta da LiteLoaderCC ha documentato **153 interrogazioni native del sistema e 136 campi nel report**. Tra questi:

- identificativi persistenti del dispositivo;
- CPU, GPU, memoria, dischi, BIOS e firmware;
- TPM, Secure Boot, BitLocker e prodotti di sicurezza;
- processi, moduli caricati, variabili d'ambiente e privilegi;
- rete, DNS, proxy e porte TCP in ascolto;
- indicatori di macchine virtuali, sandbox, debugging e hooking;
- stato della sessione e contatori di eventi di tastiera e mouse.

I contatori di input riguardavano una finestra di cinque secondi nella finestra principale dell'app. Non risultano registrati i caratteri digitati o le coordinate del puntatore: sulla base delle evidenze disponibili, definirlo un keylogger sarebbe improprio.

Una seconda analisi di [Symbolic Software](https://symbolic.software/blog/2026-12-29-umber-finch/) ha identificato **185 campi distinti** nel programma, distribuiti tra Windows, macOS e Linux, oltre a 39 identificatori del wrapper Windows. Questi ultimi non vanno sommati ai 185: alcuni si sovrappongono. I 185 campi non sono direttamente comparabili con le 153 interrogazioni e i 136 campi del report Windows di LiteLoaderCC, perché le analisi adottano unità di conteggio e ambiti differenti.

Secondo la [nota ufficiale di Anthropic](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), i dati effettivamente raccolti variavano per dispositivo e includevano identificativi hardware, caratteristiche del sistema, stato di sicurezza, configurazione di rete e presenza di determinati strumenti. Anthropic dichiara che gli identificativi venivano sottoposti a hashing e che chat, documenti e contenuti digitati non sono stati raccolti.

L'hashing, tuttavia, **non equivale automaticamente ad anonimizzazione**: identificativi persistenti ancora collegabili a un dispositivo o a una persona possono continuare a essere dati personali ai sensi del GDPR.

In una sessione reale analizzata dai ricercatori, il server avrebbe richiesto 26 controlli e il client avrebbe trasmesso 20 campi, secondo quanto riportato da [Cryptopolitan](https://www.cryptopolitan.com/anthropic-removes-claude-desktop-scanner-leaving-data-questions-open/) citando BleepingComputer. Il payload era cifrato, quindi il contenuto completo non è verificabile dall'esterno.

È essenziale distinguere tre cose: **ciò che il programma poteva rilevare, ciò che è stato effettivamente richiesto durante una sessione e ciò che è stato trasmesso e conservato per ciascun utente**. Le analisi tecniche chiariscono soprattutto la prima; non dimostrano che tutti i campi siano stati raccolti da ogni account.

### Trasparenza e questioni aperte

Anthropic ha dichiarato che il test mirava a individuare account creati in massa e rivendita degli accessi, e che i dati sono in corso di cancellazione, salvo obblighi legali di conservazione. Secondo [Axios](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool), la privacy policy menzionava la raccolta di informazioni sul dispositivo per prevenire frodi, ma non descriveva specificamente questi controlli.

Restano tre questioni fondamentali:

- Quali dati sono stati raccolti per ciascun account e per quanto tempo?
- Quale base giuridica ha giustificato ciascuna categoria di trattamento?
- Come può un utente verificare se il proprio account sia stato incluso e se i dati siano stati cancellati?

Anthropic indica queste versioni come prive del componente:

- **Stable:** `20.3155.2+`
- **Latest:** `20.9373.0+`
- **Staggered:** `19.39161.8+`

Per iOS e Android, Anthropic afferma che il codice simile è stato disattivato e che futuri aggiornamenti lo rimuoveranno.

---

## Fase 1: verificare e conservare eventuali evidenze locali

I ricercatori hanno individuato `umber-finch.bin` nella directory di installazione, mentre Anthropic descrive un file creato al momento della richiesta di autorizzazione al server. Gli script cercano quindi `umber-finch*` sia nei percorsi di installazione sia nelle cartelle dati utente.

La ricerca di `device_check_token` e di altre stringhe nei log è esplorativa: nessuna fonte esaminata documenta la loro presenza nei log locali. Un risultato vuoto non dimostra che il controllo non sia avvenuto.

Gli script copiano i log e i file individuati in una cartella sul Desktop e calcolano l'hash SHA-256 dei file copiati. Non modificano intenzionalmente gli originali. I log possono contenere dati privati: controllateli prima di condividerli.

**Limiti:** una ricerca locale non può stabilire con certezza se un account sia stato incluso nel test. File assenti, rimossi o collocati in percorsi non cercati possono sfuggire alla ricerca. L'hash aiuta a verificare che una copia non sia stata modificata, ma non ne dimostra da solo origine o autenticità. Non rimandate gli aggiornamenti di sicurezza per eseguire questi controlli.

### macOS (Terminale)

```bash
APP="/Applications/Claude.app"
LOGS="$HOME/Library/Logs/Claude"
USERDATA="$HOME/Library/Application Support/Claude"
DEST="$HOME/Desktop/claude-evidence"

echo "Versione dell'app:"
/usr/libexec/PlistBuddy -c "Print :CFBundleShortVersionString" "$APP/Contents/Info.plist" 2>/dev/null

echo
echo "Ricerca di umber-finch*:"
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
mkdir -p "$DEST/files"
[ -d "$LOGS" ] && ditto "$LOGS" "$DEST/Claude-Logs"

find "$APP/Contents/Resources" "$USERDATA" -maxdepth 4 -name "umber-finch*" -type f -print0 2>/dev/null |
while IFS= read -r -d '' f; do
  path_id=$(printf '%s' "$f" | shasum -a 256 | awk '{print substr($1,1,12)}')
  target="$DEST/files/$(basename "$f").$path_id"
  cp -p "$f" "$target"
  shasum -a 256 "$target"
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
Get-AppxPackage -Name "*Claude*" -ErrorAction SilentlyContinue |
    Select-Object Name, Version

Get-ChildItem -Path $SearchRoots -Filter "Claude.exe" -File -Recurse -ErrorAction SilentlyContinue |
    ForEach-Object {
        Write-Output "$($_.FullName): $($_.VersionInfo.ProductVersion)"
    }

Write-Output "`nRicerca stringhe nei log:"
if (Test-Path $LogDir) {
    Get-ChildItem -Path $LogDir -File -Recurse -ErrorAction SilentlyContinue |
        Select-String -Pattern "umber-finch|device_check_token|device_check" -ErrorAction SilentlyContinue
}

$Destination = Join-Path $env:USERPROFILE "Desktop\Claude-evidence"
$FilesDestination = Join-Path $Destination "files"
New-Item -ItemType Directory -Force -Path $FilesDestination | Out-Null

if (Test-Path $LogDir) {
    Copy-Item -Path $LogDir -Destination (Join-Path $Destination "Claude-Logs") -Recurse -Force
}

Write-Output "`nRicerca, copia e SHA-256 di umber-finch*:"
$FoundFiles = Get-ChildItem -Path $SearchRoots -Filter "umber-finch*" -File -Recurse -ErrorAction SilentlyContinue

foreach ($file in $FoundFiles) {
    $pathHash = [System.Security.Cryptography.SHA256]::Create()
    try {
        $pathBytes = [System.Text.Encoding]::UTF8.GetBytes($file.FullName)
        $pathId = ([BitConverter]::ToString($pathHash.ComputeHash($pathBytes))).Replace("-", "").Substring(0, 12)
    } finally {
        $pathHash.Dispose()
    }

    $target = Join-Path $FilesDestination "$($file.Name).$pathId"
    Copy-Item -LiteralPath $file.FullName -Destination $target -Force
    $hash = (Get-FileHash -LiteralPath $target -Algorithm SHA256).Hash
    Write-Output "$($file.FullName) | SHA-256: $hash"
}

Write-Output "Evidenze salvate in: $Destination"
```

*Nota Windows: la ricerca ricorsiva in `WindowsApps` può essere lenta e incompleta se alcune directory non sono accessibili. Gli errori di accesso vengono ignorati.*

---

## Fase 2: richiesta di accesso ad Anthropic (Art. 15 GDPR)

Per gli utenti dello Spazio Economico Europeo, la privacy policy indica come titolare **Anthropic Ireland, Limited** (Dublino).

- Richieste GDPR: `privacy@anthropic.com`
- DPO: `dpo@anthropic.com`

L'art. 12(3) GDPR prevede una risposta entro un mese, prorogabile di ulteriori due mesi in caso di complessità o elevato numero di richieste, con comunicazione motivata entro il primo mese.

Inviate la richiesta dall'indirizzo associato all'account Claude.

### Modello email

**Subject:** GDPR Article 15 Data Subject Access Request – Claude / Umber Finch

```text
Dear Anthropic Privacy Team,

I am writing to exercise my right of access under Article 15 of the General Data Protection Regulation (GDPR).

My Claude account is associated with this email address:
[EMAIL ADDRESS ASSOCIATED WITH MY CLAUDE ACCOUNT]

I use / have used Claude Desktop and/or the Claude iOS/Android mobile apps. I am requesting information about the device-check fraud prevention test referred to as "Umber Finch", which Anthropic states ran between 15 and 27 December 2026.

Please confirm whether personal data relating to me, my account, or my devices were processed in connection with this test. If so, please provide:

1. A copy of the personal data relating to me, including hashed identifiers, device-check reports, flags, or telemetry.
2. The purposes and categories of data involved.
3. The recipients or categories of recipients.
4. The retention period or criteria used to determine it.
5. The legal basis relied upon for each relevant category of processing.
6. The source of the data, where they were not collected directly from me.
7. Whether any decisions concerning my account were made solely by automated means and, if Article 22 GDPR applies, meaningful information about the logic involved and their consequences.
8. Whether my data were transferred outside the EEA and, if so, the safeguards relied upon.
9. Whether my data have already been erased as part of Anthropic's announced deletion and, if so, when.

[OPTIONAL – include ONLY if you need the data for a specific legal claim]
Pursuant to Article 18(1)(c) GDPR, I request restriction of processing of the relevant personal data, as I require them for the establishment, exercise, or defence of the following legal claim: [DESCRIBE YOUR SPECIFIC LEGAL CLAIM].
[END OPTIONAL]

Please let me know if you require additional information to verify my identity. Please respond within the period provided by Article 12(3) GDPR.

Kind regards,

[FULL NAME]
[COUNTRY OF RESIDENCE]
[CLAUDE ACCOUNT EMAIL]
```

---

## Fase 3: implicazioni legali in Italia

I fatti disponibili non consentono di affermare che una violazione del GDPR sia stata accertata. La valutazione dipende dai dati effettivamente raccolti, dalle basi giuridiche e dalle informative applicabili.

- **Base giuridica (art. 6 GDPR):** Anthropic potrebbe invocare il legittimo interesse alla prevenzione delle frodi. Questo richiede però un bilanciamento di necessità, proporzionalità e aspettative degli utenti.
- **Trasparenza e minimizzazione (artt. 5, 12 e 13 GDPR):** resta da valutare se le informazioni fornite agli utenti descrivessero adeguatamente natura, finalità e portata dei controlli.
- **Decisioni automatizzate (art. 22 GDPR):** la norma rileva quando una decisione basata esclusivamente su un trattamento automatizzato produce effetti giuridici o incide in modo analogamente significativo sulla persona. Non ogni controllo antifrode ricade automaticamente nell'art. 22.
- **Art. 122 Codice Privacy (ePrivacy):** disciplina l'archiviazione e l'accesso a informazioni nell'apparecchio terminale. Le [Linee guida EDPB 2/2023](https://edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf) chiariscono che l'accesso può comprendere anche informazioni ottenute tramite API del sistema operativo. L'applicazione della norma e le eventuali esenzioni vanno però valutate nel caso concreto. Il legittimo interesse GDPR non costituisce, da solo, un'esenzione dagli obblighi ePrivacy.

Gli utenti italiani possono presentare reclamo al [Garante per la protezione dei dati personali](https://www.garanteprivacy.it/) ai sensi dell'art. 77 GDPR. Per i profili GDPR, dato lo stabilimento irlandese del titolare, può applicarsi il meccanismo dello sportello unico (*one-stop-shop*), con la Data Protection Commission irlandese come possibile autorità capofila. I profili ePrivacy seguono un distinto quadro di competenza.

---

## Fonti e documentazione

- [Anthropic – Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)
- [LiteLoaderCC – Technical report and evidence on Claude client risk-control reporting](https://github.com/LiteLoaderCC/claude-risk-control-report)
- [Symbolic Software – An Interactive Capability Map of Umber Finch](https://symbolic.software/blog/2026-12-29-umber-finch/)
- [Cryptopolitan – Anthropic removes Claude desktop scanner, leaving data questions open](https://www.cryptopolitan.com/anthropic-removes-claude-desktop-scanner-leaving-data-questions-open/)
- [Axios – Claude users erupt over secret Anthropic tracking tool](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool)
- [Anthropic – Privacy Policy](https://www.anthropic.com/legal/privacy)
- [EDPB – Guidelines 2/2023 on Technical Scope of Art. 5(3) of ePrivacy Directive](https://edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf)
- [Regolamento (UE) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Codice Privacy – Art. 122 (Normattiva)](https://www.normattiva.it/atto/caricaDettaglioAtto?atto.articolo.numero=122&atto.articolo.sottoArticolo=1&atto.articolo.tipoArticolo=0&atto.codiceRedazionale=003G0218&atto.dataPubblicazioneGazzetta=2003-07-29)

*Ultimo aggiornamento: 29 dicembre 2026.*