---
layout: post
title: "Caso Anthropic 'Umber Finch': come verificare il sistema e tutelarsi legalmente (GDPR / Italia)"
date: 2026-12-29
---

> *Nota: Questa guida ha scopo puramente informativo ed educativo e non costituisce consulenza legale professionale.*

Tra il 15 e il 27 dicembre 2026, Anthropic ha distribuito nelle app desktop e mobile di Claude un modulo nascosto di *device-fingerprinting* chiamato **Umber Finch** (`umber-finch.bin`), attivato da remoto su meno del 10% degli account personali prima di essere rimosso con l'aggiornamento `20.3155.2+`.

Poiché Anthropic sta cancellando i dati raccolti, chi usa Claude in Italia/UE ha una finestra temporale stretta per raccogliere le prove prima che spariscano. Ecco la procedura completa divisa in **3 passaggi pratici** e le **possibili conseguenze legali**.

---

## Fase 1: Verifica e backup locale (prima di aggiornare Claude)

L'aggiornamento `20.3155.2+` elimina il file binario e può sovrascrivere i log. Controllate subito il vostro computer:

* **macOS (Terminale):**
  ```bash
  if grep -rqi "umber-finch" ~/Library/Logs/Claude 2>/dev/null; then echo "EXECUTED"; elif [ -e /Applications/Claude.app/Contents/Resources/umber-finch.bin ] || grep -rqEi "19\.28495\.|19\.39161\.[0-7]|19\.56994\.|20\.3155\.[0-1]" ~/Library/Logs/Claude 2>/dev/null; then echo "INSTALLED"; else echo "NO TRACE FOUND"; fi
  ```

* **Windows (PowerShell):**
  ```powershell
  Select-String -Path "$env:APPDATA\Claude\logs\*" -Pattern "umber-finch|device_check_token|19\.28495\.|19\.39161\.[0-7]|19\.56994\.|20\.3155\.[0-1]" -ErrorAction SilentlyContinue
  Get-ChildItem "$env:LOCALAPPDATA\AnthropicClaude", "$env:ProgramFiles\WindowsApps" -Recurse -Filter "umber-finch.bin" -ErrorAction SilentlyContinue | Select-Object FullName, Length
  ```

### Come interpretare il risultato
* **`EXECUTED`:** Il modulo è stato eseguito e ci sono tracce dirette nei log locali.
* **`INSTALLED`:** Avevate una build contenente `umber-finch.bin` (che restava cifrato finché il server non inviava la chiave di decifratura).
* **Backup:** Prima di aggiornare l'app, copiate `~/Library/Logs/Claude` (su Mac) o `%APPDATA%\Claude\logs` (su Windows) e l'eventuale `umber-finch.bin` in una cartella sul Desktop.

---

## Fase 2: Bloccare la cancellazione e chiedere conferma (Art. 15 GDPR)

Un risultato `INSTALLED` non basta a sapere se il vostro account sia stato effettivamente scansionato da remoto. L'unico modo per averne certezza — e impedire legalmente ad Anthropic di cancellare i vostri log prima di rispondervi — è inviare una **richiesta di accesso ex Art. 15 GDPR**.

1. **Inviate l'email:** Scrivete a `privacy@anthropic.com` (in CC `dpo@anthropic.com`) dall'**indirizzo email esatto dell'account Claude**. Per l'UE il titolare è *Anthropic Ireland, Limited*.
2. **Contenuto della richiesta:**
   * Conferma scritta se il vostro account/dispositivo sia stato targettizzato da Umber Finch (`device_check_token`).
   * Data/ora esatta dell'eventuale esecuzione, identificativi raccolti e copia integrale della telemetria.
   * Base giuridica (Art. 6 GDPR) ed eventuali terze parti coinvolte.
   * **Diffida alla cancellazione:** Intimare di conservare intatti tutti i log lato server legati al vostro account finché la richiesta Art. 15 è aperta.
3. **Bypassate il bot automatico:** La prima risposta da `privacy@anthropic.com` è un bot che vi rimanda a un articolo del blog e vi chiede di scrivere a `privacy@anthropic.com`. **Non aprite un nuovo ticket** (azzererebbe il timer legale): rispondete **nello stesso thread** chiedendo l'escalation immediata a un operatore umano del Privacy Team / DPO e ricordando la scadenza perentoria di **1 mese** prevista dall'**Art. 12(3) GDPR**.

### Modello email pronto da copiare e incollare

> **Oggetto / Subject:** Formal Data Subject Access Request (GDPR Article 15) – "Umber Finch" Device Inspection
>
> Dear Data Protection Officer / Anthropic Privacy Team,
>
> I am writing to formally exercise my right of access under **Article 15 of the General Data Protection Regulation (EU) 2016/679 (GDPR)** regarding my Claude account associated with this email address (**[Inserisci la tua email registrata su Claude]**).
>
> I have verified that an affected build of the Claude Desktop application containing the `umber-finch.bin` module was installed on my device during December 2026. Please provide clear, written confirmation of the following:
>
> 1. **Targeted Status:** Whether my account or any of my associated devices were selected or triggered to execute the "Umber Finch" module (or any related device-fingerprinting / `device_check_token` routine) at any time.
> 2. **Categories & Copy of Data:** If triggered, the exact dates and timestamps it ran, the specific hardware, system, or network identifiers collected, and a complete copy of all raw telemetry/data transmitted to your servers prior to deletion.
> 3. **Legal Basis & Recipients:** The specific lawful basis under GDPR Article 6 relied upon for this processing, and whether any collected identifiers were shared with third-party processors or sub-processors.
>
> **Notice of Preservation:** As this formal GDPR Article 15 request has now been submitted, please ensure that any server-side logs, flags, or telemetry associated with my account and the "Umber Finch" check are preserved and provided to me prior to any scheduled deletion.
>
> Please note that under GDPR Article 12(3), you are required to respond to this request without undue delay and at the latest within **one month** of receipt. A generic automated response will not be considered sufficient.
>
> Sincerely,  
> **[Nome e Cognome]**  
> **Italy**

---

## Fase 3: Cosa aspettarsi sul piano legale in Italia

Una volta ricevuta la risposta scritta di Anthropic (entro 30 giorni), si aprono tre scenari:

| Scenario | Rilevanza normativa | Possibilità di risarcimento economico |
| :--- | :--- | :--- |
| **1. Scansione confermata** (dati raccolti senza consenso) | Violazione piena del **GDPR** (mancanza di trasparenza e base giuridica). | **Possibile solo in forma collettiva.** La Corte di Giustizia UE (sent. *Österreichische Post*) esclude risarcimenti automatici senza prova di un danno concreto. Con la conferma scritta di Anthropic avrete però titolo per aderire a un'eventuale **azione di classe** (Altroconsumo, Codacons, noyb). |
| **2. Solo `INSTALLED`** (binario presente ma mai attivato) | Possibile violazione dell'**Art. 5(3) Direttiva ePrivacy** / **Art. 122 Codice Privacy** (archiviazione non autorizzata sul dispositivo dell'utente). | **Praticamente nulla (€0).** Senza estrazione di dati o danno concreto, un giudice civile rigetterebbe la domanda (col rischio di pagare le spese legali di controparte). Resta segnalabile alle autorità per far sanzionare l'azienda. |
| **3. Mancata risposta entro 30 giorni** (o risposta evasiva) | Violazione dell'**Art. 12(3) e Art. 15 GDPR** (ostacolo all'esercizio dei diritti dell'interessato). | **Nessun indennizzo diretto**, ma apre la strada a un **Reclamo gratuito (Art. 77 GDPR)** al Garante Privacy (`garanteprivacy.it`), che può comminare sanzioni amministrative pesanti. |
