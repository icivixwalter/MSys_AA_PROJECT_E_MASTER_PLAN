# Master Plan MSYS

> Sorgente del master plan: si modifica SOLO questo file `.md`, l'`.html` si rigenera con `GENERA_MASTER_PLAN.bat`.
> Versione 0.1 del 22/11/2026. Inventario automatico dei database: [MSYS_01_INVENTARIO](MSYS_01_INVENTARIO.md).
> Base di partenza: `MSYS_ATTIVA_GEST\OBJECT\MASTER_PLAN\Master Plan MSys.md` (grammatica dei nomi completa) e
> `MSys_TB99_LINK\MASTER_PLAN\MSys_TB99_00_MASTER_PLAN.md` (catalogo dei collegamenti).

## 01 Finalita'

MSYS e' il **progetto master** che gestisce gli oggetti Access (tabelle, query, form, report, macro, moduli e classi)
di se stesso e dei suoi microprogetti, e fa da **modello e supporto per altri progetti** dedicati ad altri argomenti
(lavori pubblici, banca, ...), che useranno gli stessi principi.

Principi:

- **Dall'alto verso il basso**: prima il master plan e le definizioni, poi le tabelle dei progetti specifici.
- **Un microprogetto = una sottocartella = un compito**, governati dalla **cartella principale MASTER** (`MSYS\`).
- Un errore in un microprogetto non deve bloccare gli altri: dati e oggetti restano separati.
- I dati non si copiano: si **collegano**. Gli oggetti si **trasferiscono** (esportazione/importazione).

## 02 Struttura: cartella MASTER e microprogetti

```
MSYS\                                  cartella principale MASTER
  MSys_AA_PROJECT_E_MASTER_PLAN\       master plan, definizioni, inventario (questa cartella)
  MSys_DFnn\                           microprogetti di DEFINIZIONE
  MSys_TBnn_<NOME>\                    microprogetti di ARCHIVIO / SERVIZIO
  MSYS_ATTIVA_GEST\                    applicazione MASTER (usa tutti i microprogetti)
```

Dentro ogni microprogetto:

```
<microprogetto>\
  MDB\         MSys_<COD>.mdb (back-end: solo tabelle)  +  GE_MSys_<COD>.mdb (front-end: oggetti)
  OBJECT\      oggetti esportati in testo (CLASSI, FORMS, TABLES, HTML con gli help)
  MASTER_PLAN\ piano del microprogetto (facoltativo)
  README_*.md  cosa fa il microprogetto
  git_*.BAT    salvataggio su GitHub (un repository per microprogetto)
```

## 03 Definizioni

| Termine | Significato |
|---|---|
| **Progetto MASTER** | tutto MSYS: la cartella principale che governa i microprogetti. Chiave di estrazione `MSys_*` |
| **Microprogetto** | una sottocartella con un codice (`DF11`, `TB40`), un compito, un back-end e un front-end. Chiave `MSys_<COD>_*` |
| **Definizione (DF)** | microprogetto con valori stabili che descrivono il sistema (comandi, tipi di oggetto, codici progetto, DLL...) |
| **Archivio (TB)** | microprogetto con dati che cambiano durante il lavoro; la copia di lavoro ha suffisso `_TMP` |
| **Back-end** | `MSys_<COD>.mdb`: solo tabelle, il file da proteggere |
| **Front-end** | `GE_MSys_<COD>.mdb`: collegamenti, query, form, report, moduli; si puo' ricostruire |
| **Applicazione MASTER** | `MSYS_ATTIVA_GEST_OGGETTI.mdb`: collega le tabelle di tutti i microprogetti e contiene gli oggetti importati |
| **Progetto specifico** | un progetto di un altro argomento (lavori pubblici, banca...) costruito con le regole MSYS |
| **Soggetto principale / terzo** | chi esegue un trasferimento: il microprogetto che opera su se stesso (principale) o che opera per conto di altri (terzo) |

## 04 Mappa dei microprogetti

| Codice | Cartella | Compito | Stato |
|---|---|---|---|
| DF00 | `MSys_AA_PROJECT_E_MASTER_PLAN` | modello base da copiare per un nuovo microprogetto | attivo |
| DF01 | `MSys_DF01` | **comandi e menu** | attivo |
| DF02 | `MSys_DF02` | **tipi di oggetto** (FORM, QUERY, TABELLE...) | attivo |
| DF03 | `MSys_DF03` | **quote** | da definire |
| DF04 | `MSys_DF04` | utile | da definire |
| DF05 | `MSys_DF05` | (nei vecchi README: attributi della tabella) | **da decidere**, vedi #11 |
| DF06 | `MSys_DF06` | **attributi della tabella** | senza database |
| DF10 | `MSys_DF10` | utile | da definire, senza database |
| DF11 | `MSys_DF11` | **codici di progetto** | attivo |
| DF12 | `MSys_DF12` | utile | da definire |
| DF13 | `MSys_DF13` | **DLL del progetto**: tabelle `Msys_DF13_DLL_PROGETTO`, `Msys_DF14_DLL_LIBRERIE`, `Msys_DLL_LIBRERIE`; moduli `MSys_DF13_Mdl01/Mdl04` | attivo |
| DF14 | `MSys_DF14` | utile | da definire, senza database |
| TB01 | `MSys_TB01_PROGETTI` | progetti, tipi oggetti (TB02) ed elenco oggetti (TB03) | attivo |
| TB06 | `MSys_TB06_MENU` | menu: voci (TB06), funzioni (TB07), oggetti (TB08) | attivo |
| TB12 | `Msys_TB12_FILES` | **base comune**: classi LOG/FILE/DATABASE/OGGETTI, form unica GESTIONI, registro servizi, help; trasferisce i propri oggetti | attivo |
| TB30 | `Msys_TB30_UTIL` | **utilita' di esportazione e importazione** degli oggetti tra progetti (A -> B), come soggetto principale o terzo | in ricostruzione |
| TB40 | `MSys_TB40_PROG` | **archivio dei progetti in lavorazione** (progetti e pagine) | attivo, rinominato il 22/11/2026 |
| TB99 | `MSys_TB99_LINK` | **tutti i collegamenti** di tutti i microprogetti da DF01 a TB40_PROG + TREEVIEW | attivo, da completare |
| — | `MSys_TREEVIEW` | treeview: ultimo microprogetto | attivo |
| — | `MSYS_ATTIVA_GEST` | applicazione MASTER (non e' un microprogetto) | attivo |

## 05 Trasferimento degli oggetti (esportazione e importazione)

Ogni microprogetto, TB12 compreso, puo' essere trasferito in due modi:

1. **da TB12** (`SERVIZI_Distribuisci_pf`, pulsante DISTRIBUISCI): TB12 cancella nella destinazione ogni oggetto
   `Msys_TB12*` e lo ricopia, poi ricollega le tabelle TB12. Casi speciali nella tabella `Msys_TB12_FILES_OGGETTI`
   (AZIONE = ELIMINA / INSTALLA / COLLEGA / ESCLUDI).
2. **da TB30 UTIL**: motore generale di esportazione e importazione da un progetto A a un progetto B,
   - come **soggetto principale**: opera dentro TB30 e sposta oggetti tra due database esterni;
   - come **terzo**: le sue form/moduli vengono copiati per comodita' in altri microprogetti e operano li'.

Regole:

- Gli oggetti di importazione/esportazione stanno in **TB30** con prefisso `MSys_TB30_`: `MSys_TB30_Frm21_IMPORTA_OGGETTI`
  (importazione da un database esterno, usa le classi TB12 e il catalogo TB99 collegato), `MSys_TB30_Frm21_UTILITA_ALTRI_PROGETTI`,
  `MSys_TB30_Frm21_frmProgressBar`, `MSys_TB30_Frm22_IMPORTA_CANCELLA_Oggetti_Modello(_MSYS)`, `MSys_TB30_Frm99_SERVIZI_TUTTI`.
  Dal 22/11/2026 anche le utilita' per i progetti esterni: `MSys_TB30_Frm22_CANCELLA_IMPORTA_*` (CIVILIA, GEST_MENU, LLPP_ATTI,
  Tb03/Tb04), `MSys_TB30_Frm22_ATTIVA_TUTTO`, `MSys_TB30_Frm22_GESTIONE_Oggetti_MSYS_new`, `MSys_TB30_Frm25_ESPORTA_*`.
- TB30 collega da TB99 le tabelle del catalogo `Msys_TB99_LINK` e `Msys_TB99_LINK_Object` (i dati restano in TB99).
- Negli altri progetti non ci sono piu' copie `UTILITA_Msys_*` di form e query (fase 3b); il codice progetto `UTILITA_Msys` nei dati di TB01/TB02/TB03/DF03 resta finche' non si sistema DF11.
- **TB99 non esporta e non importa oggetti**: usa la sua posizione solo per creare e ricostruire i collegamenti.
- Prima di ogni trasferimento: copia di sicurezza del database di destinazione.

## 06 Collegamenti (TB99_LINK)

- TB99 contiene i collegamenti alle tabelle di **tutti** i microprogetti, da DF01 a TB40_PROG, piu' TREEVIEW.
- Il catalogo `Msys_TB99_LINK` registra per ogni tabella collegata: nome, database (`Database_s`), codice del
  microprogetto (`COD_SUB_PROGETTO_s` = codice breve, es. `MSys_TB40`, `MSys_TB06`, `MSys_TREEVIEW`).
- Ogni collegamento di TB99 deve avere la sua riga nel catalogo (controllo: nessun collegamento senza riga).
- Non si collegano le tabelle `Errori di incollamento` (tabelle di errore create da Access) ne' il modello DF00.
- La copertura attuale e i buchi (es. TREEVIEW non collegato) sono nell'[inventario](MSYS_01_INVENTARIO.md).

## 07 Nomi e chiavi di estrazione (sintesi)

La grammatica completa e' nel master plan di `MSYS_ATTIVA_GEST`. Le regole principali:

- Prefisso sempre `MSys_` + codice del microprogetto di **4 caratteri** (`DF01`, `TB40`) + tipo e numeri + ruolo + descrizione:
  `MSys_DF01_Qry01_01_SEL_COMANDI_TUTTI`.
- La **cartella** e i **database** possono avere un nome descrittivo dopo il codice (`MSys_TB40_PROG`, `Msys_TB12_FILES`,
  `Msys_TB30_UTIL`); gli **oggetti** restano con la chiave a 4 caratteri (`MSys_TB40_Tb01_PROGETTI`), cosi' il filtro
  `MSys_TB40_*` continua a funzionare.
- Tipi: `Tb` tabella, `Qry` query, `Frm..._M` form principale, `Frm..._S` sottoform, `Rpt` report, `Mdl` modulo, `Cls` classe, `Mcr` macro.
- Ruoli delle query: `SEL INS UPD DEL GRP UNI XTB MAK`. Suffisso `_TMP` per i temporanei.
- Niente date o `_OLD` nei nomi degli oggetti in uso: le versioni stanno in git, le copie `*_OLD_*` sono escluse da git.
- **Office a 64 bit**: ogni `Declare` verso le API di Windows deve avere `PtrSafe`, e handle/puntatori (hWnd, hFile, VarPtr...)
  devono essere `LongPtr`, anche nelle variabili che li contengono. Un solo `Declare` vecchio blocca la compilazione di TUTTO il database.

## 08 Salvataggi

- Un repository git per ogni microprogetto; `DOS_ATTIVA_TUTTI_GIT.bat` li salva tutti.
- `git_STATUS+PULL+ADD+COMMIT+PUSH.BAT`: il log si scrive in `%TEMP%` e solo alla fine in `git_LOG.txt` (escluso da git).
- Copie di sicurezza locali (escluse da git): `MDB\BACKUP_CLAUDE_*`, `MDB\BACKUP_TB12_DISTRIBUISCI_*`, `AA_SALVATAGGI\` (7-Zip).
- **I file .mdb sono binari**: se due PC li modificano, git non li unisce; si sceglie una versione (`git checkout --ours/--theirs`).

## 09 Progetti specifici di altri argomenti

Un progetto di un altro argomento (es. lavori pubblici, banca) e' una **nuova cartella MASTER** con la stessa struttura:

```
<ARGOMENTO>\                       es. LLPP\  oppure  BANCA\
  <ARG>_AA_PROJECT_E_MASTER_PLAN\  il suo master plan
  <ARG>_DFnn\  <ARG>_TBnn_<NOME>\  i suoi microprogetti
```

- Riceve da MSYS la base comune (TB12) e l'utilita' di trasferimento (TB30).
- Le sue definizioni (DF) e i suoi archivi (TB) sono propri; le tabelle dei progetti specifici si attivano dopo le definizioni.
- Nell'inventario risultano ancora collegamenti a vecchi archivi di lavori pubblici (`y:\LAVORI_PUBBLICI...`): da rivedere quando si crea il master dei lavori pubblici.

## 10 Piano di lavoro

| Fase | Cosa | Stato |
|---|---|---|
| 1 | Master plan, definizioni, inventario automatico | **fatto** (22/11/2026), da integrare |
| 2 | TB40 -> `MSys_TB40_PROG` (cartella e database), ricollegati GE_TB40, ATTIVA_GEST, TB99 | **fatto** (22/11/2026) |
| 3 | Oggetti di importazione/esportazione da TB99 a TB30, rinominati `MSys_TB30_*`; tolti i doppioni da TB99 | **fatto per TB30 e TB99** (22/11/2026) |
| 3b | Copie `UTILITA_Msys_*` negli altri progetti: vecchie Frm21 e query Qry21 tolte (11 database); Frm22/Frm25 portate in TB30 come `MSys_TB30_*` | **fatto** (22/11/2026); restano i moduli DLL `UTILITA_*` di DF13 e TREEVIEW (vanno in DF13) |
| 4 | TB99 completo: collegamenti di tutti i microprogetti DF01..TB40_PROG + TREEVIEW | **fatto** (22/11/2026): 72 collegamenti, tutti nel catalogo; da valutare le tabelle locali dei front-end `GE_` |
| 5 | Pulizia dei collegamenti rotti (vecchi percorsi `MSYS_OGGETTI\`, `y:\LAVORI_PUBBLICI...`) | **fatto** (22/11/2026): 5 ricollegati, 18 tolti (elenco in [MSYS_02_COLLEGAMENTI_TOLTI](MSYS_02_COLLEGAMENTI_TOLTI.md)) |
| 6 | Nomi degli oggetti secondo la grammatica (#07), un microprogetto alla volta | da fare |
| 7 | Definizioni mancanti (DF03, DF04, DF06, DF10, DF12, DF14) e tabelle dei progetti specifici | da fare |

Ogni fase: inventario -> controllo di chi usa gli oggetti -> copia di sicurezza -> modifica -> verifica -> aggiornamento di questo piano.

## 11 Decisioni aperte

- **DF05 o DF06 per gli attributi della tabella?** DF05 ha i database, DF06 no; la definizione dice DF06.
- **Due registri di progetti e pagine**: TB40_PROG (progetti + pagine della Form MASTER) e TB12 (`Msys_TB12_FILES_PROGETTI` + `Msys_TB12_FILES` per la form unica GESTIONI) fanno cose simili. Va deciso se TB12 usera' TB40_PROG o se restano separati.
- **Codice progetto `UTILITA_Msys`** nei dati (TB01 progetti, TB02, TB03 elenco oggetti con 31 nomi vecchi, DF03 quote): da allineare a TB30 quando si sistemano i codici progetto (DF11).
- **Tabelle DLL in DF13** con nomi vecchi (`Msys_DF14_DLL_LIBRERIE`, `Msys_DLL_LIBRERIE`): rinominarle `MSys_DF13_...` insieme alle query e ai moduli di TREEVIEW che le usano. Nel back-end `MSys_DF13.mdb` ci sono anche moduli (il back-end dovrebbe avere solo tabelle).
- **`CLASSE_GESTIONE_OGGETTI_DATABASE`** esiste in 11 progetti in versioni diverse (in GE_TB06 la vecchia impediva la compilazione): tenere come riferimento quella di TB30.
- **Nomi dei microprogetti TB01 e TB06**: contengono piu' back-end (TB02, TB03, TB07, TB08) in una sola cartella.
- **`CLASSE_GESTIONE_OGGETTI_FORM**(PRENDERE QUELLA DI CASA)`** in TB99: non la usa piu' nessuno (la usava solo la vecchia form di importazione); spostarla in TB30 o eliminarla?
- **Prefisso dei moduli TB12**: `MSys_TB12_Cls*` per le classi e `Msys_TB12_FILES_Frm*` per le form (due forme diverse).

## 12 Storico

| Data | Modifica |
|---|---|
| 22/11/2026 | Creato il master plan (v0.1) e l'inventario automatico |
| 22/11/2026 | TB40 rinominato `MSys_TB40_PROG` (cartella e database); ricollegati GE_TB40_PROG, ATTIVA_GEST, TB99; catalogo TB99 aggiornato (`COD_SUB_PROGETTO_s` da `MSys_TB40N` a `MSys_TB40`) |
| 22/11/2026 | TB12: distribuzione v1.3 (cancella e ricopia tutti gli oggetti TB12, ricollega le tabelle); form GESTIONI con pagine numerate e layout adattabile |
| 22/11/2026 | Fase 3: in TB30 la nuova form di importazione (da TB99, versione del 19/11) e le altre utilita' rinominate `MSys_TB30_*`, tolte le vecchie `UTILITA_Msys_*`; TB30 riceve le classi TB12 (DISTRIBUISCI) e collega il catalogo TB99. In TB99 tolte le 8 form `UTILITA_Msys_*` e la pagina IMPORTA OGGETTI di `Msys_TB99_LINK_FrmM02_GE_LINK`: TB99 fa solo i collegamenti |
| 22/11/2026 | Fase 4: TB99 collega anche TREEVIEW (5 tabelle), TB02_TIPO_OGGETTI (7) e TB03_ELENCO_ObjProgetti (4), con le righe nel catalogo; aggiunte le righe mancanti di `Msys_TB12_FILES_OGGETTI` e `_PROGETTI`; totale 72 collegamenti |
| 22/11/2026 | Fase 3b: tolte le vecchie copie `UTILITA_Msys_Frm21/22/25` (35 form) e `UTILITA_Msys_Qry21_*` (150 query) da 11 database; 13 utilita' Frm22/Frm25 portate in TB30 come `MSys_TB30_*`; dal catalogo TB99 tolti 5 oggetti e 18 destinazioni delle form cancellate. Tutti i database compilano come prima |
| 22/11/2026 | Fase 5: collegamenti rotti puliti (5 ricollegati a DF02/DF13, 18 tolti, elenco in MSYS_02); GE_TB06 ora compila (classe `CLASSE_GESTIONE_OGGETTI_DATABASE` sostituita con quella di TB30); DLL in DF13: importate `Msys_DF14_DLL_LIBRERIE` (5 righe, dal vecchio MSys_DF14) e `Msys_DLL_LIBRERIE` (7 righe, dal vecchio MSYS_N01_OGGETTI), moduli `UTILITA_MsysDF13*` -> `MSys_DF13_*`, in TREEVIEW `UTILITA_Msys_*` -> `MSys_DF13_*`; GE_DF13 e TB99 collegano le nuove tabelle |
| 22/11/2026 | TREEVIEW ora compila: la causa era il codice a 32 bit (14 `Declare` senza `PtrSafe` in `clsFile` e `API_WINDOWS_Test_Excel`), aggiornati a 64 bit con `LongPtr` per handle e puntatori |
