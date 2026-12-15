# Lezione 5.1 – Il livello software: dal sorgente all'eseguibile

*Architettura degli Elaboratori e Laboratorio · Canale A–E · Dispensa basata sulle slide del Prof. Francesco Rundo, approfondita con il testo di Hamacher, Vranesic, Zaky e Manjikian, "Introduzione all'architettura dei calcolatori" (Cap. 4).*

---

## Introduzione: come si programma un calcolatore?

Prima di descrivere i singoli strumenti, conviene avere chiara una cosa fondamentale: il processore non capisce il C, il C++ né tantomeno il Python. Il processore esegue esclusivamente **codice macchina**, cioè sequenze di bit che codificano le istruzioni della sua **ISA** (*Instruction Set Architecture*), l'insieme delle istruzioni che quel particolare processore sa eseguire. Ogni istruzione macchina è una parola binaria i cui campi identificano l'operazione da fare (il *codice operativo*) e gli operandi coinvolti (registri, indirizzi, costanti).

Programmare direttamente in binario sarebbe impraticabile: per questo esiste il **linguaggio assemblativo (assembly)**, che rappresenta ogni istruzione macchina con un nome simbolico facilmente memorizzabile, detto *mnemonico* (per esempio `Add`, `Load`, `Subtract`), accompagnato da operandi leggibili (nomi di registri, etichette, numeri). La corrispondenza è normalmente di una riga assembly per una istruzione macchina: per questo si dice che l'assembly è un linguaggio *di basso livello*, cioè molto vicino alla macchina.

Il programma che traduce l'assembly in codice macchina binario si chiama **assemblatore** (*assembler*). Ma anche l'assembly resta scomodo per scrivere programmi grandi: manca l'espressività delle strutture di controllo evolute, delle funzioni, dei tipi di dato. I **linguaggi ad alto livello** (C, C++, Java e simili) sono più espressivi e, aspetto cruciale, indipendenti dalla ISA: lo stesso programma C può essere compilato per processori molto diversi. Il prezzo da pagare è che una singola riga di alto livello, una volta tradotta, può generare molte istruzioni macchina.

La traduzione dall'alto livello verso il codice macchina può avvenire in due modi. Il **compilatore** traduce il codice sorgente in assembly (o direttamente in codice oggetto) *prima* dell'esecuzione, una volta per tutte. Un **interprete**, invece, legge, traduce ed esegue il programma *durante* l'esecuzione, istruzione dopo istruzione: è il caso tipico di Python. La differenza ha conseguenze pratiche importanti: un programma compilato è in genere più veloce (la traduzione è già fatta), mentre un programma interpretato è più flessibile e portabile (serve solo l'interprete sulla macchina di destinazione).

Un'ultima precisazione: quando il codice macchina viene riletto e tradotto *all'indietro* in assembly per essere studiato, si parla di **disassemblazione**. È un'operazione molto usata in fase di analisi e di debug, e la incontreremo di nuovo con lo strumento `objdump`.

## 1. Dal sorgente all'eseguibile: la catena di generazione di un programma

Tra il file che scriviamo con l'editore di testi (il *file sorgente*) e il programma che il processore può effettivamente eseguire c'è una vera e propria catena di lavorazione, formata da quattro strumenti che si passano il lavoro in sequenza. È utile descriverli ciascuno con il proprio ingresso e la propria uscita, perché è proprio così che si concatenano.

### 1.1 Compilatore

Il compilatore riceve in ingresso il **file sorgente ad alto livello** (per esempio un `.c`) e produce in uscita un **file assembly** (`.s`) oppure, direttamente, un file oggetto. Il suo compito è tradurre cicli, espressioni e chiamate di funzione in sequenze di istruzioni della ISA di destinazione. Nel farlo prende decisioni che nel linguaggio assemblativo spetterebbero al programmatore: quali registri usare per le variabili, come gestire lo stack, come riordinare le operazioni per andare più veloce (lo vedremo meglio nella sezione 4).

### 1.2 Assemblatore

L'assemblatore riceve in ingresso il **file assembly** — generato dal compilatore o scritto a mano — e produce il **file oggetto** (`.o` su Unix, `.obj` su Windows). Nel fare questo codifica le istruzioni in binario, sostituisce le costanti e le etichette con i loro valori numerici e produce la **tabella dei simboli**, cioè l'elenco dei nomi definiti nel modulo con i relativi valori. L'assemblatore è l'oggetto della sezione 2.

### 1.3 Linker (collegatore)

Un programma reale è quasi mai un unico file: è suddiviso in più moduli tradotti separatamente, più eventuali librerie. Il **linker** riceve in ingresso i **file oggetto** e i **file di libreria**, e produce un unico **programma oggetto eseguibile**. Per farlo deve risolvere i riferimenti tra moduli (i *nomi esterni*: funzioni e variabili usate in un modulo e definite in un altro) e assegnare gli indirizzi definitivi a ogni pezzo di codice e dato: quest'operazione si chiama **rilocazione**. La vedremo in dettaglio nella sezione 3.

### 1.4 Loader (caricatore)

L'eseguibile risiede su disco (memoria secondaria), ma il processore esegue solo istruzioni presenti in memoria principale. Il **loader** è il programma del sistema operativo che riceve in ingresso il **programma eseguibile dal disco** e lo porta in **memoria principale (RAM)**: copia codice e dati, prepara l'ambiente di esecuzione e, infine, "salta" alla prima istruzione, dando il via all'esecuzione. Anche qui entriamo nei dettagli nella sezione 3.

In sintesi, la catena è questa:

```
prog.c ──compilatore──> prog.s ──assemblatore──> prog.o ─┐
util.c ────────────────> util.o ─────────────────────────┤
libreria (libm, ...) ────────────────────────────────────┤
                                                         ▼
                                              linker → prog (eseguibile)
                                                         ▼
                                              loader → RAM → CPU esegue
```

### 1.5 Esempio concreto: la catena con GCC

Su sistemi Unix questa catena si può percorrere passo per passo con la *GNU Compiler Collection* (GCC):

```bash
gcc -S prog.c          # compilazione: prog.c -> prog.s (assembly)
as prog.s -o prog.o    # assemblaggio: prog.s -> prog.o (file oggetto)
gcc -c util.c          # compilazione + assemblaggio: util.c -> util.o
gcc prog.o util.o -lm -o prog   # collegamento (linker) con la libreria matematica libm
./prog                 # il loader del sistema operativo carica ed esegue prog
objdump -d prog.o      # codice macchina disassemblato
nm prog.o              # tabella dei simboli
```

Alcune osservazioni che aiutano a capire cosa accade "sotto il cofano". Il comando `gcc` non è un singolo programma ma un **driver**: quando lo invochi, lui a sua volta chiama nell'ordine giusto il preprocessore (che espande le direttive `#include` e `#define`), il compilatore vero e proprio, l'assemblatore `as` e il linker `ld`. Le opzioni servono soprattutto a fermare la catena a uno stadio intermedio: `-S` si ferma all'assembly, `-c` produce il file oggetto senza collegarlo, `-o` sceglie semplicemente il nome del file di uscita. L'opzione `-lm` dice al linker di cercare i nomi esterni non ancora risolti anche nella libreria `libm`, che contiene le funzioni matematiche come `sqrt`: senza quella, una chiamata a `sqrt` resterebbe un riferimento irrisolto e il collegamento fallirebbe.

Gli ultimi due comandi sono strumenti diagnostici: `objdump -d` mostra il codice macchina di un file oggetto tradotto di nuovo in assembly (appunto, disassemblato), mentre `nm` elenca i simboli definiti nel modulo e quelli esterni che il modulo usa ma non definisce. Sono esattamente le informazioni su cui si basa il lavoro del linker.

## 2. L'assemblatore: dal codice assembly al file oggetto

### 2.1 Cosa fa l'assemblatore

L'assemblatore traduce un file sorgente assembly in un **file oggetto**: codice macchina binario più le informazioni di servizio necessarie al linker (che vedremo tra poco). Per capire il suo lavoro bisogna prima distinguere i due tipi di riga che possono comparire nel sorgente:

- un'**istruzione**, che genera codice macchina: codice operativo più campi degli operandi;
- una **direttiva** (detta anche *pseudo-istruzione*), cioè un comando rivolto all'assemblatore stesso, non al processore: serve per definire costanti, riservare memoria, fissare indirizzi. Le direttive **non producono istruzioni eseguibili**.

I compiti dell'assemblatore sono, in concreto:

1. codificare in binario il codice operativo, i numeri di registro e i modi di indirizzamento;
2. eseguire le direttive di allocazione (come `ORIGIN`, `DATAWORD`, `RESERVE`) e registrare nel file oggetto dimensione e contenuto delle sezioni di codice e dati;
3. sostituire ogni nome definito con `EQU` (*equate*, "equivale a") con il suo valore;
4. sostituire ogni etichetta con un valore numerico: un indirizzo, oppure — nel caso delle destinazioni dei salti — uno spiazzamento relativo al **PC** (*Program Counter*, il registro che contiene l'indirizzo della prossima istruzione da prelevare);
5. segnalare gli errori: mnemonico inesistente, operando non valido, simbolo non definito.

### 2.2 Da una riga assembly ai campi binari

Consideriamo una singola riga del programma d'esempio che vedremo tra poco:

```
LOOP:  Add  R3, R3, R5
```

Il campo `OP` conterrà il codice operativo dell'addizione; `R3, R3, R5` sono i numeri dei tre registri (destinazione, prima sorgente, seconda sorgente). L'etichetta `LOOP`, invece, **non genera nessun bit nell'istruzione**: il suo valore — l'indirizzo di questa istruzione — viene registrato nella tabella dei simboli, così che quando un'altra istruzione (per esempio un salto condizionato) scriverà `LOOP` come operando, l'assemblatore potrà sostituirgli l'indirizzo giusto.

### 2.3 Un programma di esempio completo

Il programma seguente somma quattro numeri presenti in memoria e salva il risultato. Vale la pena studiarlo con attenzione perché contiene tutti gli ingredienti tipici dell'assembly: direttive, istruzioni, etichette, indirizzamento immediato e indiretto, un salto condizionato che forma un ciclo.

```asm
        EQU     N, 4             ; costante: numero di elementi
        ORIGIN  0x1000           ; il codice inizia all'indirizzo 0x1000
START:  Move    R2, #N           ; R2 <- N (contatore)
        Move    R3, #0           ; R3 <- 0 (somma parziale)
        Move    R4, #NUM         ; R4 <- indirizzo del primo elemento
LOOP:   Load    R5, (R4)         ; R5 <- elemento corrente
        Add     R3, R3, R5       ; accumula
        Add     R4, R4, #4       ; elemento successivo (parole da 4 byte)
        Subtract R2, R2, #1      ; decrementa il contatore
        Branch_if_[R2]>0  LOOP   ; ripeti se R2 > 0
        Store   R3, SOMMA        ; salva il risultato
FINE:   Branch  FINE             ; arresto (ciclo infinito)
        ORIGIN  0x2000           ; i dati iniziano all'indirizzo 0x2000
SOMMA:  RESERVE 4                ; riserva 4 byte non inizializzati
NUM:    DATAWORD 3, 7, 1, 9       ; quattro parole inizializzate
        END     START            ; fine del sorgente; punto di ingresso START
```

Rileggiamolo per fasi, per capire il filo logico. Le prime due direttive preparano il terreno: `EQU N, 4` definisce la costante `N` (quanti elementi sommare) e `ORIGIN 0x1000` stabilisce che il codice che segue verrà collocato a partire dall'indirizzo esadecimale `0x1000`. Poi il programma inizializza i suoi tre "attrezzi": `R2` è il contatore che conta quanti elementi restano, `R3` è l'accumulatore della somma (parte da zero), `R4` contiene l'indirizzo dell'elemento corrente. Nota il simbolo `#`: indica un **operando immediato**, cioè un valore scritto direttamente nell'istruzione invece di essere letto dalla memoria.

Il cuore del programma è il ciclo etichettato `LOOP`. L'istruzione `Load R5, (R4)` usa l'**indirizzamento indiretto tramite registro**: le parentesi `(R4)` significano "la locazione di memoria il cui indirizzo è contenuto in R4", così a ogni passata si legge l'elemento successivo. La somma viene accumulata in `R3`, l'indirizzo in `R4` viene avanzato di 4 byte (ogni parola occupa 4 byte, quindi gli elementi del vettore distano 4 byte l'uno dall'altro) e il contatore `R2` viene decrementato. Il salto condizionato `Branch_if_[R2]>0 LOOP` riporta l'esecuzione a `LOOP` finché il contatore non arriva a zero: è la traduzione in assembly del `while` dei linguaggi ad alto livello.

Usciti dal ciclo, il risultato viene salvato con `Store` e il programma termina con `Branch FINE`: un salto a se stesso, cioè un ciclo infinito che "congela" l'esecuzione. Nei sistemi senza sistema operativo questa è una maniera elementare di terminare un programma.

Le direttive della seconda parte definiscono i dati: `ORIGIN 0x2000` colloca la sezione dati all'indirizzo `0x2000`; `RESERVE 4` riserva 4 byte **non inizializzati** per il risultato (l'etichetta `SOMMA` vale quindi `0x2000`); `DATAWORD` inserisce le quattro parole con i loro valori iniziali (l'etichetta `NUM` vale `0x2004`, perché i 4 byte di `SOMMA` vengono prima). Infine `END START` chiude il sorgente e indica che l'esecuzione deve iniziare dall'istruzione etichettata `START`: questa informazione finirà nell'header del file oggetto come **punto di ingresso** (*entry point*).

Le direttive usate, in riassunto: `EQU` definisce una costante; `ORIGIN` fissa l'indirizzo da cui collocare ciò che segue; `RESERVE` riserva byte non inizializzati; `DATAWORD` inserisce parole con valori iniziali; `END` chiude il sorgente indicando il punto di ingresso.

### 2.4 Il contatore di locazione, la tabella dei simboli e i riferimenti in avanti

Per assegnare gli indirizzi l'assemblatore usa un registro logico interno chiamato **contatore di locazione** (*LC, Location Counter*): contiene l'indirizzo che avrà la prossima parola generata. Parte dal valore fissato dall'ultima direttiva `ORIGIN` e aumenta di 4 a ogni istruzione o parola da 32 bit. Ogni volta che incontra un'etichetta o un nome definito con `EQU`, registra nome e valore nella **tabella dei simboli**; ogni uso successivo del nome viene sostituito con il valore memorizzato.

Per il programma d'esempio la tabella dei simboli risulta:

| Simbolo | Valore | Tipo |
|---|---|---|
| `N` | 4 | costante (`EQU`) |
| `START` | 0x1000 | etichetta, codice |
| `LOOP` | 0x100C | etichetta, codice |
| `FINE` | 0x1024 | etichetta, codice |
| `SOMMA` | 0x2000 | etichetta, dati |
| `NUM` | 0x2004 | etichetta, dati |

(si noti che `LOOP` vale `0x100C` perché tra `START` e `LOOP` ci sono tre istruzioni da 4 byte ciascuna: 0x1000 + 12 = 0x100C).

Qui emerge un problema interessante. Un **riferimento in avanti** (*forward reference*) si verifica quando un simbolo viene **usato prima di essere definito** nel sorgente. Nel programma d'esempio accade due volte: l'istruzione `Move R4, #NUM`, che si trova all'indirizzo `0x1008`, usa il nome `NUM`, che verrà definito solo molto più avanti, con la riga `NUM: DATAWORD ...` dopo la direttiva `ORIGIN 0x2000`; e la stessa cosa vale per l'etichetta di destinazione di un salto in avanti. Se l'assemblatore leggesse il sorgente una sola volta, al primo uso di questi simboli il loro valore non sarebbe ancora noto e non potrebbe codificare l'istruzione.

### 2.5 L'assemblatore a due passate

La soluzione standard è organizzare il lavoro in **due passate** (*two-pass assembler*), cioè scandire il sorgente due volte:

1. **Prima passata**: l'assemblatore legge tutto il sorgente solo per costruire la tabella dei simboli. Per ogni riga calcola quanto spazio occuperà (usando il contatore di locazione), registra le etichette con i loro indirizzi e i nomi `EQU` con i loro valori, ma non genera ancora codice.
2. **Seconda passata**: rileggendo il sorgente, questa volta ogni simbolo è già in tabella; l'assemblatore può quindi sostituire ogni nome con il suo valore e generare il codice macchina completo, risolvendo anche tutti i riferimenti in avanti.

Il costo è un doppio scandimento del file; il beneficio è che qualsiasi ordine di definizione e uso dei simboli viene gestito correttamente. È lo stesso schema concettuale che si ritrova in molti altri contesti della traduzione dei linguaggi.

### 2.6 La struttura di un file oggetto

Il file oggetto non contiene solo codice macchina: contiene anche tutte le informazioni che serviranno al linker e al loader. La sua struttura tipica è la seguente:

| Componente | Contenuto |
|---|---|
| **Header** (intestazione) | tipo di file, ISA di destinazione, dimensione delle sezioni, eventuale indirizzo di caricamento e punto di ingresso (la prima istruzione da eseguire) |
| **Sezione codice** (`.text`) | le istruzioni in codice macchina |
| **Sezione dati** (`.data`) | le variabili con valore iniziale (quelle prodotte da `DATAWORD`) |
| **Sezione `.bss`** | lo spazio per i dati non inizializzati (prodotti da `RESERVE`): nel file è registrata solo la dimensione, non il contenuto, che non esiste |
| **Tabella dei simboli** | i simboli definiti ed esportati (visibili agli altri moduli) e i simboli esterni usati ma definiti altrove |
| **Informazioni di rilocazione** | l'elenco delle posizioni del codice che contengono indirizzi da correggere quando il linker sposta il modulo |
| **Informazioni di debug** (facoltative) | la corrispondenza tra istruzioni e righe del sorgente, i nomi delle variabili |

I formati più diffusi per questo tipo di file sono **ELF** (*Executable and Linkable Format*) su Linux, **PE/COFF** (*Portable Executable / Common Object File Format*) su Windows e **Mach-O** su macOS. Il nome ELF dice già molto: è un formato pensato sia per il collegamento sia per l'esecuzione, cioè serve sia al linker sia al loader.

## 3. Linker, librerie e loader

### 3.1 Il linker (collegatore)

Un programma reale viene suddiviso in più file sorgente, o **moduli**, che vengono tradotti separatamente: questo permette a più persone di lavorare in parallelo, permette di ricompilare solo i moduli modificati e permette di riusare codice. Ma c'è un prezzo: quando un modulo chiama un sottoprogramma o usa un dato definito in un altro, l'assemblatore — che vede un solo modulo alla volta — produce un file oggetto **incompleto**, con riferimenti a **nomi esterni** non risolti.

Ogni file oggetto contiene quindi due liste che servono esattamente a questo: la lista dei **nomi esterni usati** (importati, dichiarati per esempio con la direttiva `.extern` nell'assemblatore GNU) e la lista delle **etichette esportate**, cioè rese visibili agli altri moduli (direttiva `.global`). Il **linker** unisce tutti i file oggetto e le librerie, associa ogni nome esterno alla sua definizione e produce un unico **programma oggetto completo**.

Gli errori tipici del collegamento sono due: il *undefined reference* (un simbolo usato ma mai definito in nessun modulo o libreria) e il caso opposto, un simbolo definito in più moduli, che crea ambiguità.

### 3.2 La rilocazione degli indirizzi

C'è un secondo problema che il linker deve risolvere, e che nasce da una scelta comoda ma parziale: l'assemblatore traduce ogni modulo **come se il modulo iniziasse all'indirizzo 0**. Tutti gli indirizzi dentro un file oggetto sono quindi **relativi al modulo**. Ma quando il linker colloca i moduli uno dopo l'altro nello spazio di memoria del programma, assegna a ciascuno un **indirizzo base**, e ogni campo che contiene un indirizzo assoluto va **rilocato**: al valore relativo si somma l'indirizzo base del modulo. Le posizioni da correggere sono proprio quelle elencate nelle *informazioni di rilocazione* del file oggetto, che abbiamo visto nella tabella precedente.

Un esempio numerico rende tutto chiaro. Supponiamo che nel modulo `calc.o` l'etichetta `CICLO` valga `0x010` (indirizzo relativo). Se il linker assegna a `calc.o` l'indirizzo base `0x1100`, l'etichetta diventa `0x1100 + 0x010 = 0x1110`. Allo stesso modo, se il modulo `main` contiene la chiamata `Call MEDIA`, il linker sostituirà il riferimento con l'indirizzo assoluto `0x1100` del sottoprogramma rilocato.

Una precisazione importante: i salti **relativi al PC** all'interno dello stesso modulo **non vanno corretti**. In un salto relativo, infatti, l'istruzione codifica non un indirizzo assoluto ma la distanza tra se stessa e la destinazione; e visto che istruzione e destinazione vengono spostate insieme dal linker, la distanza tra loro non cambia. È un'elegante conseguenza della progettazione delle ISA: i salti relativi rendono il codice "portabile" dentro l'eseguibile, indipendentemente da dove il linker lo colloca.

### 3.3 Le librerie

Molte funzioni — quelle matematiche, l'ingresso/uscita, la gestione delle stringhe — servono a migliaia di programmi diversi. Sarebbe assurdo ricompilarle per ogni progetto: per questo esistono le **librerie**, file che raccogliono più file oggetto con sottoprogrammi di uso comune. Le librerie statiche vengono create con un programma di utilità chiamato **archiver**, per esempio con il comando `ar rcs libcalc.a media.o somma.o` su Unix; il file di libreria contiene anche un **indice dei simboli** definiti da ciascun modulo contenuto, così che il linker possa trovare rapidamente ciò che serve. Quando si invoca il linker si indicano le librerie da usare, per esempio `gcc prog.o -lcalc`: il linker usa l'indice per risolvere i nomi esterni e — dettaglio importante — include nel programma finale **solo i moduli della libreria effettivamente necessari**, non tutta la libreria.

Le librerie si dividono in due grandi famiglie, le cui differenze conviene conoscere bene:

| | **Libreria statica** (`.a` su Unix, `.lib` su Windows) | **Libreria dinamica** (`.so`, *shared object*, su Unix; `.dll`, *dynamic-link library*, su Windows) |
|---|---|---|
| Collegamento | il codice viene **copiato** nell'eseguibile durante il collegamento | nell'eseguibile restano solo **riferimenti**; il codice è caricato dal linker dinamico all'avvio o durante l'esecuzione |
| Eseguibile risultante | autonomo (funziona anche dove la libreria non c'è), ma più grande | più piccolo, ma richiede che la libreria sia presente sul sistema |
| Aggiornamento | per aggiornare la libreria bisogna **ricollegare** il programma | la libreria è aggiornabile **senza ricollegare** i programmi |
| Memoria | ogni programma ha la sua copia | **una sola copia in memoria, condivisa** tra più programmi |

In sintesi: statica significa "incapsulata nell'eseguibile", dinamica significa "caricata al momento e condivisa". Il compromesso è tra autonomia e dimensione da un lato, flessibilità ed efficienza di memoria dall'altro.

### 3.4 Il loader (caricatore)

Ultimo anello della catena. I file sorgente, i file oggetto e gli eseguibili risiedono nella **memoria secondaria** (disco o SSD, *Solid State Drive*), ma il processore preleva istruzioni e operandi solo dalla **memoria principale** (RAM, *Random Access Memory*). Il **loader** è il programma del sistema operativo che, quando l'utente chiede di eseguire un programma:

1. legge dall'**header** del file oggetto la dimensione delle sezioni, l'indirizzo di caricamento e il punto di ingresso;
2. riserva la memoria necessaria, vi copia codice e dati e azzera l'area dei dati non inizializzati;
3. se necessario, esegue un'ulteriore rilocazione degli indirizzi e collega le librerie dinamiche;
4. inizializza lo **SP** (*Stack Pointer*, il puntatore alla cima dello stack) e gli argomenti del programma;
5. salta alla prima istruzione: carica nel **PC** il punto di ingresso.

Da quel momento il programma è in esecuzione. L'immagine del programma in memoria che ne risulta è tipicamente organizzata così: in alto lo **stack**, che contiene i dati delle chiamate (parametri, indirizzi di ritorno, variabili locali), e la **heap**, l'area della memoria allocata dinamicamente; più in basso il codice e i dati statici. Lo stack cresce verso il basso e la heap verso l'alto: così i due possono crescere entrambi senza collidere fino a esaurire lo spazio tra loro.

## 4. Il compilatore e il codice C

### 4.1 Cosa fa (e cosa ci risparmia) il compilatore

Il compilatore traduce un file sorgente ad alto livello in un file assembly (o direttamente in file oggetto) e, nel farlo, segnala gli errori **sintattici** (scritte malformate) e **semantici** (uso di variabili o tipi incoerente). Ma il suo valore va oltre la semplice traduzione: automatizza compiti che in assembly spetterebbero al programmatore, come l'**assegnazione delle variabili ai registri** del processore e la gestione dello stack e delle **aree di attivazione** (*stack frame*: la zona dello stack che contiene i parametri, l'indirizzo di ritorno e le variabili locali di ciascuna chiamata). Quando in C scrivi una funzione che ne richiama un'altra, è il compilatore a generare tutto il codice che salva e ripristina registri, costruisce e distrugge gli stack frame.

Un **compilatore ottimizzante** fa un passo in più: riordina, combina ed elimina istruzioni per ridurre il tempo di esecuzione o la dimensione del codice, **senza cambiare il risultato** del programma. In GCC i livelli di ottimizzazione si selezionano con le opzioni `-O0` (nessuna ottimizzazione, utile per il debug) fino a `-O3` (ottimizzazioni spinte). Un esempio classico: se una variabile usata come contatore di un ciclo viene tenuta in un registro invece che in memoria, le istruzioni `Load`/`Store` ad ogni iterazione spariscono; una `Load` prima del ciclo porta il valore iniziale nel registro e una `Store` dopo il ciclo salva il risultato.

Infine, un dettaglio che diventa cruciale nei progetti reali: un programma ad alto livello può chiamare sottoprogrammi di altri file, anche scritti in assembly o in altri linguaggi, e il linker li collega — **a condizione che tutti rispettino la stessa convenzione di chiamata**. Questa convenzione è definita dall'**ABI** (*Application Binary Interface*) e specifica come si passano i parametri (in quali registri, o sullo stack), quali registri ogni funzione deve preservare e come si usa lo stack. L'ABI è il "contratto" che rende possibile mescolare codice scritto in linguaggi diversi: se lo rispetti, la tua funzione assembly può essere chiamata dal C senza sorprese.

### 4.2 I/O a programma tramite scansione (polling)

Veniamo a un'applicazione concreta che mostra il C "a contatto con l'hardware": leggere caratteri dalla tastiera e mostrarli sullo schermo, senza interruzioni. Il meccanismo si chiama **scansione** o **polling**, e si fonda su un'idea importante: l'**I/O mappato in memoria**. I registri delle interfacce di I/O (*Input/Output*) hanno indirizzi nello **stesso spazio delle locazioni di memoria**: il processore vi accede con le normali istruzioni `Load`/`Store`, e in C con semplici puntatori. Non servono istruzioni speciali: un registro di periferica è, dal punto di vista delle istruzioni, una locazione di memoria particolare.

Ogni dispositivo di questo tipo ha un registro di **dati** (il carattere da leggere o scrivere) e un registro di **stato**, che contiene bit che dicono se il dispositivo è pronto:

| Registro | Indirizzo | Contenuto |
|---|---|---|
| `KBD_DATA` | 0x4000 | carattere ricevuto (8 bit) |
| `KBD_STATUS` | 0x4004 | bit 1 = `KIN` (*Keyboard INput*): vale 1 quando c'è un nuovo carattere |
| `KBD_CONT` | 0x4008 | bit 1 = `KIE` (*Keyboard Interrupt Enable*): abilita le interruzioni della tastiera |
| `DISP_DATA` | 0x4010 | carattere da mostrare (8 bit) |
| `DISP_STATUS` | 0x4014 | bit 2 = `DOUT` (*Display OUTput*): vale 1 quando lo schermo può ricevere un carattere |

Il **polling** consiste nel leggere ciclicamente il bit di stato finché il dispositivo non è pronto: "è arrivato un carattere? no... è arrivato? no... è arrivato? sì!". Il bit `KIN` vale 1 quando la tastiera ha un carattere pronto; il bit `DOUT` vale 1 quando lo schermo può accettarne uno nuovo. Per leggere un singolo bit si usa una **maschera**: una costante con un solo `1` nella posizione del bit da esaminare (per esempio `0x2` per il bit 1, `0x4` per il bit 2). L'operazione di AND bit a bit tra il registro di stato e la maschera dà `0` **se e solo se** quel bit vale `0`: è il modo standard per isolare un bit.

Nel codice C c'è un dettaglio essenziale: il qualificatore **`volatile`**. Scrivendo

```c
#define KBD_STATUS ((volatile char *) 0x4004)
```

si dichiara che il contenuto di quell'indirizzo può cambiare **indipendentemente dal flusso del programma** (è la tastiera a cambiarlo, non una tua istruzione). Senza `volatile`, un compilatore ottimizzante potrebbe "accorgersi" che il valore non viene modificato da nessuna istruzione del programma e sostituire la rilettura continua con una sola lettura — e il polling si fermerebbe per sempre al primo test. `volatile` obbliga il compilatore a rileggere il registro a ogni accesso.

Ecco i due programmi equivalenti a confronto. La versione assembly:

```asm
KBD_DATA    EQU  0x4000
KBD_STATUS  EQU  0x4004      ; bit 1 = KIN
DISP_DATA   EQU  0x4010
DISP_STATUS EQU  0x4014      ; bit 2 = DOUT
        Move   R2, #KBD_DATA   ; R2: tastiera
        Move   R3, #DISP_DATA  ; R3: schermo
CICLO_KBD:
        LoadByte R4, 4(R2)     ; KBD_STATUS
        And    R4, R4, #2      ; isola KIN
        Branch_if_[R4]=0 CICLO_KBD
        LoadByte R5, (R2)      ; carattere
CICLO_DISP:
        LoadByte R4, 4(R3)     ; DISP_STATUS
        And    R4, R4, #4      ; isola DOUT
        Branch_if_[R4]=0 CICLO_DISP
        StoreByte R5, (R3)     ; invia
        Branch CICLO_KBD
```

(`LoadByte`/`StoreByte` leggono e scrivono un byte; l'indirizzo `4(R2)` vale "contenuto di R2 più 4", ed è così che si arriva ai registri di stato, che distano 4 byte da quelli dei dati.)

E la versione C, molto più corta:

```c
#define KBD_DATA    ((volatile char *) 0x4000)
#define KBD_STATUS  ((volatile char *) 0x4004)
#define DISP_DATA   ((volatile char *) 0x4010)
#define DISP_STATUS ((volatile char *) 0x4014)

int main(void)
{
    char ch;
    while (1) {                      /* ciclo senza fine */
        while ((*KBD_STATUS & 0x2) == 0)
            ;                        /* attende KIN = 1 */
        ch = *KBD_DATA;              /* legge il carattere */
        while ((*DISP_STATUS & 0x4) == 0)
            ;                        /* attende DOUT = 1 */
        *DISP_DATA = ch;             /* lo invia allo schermo */
    }
}
```

Il codice C è molto più corto dell'assembly: è il compilatore a gestire i registri del processore. Ma la logica è identica e leggerla in entrambe le versioni è il modo migliore per capire esattamente cosa il compilatore genera a partire dal C.

Il limite del polling è evidente: il processore resta **imprigionato nei cicli di attesa**. Se la tastiera non scrive nulla, il processore continua a testare `KIN` inutilmente, senza poter fare nient'altro. La soluzione è il tema della prossima sottosezione.

### 4.3 I/O tramite interruzioni

Con le **interruzioni** il rapporto si rovescia: il processore non attende più in un ciclo, ma va avanti a fare altro; è il **dispositivo** a inviare una richiesta quando è pronto. A quel punto il processore sospende il programma corrente ed esegue una **routine di servizio**, chiamata **ISR** (*Interrupt Service Routine*), che gestisce l'evento e poi riprende il programma interrotto.

Configurare le interruzioni richiede però di scrivere **registri di controllo del processore**, che non sono accessibili dal C: si tratta di

- **IENABLE**: abilita le richieste dei singoli dispositivi (il bit 1 riguarda la tastiera);
- **PS** (*Processor Status*, registro di stato): il suo bit 0, chiamato **IE** (*Interrupt Enable*), abilita globalmente le interruzioni.

Inoltre, l'interfaccia della tastiera va abilitata a *chiedere* interruzioni ponendo a 1 il bit **KIE** nel registro di controllo `KBD_CONT`, e il **vettore di interruzione** — la locazione di memoria all'indirizzo **IVECT** (`0x20`) — deve contenere l'indirizzo della ISR: è così che il processore sa *dove* trovare la routine da eseguire quando arriva la richiesta.

Come si scrivono registri di controllo inaccessibili dal C? Molti compilatori permettono di **inserire assembly nel C** con la direttiva `asm("istruzione")` (*assembly in linea*). Inoltre diversi compilatori — soprattutto per sistemi *embedded* — consentono di scrivere la ISR direttamente in C con una parola chiave non standard, per esempio `interrupt void intserv()`: il compilatore, riconosciuta la funzione come ISR, genera automaticamente il codice che salva e ripristina i registri e termina la funzione con il **rientro da interruzione** invece del normale ritorno (l'istruzione *Return-from-interrupt*, che ripristina PC e PS salvati e riprende il programma interrotto).

Vediamo la versione assembly completa, che rende esplicito ogni passaggio:

```asm
IVECT      EQU  0x20              ; vettore di interruzione
KBD_DATA   EQU  0x4000            ; dati tastiera
KBD_CONT   EQU  0x4008            ; controllo: bit 1 = KIE
DISP_DATA  EQU  0x4010            ; dati schermo
MAIN:   Move   R2, #KBD_DATA
        Move   R3, #0x2
        StoreByte R3, 8(R2)       ; KIE = 1
        Move   R2, #IVECT
        Move   R3, #INTSERV
        Store  R3, (R2)           ; vettore <- ISR
        Move   R2, #0x2
        MoveControl IENABLE, R2   ; tastiera abilitata
        Move   R2, #0x1
        MoveControl PS, R2        ; IE = 1
CICLO:  Branch CICLO              ; attesa continua
INTSERV: Subtract SP, SP, #8      ; salva R2 e R3
        Store  R2, 4(SP)
        Store  R3, (SP)
        Move   R2, #KBD_DATA
        LoadByte R3, (R2)         ; legge il carattere
        Move   R2, #DISP_DATA
        StoreByte R3, (R2)        ; lo mostra
        Load   R2, 4(SP)          ; ripristina R2 e R3
        Load   R3, (SP)
        Add    SP, SP, #8
        Return-from-interrupt
```

Il **programma principale** fa cinque cose in ordine: pone KIE = 1 nel registro `KBD_CONT` (l'indirizzo `8(R2)` con R2 = 0x4000 arriva a 0x4008); scrive in `IVECT` l'indirizzo della ISR; abilita la tastiera nel registro `IENABLE`; pone IE = 1 nel registro `PS`; infine resta in un ciclo di attesa (`CICLO: Branch CICLO`). L'istruzione `MoveControl` è l'unica in grado di scrivere i registri di controllo come `IENABLE` e `PS`. Dopo di che il programma "non fa niente": è proprio il punto — il lavoro lo farà la ISR quando la tastiera sarà pronta.

La **routine di servizio** deve invece comportarsi da buona ospite: salva sullo stack (il registro **SP**, *Stack Pointer*, punta alla sua cima) i registri che va a usare, in questo caso R2 e R3; copia il carattere da `KBD_DATA` a `DISP_DATA` (la lettura di `KBD_DATA` azzera automaticamente il bit `KIN`, e qui si assume che lo schermo sia sempre pronto); ripristina i registri e rientra con `Return-from-interrupt`, che riporta il processore al programma interrotto come se niente fosse stato.

La versione C dello stesso programma:

```c
#define IVECT      ((volatile unsigned int *) 0x20)
#define KBD_DATA   ((volatile char *) 0x4000)
#define KBD_CONT   ((volatile char *) 0x4008)
#define DISP_DATA  ((volatile char *) 0x4010)

interrupt void intserv(void);        /* dichiarazione */

int main(void)
{
    *KBD_CONT = 0x2;                 /* KIE = 1 */
    *IVECT = (unsigned int) &intserv;   /* vettore <- indirizzo della ISR */
    asm("Subtract SP, SP, #4");      /* salva R2 */
    asm("Store R2, (SP)");
    asm("Move R2, #0x2");
    asm("MoveControl IENABLE, R2");  /* tastiera */
    asm("Move R2, #0x1");
    asm("MoveControl PS, R2");       /* IE = 1 */
    asm("Load R2, (SP)");            /* ripristina */
    asm("Add SP, SP, #4");
    while (1)
        ;                            /* lavoro svolto dalla ISR */
}

interrupt void intserv(void)
{
    *DISP_DATA = *KBD_DATA;          /* trasferisce un carattere */
}
```

Confrontando le due versioni si notano tre cose che vale la pena fissare. Primo: la parola chiave `interrupt` dice al compilatore che `intserv` è una ISR, e lui genera di nascosto il salvataggio/ripristino dei registri e il `Return-from-interrupt` finale. Secondo: l'indirizzo della funzione, ottenuto con l'operatore `&` (`&intserv`), viene scritto nel vettore `IVECT` — la funzione C è, in fondo, un indirizzo di memoria come gli altri. Terzo: le istruzioni `asm` modificano il registro `R2`, e poiché il compilatore potrebbe usare `R2` per le proprie variabili, il programmatore deve salvarlo e ripristinarlo a mano. È un buon esempio del perché l'assembly in linea vada usato con cautela: fuori dal controllo del compilatore, le sue conseguenze sono responsabilità tua.

Si noti il netto contrasto con il polling: nel programma principale non c'è più nessun ciclo che testa bit di stato; c'è solo un'attesa passiva, e la logica di trasferimento è tutta dentro la ISR. Il processore "spreca" molto meno tempo.

## 5. Il debugger

### 5.1 A cosa serve

Compilatore e assemblatore rilevano gli errori **sintattici** e i nomi non definiti, ma esiste una categoria di errori che sfugge completamente alla traduzione: gli **errori logici**, detti anche **bug**. In quel caso il programma viene tradotto correttamente — nessun messaggio d'errore — ma **non fa ciò che vorresti** che facesse. Per esempio calcola una media sbagliata, oppure entra in un ciclo infinito, oppure corrompe una variabile.

Il **debugger** è lo strumento che permette di individuare questi errori: esegue il programma oggetto **sotto controllo**, può sospenderlo in qualunque punto e consente di esaminare (e, se serve, modificare) registri e memoria. Ha due modalità fondamentali:

- **trace mode** (esecuzione passo-passo): il programma si ferma dopo ogni istruzione, così puoi seguirne l'esecuzione riga per riga, osservando come cambiano registri e memoria;
- **breakpoint** (punto di arresto): il programma esegue a piena velocità e si ferma solo nei punti scelti da te.

Esempi di debugger diffusi: **GDB** (*GNU Debugger*), **LLDB** (il debugger del progetto LLVM) e i debugger integrati negli **IDE** (*Integrated Development Environment*). Una sessione tipica con GDB su un programma assembly appare così:

```text
(gdb) break LOOP       # imposta un breakpoint sull'etichetta LOOP
(gdb) run              # avvia il programma
(gdb) info registers   # mostra i registri
(gdb) x/4dw &NUM       # esamina 4 parole in decimale a partire da NUM
(gdb) stepi            # esegue una sola istruzione macchina
(gdb) continue         # riprende l'esecuzione
```

(il comando `x/4dw` si legge "esamina (`x`) 4 parole (`w`, *word*) in decimale (`d`)"; `stepi` esegue esattamente una istruzione macchina).

Ma *come fa* un debugger, che è un programma come gli altri, a fermare e controllare un altro programma? La risposta sta in due meccanismi costruiti dentro il processore stesso, che meritano di essere capiti.

### 5.2 Il trace mode e il bit T

Il registro di stato **PS** (*Processor Status*) contiene un bit dedicato, il bit **T** (*Trace*). Il funzionamento è semplice ed elegante: se T = 1, al termine di **ogni istruzione** il processore genera un'**eccezione** — cioè un'interruzione causata dal processore stesso, non da un dispositivo esterno. La routine di servizio di questa eccezione è, per l'appunto, il **debugger**: quando l'eccezione scatta, il controllo passa a lui, e il programmatore può esaminare (e modificare, se vuole) registri e memoria.

Un dettaglio importante: mentre il debugger è in esecuzione, T vale **0**. Il motivo è ovvio appena ci si pensa: se il bit T restasse attivo anche durante il debugger, ogni istruzione del debugger stesso genererebbe un'eccezione, e il debugger traccerebbe se stesso all'infinito. Le interruzioni di trace vengono quindi disabilitate automaticamente all'ingresso nella routine del debugger.

Al comando "continua" avviene il rientro dall'eccezione: il PS salvato viene ripristinato, e con lui T torna a valere 1. Viene eseguita la sola istruzione successiva del programma tracciato, poi una nuova eccezione riporta il controllo al debugger, e il ciclo si ripete. È così che il programma "avanza di un passo alla volta".

### 5.3 I breakpoint e l'istruzione Trap

Il trace mode è potente ma lentissimo: eseguire un programma di centomila istruzioni istruzione per istruzione non è praticabile. I **breakpoint** risolvono il problema: il programma esegue a piena velocità e si ferma solo nei punti scelti. Il meccanismo software si basa su un'istruzione speciale, la **trap** (o *interruzione software*): un'istruzione che, quando viene eseguita, genera un'interruzione — le stesse attività che si avrebbero per una richiesta di interruzione hardware — trasferendo il controllo alla routine registrata, che in questo caso è il debugger.

La procedura è la seguente:

1. il programmatore indica gli indirizzi in cui fermarsi;
2. il debugger **salva le istruzioni originali** a quegli indirizzi e le **sostituisce con una trap**;
3. il programma esegue normalmente; quando arriva alla trap, il controllo passa al debugger;
4. per riprendere, il debugger rimette l'istruzione originale, la esegue da sola (in trace mode, così da fermarsi subito dopo), reinserisce la trap — perché il breakpoint deve **restare attivo** per le esecuzioni successive — e riprende l'esecuzione normale.

Un esempio concreto rende visibile la sostituzione:

| Indirizzo | Prima | Con breakpoint |
|---|---|---|
| 0x1008 | `Move R4, #NUM` | `Move R4, #NUM` |
| 0x100C | `Load R5, (R4)` | `Trap` |
| 0x1010 | `Add R3, R3, R5` | `Add R3, R3, R5` |
| 0x1014 | `Add R4, R4, #4` | `Add R4, R4, #4` |

Esiste anche una variante hardware: alcuni processori hanno appositi **registri di debug** che confrontano continuamente il PC con gli indirizzi scelti, senza modificare il codice. Questo è utile per esempio per programmi in **ROM** (*Read-Only Memory*), dove sostituire un'istruzione con una trap è impossibile perché la memoria è di sola lettura.

## 6. Il sistema operativo

### 6.1 Che cos'è e com'è fatto

Tutto ciò che abbiamo visto finora — compilare, collegare, caricare, eseguire, fare debug — avviene sotto la regia di un attore fondamentale: il **sistema operativo (SO)**. Il SO coordina tutte le attività del calcolatore: l'esecuzione, anche **concorrente**, dei programmi; la gestione della memoria; la gestione dei dispositivi di I/O e dei file; l'interfaccia con l'utente; la protezione tra programmi.

È formato da due parti. Il **nucleo**, o **kernel**, contiene le routine essenziali (gestione di interruzioni, memoria, processi) ed è **sempre residente** in memoria principale: non può essere scaricato, perché serve continuamente. I **programmi di utilità** (compilatori, editor, shell, utility di sistema) risiedono invece su disco e vengono caricati in memoria solo quando servono.

L'organizzazione è a strati: il kernel si appoggia direttamente sull'hardware (processore, memoria, I/O); i programmi di utilità del SO usano i servizi del kernel; i programmi applicativi usano i servizi di entrambi. **Ogni livello usa i servizi di quello sottostante.**

L'avvio della macchina merita una menzione, perché è un caso speciale: all'accensione la memoria è vuota, quindi non c'è nulla da eseguire. Per questo esiste un programma in **memoria non volatile** (firmware in ROM o flash, come il **BIOS**, *Basic Input/Output System*, o il suo successore **UEFI**, *Unified Extensible Firmware Interface*), che esegue il **bootstrap**: carica un *boot loader* — un piccolo programma che a sua volta carica in memoria il kernel del sistema operativo. È una catena: il firmware carica il boot loader, il boot loader carica il sistema operativo.

Una volta avviato, il SO offre i suoi servizi ai programmi tramite le **chiamate di sistema** (*system call*): sono il modo ufficiale con cui un programma chiede al kernel, per esempio, di leggere un file o aprire una connessione. Meccanicamente, una chiamata di sistema è realizzata con un'**interruzione software**: esattamente l'istruzione di tipo trap che abbiamo incontrato con i breakpoint.

### 6.2 Un solo programma: dove va il tempo del processore

Per capire perché esiste il multitasking, osserviamo cosa succede con **un solo programma** in esecuzione, seguendo una tipica sequenza temporale:

- da t₀ a t₁: il SO avvia la lettura del programma dal disco e lo carica in memoria;
- da t₁ a t₂: il programma esegue i suoi calcoli;
- da t₂ a t₃: il programma chiede al SO di leggere dati dal disco, e **attende** che la lettura finisca;
- da t₃ a t₄: il programma elabora i dati ricevuti;
- da t₄ a t₅: il SO gestisce la stampa dei risultati;
- a t₅: il SO termina il programma.

Il processore, in questa sequenza, **salta di continuo** tra routine del SO, routine di I/O e programma utente. E nota cosa accade mentre il disco o la stampante lavorano fisicamente: il processore **resta inattivo**, in attesa. È uno spreco enorme. Se ci fossero più programmi in memoria, il SO potrebbe usare quel tempo morto per eseguirne un altro. Da questa osservazione nasce il multitasking.

### 6.3 Multitasking e time slicing

Un sistema operativo **multitasking** (o concorrente) mantiene **più programmi in esecuzione** contemporaneamente. Attenzione: con un solo processore, in ogni istante solo uno sta davvero eseguendo; ma il SO li alterna così rapidamente che all'utente sembra che procedano in parallelo. Si parla di **parallelismo virtuale**: il parallelo è un'apparenza, bene costruita.

Tutto il meccanismo si regge sulle interruzioni, che a questo punto del percorso conosci bene: il SO comunica con i programmi e con le periferiche tramite interruzioni hardware (dai dispositivi) e software (le chiamate di sistema), ciascuna con il proprio **vettore di interruzione** — la tabella degli indirizzi delle routine di servizio.

Il meccanismo dell'alternanza si chiama **time slicing** (*suddivisione in fette di tempo*): il tempo del processore è diviso in **quanti** di durata τ, e un **timer** hardware genera un'interruzione alla fine di ogni quanto. La routine di servizio del timer attiva lo **scheduler**, che ha due compiti: salvare lo stato del programma interrotto (registri, PC, PS) e scegliere il prossimo programma da eseguire. L'operazione complessiva — salvare lo stato di uno, caricare quello di un altro — si chiama **cambio di contesto** (*context switch*). È esattamente lo stesso principio del "salvare il contesto" che incontravamo nella ISR: qui la "routine" è lo scheduler e il contesto è un intero programma.

Ogni programma, nel suo ciclo di vita, si trova in uno di tre stati:

- **RUNNING**: il programma è in esecuzione sul processore;
- **RUNNABLE**: è pronto a eseguire, ma il processore è occupato con un altro programma (sta "in fila");
- **BLOCKED**: non può eseguire perché attende un evento — tipicamente il completamento di un'operazione di I/O.

Un programma passa da RUNNING a BLOCKED quando chiede un'operazione di I/O e deve aspettare; torna RUNNABLE quando l'I/O è completato; e lo scheduler muove i programmi tra RUNNABLE e RUNNING a ogni cambio di contesto. La distinzione tra RUNNABLE e BLOCKED è la chiave di tutto: lo scheduler può dare il processore solo ai programmi RUNNABLE, e un programma BLOCKED non costa tempo di processore a nessuno — ed è proprio per questo che il multitasking funziona: mentre un programma è bloccato su un disco, un altro usa la CPU.

## Riepilogo della lezione

Riuniamo gli strumenti incontrati, ciascuno con il suo compito nella catena che porta dal sorgente al programma in esecuzione:

| Strumento | Compito essenziale |
|---|---|
| **Compilatore** | traduce l'alto livello in assembly; gestisce registri e aree di attivazione; ottimizza (`-O0`…`-O3`) |
| **Assemblatore** | codifica le istruzioni in binario; con le due passate risolve i riferimenti in avanti |
| **Linker** | unisce file oggetto e librerie; risolve i nomi esterni; rilocazione degli indirizzi |
| **Loader** | copia l'eseguibile in memoria principale, prepara lo stack e salta al punto di ingresso |
| **Debugger** | trace mode (bit T di PS) e breakpoint (trap) per trovare gli errori logici |
| **Sistema operativo** | gestisce le risorse; multitasking con interruzioni, quanti di tempo e scheduler |

Il filo che collega tutto è uno: il **livello software è la catena di traduzioni e di servizi che trasforma il codice scritto da una persona in istruzioni eseguite da un processore** — e ogni anello della catena lascia nel prodotto finale una traccia riconoscibile: la tabella dei simboli dell'assemblatore, i riferimenti risolti del linker, il punto di ingresso del loader, i meccanismi di interrupt che il debugger e il sistema operativo condividono.
