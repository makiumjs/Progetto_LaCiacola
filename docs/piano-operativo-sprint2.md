# 🚀 Piano Operativo — Sprint 2: Dati Strutturati, Tabelle Accessibili & Fotogiornalismo

**Progetto:** La Ciacola di Feltre (`makiumjs/Progetto_LaCiacola`)  
**Classe:** 5ITA — **Materia:** GPOI (Gestione Progetto e Organizzazione d'Impresa)  
**Docente:** Prof. Cassarino  
**Periodo:** 11 Dicembre 2026 – **Consegna Tassativa: 15 Gennaio 2027**

---

## 🎯 Sprint Goal (Obiettivo dello Sprint 2)
Arricchire e completare tutte le pagine del portale con:
1. **Tabelle dati pienamente accessibili** (`<table>`, `<caption>`, `<thead>`, `<tbody>`, `<th scope="col">`, `<th scope="row">`).
2. **Liste di definizione (`<dl>`, `<dt>`, `<dd>`)** e marcatori semantici temporali/geografici (`<time datetime="...">`, `<address>`, `<data value="...">`).
3. **Fotogiornalismo ottimizzato**: immagini reali nella cartella `img/` con nomi esclusivamente in **`kebab-case` minuscolo** (es. `museo-civico-facciata.jpg`), inserite in `<figure>` + `<figcaption>` e con attributo `alt` descrittivo (niente link esterni temporanei o URL di Google).
4. **Zero `<div>` e Zero `<span>`**, pipeline W3C **Verde ✅** e navigazione `<nav>` unificata su tutte le 5 pagine.

---

## 🔄 1. Rotazione Obbligatoria dei Ruoli (Sprint 2)

Come previsto da [`docs/pianificazione-sprint.md`](pianificazione-sprint.md), in questo Sprint tutti i ruoli ruotano:

| Feature Team | Pagina | 👑 Scrum Master *(Report + Merge)* | 📚 Product Specialist *(Dati & Foto)* | 🛡️ QA & Accessibilità *(W3C + WCAG)* | 👨‍💻 Core Developer *(HTML5)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Team 1** | [`storia.html`](../storia.html) | **De Marzo** | **Cirillo** (`@ErMagoDaAMagica`) | **Pavan** (`@Sandrino-SixSeven67`) | **Di Dato** (`@lorenzodidato-a11y`) |
| **Team 2** | [`musei.html`](../musei.html) | **Xing** (`@magikoDih`) | **Lika** (`@likassss`) | **Romaniuk** (`@BellaFicha443`) | **Corso** (`@orsoCorso`) |
| **Team 3** | [`eventi.html`](../eventi.html) | **Fongaro** (`@davidefongaro`) | **Fongaro** *(con team)* | **Merlo** (`@andreamerlo-glitch`) | **Pizzolon** (`@albertopizzolon-roma`) |
| **Team 4** | [`mobilita.html`](../mobilita.html) | **Bordin** (`@Brodin67`) | **Bordin** *(con team)* | **Romagna** (`@francesco-roma-gna`) | **Facchin** (`@WorseThanEpstine`) |

---

## 📅 2. Tabella di Marcia del Mese (Scadenza: 15 Gennaio 2027)

| Settimana | Attività Principali | Output Verificabile |
| :--- | :--- | :--- |
| **Settimana 1 (11–18 Dic)** | • Rotazione ruoli e apertura **3 nuove Issue Sprint 2** sulla Board Scrumban.<br>• Creazione nuovi branch `sprint2/teamX-...` da `main` aggiornato.<br>• Progettazione tabelle accessibili e raccolta foto locali in `img/`. | 4 branch `sprint2/...` attivi + 3 Issue per Team in `Todo` / `In Progress`. |
| **Settimana 2 (19 Dic – 4 Gen)** *(Pausa Natalizia / Lavoro Autonomo)* | • Inserimento tabelle (`<caption>`, `<thead>`, `<tbody>`, `<th scope>`).<br>• Inserimento `<dl>`, `<time>`, `<address>` e immagini locali in `img/` (`kebab-case`).<br>• **Team 2 (`musei.html`)**: ripristino obbligatorio della `<table>` orari/tariffe. | Commit regolari di tutti i membri sul proprio branch `sprint2/teamX-...`. |
| **Settimana 3 (5–11 Gen)** | • Collaudo locale (`grep` anti-`div`/`span`, test navigazione `Tab`).<br>• Apertura **Pull Request** verso `main` con template DoD compilato.<br>• Verifica semaforo **Verde ✅** su GitHub Actions (`w3c-validator.yml`). | 4 Pull Request aperte con pipeline CI verde e commento di review del **QA**. |
| **Settimana 4 (12–15 Gen)** | • **Approve & Merge** dello Scrum Master (`CODEOWNERS`).<br>• Consegna **`docs/report-sprint2-teamX.md`** (da [`template-report-sprint.md`](templates/template-report-sprint.md)).<br>• Spostamento di tutte le Issue Sprint 2 in **`Done`** sulla Board. | **Consegna entro il 15 Gennaio 2027** per valutazione ufficiale (scala 1–10). |

---

## 🧭 3. Comandi Git per Iniziare lo Sprint 2

### 👑 FASE 1 — SOLO lo Scrum Master di Sprint 2 (`De Marzo`, `Xing`, `Fongaro`, `Bordin`)
```bash
git checkout main
git pull origin main

# Scegli SOLO il comando del tuo Team:
git checkout -b sprint2/team1-storia     # Team 1 (De Marzo)
git checkout -b sprint2/team2-musei      # Team 2 (Xing)
git checkout -b sprint2/team3-eventi     # Team 3 (Fongaro)
git checkout -b sprint2/team4-mobilita   # Team 4 (Bordin)

# Pubblica il branch su GitHub:
git push -u origin sprint2/teamX-<tema>
```

### 🤝 FASE 2 — I Compagni di Team
```bash
git fetch --all
git checkout sprint2/teamX-<tema>
git pull origin sprint2/teamX-<tema>
```

---

## ✅ 4. Checklist di Consegna (15 Gennaio 2027)
Prima della valutazione del **15 Gennaio**, ogni Team deve avere su `main`:
- [ ] Pagina `.html` aggiornata con `<table>` accessibile, `<dl>`, `<time>`, `<address>` e immagini locali in `img/` (`kebab-case`).
- [ ] Zero `<div>` e zero `<span>` (`grep -rn -i -E "<(div|span)([[:space:]>]|$)" . --include="*.html"` = vuoto).
- [ ] Pull Request approvata dallo **Scrum Master** di Sprint 2 + commento di verifica del **QA** + pipeline CI **Verde ✅**.
- [ ] File `docs/report-sprint2-teamX.md` compilato in tutte le 6 sezioni e unito su `main`.
- [ ] Tutte le 3 Issue di Sprint 2 nella colonna **`Done`** della [Board Scrumban](https://github.com/users/makiumjs/projects/3/views/1).
