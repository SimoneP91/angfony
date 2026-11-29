# Il progetto

## L'obiettivo

Arrivare al **18 gennaio 2027** sapendo **di cosa si parla** in un progetto Symfony + Angular:

1. aprire un progetto e capire dove sta ogni cosa;
2. fare da soli una modifica piccola: un campo, un endpoint, una validazione, una pagina;
3. leggere il codice scritto dall'AI e accorgersi quando è sbagliato.

**Non** conta finire l'app. Conta aver toccato ogni pezzo una volta, con le mani e capendolo, e
avere le parole giuste in testa.

## Stack

| Parte | Tecnologia |
| --- | --- |
| Backend | PHP (la versione richiesta dalla Symfony scelta), **Symfony 8.x** (ultima stabile), Doctrine ORM 3 |
| Database | MySQL |
| API | REST in JSON, autenticazione con JWT |
| Frontend | Angular (ultima stabile), piccolo: poche pagine che usano le API |
| Test | PHPUnit |
| Ambiente | Docker Compose **sul server di casa**, usato dal PC con VS Code Remote - SSH |
| Git e DevOps | fuori dal focus: git serve solo a salvare il lavoro su GitHub, un branch solo (`main`) |

Le versioni esatte di Symfony e Angular si verificano online al momento dell'installazione, senza
fidarsi della memoria del modello. Il motivo della scelta è in [Decisioni prese](#decisioni-prese).

Struttura prevista del repository:

```text
angfony/
├── backend/        applicazione Symfony
├── frontend/       applicazione Angular (dalla sessione 8)
├── docker/         Dockerfile e configurazioni (nginx, PHP)
├── docs/           progetto, diario
├── compose.yaml    l'ambiente di sviluppo
└── CLAUDE.md
```

`backend/` sta in una sottocartella anche perché `composer create-project` vuole una cartella vuota.

## Il dominio

Ridotto all'essenziale: ogni pezzo c'è perché fa studiare qualcosa che serve al lavoro.

| Pezzo | Cos'è | Cosa fa studiare |
| --- | --- | --- |
| **Utente** | chi usa l'app | login, password, JWT |
| **Conto** | conto corrente, carta, contanti | relazioni Doctrine, **voter** (ognuno vede solo i suoi conti) |
| **Movimento** | entrata o uscita: importo in centesimi, data, descrizione, categoria | value object `Importo`, enum del tipo, validazione |
| **Categoria** (se avanza tempo) | spesa, casa, auto, svago… | un'altra relazione |
| **Trasferimento** (se avanza tempo) | da un conto all'altro: due movimenti | **transazione**: o tutti e due, o nessuno |

### Regole del dominio

- Ogni utente vede e modifica **solo** i propri conti e movimenti (voter).
- Gli importi sono **interi in centesimi**.
- Un trasferimento crea due movimenti **nella stessa transazione**: se uno fallisce, non resta
  niente a metà.

### Domande "da senior" da discutere quando arrivano

- **Saldo salvato o calcolato?** Tenere un campo saldo aggiornato a ogni movimento, oppure
  calcolarlo con una somma? Vantaggi e rischi di ciascuna scelta.
- **JWT o sessione con cookie?** Per una single-page app servita dallo stesso dominio la sessione è
  spesso più semplice e più sicura. Il piano usa JWT perché è quello che l'utente troverà più
  probabilmente al lavoro, ma il confronto va fatto.
- **Dove sta una regola?** Nell'entity, nel service o in un validator.

## Il metodo

- **Tempo disponibile**: un'ora scarsa, non tutti i giorni. Circa **4 sessioni a settimana da
  45-50 minuti**, cioè circa 30 sessioni e 25 ore fino al 18/1.
- Per questo il piano conta le **sessioni**, non i giorni. Le date servono solo come controllo.
- **Ogni sessione**:
  1. 5 minuti di ripasso: 3 domande sulla sessione precedente;
  2. il resto: **un concetto solo**, spiegato con la mappa dell'ufficio e con il confronto "in
     PHP procedurale lo facevi così".
- **Ogni concetto passa tre volte**: spiegato, scritto nel codice, rispiegato dall'utente qualche
  sessione dopo.
- **Fine di ogni blocco**: 20 minuti di domande con la skill `coach-colloquio-tecnico`. Va bene
  anche dal telefono, nei tempi morti.
- **Riposo**: almeno un giorno libero a settimana.
- In Angular valgono gli stessi riferimenti della mappa: anche lì ci sono i service e la
  dependency injection, con la stessa idea. Le due metà si spiegano a vicenda.
- Si studia **solo lo stile di oggi** di Symfony e Angular. Lo stile vecchio (annotazioni,
  `NgModule`, `*ngIf`) si segnala quando lo scrive l'AI, come errore tipico.

## Il piano

Il piano è diviso in **fette verticali**: ogni fetta costruisce un pezzo di backend e, finito
quello, la parte di Angular che lo usa. Così, ovunque ci si fermi, si ha un pezzo completo, dal
database alla pagina nel browser.

Dentro una fetta non si alterna a ogni sessione: prima il blocco di backend, poi quello di
frontend.

### Fetta 1: l'elenco dei conti (sessioni 1–9)

| # | Sessione |
| --- | --- |
| 1 | VS Code Remote - SSH, primo commit, repository su GitHub, deploy key, clone sul server |
| 2 | Docker sul server: nginx, PHP-FPM, MySQL |
| 3 | Symfony installato: le cartelle, `bin/console` |
| 4 | il giro di una richiesta e il primo controller, che risponde in JSON |
| 5 | service e dependency injection |
| 6 | **interfacce**: i conti in un archivio finto, dietro un'interfaccia |
| 7 | TypeScript per chi conosce la OOP di PHP; Node sul server |
| 8 | Angular installato: il primo componente e il suo template |
| 9 | un servizio Angular che chiama l'API (attraverso il proxy) e mostra l'elenco dei conti |

### Fetta 2: i conti nel database (sessioni 10–12)

| # | Sessione |
| --- | --- |
| 10 | Doctrine: l'entity `Conto` e la migration |
| 11 | il repository di Doctrine e l'SQL che genera |
| 12 | l'archivio vero prende il posto di quello finto **senza toccare il controller**. In Angular non cambia niente, ed è questa la lezione |

### Fetta 3: i movimenti (sessioni 13–20)

| # | Sessione |
| --- | --- |
| 13 | value object `Importo`, enum, primi test PHPUnit |
| 14 | l'entity `Movimento` e la relazione con `Conto` |
| 15 | il problema N+1 |
| 16 | API: ricevere JSON e validarlo |
| 17 | API: rispondere ed errori |
| 18 | Angular: routing, dalla pagina del conto ai suoi movimenti |
| 19 | Angular: il form per un nuovo movimento |
| 20 | ripasso |

### Fetta 4: il login (sessioni 21–23)

| # | Sessione |
| --- | --- |
| 21 | l'utente e il login con JWT |
| 22 | voter: ognuno vede solo i suoi conti |
| 23 | Angular: la pagina di login e il JWT allegato a ogni chiamata |

### Fetta 5: verso il lavoro vero (sessioni 24–25)

| # | Sessione |
| --- | --- |
| 24 | un'entity sopra una tabella già esistente e disordinata |
| 25 | **da PHP procedurale a Symfony**: uno script vecchio diviso in controller, service e repository |

### Sempre l'ultima

**Orientarsi in un progetto sconosciuto.** È l'ultima sessione prima del 18/1, ovunque si sia
arrivati.

### Controlli e tagli

| Entro il | Fatto |
| --- | --- |
| 14/12 | fetta 1 |
| 4/1 | fetta 3 |
| 11/1 | fetta 4 |
| 17/1 | fetta 5 e "orientarsi" |

**Se si è in ritardo a un controllo**, si taglia in quest'ordine:

1. il ripasso della fetta 3 (sessione 20);
2. la tabella disordinata (sessione 24);
3. il form di Angular (sessione 19).

**Non si tagliano mai**: interfacce, Doctrine, voter, "da PHP procedurale a Symfony", orientarsi in
un progetto sconosciuto.

**Se avanza tempo**: categorie, trasferimento in transazione (con un test di integrazione), signals
di Angular, API Platform (su un branch da buttare).

**Se il tempo non basta**, ci si ferma dove si è arrivati: ogni fetta finita è un pezzo completo.

## Dopo il 18 gennaio (facoltativo)

Tolti dal piano per mancanza di tempo. Si riprendono con calma, se e quando serve.

- **Strumenti di qualità**: PHPStan al livello massimo, PHP CS Fixer, ESLint.
- **DevOps**:
  1. regole sui branch (ruleset: niente cancellazioni né force push, PR obbligatoria, controlli
     della CI obbligatori);
  2. CI a ogni push: PHPStan, PHPUnit, formattatore, poi la build di Angular;
  3. PR automatica da `feature/…` a `sviluppo` (c'è già un modello funzionante in
     `../homeserver/.github/workflows/auto-pr.yml`);
  4. rilascio in produzione sul server, prima a mano e poi automatico;
  5. immagini Docker costruite dalla CI, due ambienti con approvazione, un runner GitHub sul
     server. Su un repository pubblico il runner va configurato con attenzione, perché un
     estraneo potrebbe proporre codice da far eseguire al server;
  6. backup del database e un controllo in Uptime Kuma.
- **Dominio**:
  - **Documenti** (PDF e foto): upload validato, file fuori da `public/`, download solo per il
    proprietario, archivio dietro un'interfaccia;
  - **Import CSV** dalla banca: un lettore per banca dietro un'interfaccia (Strategy), import
    idempotente. Da decidere cosa rende unico un movimento: due caffè uguali nello stesso giorno
    non sono un doppione;
  - **Messenger**: lavori in background (testo dei PDF, import lunghi);
  - **spese ricorrenti** con Symfony Scheduler.

## Decisioni prese

Una riga per decisione, con il motivo. Quando una decisione aperta si chiude, si sposta qui.

*28/11/2026*

- **Obiettivo**: "sapere di cosa si parla" il 18/1, non un'app finita. Motivo: l'utente parte da
  zero su Symfony e Angular, ha poco tempo e impara meglio con meno argomenti visti più volte.
- **Piano a sessioni** (circa 30), non a settimane. Motivo: un'ora scarsa, non tutti i giorni.
- **Piano a fette verticali**: un pezzo di backend, poi la parte di Angular che lo usa. Proposto
  dall'utente. Motivo: ovunque ci si fermi, si hanno tutte e due le metà dello stack, e si vede
  presto il giro completo dal browser al database.
- **Angular chiama l'API attraverso il proxy di sviluppo di Angular.** Motivo: Angular e Symfony
  girano su porte diverse, e senza proxy il browser blocca le chiamate (CORS).
- **Versioni**: Doctrine ORM 3, Angular ultima stabile. Motivo: il progetto dell'azienda ha
  circa un anno, quindi è nato con versioni moderne (Symfony 7.4 o 8, Angular 20 o successivo).
  Symfony: vedi la decisione del 29/11 (8.x al posto della 7.4).
- **Server web**: nginx + PHP-FPM. Motivo: la combinazione più diffusa nelle aziende PHP.
- **Ambiente di sviluppo sul server di casa**, non Docker sul PC. Il codice sta in
  `~/progetti/angfony`, fuori da `/srv/apps` (che è per la produzione e finisce nei backup). Dal
  PC si lavora con VS Code Remote - SSH, e Claude Code gira nella finestra remota. L'app ascolta
  solo su `127.0.0.1` e si apre dal PC con l'inoltro di porta di VS Code. Motivo: niente Docker
  pesante su Windows, si lavora su Linux come al lavoro e in produzione.
- **RAM del server** (misurata il 28/11: 2,7 GB disponibili): basta per il backend senza spegnere
  niente. Dalla sessione 8, quando arriva Angular, durante le sessioni si fermano i servizi che non
  servono. MySQL ha un limite di memoria nel `compose.yaml`.
- **Push su GitHub dal server** con una deploy key **con permesso di scrittura, solo per questo
  repository**.
- **File Docker scritti da Claude** (`compose.yaml`, Dockerfile, configurazioni di nginx e PHP),
  commentati riga per riga. L'utente li legge, lancia i comandi e li rispiega. Motivo: scriverli
  da zero costerebbe 4-5 sessioni su 30. Tutto il resto dell'installazione resta all'utente.
- **DevOps e strumenti di qualità rimandati** a dopo il 18/1 (vedi sopra).

*29/11/2026*

- **Nome: Angfony** (Angular + Symfony), al posto del provvisorio "cassetto". Repository e
  cartelle in minuscolo: `angfony`. Motivo: è il nome scelto dall'utente; il minuscolo è la
  convenzione per repository, cartelle e progetti Docker, e su Linux evita problemi con le
  maiuscole.
- **Niente glossario.** Motivo: l'utente preferisce mettere tutto il tempo su Symfony e Angular, e
  studiare i termini quando gli servono.
- **Git e DevOps fuori dal focus.** Un branch solo, `main`, niente pull request; commit e push li
  fa Claude quando l'utente dice "salva". Il branch `sviluppo` rimasto su GitHub si ignora.
  Motivo: in azienda git e DevOps sono in gran parte automatizzati, e il tempo va tutto su
  Symfony, Doctrine e Angular.
- **Symfony 8.x** (ultima stabile) al posto della 7.4 LTS, deciso dall'utente. Motivo: è la
  versione corrente; la 7.4 e la 8 hanno le stesse API (la 8 toglie solo le parti deprecate),
  quindi studiare la 8 copre anche la 7.4. Richiede PHP 8.4.
- **Ambiente Docker** (sessione 2): nginx stabile, PHP 8.4 FPM (Alpine), MySQL 8.4 LTS. Porta di
  sviluppo **8080** su `127.0.0.1`. MySQL senza porte esposte. Container senza `restart` e con
  `mem_limit`; PHP gira con l'utente 1000, così i file creati sono dell'utente. Password di MySQL
  nel `.env` della radice, escluso da git (modello in `.env.example`).

## Decisioni aperte

1. **Lingua degli identificatori.** Consigliato: classi, metodi e tabelle **in inglese** (come
   quasi ovunque al lavoro), commenti e documentazione **in italiano**. Se si sceglie l'inglese,
   serve una tabellina che dica come si traduce ogni nome del dominio. Attenzione a "Movimento": tradotto con
   `Transaction` si confonde con la transazione del database (meglio `Entry` o `Movement`).
   `Importo` può diventare `Money` o `Amount`.
2. **Segno dell'importo.** Importo sempre positivo più un enum entrata/uscita, oppure importo con
   il segno (−1200 per un'uscita)? Da decidere alla sessione 13, quando si scrive `Importo`.
3. **Cancellare un conto che ha movimenti.** Vietato, oppure si "archivia" il conto (si nasconde
   ma non si cancella)? Da decidere quando si arriva alle entity.
4. **Angular sul server.** Node in un container o installato sul server? Da decidere alla
   sessione 7.
