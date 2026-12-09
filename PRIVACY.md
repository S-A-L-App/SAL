# Privacy Policy / Informativa sulla Privacy — S.A.L. (Steam Achievement Lens)

**Ultimo aggiornamento / Last updated:** 2026-12-09  
**Titolare / Publisher:** AldAndrew (Andrea Alduino) — **S.A.L. App**  
**Contatti e Supporto / Contact & Support:** [https://github.com/S-A-L-App/SAL/issues](https://github.com/S-A-L-App/SAL/issues)

---

## 🇮🇹 Italiano

### 1. Principi Fondamentali
**S.A.L. (Steam Achievement Lens)** rispetta rigorosamente la tua privacy:
- **Zero telemetria, zero analytics, zero tracciamento e zero pubblicità.**
- **Nessuna raccolta, vendita o condivisione di dati personali** con server del Titolare o terze parti.
- **Accesso locale rigorosamente in sola lettura (read-only)**: S.A.L. non modifica mai file di gioco, memoria di gioco né achievement di Steam.

### 2. Dati Locali Consultati sul Tuo PC (Mai Inviati Online)
Per visualizzare i giochi installati, i progressi degli achievement e il gioco attualmente in esecuzione, S.A.L. legge **esclusivamente in locale** (in sola lettura) alcuni file e stati di sistema sul tuo PC:
- **Percorso di installazione di Steam e librerie giochi** (`libraryfolders.vdf`, `appmanifest_*.acf`) per individuare i giochi installati sui tuoi dischi.
- **Dati locali account e possesso DLC** (`loginusers.vdf`, `localconfig.vdf`, `packageinfo.vdf`) per identificare gli account locali disponibili e distinguere gli achievement che richiedono un DLC non posseduto.
- **Statistiche e achievement locali** (`UserGameStatsSchema_*.bin`, `UserGameStats_*.bin`) per mostrare lo stato sbloccato/bloccato e le barre di progresso live.
- **Nomi dei processi in esecuzione e `RunningAppID` di Steam** per rilevare automaticamente quale gioco Steam è attivo e abilitare il Mini-Overlay in-game.

**Questi dati rimangono esclusivamente sul tuo computer** e non vengono mai trasmessi a server esterni.

### 3. Richieste di Rete Opzionali
S.A.L. effettua connessioni HTTPS esclusivamente quando necessario per fornire le sue funzioni informative:
- **Pagine e API pubbliche di Steam Store / Steam Community / siti pubblici di guide achievement**: utilizzate per scaricare metadati pubblici dei giochi, immagini, percentuali globali e testi pubblici delle guide.
- **GitHub Releases API (`S-A-L-App/SAL`)** *(solo nelle build distribuite via GitHub / Inno Setup)*: utilizzata per verificare la disponibilità di nuove versioni dell'app. Nelle build **Microsoft Store (MSIX)** il controllo aggiornamenti GitHub è disabilitato, poiché gli aggiornamenti sono gestiti direttamente da Microsoft Store.
- **Sintesi testuale AI opzionale di terze parti**: quando S.A.L. sintetizza una guida strutturata, invia **esclusivamente il titolo/descrizione pubblici dell'achievement e brevi estratti di guide pubbliche** per generare istruzioni leggibili nella tua lingua. **Non vengono mai inviate credenziali Steam, SteamID, dati dell'account né informazioni personali.**

### 4. Log e Impostazioni Locali
- Le impostazioni dell'app e i log diagnostici (`sal.log`) vengono salvati **esclusivamente in locale** nella cartella `%LocalAppData%\SAL\` (e `%LocalAppData%\SAL\logs\`).
- I log non vengono mai caricati automaticamente. Solo se decidi volontariamente di aprire una segnalazione su GitHub puoi scegliere cosa allegare.

### 5. Esclusione di Affiliazione con Valve / Steam
S.A.L. (Achievement Lens for Steam) è un'applicazione companion indipendente e **non è affiliata, approvata né sponsorizzata da Valve Corporation**. Steam e il logo Steam sono marchi e/o marchi registrati di Valve Corporation.

### 6. Contatti e Richieste sulla Privacy
Per qualsiasi domanda, richiesta di chiarimento o segnalazione relativa alla privacy puoi contattare il Titolare tramite la pagina ufficiale:  
👉 **[https://github.com/S-A-L-App/SAL/issues](https://github.com/S-A-L-App/SAL/issues)**

---

## 🇬🇧 English

### 1. Core Privacy Principles
**S.A.L. (Steam Achievement Lens)** is built with privacy first:
- **Zero analytics, zero telemetry, zero tracking, and zero ads.**
- **No collection, sale, or sharing of personal data** with the Publisher or third parties.
- **Strictly read-only local access:** S.A.L. never modifies game files, game memory, or Steam achievements.

### 2. Local Data Accessed on Your PC (Never Uploaded)
To display your installed Steam games, live achievement progress, and the currently running game, S.A.L. reads the following information **strictly locally and in read-only mode** on your PC:
- **Steam installation path & game libraries** (`libraryfolders.vdf`, `appmanifest_*.acf`) to detect games installed across your drives.
- **Local account list & DLC ownership metadata** (`loginusers.vdf`, `localconfig.vdf`, `packageinfo.vdf`) to let you switch between local Steam accounts and identify DLC-locked achievements.
- **Local achievement & stat files** (`UserGameStatsSchema_*.bin`, `UserGameStats_*.bin`) to render unlocked status and live progress bars.
- **Running process names & Steam `RunningAppID`** to detect the active Steam game automatically and enable the in-game Mini-Overlay.

**None of this local data is ever uploaded or shared.**

### 3. Optional Network Requests
S.A.L. makes outbound HTTPS requests solely to power its guide and catalog features:
- **Public Steam Store / Steam Community pages & public achievement guide sites:** used to fetch public game metadata, global achievement percentages, and publicly available guides.
- **GitHub Releases API (`S-A-L-App/SAL`)** *(GitHub / Inno Setup builds only)*: used to check for newer releases. In **Microsoft Store (MSIX)** builds, in-app GitHub update checks are disabled as updates are handled exclusively by Microsoft Store.
- **Optional third-party AI text synthesis:** when synthesizing a structured guide, S.A.L. sends **only the public achievement title/description and relevant public guide excerpts** to produce clear steps in your language. **Zero Steam credentials, zero SteamID, and zero personal data are ever sent.**

### 4. Local Settings & Diagnostic Logs
- User preferences and diagnostic logs (`sal.log`) are stored **locally only** under `%LocalAppData%\SAL\` (and `%LocalAppData%\SAL\logs\`).
- Logs are never uploaded automatically. They remain on your machine unless you voluntarily choose to share excerpts when submitting a bug report.

### 5. Valve / Steam Non-Affiliation Disclaimer
S.A.L. (Achievement Lens for Steam) is an independent companion application and is **NOT affiliated with, endorsed by, or sponsored by Valve Corporation**. Steam and the Steam logo are trademarks and/or registered trademarks of Valve Corporation.

### 6. Contact & Support
If you have any questions regarding this Privacy Policy, please reach out via the official repository issue tracker:  
👉 **[https://github.com/S-A-L-App/SAL/issues](https://github.com/S-A-L-App/SAL/issues)**
