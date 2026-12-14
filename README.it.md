<p align="center">
  <img src="images/icon.png" width="128" alt="4DJ">
</p>

<h1 align="center">4DJ</h1>

<p align="center">
  Software per DJ per macOS, Windows, Linux, iPhone e iPad (Android in arrivo)<br>
  <a href="README.md">English</a> · <b>Italiano</b> · <a href="https://github.com/kikoz85/4dj/releases/latest"><b>Scarica</b></a>
</p>

<p align="center">
  <a href="https://github.com/kikoz85/4dj/releases/latest"><img src="https://img.shields.io/github/v/release/kikoz85/4dj?label=download&color=D4A64A" alt="Download"></a>
  <a href="https://apps.apple.com/app/4dj/id6830381237"><img src="https://img.shields.io/badge/App%20Store-Mac%2C%20iPhone%20%26%20iPad-0D96F6?logo=apple&logoColor=white" alt="Scarica dall'App Store"></a>
  <a href="https://snapcraft.io/4dj-mixer"><img src="https://img.shields.io/badge/Snap%20Store-Linux-E95420?logo=snapcraft&logoColor=white" alt="Scarica dallo Snap Store"></a>
  <a href="https://apps.microsoft.com/detail/9P5BWS6LM4BB"><img src="https://img.shields.io/badge/Microsoft%20Store-scarica-0078D4?logo=microsoft&logoColor=white" alt="Scarica dal Microsoft Store"></a>
  <a href="https://www.enricofanucchi.com/it/app/4dj?utm_source=github&utm_campaign=4dj"><img src="https://img.shields.io/badge/website-enricofanucchi.com-F7941D" alt="Sito"></a>
  <a href="https://github.com/sponsors/kikoz85"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?logo=githubsponsors&logoColor=white" alt="Sostieni 4DJ su GitHub"></a>
</p>

![4DJ: due deck in sync, il mixer, le unità FX e il browser](images/main.png)

![Lo stesso con l'aspetto Day](images/main-day.png)

4DJ ha la disposizione che i DJ conoscono già: deck, mixer, effetti e browser dove te li aspetti, così puoi mixare subito. E va oltre: stem creati sul tuo computer, transizioni che restano in tonalità e a tempo, un tablet come secondo schermo e controller che si mappano da soli.

## Indice

- [Scarica e installa](#scarica-e-installa)
- [Requisiti di sistema](#requisiti-di-sistema)
- [Cosa fa 4DJ](#cosa-fa-4dj)
- [Screenshot](#screenshot)
- [Kontrol S2 MK3](#kontrol-s2-mk3)
- [Tastiera](#tastiera)
- [Aggiornamenti](#aggiornamenti)
- [Sostieni 4DJ](#sostieni-4dj)
- [Domande](#domande)

## Scarica e installa

Scarica l'installer per il tuo sistema dall'[ultima release](https://github.com/kikoz85/4dj/releases/latest).

| Sistema | File | Installazione |
|---|---|---|
| macOS 13.4 o successivo (Apple Silicon e Intel) | [Mac App Store](https://apps.apple.com/app/4dj/id6830381237) | Installa **4DJ** dal Mac App Store: è gratis, e l'App Store lo tiene aggiornato. |
| macOS 13.4 o successivo (Apple Silicon e Intel) | `4DJ-<versione>-macOS.dmg` | Apri il DMG e trascina 4DJ in Applicazioni. L'app è firmata e notarizzata da Apple: si apre come tutte le altre. |
| iPhone e iPad, iOS/iPadOS 16 o successivo | [App Store](https://apps.apple.com/app/4dj/id6830381237) | Installa **4DJ** dall'App Store: è gratis, e l'App Store lo tiene aggiornato. |
| Windows 10/11, x64 o ARM64 | [Microsoft Store](https://apps.microsoft.com/detail/9P5BWS6LM4BB) | Installa **4DJ - DJ Mixer** dallo Store: nessun avviso, e lo Store lo tiene aggiornato. |
| Windows 10/11, x64 o ARM64 | `4DJ-<versione>-windows-x64.msi` o `-arm64.msi` | Avvia l'MSI. Se SmartScreen lo blocca, scegli **Ulteriori informazioni → Esegui comunque**. |
| Linux x64 o ARM64, qualsiasi distribuzione con snapd | [Snap Store](https://snapcraft.io/4dj-mixer) | Installa **4DJ** dallo Snap Store, oppure `sudo snap install 4dj-mixer`: lo Snap Store lo tiene aggiornato. Per schede audio, MIDI e console: `sudo snap connect 4dj-mixer:alsa` e `sudo snap connect 4dj-mixer:raw-usb`. |
| Linux x64 o ARM64: Debian, Ubuntu, Mint… | `4dj_<versione>_amd64.deb` o `_arm64.deb` | Aprilo con il programma di installazione, oppure `sudo apt install ./4dj_<versione>_amd64.deb` (`_arm64.deb` su ARM). |
| Linux x64 o ARM64: Fedora, openSUSE… | `4dj-<versione>-1.x86_64.rpm` o `.aarch64.rpm` | Aprilo con il programma di installazione, oppure `sudo dnf install ./4dj-<versione>-1.x86_64.rpm` (`.aarch64.rpm` su ARM). |
| Linux x64 o ARM64: qualsiasi distribuzione | `4DJ-<versione>-linux-x86_64.AppImage` o `-aarch64.AppImage` | Rendilo eseguibile (Proprietà → Consenti l'esecuzione) e aprilo. |

Al primo avvio l'**Assistente di configurazione** chiede tre cose: la scheda audio, le cartelle della tua musica e quanti deck vuoi. Vieni da un'altra app per DJ? **Importa collezione…** nel browser (rekordbox, anche direttamente da una chiavetta USB esportata per i CDJ, Serato, VirtualDJ o collection.nml) porta le tue tracce con BPM, tonalità, beatgrid (anche dinamiche), hotcue e memory cue con i loro colori, valutazioni e playlist. I file vengono solo letti, mai modificati.

## Requisiti di sistema

| | Minimi | Consigliati |
|---|---|---|
| **macOS** | macOS 13.4, Intel o Apple Silicon, 8 GB di RAM | Apple Silicon (M1 o successivo), 16 GB di RAM |
| **Windows** | Windows 10 a 64 bit (x64 o ARM64), CPU dual-core, 8 GB di RAM | Windows 11, CPU quad-core (Intel Core i5 di 8ª generazione / Ryzen 5 o superiore), 16 GB di RAM |
| **Linux** | 64 bit (x64 o ARM64) con glibc 2.35: Ubuntu 22.04, Debian 12, Fedora 36 o successivi; GTK 3, PipeWire o ALSA; CPU quad-core, 8 GB di RAM | Ubuntu 24.04, Debian 13, Fedora 39 o successivi (necessari per StemX); PipeWire; 16 GB di RAM |
| **iPhone / iPad** | iOS o iPadOS 16 | iPad con M1 o successivo |

Per tutti i sistemi:

- **Disco:** circa 1 GB per 4DJ e il modello StemX, più circa 13 MB per ogni minuto di musica separata in stem. Un SSD carica le tracce più in fretta.
- **Audio:** va bene qualsiasi scheda audio. Per ascoltare in cuffia la traccia successiva serve una scheda con 4 uscite o un controller DJ con scheda audio integrata (come la Kontrol S2 MK3).
- **Schermo:** 1280 × 800 o più grande.
- **StemX** lavora sul processore ed è il compito più pesante: su un PC a basso consumo (come un Intel N95) una traccia richiede qualche minuto; puoi preparare gli stem in anticipo dal browser.

## Cosa fa 4DJ

### Deck
- 2 o 4 deck. Play, CUE (tenuto: anteprima, come un CDJ), 8 hotcue per traccia, loop da 1/2 a 32 battute, beatjump, Slip mode e reverse.
- Tempo fader con key lock, manopola KEY per ±12 semitoni, e SYNC (Beat Sync o Tempo Sync).
- Scratch e nudge trascinando la waveform. Waveform a colori con zoom (anche collegato tra i deck), overview, segni di cue e loop colorati, e avviso prima della fine della traccia. Le tracce con il tempo che cambia mantengono la loro **beatgrid dinamica**.
- Un **phase meter** sopra ogni waveform mostra quanto le battute sono lontane da quelle dell'altro deck: mixando a mano, tieni la barra al centro (diventa verde quando sono a tempo).

### StemX: stem sul tuo computer
- Divide qualsiasi traccia in **batteria, basso, altro e voce**, senza mandare nulla online.
- Seleziona le tracce nel browser e scegli **Prepare Stems**. Ogni traccia si fa una volta sola; mentre un deck suona il lavoro aspetta, così il set non rallenta mai.
- Sul deck ogni stem ha volume, mute, filtro e il suo interruttore FX. **ACAP** lascia solo la voce, **INST** la toglie.

### SmartSync e Key Morphing
- **SMART SYNC** rende il prossimo crossfade armonico e a tempo: tonalità e tempo scorrono insieme e la traccia nuova finisce nella sua tonalità e nel suo tempo.
- **SMART** nel browser ordina le tracce per quanto si mixano bene con quella in play.

### Mixer ed effetti
- EQ a tre bande e filtro in stile club. Crossfader con curva, auto crossfade, cue mix in cuffia.
- **Secondo dispositivo**: il master (o le cuffie) può suonare anche su un altro dispositivo audio, ad esempio il master su una cassa Bluetooth mentre le cuffie restano sulla console (Impostazioni → Audio → Instradamento uscite).
- Due unità FX con 19 effetti (delay, riverberi, flanger, phaser, gater, beatmasher e altri), Insert o Post Fader.
- Mixer FX: la manopola del filtro può diventare un effetto. Il **Maximizer** alza il volume del master senza distorcere.

### Libreria e browser
- Track Collection, playlist, History, cartelle di musica e un **Explorer** per tutte le cartelle e i dischi del computer.
- Ricerca istantanea, ordinamento, valutazioni, selezione multipla, tonalità in Camelot, Open Key o notazione musicale, colorate in base a quanto si mixano.
- Le **Smart Playlist** si riempiono da sole seguendo delle regole: BPM 124–128, Key 8A o le key che si mixano con essa, 4 stelle o più, genere, aggiunti negli ultimi 30 giorni, mai suonati… con il conteggio dei brani che si aggiorna mentre le scrivi.
- **Importa collezione…** porta la tua collezione da **rekordbox** (una chiavetta USB esportata per i CDJ si legge così com'è, senza XML; oppure l'esportazione XML: File > Esporta collezione in formato xml), **Serato** (le cartelle `_Serato_` in Musica e sui dischi: crate e Smart Crate, più hotcue con i loro colori, loop e beatgrid dai file, anche da file preparati con versioni vecchie), **VirtualDJ** (database.xml e le sue playlist) e dai file **collection.nml**. I file vengono solo letti; i brani già presenti in 4DJ vengono aggiornati, non duplicati; le playlist finiscono in una cartella con il nome dell'app.
- I tuoi file audio non vengono mai modificati.

### Set sicuri
- **Dopo una chiusura imprevista** (un crash, un'interruzione di corrente) i deck tornano con gli stessi brani, nello stesso punto, con i loro loop, il tempo e il key lock, in pausa: premi PLAY quando sei pronto.
- **Controlla tracce…** su una playlist o sull'intera collezione trova prima della serata i brani mancanti, illeggibili o non analizzati, e li sistema: trova i file spostati, analizza ora, rimuovi dalla playlist.
- **I file spostati vengono ritrovati**: un brano spostato in un'altra cartella, o un disco che torna con un'altra lettera o un altro nome, viene ritrovato da solo (anche quando lo carichi su un deck); cue, beatgrid, valutazione e playlist restano con il brano.

### Registrazione, microfono e loop
- **Audio Recorder** con gain, meter e CUT, in WAV a 24 bit. Registra il master o un ingresso esterno.
- **Microfono** con talkover (la musica si abbassa mentre parli) e ingresso **Aux**.
- **Loop Recorder**: registra da 4 a 32 battute del master, del cue, del microfono o dell'aux, poi overdub, undo e redo.

### Ingressi, timecode e sync
- Deck **Live Input**: un giradischi o un CDJ attraverso EQ, filtro, FX e fader di un deck.
- **Timecode**: vinili o CD di controllo (portante a 1 kHz, 2 kHz, vinile a 2,5 kHz o CD a 3 kHz) muovono la traccia. In **modalità assoluta** (dischi e CD a 1 kHz, dischi a 2 kHz) appoggiando la puntina la traccia va nello stesso punto. Pitch stabile con qualunque buffer audio, e un avviso quando il segnale di un deck sembra un altro supporto.
- **MIDI clock** in uscita verso drum machine e altri strumenti, o in ingresso per seguirli.

### Console e tablet
- La **Kontrol S2 MK3** funziona in modo nativo: vedi sotto. Anche **Kontrol S2 MK1, S2 MK2, S3, S4 MK2 e S4 MK3** funzionano in modo nativo, in Beta: una verifica di due minuti in **Impostazioni → Console** conferma ogni controllo e luce sulla tua console e corregge ciò che è diverso.
- **Più di 110 console MIDI** vengono riconosciute appena collegate e funzionano subito, controlli e luci. Ognuna è in Beta finché non la verifichi: una verifica di due minuti in **Impostazioni → Console** conferma ogni controllo e luce e corregge ciò che è diverso; dopo non è più in Beta.
  - **Pioneer DJ**: DDJ-200, DDJ-400, DDJ-800, DDJ-1000, DDJ-FLX2, DDJ-FLX4, DDJ-FLX6, DDJ-FLX10, DDJ-GRV6, DDJ-REV1, DDJ-REV5, DDJ-REV7, DDJ-RB, DDJ-RR, DDJ-RZ, DDJ-RZX, DDJ-SB, DDJ-SB2, DDJ-SB3, DDJ-SX, DDJ-SX3, DDJ-SZ
  - **Hercules**: DJControl Inpulse 200, 300 e 500, Starlight, Compact, MIX, Jogvision, Instinct, AIR, MP3, MP3 e2 / MP3 LE / Glow, Steel; DJ Console RMX, RMX2, Mk2, Mk4, 4-Mx
  - **Numark**: Mixtrack, Mixtrack Pro, Mixtrack (Pro) II, Mixtrack (Pro) 3, Mixtrack Platinum, Mixtrack Platinum FX, Mixtrack Pro FX, Party Mix, DJ2Go, DJ2GO2 Touch, NS4FX, NS6II, NS7, N4, Mixstream Pro, Omni Control, Total Control, iDJ Live II
  - **Denon DJ**: MC3000, MC4000, MC6000MK2, MC7000
  - **Reloop**: Mixage, Beatmix 2/4 MK2, Terminal Mix 2/4, Beatpad, Jockey 3 Master Edition, Digital Jockey 2
  - **Behringer**: CMD STUDIO 4a, CMD Micro, CMD MM-1, BCD2000, BCD3000
  - **Vestax**: VCI-100, VCI-100MKII, VCI-300, VCI-400, Typhoon, Spin
  - **Korg**: KAOSS DJ, nanoKONTROL2, nanoPAD2 · **Novation**: Launchpad MK2, Launchpad Mini MK3 · **Akai**: LPD8 · **Allen & Heath**: Xone:K2 · **DJ TechTools**: MIDI Fighter Twister, MIDI Fighter Spectra
  - **Altre**: Roland DJ-505, Stanton DJC.4, ION Discover DJ e Discover DJ Pro, MixVibes U-Mix Control 2 e Pro 2, Gemini FirstMix, DJ-Tech i-Mix Reload, DJ-Tech DJM-101 e Mixer One, Kontrol DJ KDJ500, M-Audio X-Session Pro, Evolution X-Session, Faderfox DJ2, M-Vave SMC-Mixer
- Funzionano anche i **lettori CD e media**, un deck ciascuno: il primo collegato è il deck A, il successivo il deck B (Pioneer DJ CDJ-350, CDJ-850 e CDJ-2000, Denon DJ DN-SC2000 e DN-HS5500, Gemini CDMP-7000, American Audio Radius 2000, DJ-Tech CDJ-101).
- Anche il mixer **Kontrol Z1** e la **Kontrol F1** funzionano in modo nativo (macOS, Windows, Linux, Android), in Beta.
- **Qualsiasi altra console** si configura con una procedura guidata: un disegno mostra il controllo da toccare, tu lo tocchi sulla console; il deck destro si ricava dal sinistro, poi le luci. Niente da scrivere.
- **Importa mappatura (.tsi)**: una mappatura fatta in un'altra app DJ funziona in 4DJ, controlli e luci.
- **Prova console** registra cosa invia una console e salva un rapporto da condividere se qualcosa non va. La regolazione a mano resta in **Advanced Mapping**.
- **RemoteDeck**: un tablet o un telefono sulla stessa rete diventa un secondo schermo e una superficie touch (waveform, hotcue, loop, XY pad per gli effetti).

### Aspetto e impostazioni
- **Day e Night**: due aspetti, scelti con il sole e la luna in alto a destra. Night è nero e oro per le consolle al buio, Day è chiaro per la luce del giorno e i set all'aperto.
- Sui portatili la barra in alto mostra la **batteria**, così durante un set senza corrente sai sempre quanta ne resta.
- I knob mostrano il valore in percentuale mentre si muovono.
- Una schermata di caricamento mostra la versione e ogni parte di 4DJ mentre si carica.
- **iPhone e iPad**: sull'iPad 4DJ ha la disposizione completa del computer, sull'iPhone una disposizione pensata per il telefono. La Kontrol S2 MK3 funziona nella sua modalità MIDI (tieni premuto il tasto FLX sinistro mentre la colleghi).
- **Android** (in arrivo): layout per telefono e tablet per fare un set intero dal dispositivo, con la Kontrol S2 MK3 via USB.
- **Cinque lingue**: English, Italiano, Français, Deutsch ed Español. 4DJ parte nella lingua del sistema (in inglese se è un'altra) e puoi cambiarla in **Impostazioni → Interfaccia → Generale**. Le parole che i DJ usano ovunque (PLAY, CUE, SYNC, LOOP, FX…) restano uguali in ogni lingua.
- **Aiuto** dentro 4DJ (il **?** in alto a destra): ogni funzione spiegata, con la ricerca, nella tua lingua.
- **Un file rotto non ferma mai il set**: un file danneggiato o non audio viene rifiutato, il deck lampeggia di rosso con **CANNOT LOAD** e il nome del file, e la musica continua.
- Impostazioni complete, con **Esporta / Importa** di tutte le impostazioni e **Ripristina predefiniti**.

## Screenshot

| | |
|---|---|
| ![Stem sul deck B](images/stems.png) | ![Loop Recorder e Audio Recorder](images/recorders.png) |
| **StemX**: il deck B come batteria, basso, altro e voce. | **Loop Recorder** e **Audio Recorder** negli spazi FX, si cambiano con le loro tab. |
| ![Mixer FX](images/settings-mixer-fx.png) | ![Effects](images/settings-effects.png) |
| **Mixer FX**: gli effetti dei tasti FX SELECT della S2 MK3. | **Effects**: routing e gli effetti offerti nei menu. |
| ![Console](images/settings-consoles.png) | ![Configurazione console](images/console-setup.png) |
| **Console**: cosa è collegato e se è pronto, importazione, prova. | **Configurazione console**: tocca il controllo che il disegno indica. |
| ![Input Routing](images/settings-input-routing.png) | ![Timecode](images/settings-timecode.png) |
| **Input Routing**: microfono e aux con i meter, talkover. | **Timecode**: ogni deck suona la sua traccia, un vinile timecode o il suo ingresso. |
| ![Mix Recorder](images/settings-mix-recorder.png) | ![Analysis](images/settings-analysis.png) |
| **Mix Recorder**: sorgente, cartella, nome dei file, dimensione. | **Analysis**: range dei BPM, cue automatico, notazione delle tonalità, cartella degli stem. |
| ![Updates](images/settings-updates.png) | |
| **Updates**: controllo automatico e Check for Updates. | |

## Kontrol S2 MK3

Collegala e 4DJ la usa subito, scheda audio compresa (master e cuffie), su macOS, Windows e Linux. 4DJ parte da come è impostata la console: fader, EQ, gain, filtro, crossfader e volume vengono letti quando si collega, così un fader abbassato o i bassi al massimo lasciati sulla console si ritrovano uguali sullo schermo. Quando chiudi 4DJ, le luci della console si spengono. Su Windows e Linux 4DJ usa la sua scheda in modalità a bassa latenza: circa 7 ms su Windows, circa 8 ms su Linux (16 ms dove il sistema non dà la priorità real-time all'audio, così non ci sono interruzioni).

Su Linux il .deb e l'.rpm danno a 4DJ l'accesso alla console già durante l'installazione: non c'è altro da fare. Con l'AppImage, la prima volta che colleghi la console 4DJ chiede di abilitarla: scegli **Enable** e inserisci la password una volta. Con la Snap collega una volta `alsa` e `raw-usb` (vedi Scarica e installa); per le console HID, come la S2 MK3, 4DJ mostra il comando da digitare quando la colleghi.

| Controllo | In 4DJ |
|---|---|
| PLAY, CUE, SYNC, KEYLOCK | Come scritto sulla console (SHIFT + CUE: torna all'inizio; SHIFT + SYNC: master; SHIFT + KEYLOCK: range del tempo) |
| FLX, REV | Slip mode; reverse finché tenuto |
| Jog | Sopra: scratch. Bordo: nudge. SHIFT: ricerca veloce |
| Pad | HOTCUES, SHIFT + HOTCUES = loop, SAMPLES = Sample Deck, SHIFT + SAMPLES = stem |
| BROWSE | Gira per scegliere, premi per caricare |
| MOVE | Beatjump |
| LOOP | Gira: ridimensiona il loop attivo o sceglie la misura del prossimo. Premi: loop acceso/spento |
| FX SELECT 1–4 | FX 1: filtro acceso/spento. FX 2–4: l'effetto scelto in Impostazioni → Mixer FX |
| MIC | Microfono acceso/spento, con talkover |
| QUANT | Quantizzazione |
| Mixer | Gain, EQ, filtro, fader, crossfader, cuffie, VU meter |

## Tastiera

| Tasti (deck A / deck B) | Funzione |
|---|---|
| Q / P | CUE (tenuto: anteprima) |
| W / O | Play / pausa |
| E / I | SYNC |
| 1 2 3 4 / 7 8 9 0 | Hotcue 1–4 |
| D / J | Loop acceso / spento |
| ← → | Crossfader |
| ↑ ↓ | Traccia precedente / successiva nel browser |
| Shift ← / Shift → | Carica la traccia selezionata sul deck A / B |
| ⌘F | Cerca |
| ⌘1 – ⌘4 | Layout: Essential, Mixer, Extended, Browser |

Su Windows e Linux ⌘ è Ctrl. In 4DJ premi **?** per l'elenco completo.

## Aggiornamenti

4DJ cerca una nuova release a ogni avvio e ogni poche ore; quando ce n'è una, in alto compare **UPDATE** finché non la installi. In **Impostazioni → Interfaccia → Aggiornamenti** puoi spegnere il controllo automatico, oppure usare **Cerca aggiornamenti** quando vuoi. **Scarica e installa** scarica l'installer per il tuo sistema e lo apre: non viene installato nulla senza di te. Se hai installato 4DJ dal Microsoft Store, dall'App Store o dallo Snap Store, gli aggiornamenti arrivano dallo Store.

## Sostieni 4DJ

4DJ è gratuito e sviluppato nel tempo libero. Se ti è utile, puoi sostenerne lo sviluppo con **[GitHub Sponsors](https://github.com/sponsors/kikoz85)** (il pulsante **Sponsor** è anche in cima a questa pagina e nell'app, in **Impostazioni → Interfaccia → Generale** e **Info**) oppure dalla pagina [Sostienimi](https://www.enricofanucchi.com/it/sostienimi?utm_source=github&utm_campaign=4dj) del sito. Le donazioni hanno pagato la firma dell'app per macOS e pagheranno quella dell'installer per Windows, così anche Windows smetterà di chiedere conferma al primo avvio, e il tempo per le prossime versioni. Anche una ⭐ al repository aiuta.

## Domande

**Dove sono le mie impostazioni?** In 4DJ. **Impostazioni → Esporta…** le salva in un file, per un backup o un altro computer; **Importa…** le riporta.

**4DJ modifica i miei file musicali?** No. BPM, tonalità, griglie, cue e valutazioni restano nella libreria di 4DJ.

**Su Windows, perché le altre app non suonano sulla scheda della console?** Per la latenza più bassa 4DJ prende la scheda della Kontrol S2 MK3 tutta per sé (modalità esclusiva). Le altre app tornano a suonare quando chiudi 4DJ; in **Impostazioni → Audio → Dispositivi** puoi spegnere la modalità esclusiva (latenza più alta).

**Dove sono le mie registrazioni?** In Musica/4DJ Recordings, o nella cartella scelta in **Impostazioni → Registrazione → Mix Recorder**.

**Posso portare la collezione da un'altra app per DJ?** Sì: **Importa collezione…** nel browser legge rekordbox (chiavette USB esportate per i CDJ, o l'esportazione XML), Serato, VirtualDJ e i file collection.nml, con BPM, tonalità, beatgrid, hotcue e memory cue con i loro colori, valutazioni e playlist. I file vengono solo letti, mai modificati.

---

Copyright © 2026 Enrico Fanucchi. Tutti i diritti riservati. Componenti di terze parti: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Kontrol S2 MK3 è un prodotto di Native Instruments GmbH; gli altri nomi sono marchi dei rispettivi proprietari. 4DJ è un software indipendente, non affiliato né approvato da loro.
