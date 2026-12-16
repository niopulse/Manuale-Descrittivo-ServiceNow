# 📘 ServiceNow ITSM & Operations: Manuale Tecnico Completo

Manuale di riferimento avanzato e operativo focalizzato sui fondamenti di ServiceNow (IT Service Management). Questo documento è pensato per attività di Help Desk, supporto tecnico di primo e secondo livello (L1/L2) e amministrazione di piattaforma.

---

## 📑 Indice
1. [Gestione dell'Istanza di Sviluppo](#1-gestione-dellistanza-di-sviluppo)
2. [Next Experience: Navigazione e Accesso](#2-next-experience-navigazione-e-accesso)
3. [Elenchi e Filtri (Lists & Condition Builder)](#3-elenchi-e-filtri-lists--condition-builder)
4. [Gestione dei Moduli Operativi](#4-gestione-dei-moduli-operativi)
5. [Gestione dei Compiti (Task e Incident Management)](#5-gestione-dei-compiti-task-e-incident-management)
6. [Analisi della Piattaforma (Platform Analytics & Reporting)](#6-analisi-della-piattaforma-platform-analytics--reporting)
7. [Gestione della Conoscenza (Knowledge Base)](#7-gestione-della-conoscenza-knowledge-base)
8. [Catalogo di Servizio (Service Catalog)](#8-catalogo-di-servizio-service-catalog)
9. [Agente Virtuale (Virtual Agent)](#9-agente-virtuale-virtual-agent)
10. [Architettura Tecnica & Struttura Dati](#10-architettura-tecnica--struttura-dati)
11. [Governance, Automazione & Sviluppo Avanzato](#11-governance-automazione--sviluppo-avanzato)

---

## 1. Gestione dell'Istanza di Sviluppo

L'ambiente di apprendimento e test si basa su un'istanza cloud dedicata di ServiceNow (Developer Instance).

- **Ibernazione dell'Istanza:** Le Personal Developer Instance (PDI) si ibernano dopo un periodo di inattività (indicativamente una decina di giorni) e si risvegliano dal portale developer. Se l'inattività continua a lungo, l'istanza può essere rilasciata e il lavoro perso: conviene salvare le configurazioni importanti in update set o source control.
- **Gestione Risorse:** Dal portale developer si gestisce il ciclo di vita dell'istanza (risveglio, reset dei dati di test, rilascio), assicurando la continuità operativa per i moduli di laboratorio.

---

## 2. Next Experience: Navigazione e Accesso

L'interfaccia moderna di ServiceNow (**Next Experience**) è progettata per ottimizzare il flusso di lavoro degli operatori IT.

- **Banner Frame (Barra Superiore):**
  * Contiene la ricerca globale (**Search**), che permette di trovare rapidamente record, articoli della Knowledge Base e utenti in tutta l'istanza.
  * Gestisce i collegamenti rapidi ai **Preferiti** (Favorite), la **Cronologia** (History) delle pagine visitate e il menu utente per le impostazioni personali (lingua, fuso orario, temi).
- **Application Navigator (Menu Laterale "All"):**
  * La barra di navigazione universale situata a sinistra.
  * Sfrutta il filtro testuale in alto per accedere istantaneamente a qualsiasi modulo o tabella senza dover navigare manualmente tra le categorie gerarchiche.

---

## 3. Elenchi e Filtri (Lists & Condition Builder)

Le tabelle di ServiceNow permettono di visualizzare, ordinare e manipolare grandi volumi di dati operativi.

- **Personalizzazione delle Colonne (List Header & Gear Icon):**
  * Tramite l'icona dell'ingranaggio è possibile aggiungere o rimuovere colonne (campi) dalla visualizzazione tabellare in base alle proprie esigenze di analisi (es. aggiungere *Priority* o *Assignment group*).
- **Condition Builder (Costruttore di Condizioni):**
  * Permette di filtrare i record combinando operatori logici (`AND`, `OR`). Esempio tipico: filtrare tutti gli incidenti con `State != Closed` E `Assignment group is not empty`.
- **List Editor (Modifica in Blocco):**
  * Consente di modificare i dati direttamente dalla tabella con un doppio clic sulla cella.
  * Sfruttando il tasto **Shift (Maiusc)** e trascinando la selezione del mouse su più righe, è possibile applicare un aggiornamento massivo (bulk update) e confermare l'operazione cliccando sull'icona della **spunta verde**.
  * *Nota:* Di base ServiceNow non obbliga *Assigned to* ad appartenere all'*Assignment group*: quando quel vincolo esiste, deriva da configurazioni specifiche dell'istanza (reference qualifier, data lookup o regole custom).

---

## 4. Gestione dei Moduli Operativi

I moduli rappresentano le singole viste funzionali all'interno delle applicazioni di ServiceNow.

- **Separazione dei flussi:** Distinzione netta tra moduli di creazione (*Create New*), code di lavoro attive (*Open / In Progress*), e viste personali (*Assigned to me*).
- **Viste di Ruolo (Views):** A seconda del profilo o dell'esigenza (es. vista *Self Service* per gli utenti finali vs vista *ITIL* per i tecnici), i campi visibili sui moduli (*Forms*) cambiano per mostrare solo le informazioni rilevanti.

---

## 5. Gestione dei Compiti (Task e Incident Management)

Nel framework ITSM, il **Task** è l'unità fondamentale di tracciamento del lavoro.

- **Tipologie di Record:**
  * **Incident:** Interruzione non pianificata o degrado di un servizio IT (focus sul ripristino rapido).
  * **Service Request:** Richiesta standard di beni o servizi dal catalogo.
  * **Problem:** Analisi della causa radice (*Root Cause Analysis*) per prevenire incidenti ricorrenti.
  * **Change Request:** Proposta strutturata di modifica all'infrastruttura IT di produzione (richiede analisi rischi e piano di rollback).
- **Campi Chiave della Form:**
  * `Caller`: L'utente che subisce il disservizio.
  * `Priority`: Deriva dalla matrice *Impact* (impatto sul business) × *Urgency* (tempistica richiesta), configurabile tramite data lookup: non è un campo da impostare a piacere.
  * `Assignment Group` & `Assigned to`: Team di competenza e operatore incaricato.
- **Tracciabilità e Comunicazione (Note):**
  * **Work Notes (Note di lavoro):** Visibili esclusivamente al team tecnico. Utilizzate per log di diagnostica, comandi eseguiti e appunti interni.
  * **Additional Comments (Commenti aggiuntivi):** Visibili anche all'utente finale (tramite portale o email) per comunicare aggiornamenti sullo stato della pratica.
  * **Activity Stream:** Cronologia che mostra azioni, modifiche di stato e note inserite nel tempo. Per l'audit vero e proprio la fonte è la tabella `sys_audit`, se abilitata per quella tabella.

---

## 6. Analisi della Piattaforma (Platform Analytics & Reporting)

L'ambiente di **Platform Analytics** permette di trasformare i dati operativi in metriche visive per il controllo e la gestione del servizio.

- **Reports (Report Tradizionali):**
  * Generazione di grafici a barre, a torta o tabelle pivot basate sui dati in tempo reale delle tabelle (es. distribuzione degli incidenti aperti per gruppo o priorità).
- **Dashboards:**
  * Pannelli di controllo unificati che raggruppano più report e widget per offrire ai Team Leader e ai manager una panoramica immediata delle performance del supporto.
- **Performance Analytics (PA):**
  * Raccolta e storicizzazione dei dati nel tempo tramite job di data collection schedulati, che alimentano indicatori con breakdown: senza job attivi gli indicatori restano vuoti. Serve a monitorare i KPI a lungo termine e identificare i trend di carico di lavoro.

---

## 7. Gestione della Conoscenza (Knowledge Base)

Il modulo di Knowledge Management serve a raccogliere, validare e condividere soluzioni tecniche e guide procedurali.

- **Articoli di Knowledge:** Documenti strutturati consultabili dagli operatori di Help Desk (per accelerare la risoluzione dei ticket ricorrenti) o pubblicati sul portale per gli utenti finali (Self-Help).
- **Ciclo di vita:** Gli articoli passano per stati precisi — Draft, revisione/approvazione, Published, Archived/Retired — in base a ruoli e permessi specifici. Un buon articolo KB nasce spesso dalla soluzione di un Incident o da un Known Error di un Problem.

---

## 8. Catalogo di Servizio (Service Catalog)

Il punto di contatto strutturato attraverso cui gli utenti richiedono beni, hardware, software o servizi IT autorizzati.

- **Struttura delle Richieste:**
  * **REQ (Request):** Il contenitore o carrello d'acquisto generale.
  * **RITM (Requested Item):** Lo specifico bene o servizio richiesto nel catalogo.
  * **SCTASK (Catalog Task):** Il compito operativo concreto assegnato al gruppo tecnico per evadere l'ordine.
- **Flussi di Approvazione:** Automazione dei processi di autorizzazione gerarchica o tecnica prima che la richiesta venga presa in carico dai reparti operativi.

---

## 9. Agente Virtuale (Virtual Agent)

Strumento di intelligenza conversazionale integrato in ServiceNow.

- **Automazione del supporto di primo livello:** Chatbot configurabili per guidare gli utenti nella risoluzione autonoma di problemi comuni, nella ricerca di articoli KB o nell'apertura automatica di ticket senza l'intervento umano diretto.

---

## 10. Architettura Tecnica & Struttura Dati

Comprendere i mattoni fondamentali che compongono il database e il funzionamento dell'ambiente ServiceNow.

- **Istanza (Instance):**
  * L'ambiente cloud privato e dedicato all'interno dell'ecosistema ServiceNow, identificabile tramite URL univoco (es. `https://nomeazienda.service-now.com`).
  * Gestita solitamente su tre livelli di ciclo di vita: **Development (Dev)**, **Test (Test/QA)** e **Production (Prod)**.
- **Tabella (Table):**
  * Il contenitore logico dei dati nel database. Le principali tabelle di sistema includono:
    * `task`: Tabella padre di tutti i ticket e le attività.
    * `incident`: Tabella specifica per la gestione degli incidenti.
    * `sys_user`: Tabella anagrafica degli utenti di sistema.
    * `cmdb_ci`: Tabella centrale per i Configuration Item (CMDB).
- **Record (Record):**
  * Una singola riga all'interno di una tabella (es. il singolo ticket `INC0010023` nella tabella `incident`).
- **Campo (Field):**
  * Una colonna di una tabella che rappresenta una specifica proprietà o attributo del record (es. *Short Description*, *Priority*, *State*).

---

## 11. Governance, Automazione & Sviluppo Avanzato

Concetti fondamentali per la gestione delle modifiche, la sicurezza e la configurazione della piattaforma.

- **Application Scope (Ambito dell'Applicazione):**
  * Il perimetro logico di sicurezza e isolamento che delimita script, tabelle e configurazioni custom, evitando che interferiscano con le funzionalità standard del sistema. Le applicazioni custom vivono in uno scope proprio (prefisso `x_`); lo scope Global è da evitare per i nuovi sviluppi.
- **Update Set (Set di Aggiornamento):**
  * Contenitore che registra le modifiche di configurazione (campi, regole, moduli, flussi) effettuate in un'istanza di Development per esportarle e importarle in Test e Production. Cattura la configurazione, non i dati operativi come i ticket.
- **Out-of-the-Box (OOTB):**
  * Tutte le funzionalità, tabelle, moduli e flussi fornite di serie da ServiceNow senza la necessità di personalizzazioni o codice custom.
- **ACL (Access Control List):**
  * Regole di sicurezza che controllano gli accessi in lettura, scrittura, creazione e cancellazione (CRUD) su tabelle e campi specifici in base ai ruoli utente.
- **Flow Designer:**
  * L'ambiente grafico di orchestrazione e automazione visiva per creare flussi di approvazione e processi di lavoro senza scrivere codice complesso.

---

## 12. Termini da Ripassare Prima di un Colloquio

- **SLA / OLA / UC:** Lo SLA è l'impegno verso l'utente (es. risolvere entro 8 ore lavorative), l'OLA è l'accordo interno tra team, l'Underpinning Contract è il contratto con un fornitore esterno. Attenzione alla differenza tra tempo di risposta e tempo di risoluzione.
- **Problem vs Incident:** L'Incident si chiude ripristinando il servizio; il Problem cerca la causa radice per evitare che si ripeta. Il workaround è la soluzione temporanea, il Known Error è il problema documentato con la sua soluzione.
- **Change:** Standard (pre-approvato, a basso rischio), Normal (passa dal CAB) ed Emergency (urgente, approvazione rapida). Ogni Change serio ha analisi dei rischi e piano di rollback.
- **CMDB:** Il database dei Configuration Item (server, applicazioni, servizi) e delle loro relazioni: serve a capire l'impatto di un guasto o di una modifica.
- **Ruoli base:** `itil` per gli operatori di supporto, `admin` per gli amministratori di piattaforma. Principio da ricordare: minimo privilegio, mai admin a tutti.
