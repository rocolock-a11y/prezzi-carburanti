# Prezzi dei carburanti in Italia: un'analisi con Pandas

Analisi dei prezzi di benzina, gasolio, GPL e metano praticati da circa 21.500 distributori italiani, a partire dai dati aperti che il Ministero delle Imprese e del Made in Italy (MIMIT) pubblica ogni mattina.

**[Apri il notebook con codice, tabelle e grafici](analisi_carburanti.ipynb)**

*English version below.*

## Cosa è emerso

Dati del 5 dicembre 2026.

- La benzina self costa in mediana **1,899 €** al litro, il gasolio self **2,177 €**.
- I prezzi sono quasi tutti uguali: 1,899 € è il prezzo di un distributore su cinque e il **68%** vende la benzina self sotto 1,90 €. È l'effetto del tetto ai prezzi (*price cap*) introdotto a ottobre 2026 da Eni e poi da IP, Q8 e Tamoil.
- Al **servito**, a parità di distributore, la benzina costa di solito **20 cent in più** al litro: 10 € su un pieno da 50 litri. Un distributore su tre però non fa differenza.
- Tra le regioni la distanza massima è di appena **3,6 cent** al litro: più economico il Veneto, più cara la Basilicata. La Puglia è 1 cent sopra la media italiana.
- In **autostrada** la benzina self costa in media **3,2 cent** in più al litro.
- In **provincia di Bari** il prezzo medio è in linea con l'Italia (1,902 €). Scegliendo il distributore più economico invece di uno nella media si risparmiano circa 6,60 € su un pieno.

![Quanti distributori stanno sotto 1,90 €, per marchio](grafici/marchi_sotto_1_90.png)

![Prezzo medio della benzina self per regione](grafici/regioni.png)

## Cosa fa il codice

- **Scarica i dati** dal sito del MIMIT e ne tiene una copia locale, che aggiorna se ha più di 12 ore.
- **Pulisce i dati**, risolvendo problemi che non danno errori ma falsano i risultati:
  - un centinaio di righe con il separatore `|` dentro il nome del distributore;
  - la sigla di Napoli, `NA`, che Pandas legge come "valore mancante" (si perderebbero quasi 900 distributori);
  - prezzi fermi da anni e prezzi impossibili, come metano a 0,10 € al kg.
- **Unisce** prezzi e anagrafica dei distributori con `merge` e aggiunge la regione a partire dalla provincia.
- **Analizza** con `groupby`, `pivot_table`, `value_counts` e percentili. Il servito viene confrontato con il self *dello stesso distributore*, per non mescolare impianti diversi.
- **Genera i grafici** con Matplotlib e un riepilogo scritto direttamente dai dati, che resta corretto quando il notebook viene rieseguito.

## Come eseguirlo

Serve Python 3.10 o successivo.

```bash
pip install -r requirements.txt
jupyter notebook analisi_carburanti.ipynb
```

In alternativa si può aprire il notebook in VS Code e usare **Run All**. A ogni esecuzione vengono scaricati i dati del giorno, quindi i risultati cambiano rispetto a quelli riportati qui.

## Fonte dei dati

[MIMIT, Carburanti: prezzi praticati e anagrafica degli impianti](https://www.mimit.gov.it/it/open-data/elenco-dataset/carburanti-prezzi-praticati-e-anagrafica-degli-impianti), licenza [IODL 2.0](https://www.dati.gov.it/iodl/2.0/).

---

## English

An analysis of the petrol, diesel, LPG and methane prices charged by about 21,500 Italian filling stations, based on the open data published every morning by the Italian Ministry of Enterprises (MIMIT).

Main findings, as of 5 December 2026:

- Self-service petrol has a median price of €1.899 per litre. Prices are very uniform: 68% of stations sell it below €1.90, an effect of the price cap introduced by the main oil companies in October 2026.
- Full service usually costs 20 cents more per litre than self-service at the same station.
- The gap between the cheapest and the most expensive region is only 3.6 cents per litre. Motorway stations charge 3.2 cents more on average.

The notebook downloads the data, cleans it (rows broken by separators inside station names, the Naples province code `NA` being read as a missing value, stale and impossible prices), joins prices and stations, and analyses them with Pandas `groupby`, `pivot_table` and percentiles, with charts made in Matplotlib.

---

Progetto di Ettore De Benedictis. [Portfolio](https://rocolock-a11y.github.io/portfolio/)
