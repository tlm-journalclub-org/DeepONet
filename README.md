# DeepONet

Lab pratico sulle Deep Operator Networks per il journal club [Trento Local Minimum](https://github.com/tlm-journalclub-org).

**Talk:** Deep Operator Network: from basis to radiation chemistry (Lorenzo Castelli, UniTN & NEST)  
**Ambiente:** Jupyter Notebook su Google Colab (gira anche su CPU in pochi minuti)

Di solito una rete neurale impara una funzione: un vettore entra, un numero esce. Una **DeepONet** impara un **operatore**: una funzione intera entra, un'altra funzione intera esce. Lo vediamo sull'esempio più semplice possibile, l'equazione di Poisson in una dimensione, $-u'' = f$ con $u(0) = u(1) = 0$: data la $f$, la rete restituisce la soluzione $u$.

---

## Struttura

| File | Contenuto | Colab |
|------|-----------|-------|
| `lab_deeponet.ipynb` | Dati esatti per Poisson 1D, una DeepONet scritta da zero in PyTorch, training, soluzioni, dimensione latente | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tlm-journalclub-org/DeepONet/blob/main/lab_deeponet.ipynb) |

| # | Sezione | Domanda |
|---|---|---|
| 1 | Il problema | Che cosa vuol dire "imparare un operatore"? |
| 2 | La DeepONet | Come fa una rete a prendere in ingresso una funzione? |
| 3 | Training | Quanto ci mette a imparare? Quali frequenze impara prima? |
| 4 | Le soluzioni | Le soluzioni predette sono buone? Anche su una griglia mai vista? |
| 5 | La dimensione latente $p$ | Quante "funzioni di base" servono alla rete? |
| 6 | Che cosa ha imparato il trunk | La rete ha riscoperto i seni? |

**Dati:** generati nel notebook in forma esatta: $f$ è una somma di 10 seni con coefficienti casuali, e la soluzione $u$ si scrive in forma chiusa. Niente download.  
**Modello:** una DeepONet (branch + trunk, MLP da 3 strati) scritta in PyTorch, ~19k parametri.  
**Tempi:** circa 3 minuti in tutto su una CPU recente (mezzo minuto per ogni training).

---

## Setup

### Opzione A
1. Cliccare sul pulsante "Open in Colab" per aprire il notebook in Google Colab
2. (Facoltativo) Selezionare il runtime **T4 GPU** da Colab: velocizza i training, ma non è necessario
3. Eseguire il notebook

### Opzione B — VSCode + (optional) GPU Colab

È possibile eseguire i notebook direttamente in VSCode usando le GPU gratuite di Google Colab, senza aprire il browser.

1. Installare l'estensione **Colab** dal marketplace di VSCode
2. Aprire il notebook `.ipynb`
3. In alto a destra, cliccare su **Select Kernel → Existing Jupyter Server**
4. Scegliere **Connect to Google Colab** e autenticarsi con il proprio account Google
5. Selezionare il runtime **T4 GPU** da Colab

In questo modo si lavora nell'editor locale con la GPU hostata da Google.

### Opzione C — Locale

```bash
pip install -r requirements.txt
jupyter lab
```

---

## Crediti

Basato sul materiale di Lorenzo Castelli sulle DeepONet.  
Riferimento: L. Lu, P. Jin, G. Pang, Z. Zhang, G. E. Karniadakis, *Learning nonlinear operators via DeepONet based on the universal approximation theorem of operators*, Nature Machine Intelligence 3, 218–229 (2021).
