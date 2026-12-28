# PRIMAL GYM

Web app per smartphone che tiene traccia della scheda di allenamento e gestisce i tempi di recupero. Tutto il codice è in un unico file, `index.html`, senza installazione né server.

## Funzionalità

- Due schede, **Sessione A** e **Sessione B**
- Peso, ripetizioni e RIR per ogni serie, pre-compilati con gli ultimi valori (RIR escluso)
- Timer di recupero (180 s o 75 s), con avviso visivo e sonoro
- Grafici: peso massimo con 1RM stimato, volume, sforzo percepito, durata
- Punteggio di consistenza del volume e avviso di possibile affaticamento
- Carico proposto (+1 kg) se l'ultima volta la serie era a RIR 3 o più
- Energia da 1 a 5, trend del volume, report mensile da salvare in PDF e copia dei dati per un assistente IA
- Note per sessione, storico, esportazione e importazione del backup in JSON

## Come si usa

1. Scegli la sessione.
2. Controlla o modifica peso e ripetizioni, seleziona il RIR.
3. Tocca **✓** subito dopo ogni serie fatta.
4. Avvia il recupero.
5. A fine allenamento aggiungi una nota (facoltativa) e tocca **Salva progressi**.

## Pubblicazione su GitHub Pages

1. Carica `index.html`, `README.md` e `LICENSE` in un repository.
2. Vai su **Settings → Pages**.
3. Scegli il branch `main` e salva.

## Dati e privacy

I dati restano nel `localStorage` del browser e l'app non li invia a nessun server. Possono andare persi cancellando i dati del browser o cambiando telefono: esporta spesso un backup. Il file di backup contiene anche le tue note, quindi non caricarlo in un repository pubblico.

La pagina scarica da servizi esterni [Chart.js](https://www.chartjs.org/) (cdnjs) e il font Barlow (Google Fonts). Serve quindi una connessione, almeno per il primo caricamento.

## Personalizzazione

Esercizi, serie e tempi di recupero (`rest`) si modificano nell'oggetto `PLANS` dentro `index.html`. Non cambiare gli `id` degli esercizi già usati, altrimenti lo storico non viene più collegato.

## Limiti

- Su iPhone la vibrazione non è supportata.
- Tieni l'app aperta e lo schermo acceso per ricevere l'avviso del timer.
- 1RM, suggerimenti e avviso di affaticamento sono stime basate su regole semplici. Non sostituiscono il parere di un professionista.

## Licenza

Distribuita con licenza [MIT](LICENSE). Chart.js e Barlow mantengono le rispettive licenze.
