# PaySim | Rilevamento delle frodi nei pagamenti digitali

**Italiano** · [English](./README.md)

**Quanti pagamenti deve controllare un analista antifrode?** Su 16.000 pagamenti simulati del campione di test, Decision Tree ha segnalato 36 operazioni e individuato 15 frodi su 21. Random Forest ha individuato altrettante frodi con 38 controlli e ha ottenuto il risultato migliore nell’ordinare le operazioni per livello di rischio.

[Consulta il notebook, le matrici di confusione e le curve ROC](./PaySim_Fraud_Detection_NM.ipynb) · [Apri in Google Colab](https://colab.research.google.com/github/Nico3009/paysim-fraud-detection/blob/main/PaySim_Fraud_Detection_NM.ipynb) · [Dataset PaySim](https://www.kaggle.com/datasets/ealaxi/paysim1)

## Confronto tra i modelli

Nel campione di test solo 21 pagamenti erano fraudolenti. Un modello che classificasse tutte le operazioni come regolari raggiungerebbe un’**accuratezza del 99,87%** senza individuare alcuna frode. Ho quindi confrontato il numero di frodi rilevate da ciascun modello e il numero di pagamenti regolari inviati al controllo.

| Modello | Frodi rilevate | Falsi allarmi | Precision | Recall | F1 | ROC-AUC |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Decision Tree | 15/21 | 21 | 41,67% | 71,43% | **0,5263** | 0,8565 |
| Random Forest | 15/21 | 23 | 39,47% | 71,43% | 0,5085 | **0,9736** |
| Local Outlier Factor | 14/21 | 1.069 | 1,29% | 66,67% | 0,0254 | 0,8255 |
| Isolation Forest | 3/21 | 809 | 0,37% | 14,29% | 0,0072 | 0,5973 |

## Cosa cambia se il numero di controlli è limitato?

Ho provato ad alzare la soglia del punteggio di rischio di Random Forest. Il grafico mostra quante delle 38 segnalazioni iniziali corrispondevano a frodi e quante a pagamenti regolari.

```mermaid
pie showData
    title Random Forest — 38 controlli alla soglia standard
    "Frodi rilevate" : 15
    "Falsi allarmi" : 23
```

| Regola di Random Forest | Controlli | Frodi rilevate | Falsi allarmi | Frodi non rilevate |
| :--- | ---: | ---: | ---: | ---: |
| Soglia standard | 38 | 15 | 23 | 6 |
| Punteggio di rischio ≥ 80/100 | 14 | 12 | 2 | 9 |

Con la soglia più alta sono serviti **24 controlli in meno**, ma sono sfuggite **3 frodi in più**. Per scegliere la soglia occorre stimare sia le perdite dovute alle frodi sia il costo dei controlli. Il punteggio non è calibrato, quindi 80 punti non equivalgono necessariamente a una probabilità di frode dell’80%.

## Metodo e limiti dell’analisi

- Ho estratto un campione stratificato di 80.000 transazioni simulate con PaySim, di cui 103 fraudolente. Ho usato 64.000 operazioni per l’addestramento e 16.000 per il test.
- Ho applicato un sovracampionamento di tipo SMOTE solo ai dati di addestramento. Sul campione bilanciato ho poi calcolato i parametri per la standardizzazione. Anche i due modelli di rilevamento delle anomalie hanno utilizzato questo campione, costruito con l’aiuto delle etichette di frode.
- L’analisi ricostruisce il progetto del mio master. Tra le variabili figurano i saldi successivi al pagamento e un indicatore antifrode preesistente. Per valutare l’uso in tempo reale occorre verificare quali dati siano disponibili prima di autorizzare il pagamento.
- Con appena 21 frodi nel test, un solo caso modifica il recall di 4,76 punti percentuali. Confronterei quindi i modelli sui dati di un periodo successivo, a parità di controlli disponibili.

## Come eseguire l’analisi

Il [notebook](./PaySim_Fraud_Detection_NM.ipynb) contiene spiegazioni in italiano e grafici già salvati nella sezione 5. Puoi consultare i risultati su GitHub senza scaricare il dataset.

1. Apri il notebook in Colab o Jupyter. Per riprodurre l’ambiente originale, usa Python 3.13 ed esegui il comando seguente in una cella separata.

   ```python
   %pip install numpy==2.3.2 pandas==2.3.2 scikit-learn==1.7.1 matplotlib==3.10.5 kagglehub
   ```

2. Riavvia il kernel ed esegui le celle in ordine. Se il CSV non è presente in locale, KaggleHub scarica la versione 2 di PaySim. Prima del campionamento occorre memoria sufficiente per caricare oltre sei milioni di righe.
3. Nella sezione 6 trovi la simulazione delle soglie di controllo e nella sezione 7 il confronto con i risultati del progetto originale.

---

**Nicola Martiradonna** · Master AMDP · Unitelma Sapienza · 2026
