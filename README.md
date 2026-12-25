# 🗝️ Kingdom Hearts II Vocalia's Saga 🗝️
Benvenuti nella repository ufficiale della mod di doppiaggio e adattamento in italiano per Kingdom Hearts II Final Mix, interamente realizzata da Vocalia Studios.

Questo progetto nasce dalla nostra passione per la saga con l'obiettivo di offrire un'esperienza di gioco completamente localizzata nella nostra lingua, combinando un adattamento fedele all'opera originale con un doppiaggio professionale di alta qualità.

## 🌟 Caratteristiche
- **Doppiaggio integrale:** Tutte le scene d'intermezzo e i dialoghi di gioco saranno completamente in italiano
- **Adattamento dei testi:** Traduzione e revisione adattata di tutti i testi di gioco, dei menu e dei sottotitoli
- **Integrazione audio:** Le tracce audio sono state bilanciate e sincronizzate con il labiale e le animazioni dei persoanggi
- **Compatibilità:** La mod è progettata per integrarsi con le versioni PC Steam ed Epic Games di Kingdom Hearts II Final Mix

## 🗝️ Stato del progetto
Kingdom Hearts II Vocalia's Saga è un progetto in evoluzione, e abbiamo deciso di rilasciare la mod ad episodi, senza aspettare che sia completa al 100%.
La versione 0.4 attualmente disponibile include i seguenti mondi:
- Crepuscopoli (Prologo)
- La Torre Misteriosa
- La Fortezza Oscura (1a visita)
- La Terra dei Dragoni (1a visita)
- Il Castello della Bestia (1a visita)
- La Fortezza Oscura (2a visita)
- Il Bosco dei 100 Acri (1a visita)
- Il Monte Olimpo (1a visita)
- Il Castello Disney
- Il Fiume senza tempo
- Port Royal (1a visita)
- Agrabah (1a visita)
- La Città di Halloween (1a visita)
Rilasceremo i nuovi mondi con cadenza regolare fino a che il gioco non sarà completamente adattato in italiano.
Seguite i nostri profili social per rimanere sempre aggiornati sullo stato dei lavori.

## 🛠️ Installazione
Questa mod è stata sviluppata per integrarsi perfettamente con l'ecosistema **OpenKH Mods Manager**.
Affinché OpenKH Mods Manager possa leggere e compilare la mod correttamente è necessario seguire questi passaggi:
- Scaricare ed installare l'ultima versione di [OpenKH Mods Manager](https://github.com/OpenKH/OpenKh/releases) cliccando su `openkh.zip`
- Seguire la [procedura guidata](https://openkh.dev/tool/GUI.ModsManager/#intro-to-mod-manager) indicando il percorso in cui è installata la vostra versione del gioco, che servirà come base per applicare la mod
Una volta configurato correttamente OpenKh, è possibile installare la mod sia tramite GitHub che tramite Nexus Mods.

### Requisiti
Per utilizzare questa mod è necessario avere una copia originale installata di Kingdom Hearts II Final Mix.

### GitHub (aggiornamenti automatici)
- Fare clic nel menu in alto su "**Mods > Install a new mod**" o sul "**+**" verde al centro della schermata ed inserire il testo **FriendsAreMyPower94/KH2_Vocalias_Saga** nel box "**Add a new mod from GitHub**" e premere il tasto **Install**
- Fare clic sul pulsante "**Build and Run**" nel menu in alto per compilare la mod e avviare il gioco

### Nexus Mods (aggiornamenti manuali)
- Scaricare il file `KH2_Vocalias_Saga.zip` dalla pagina di Nexus Mods.
- Fare clic nel menu in alto su "**Mods > Install a new mod**" o sul "**+**" verde al centro della schermata e selezionare il file `.zip` scaricato precedentemente (oppure su può semplicemente trascinare il file `KH2_Vocalias_Saga.zip` nella finestra del programma)
- Fare clic sul pulsante "**Build and Run**" nel menu in alto per compilare la mod e avviare il gioco


### Video
All'interno del gioco sono presenti anche dei file in formato video, come l'opening e l'ending, che devono essere sostituiti a quelli originali.
Scaricare tutti i **video in italiano** da [questo link](https://drive.google.com/file/d/1VTsbUI5w4If7eDh_J2SqAEijMtrYl2qv/view?usp=sharing) e sovrascrivere l'intero contenuto della cartella `juefigs` all'interno della cartella d'installazione del gioco; per farlo è sufficiente trascinare l'intera cartella `juefigs` scaricata all'interno della cartella d'installazione del gioco.
Il percorso dovrebbe essere qualcosa di simile a questo:
- **STEAM:** C:\Program Files (x86)\Steam\steamapps\common\KINGDOM HEARTS -HD 1.5+2.5 ReMIX-
- **EPIC GAMES:** C:\Program Files\Epic Games\KH_1.5_2.5

### 🐧 Installazione su Linux / Steam Deck
La procedura per sistemi basati su Linux (incluso SteamOS per Steam Deck) richiede alcuni passaggi manuali aggiuntivi.

#### Parte 1: Configurazione di OpenKH
1.  Segui le istruzioni di installazione standard per Windows/OpenKH, ma con una differenza importante: **non installare gli script del Mod Loader** quando richiesto durante la configurazione.
2.  Installa la mod "Vocalia's Saga" come descritto nella sezione [GitHub](#github-aggiornamenti-automatici) o [Nexus Mods](#nexus-mods-aggiornamenti-manuali).
3.  Avvia il processo di **Build** tramite OpenKH. Questo genererà i file della mod necessari per il passaggio successivo.
4.  Una volta completata la build, apri la cartella dove è installato il gioco e naviga in `Image/dt/`. Al suo interno troverai i file `kh2_first.pkg` e `kh2_first.hed` pronti per essere copiati.

#### Parte 2: Copia manuale dei file
Ora dovrai copiare i file generati e i video nella cartella di gioco. Per farlo, puoi usare una chiavetta USB o un servizio di trasferimento file.

1.  **Su Steam Deck, avvia la Modalità Desktop.**
2.  Apri il file manager e naviga fino alla cartella di installazione del gioco. Per trovarla facilmente da Steam:
    -   Vai alla **Libreria**.
    -   Clicca con il tasto destro su **KINGDOM HEARTS -HD 1.5+2.5 ReMIX-**.
    -   Seleziona **Proprietà > File installati > Sfoglia...**
3.  Copia i seguenti file e cartelle nelle destinazioni specificate all'interno della cartella di gioco:
    -   Copia i file `kh2_first.pkg` e `kh2_first.hed` (generati da OpenKH) nella sottocartella `Image/dt/`.
    -   Copia la cartella `juefigs` (scaricata separatamente) nella cartella principale del gioco, sovrascrivendo quella esistente.
4.  A questo punto, l'installazione è completa! Puoi tornare alla modalità di gioco e avviare Kingdom Hearts II Final Mix.

### FAQ
- Dove metto tutte queste cose che mi avete dato?
Metti in cartelle separate OpenKH, la mod e i video.

- Ho una versione piratata e il gioco non ha le scritte italiane!
Per quanto noi di Vocalia Studios non supportiamo in alcun modo la pirateria e riteniamo che la mod debba essere installa solo sulle versioni originali e regolarmente acquistate del gioco, abbiamo effettutato dei test di compatibilità anche con alcune versioni pirata del gioco.
In questo caso, dopo aver installato la mod come da guida, è importante forzare la lingua italiana nel file di configurazione del gioco.
Cerca quindi il "epic_emu.ini" (se hai la versione EPIC GAMES) o "config.user.ini" (se hai la versione STEAM) nella cartella di gioco e trova la sezione con la lingua del gioco; cambiala in "it" (per EPIC GAMES) o "italian" (per STEAM) e salva il file.

- Le voci sono inglesi anche se ho fatto tutto!
Reinstalla OpenKH e posizionale nella cartella "Download"; alle volte un posizionamento errato può creare conflitti con la mod.

- Devo modificare il nome di qualche file?
No, nope, nada, proprio no.

- Devo impostare qualcosa nel computer o nel gioco?
Non serve! Se però vuoi condividere il gioco su Discord disattiva "Windows Sonic for Headphones" nelle Impostazioni audio del PC, altrimenti potrebbero non sentirsi le voci nella condivisione schermo!


## 💬 Community e Supporto
Questa mod, proprio come Vocalia Studios, è un progetto in continua evoluzione.

Nonostante l'impegno dedicato al controllo della qualità, potrebbero essere presenti bug, errori di traduzione, problemi di sincronizzazione, imperfezioni nel doppiaggio o altri difetti tecnici.

Se mai doveste riscontrarne qualcuno, non esistate a segnalarcelo! Ogni feedback sarà prezioso e ci aiuterà a migliorare ulteriormente l'esperienza di gioco.

Rilasceremo aggiornamenti costanti per correggere i problemi riscontrati, rifinire ogni aspetto della mod e renderla, versione dopo versione, sempre più completa e curata.

Grazie per il supporto e... godetevi la nostra piccola impresa!

**— Il Team Vocalia Studios —**


Inoltre, vi invitiamo a unirvi ai nostri canali social per seguire tutti gli aggiornamenti sul progetto:
- Instagram: [vocaliastudios](https://www.instagram.com/vocaliastudios/) - [friendsaremypower94](https://www.instagram.com/friendsaremypower94/)
- YouTube: [𝐕𝐎𝐂𝐀𝐋𝐈𝐀 𝑺𝒕𝒖𝒅𝒊𝒐𝒔](https://www.youtube.com/@vocaliastudio) - [FriendsAreMyPower94](https://www.youtube.com/@FriendsAreMyPower94)

## 👥 Crediti
Questo progetto è stato reso possibile grazie al lavoro del team di Vocalia Studios e a tutti i doppiatori e adattatori che vi hanno preso parte:
- **Direzione del doppiaggio:** Vocalia Studios
- **Adattamento:** Vocalia Studios, FriendsAreMyPower94
- **Editing audio:** Vocalia Studios
- **Modding:** FriendsAreMyPower94
- **Cast:** [In aggiornamento]

### Crediti Extra
- **Linux:** SavT

**Nota bene:** Non è consentito in alcun modo il riutilizzo, totale o parziale, del codice o dei file presenti in questo repository. Tutto il materiale contenuto è prodotto e di proprietà di Vocalia Studios.

Kingdom Hearts è un marchio registrato di Disney e Square Enix. Questa mod non è a scopo di lucro ed è stata creata dai fan per i fan.