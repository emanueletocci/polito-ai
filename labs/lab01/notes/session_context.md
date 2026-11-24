# Lab 1 – contesto della sessione di revisione (24–25/11/2026)

Riepilogo del lavoro fatto con Claude Code sul report (`report/latex/main.tex`) e sul notebook (`notebook.ipynb`), per riprendere in futuro.

## Stato dei file

| File | Stato |
|---|---|
| `report/latex/main.tex` / `main.pdf` | Rivisti, non committati. Corpo in 10 pagine (pp. 1–10), logbook in appendice da p. 11 (PDF totale 13 pagine). |
| `report/latex/img/f-007.png` | Nuovo: Figura 7 (quote delle classi in D vs D2). Non tracciato da git. |
| `notebook.ipynb` | Rieseguito per intero sulla GPU (RTX 5070 Ti): metriche identiche alla versione precedente, tempi dei Task 5–6 ~3× più lunghi. Poi alleggerito (vedi sotto). 127 celle. |
| `logbook.md`, `notebook.html` | Cancellati (erano obsoleti). Recuperabili con `git checkout --` finché non si committa. |
| `report/latex/report_corretto_v6.pdf` | Risulta cancellato dal working tree (non da Claude). |
| `notebook_old.ipynb` | Versione dei compagni, solo letta, non modificata. |

**Da fare prima della consegna:** generare a mano l'export HTML del notebook (richiesto dalla traccia), poi commit.

## Decisioni prese

### Stile e formattazione del report
- Introduzione: un solo paragrafo, **impersonale**. Il resto del report resta in prima persona plurale ("we"), coerente con l'esempio delle linee guida.
- Nomi delle feature con `\feat{}` (monospace), nomi delle classi con `\cls{}` (maiuscoletto), escluse le tabelle.
- Risposte: risposta diretta, poi elenco puntato dove aiuta, poi breve commento; numeri solo dove servono (il resto è nelle tabelle).
- Font: 9pt (`extarticle`), margini 1in, Times; logbook portato da `\scriptsize` a `\normalsize` (9pt).
- `placeins` + `\FloatBarrier` prima del Task 2; Figura 4 in `[!b]`, così l'elenco del Setup 2A non è spezzato dalle figure.
- Il limite di 10 pagine è al pelo: ogni aggiunta va compensata con un taglio.

### Contenuti
- Task 1: Cleaning come elenco puntato; risposte sui campioni, stratificazione e scaling semplificate e meno numeriche.
- Task 2A: Setup come elenco di iperparametri; corretto "Brute Force has the highest recall" (falso: DoS Hulk 0.997, PortScan 0.996).
- Task 2B: Tabella 3 con colonna "Variant" e lr diretto; classifica S1–S3 **per macro-F1** (S3 < S2 < S1), spiegata con le curve; il logbook non contiene giudizi di classifica.
- Task 3: tolto D1 dalla Tabella 5 (confronto solo D vs D2, entrambi deduplicati); aggiunta Figura 7; risultati del controfattuale ed effetti della deduplicazione come elenchi.
- Task 4: corretti i 34 falsi allarmi di R8 (30 Benign + 4 DoS Hulk, non 34 Benign) e la scomposizione del calo R5→R7 (anche DoS Hulk); discussa la previsione sbagliata di R8 (macro-F1 doveva salire, è sceso); corretta la conclusione di R8 nel logbook.
- Task 5–6: risposte riorganizzate; tempi aggiornati al nuovo run (es. batch 16: 136.3 s; R20 vs R19: 11.9 s vs 101.3 s).
- Didascalie delle figure verificate e corrette (in particolare Fig. 1, 2, 5, 6; nota "the horizontal axis counts epochs from 0" per Fig. 4 e 8).
- Soglia di rumore 0.05: **mantenuta** (strategia A). Aggiunta la frase sulla misura CPU vs GPU (R3: 0.910 vs 0.952; R16: 0.817 vs 0.782). Questi numeri non sono nel notebook attuale: conservare l'output dell'esecuzione su CPU.
- Introduzione del logbook accorciata (ID con run di partenza, risultati su validation, budget 24 run).

### Notebook
- Risposte alle domande **tolte** dal notebook: restano solo nel report. Al loro posto 11 rimandi del tipo "The answers to the questions of Task 2B are in Section 2.2 of the report."
- Tutti i 41 commenti markdown di `notebook_old.ipynb` sono presenti (resi impersonali, refusi corretti, alcuni riallineati al codice: 5B, 5D, R24, confronto finale).
- Aggiunti: gruppo e membri in testa; cella del grafico della Figura 7 (dopo `D2 = D_nodup`); un titolo `#### Rn (←Rk)` prima di ogni run, come chiedono le raccomandazioni.
- Tolto il bar chart "Class distribution after cleaning" (ridondante).

## Punti ancora aperti
1. **Colonne del logbook**: le raccomandazioni chiedono "What I changed (one thing)" e "What I concluded"; nel report sono ancora "Change" e "Conclusion".
2. **Task 2B**: manca la risposta a "How high are you expecting the too-high LR to be?" (proposta: descrivere la scelta fatta, lr 0.5 = 1000× il baseline).
3. ~~**Coerenza temporale del logbook**~~ **Risolto**: R1 (la frase sulle porte sta nella conclusione e rimanda all'analisi del Task 3), R6 (ipotesi di Alberto, solo sovrapposizione Brute Force/Benign) e R20 (ipotesi di Andrea: stop atteso ~epoca 54, ~150 epoche risparmiate) ora sono tutte coerenti con le informazioni disponibili prima del run. Nessun †: la nota di trasparenza in testa all'Appendice A è stata tolta.
4. **Nota sul primo giro di 24 run scartato** (presente prima della v6, poi tolta): decisione del gruppo se reinserirla.
5. Export HTML del notebook e commit.

## Note operative
- VS Code / LaTeX Workshop ricompila `main.tex` a ogni salvataggio: non lanciare `latexmk` nella cartella del report in parallelo (ha già corrotto `main.pdf` una volta). Per verifiche, compilare in una cartella separata (`latexmk -outdir=...`).
- Se il notebook è aperto in VS Code, dopo modifiche esterne va ricaricato dal disco senza salvare la versione aperta.
- Le copie di backup intermedie erano nella scratchpad di sessione (`/tmp/...`) e potrebbero non esistere più.
