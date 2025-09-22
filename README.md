Primo esperimento in Python per la ricerca di correlazioni non evidenti in un database di test effettuati, divisi per formulazioni

Il programma automatizzato, utilizzando matplotlib, legge il file Excel contenente le colonne numeriche dei test e la colonna
"formulazione", quindi pulisce i fati sostituendo eventuali virgole con punti decimali, rimuove i caratteri non numerici,
converte le colonne numeriche in float e rimuove le righe con dati mancanti.
A questo punto calcola la correlazione lineare tra tutte le proprietà numeriche, in questo modo si genera una heatmap dettagliata
con i valori di correlazione. Quindi viene salvata come .png su Desktop. Questo ha permesso a me di verificare se vi erano
correlazioni non evidenti tra i vari parametri.
Inoltre seleziona alcune proprietà principali come Densità, Forza di snervamento ecc., vosualizza scatter plot a coppie per
queste proprietà e colora i punti in base alla formulazione; quindi salva l'immagine su Desktop. Questo l'ho trovato meno utile
nel mio caso.

Nessun file excel viene modificato durante l'operazione, l'output sono due .png pronte per analisi e report.

Requisiti:
-Python3
-Librerie python: pip install pandas matplotlib seaborn openpyxl

Esempio di utilizzo: python grafici_formulazioni.py
