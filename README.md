# Análise de Sinais de Vibração de Drones e Detecção de Falhas em Hélices

Projeto desenvolvido para a disciplina **CIN0020 – Sinais e Sistemas (2026.2)** — Centro de Informática (CIn/UFPE), utilizando o conjunto de dados **DronePropB** (*Ground Testing Dataset for Commercial Drones with Defective Propellers*).

O projeto investiga sinais reais de vibração de um acelerômetro piezoelétrico (amostrado a **10.000 Hz**) para comparar hélices saudáveis e danificadas nos domínios do **tempo** e da **frequência**, e avaliar modelos de **Machine Learning** na detecção de falhas.

---

## Estrutura do Repositório

```text
prop-fault-vibration-analysis/
├── notebooks/
│   ├── 01_entrega1_analise_sinais.ipynb   # 1ª Entrega: análise temporal, FFT, resolução, aliasing e velocidade
│   └── 02_entrega2_modelos_ml.ipynb       # 2ª Entrega: auditoria (111→72), modelos A/B/C e análise de erros
├── data/
│   ├── auditoria_111_arquivos.csv         # Inventário e verificação MD5 dos 111 arquivos do DronePropB
│   ├── caracteristicas_janelas_entrega1.csv # Features das 720 janelas (16 arquivos da 1ª entrega)
│   ├── caracteristicas_72_arquivos.csv    # Features das 3.120 janelas (72 arquivos válidos da 2ª entrega)
│   ├── metricas_modelos_entrega2.csv      # Métricas globais out-of-fold (Modelos A, B e C)
│   └── metricas_por_fold_entrega2.csv     # Métricas detalhadas por fold
├── figuras/                               # Gráficos em alta resolução (fig01 a fig15) para relatório e slides
├── nosso dataset/                         # 16 arquivos .mat selecionados na 1ª entrega
├── pyproject.toml                         # Dependências Python gerenciadas com uv
├── uv.lock                                # Versões travadas para reprodutibilidade
└── .gitignore                             # Ignora /dataset/ (111 arquivos .mat, ~500 MB) e .venv/
```

---

## Resumo das Entregas

### 1ª Entrega — Análise e Extração de Características (`01_entrega1_analise_sinais.ipynb`)
- **Recorte exploratório:** 16 arquivos do acelerômetro piezoelétrico (10 kHz), organizados em 4 grupos (`SP1/C1`, `SP3/C1`, `SP1/C3`, `SP3/C3`), divididos em janelas de 1 s (10.000 amostras, $\Delta f = 1\text{ Hz}$).
- **Domínio do tempo:** a amplitude de vibração (`RMS`, `desvio padrão`, `pico`) depende mais da velocidade do motor, da montagem e da tensão da bateria do que do defeito isolado. Com média próxima de zero, `RMS ≈ desvio padrão`, porém o `desvio padrão` é imune a *offset* DC.
- **Domínio da frequência (FFT):** os picos principais correspondem à frequência de rotação ($f_{\text{rot}} \approx 56\text{ Hz}$ em `SP1` e $133\text{–}140\text{ Hz}$ em `SP3`) e seus harmônicos. Em `SP3/C3` (bateria estável), o defeito transfere energia do 3º harmônico (~414 Hz) para a fundamental (~140 Hz), elevando a potência relativa em B1 de ~40% para ~84% mesmo com RMS quase inalterado.
- **Resolução espectral e aliasing:** demonstração experimental de $\Delta f = 1/T$ (0,05 s a 2 s) e do efeito de *aliasing* ao subamostrar para 500 Hz (pico de 402,5 Hz dobrando falsamente em 97,5 Hz sem filtro anti-aliasing).

### 2ª Entrega — Treinamento, Avaliação e Comparação dos Modelos (`02_entrega2_modelos_ml.ipynb`)

#### Seleção dos dados (111 → 72 arquivos válidos)
Para eliminar o vazamento de dados (*data leakage*) entre janelas do mesmo ensaio e permitir separar **arquivos saudáveis e danificados distintos** entre treino e teste, auditamos todos os 111 arquivos `.mat` originais do DronePropB:
- **Excluídos 3 arquivos `C4/SP0`:** não possuem `BatteryVolt` nem `IMUData`, duram 120 s, têm pico fixo em 60 Hz (ruído de rede) e não têm classe danificada correspondente.
- **Excluídos 36 arquivos `C2`:** verificação por **hash MD5** comprovou que todos os 9 arquivos saudáveis de `C2` são **cópias binárias exatas** dos 9 saudáveis de `C1`, o que causaria duplicação/vazamento.
- **Selecionados todos os 72 arquivos únicos e válidos (`C1` e `C3`, `SP1–SP3`, `F0` com repetições `R1–R3`, e `F1–F3` com severidades `SV1–SV3`)**, totalizando **3.120 janelas de 1 s** (960 saudáveis e 2.160 danificadas).

#### Metodologia e Resultados Principais
- **Algoritmo:** `RandomForestClassifier` (`n_estimators=200`, `max_depth=8`, `min_samples_leaf=2`, `class_weight='balanced'`, `random_state=42`).
- **Divisão treino/teste (idêntica nos 3 modelos):** validação cruzada **3-fold estritamente por arquivo** (`Fold k = R_k + SV_k`), garantindo zero sobreposição de arquivos entre treino e teste.

| Modelo | Características | Acurácia | Precisão (danif.) | Recall (danif.) | F1-score (danif.) | F1-macro |
|---|---|---:|---:|---:|---:|---:|
| **Modelo A (Tempo)** | `desvio`, `pico`, `fator_crista` | 54,0% | 70,3% | 58,1% | 0,636 | 0,505 |
| **Modelo B (Frequência)** | `f_dom`, `centroide`, `entropia`, `Prel_B1`, `Prel_B3` | **78,0%** | **84,1%** | **84,3%** | **0,842** | **0,742** |
| **Modelo C (Combinado)** | União das 8 características (A + B) | 72,9% | 80,4% | 80,6% | 0,805 | 0,682 |

![Matrizes de confusão dos Modelos A, B e C](figuras/fig12_matrizes_confusao.png)

![Importância das características no Modelo C](figuras/fig14_importancia_features.png)

#### Principais Conclusões
1. **Frequência superou amplamente o Tempo (+24,0 p.p. em acurácia):** o domínio espectral captura a redistribuição de energia nos harmônicos da rotação mesmo quando a amplitude no tempo não distingue a falha.
2. **Combinar os dois domínios (Modelo C) não melhorou o desempenho:** a análise de *Permutation Importance* no teste inédito mostrou que todas as 5 características espectrais lideram a generalização, enquanto as variáveis temporais de amplitude (`desvio`, `pico`) sofrem com variações de velocidade, montagem e bateria, gerando sobreajuste aos arquivos de treino.
3. **Importância da validação por arquivo:** uma divisão aleatória por janela infla artificialmente a acurácia em +16 a +21 p.p. (chegando a ~94–95%) e mascara a queda real de generalização do Modelo C.

---

## Como Reproduzir Localmente

Este projeto usa [`uv`](https://docs.astral.sh/uv/) para gerenciar o Python e as dependências definidas em `pyproject.toml`:

```bash
# 1. Instalar dependências e criar o ambiente virtual isolado (.venv)
uv sync

# 2. Abrir o Jupyter Lab para explorar ou reexecutar os notebooks
uv run jupyter lab
```

> **Nota sobre os dados:** os 111 arquivos `.mat` brutos do DronePropB (~500 MB) ficam fora do Git (`/dataset/` está no `.gitignore`). O notebook `02_entrega2_modelos_ml.ipynb` executa normalmente usando os CSVs leves já salvos em `data/`, e também reexecuta a extração completa automaticamente caso os `.mat` estejam em `dataset/`.

---

## Referências
- Ismail, M. A. A. et al. *DronePropB: Ground Testing Dataset for Commercial Drones with Defective Propellers*. Mendeley Data, 2024. DOI: `10.17632/xkvfjmm8zg.1`.
- Ismail, M. A. A. et al. *DronePropA: Motion trajectories dataset for defective drones*. Data in Brief, v. 60, 2025.
- Oppenheim, A. V.; Willsky, A. S. *Sinais e Sistemas*. 2ª ed. Pearson.
