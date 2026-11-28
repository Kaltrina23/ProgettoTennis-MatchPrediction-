# Predizione dell'esito di match di tennis ATP

Progetto universitario di Machine Learning sviluppato nell'ambito del corso **AI Lab**.

## Obiettivo

Il progetto analizza dati storici di match di tennis ATP per costruire modelli di classificazione in grado di prevedere se il giocatore favorito, individuato in base al win rate storico, vincerà la partita oppure subirà un upset.

## Dati

Il notebook utilizza file CSV del **Match Charting Project**. Inserire i file nella cartella `data/`:

- `charting-m-matches.csv`
- `charting-m-points-to-2009.csv`
- `charting-m-points-2010s.csv`
- `charting-m-points-2020s.csv`

I dataset non sono inclusi nel repository. Prima di eseguire il notebook, procurarsi i file originali e salvarli nella cartella `data/`.

## Metodologia

Il notebook segue le principali fasi del processo di analisi:

1. Caricamento, esplorazione e controllo della qualità dei dati.
2. Pulizia dei dati e codifica delle variabili categoriche.
3. Feature engineering con statistiche storiche dei giocatori, tra cui win rate, forma recente, risultati testa a testa (H2H) e giorni di riposo.
4. Suddivisione temporale dei dati in training set e test set, per rispettare l'ordine cronologico ed evitare data leakage.
5. Addestramento e ottimizzazione dei modelli con `TimeSeriesSplit` e `RandomizedSearchCV`.
6. Valutazione e confronto dei modelli.
7. Analisi dell'importanza delle feature e degli errori di previsione.

## Modelli

- **Random Forest**
- **XGBoost**

I modelli vengono confrontati anche con una baseline che prevede sempre la vittoria del favorito.

## Metriche e analisi

La valutazione considera Accuracy, Precision, Recall, F1-score, ROC-AUC e Brier Score. Il notebook include inoltre la curva ROC, la matrice di confusione, l'analisi della calibrazione delle probabilità, la feature importance (MDI e permutation importance) e un'analisi degli errori. Per confrontare alcune distribuzioni tra previsioni corrette ed errate viene utilizzato il test U di Mann–Whitney.

## Tecnologie utilizzate

- Python
- Pandas e NumPy
- Scikit-learn
- XGBoost
- Matplotlib e Seaborn
- SciPy
- Jupyter Notebook


## Struttura del progetto

```text
.
├── data/
│   └── (file CSV del Match Charting Project)
├── images/
│   └── (grafici generati dal notebook)
├── tennis_prediction_consegna.ipynb
├── requirements.txt
└── README.md
```

I nomi e la struttura delle cartelle `data/` e `images/` corrispondono a quelli impostati nel notebook.
