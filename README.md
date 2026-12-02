# Análise de vibração de hélices de drone (DronePropB)

Projeto da disciplina CIN0020 Sinais e Sistemas (2026.2). Usamos sinais de vibração de drones para diferenciar hélices saudáveis de danificadas: primeiro analisando os sinais no tempo e na frequência (entrega 1) e depois treinando classificadores com as características extraídas (entrega 2).

## O que abrir

| Para... | Abra |
|---|---|
| Ver o código e os resultados da entrega 2 | [`notebooks/02_entrega2_modelos_ml.ipynb`](notebooks/02_entrega2_modelos_ml.ipynb) |
| Ver o código da entrega 1 | [`notebooks/01_entrega1_analise_sinais.ipynb`](notebooks/01_entrega1_analise_sinais.ipynb) |
| Ler o relatório final | [`relatorio_latex/2o_relatorio/entrega_02_grupo7_Punk-Bugs.pdf`](relatorio_latex/2o_relatorio/entrega_02_grupo7_Punk-Bugs.pdf) |

O GitHub já mostra os notebooks com todos os gráficos e tabelas. Só é preciso rodar se quiser reproduzir os resultados.

## Como rodar

### Opção 1: Google Colab (sem instalar nada)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vitorcosta7/prop-fault-vibration-analysis/blob/main/notebooks/02_entrega2_modelos_ml.ipynb)

Clique no botão e depois em **Ambiente de execução > Executar tudo**. O notebook baixa sozinho a tabela de características deste repositório. Leva menos de um minuto.

### Opção 2: no seu computador

Com Python 3.10 ou mais novo:

```bash
git clone https://github.com/vitorcosta7/prop-fault-vibration-analysis.git
cd prop-fault-vibration-analysis
pip install -r requirements.txt
jupyter notebook notebooks/02_entrega2_modelos_ml.ipynb
```

Quem usa [`uv`](https://docs.astral.sh/uv/) pode trocar o `pip install` por `uv sync` (as versões estão travadas em `uv.lock`).

## Organização

```
notebooks/         notebooks das duas entregas
data/              tabelas de características e métricas (CSV)
figuras/           gráficos gerados pelos notebooks (fig01 a fig15)
relatorio_latex/   relatório em LaTeX e o PDF
nosso dataset/     os 16 arquivos .mat usados na entrega 1
```

Arquivos em `data/`:

- `caracteristicas_72_arquivos.csv`: uma linha por janela de 1 s, com as características de tempo e frequência dos 72 arquivos usados na entrega 2. É a entrada do notebook 2.
- `auditoria_111_arquivos.csv`: lista dos 111 arquivos do DronePropB e o motivo de cada um ter sido usado ou não.
- `metricas_modelos_entrega2.csv`: métricas finais dos modelos A, B e C (gerado pelo notebook 2).

## Resumo da entrega 2

- Usamos 72 dos 111 arquivos do DronePropB (montagens C1 e C3, com as 3 repetições saudáveis), num total de 3.120 janelas de 1 s.
- Treino e teste foram separados **por arquivo**, para o modelo nunca ser testado numa gravação que já viu.
- Mesmo algoritmo (Random Forest) com três conjuntos de características:

| Modelo | Características | F1-macro | Acurácia |
|---|---|---|---|
| A (tempo) | RMS, pico, fator de crista | 0,50 | 54% |
| B (frequência) | freq. dominante, centroide, entropia, potência em B1 e B3 | **0,74** | **78%** |
| C (combinado) | as oito | 0,68 | 73% |

As características de frequência foram as mais eficazes, e juntar as de tempo piorou o resultado. Detalhes e discussão no notebook e no relatório.

## Dados originais

Os 111 arquivos `.mat` (cerca de 500 MB) não estão no repositório. Eles são do DronePropB (Ismail et al., Mendeley Data, 2024, DOI 10.17632/xkvfjmm8zg.1) e só são necessários para recalcular as características.
