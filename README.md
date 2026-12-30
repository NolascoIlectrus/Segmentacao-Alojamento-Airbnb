# Segmentacao-Alojamento-Airbnb

Projeto de **segmentação de alojamentos Airbnb em Berlim** para a unidade curricular de *Manipulação de Dados & Machine Learning*. O objetivo é identificar perfis de alojamento através de **PCA** e **métodos de clustering**, explicando como as escolhas de dados e de representação influenciam os resultados.

## Dataset

| Campo | Valor |
|---|---|
| Cidade | Berlim (Berlin), Alemanha |
| Fonte | [Inside Airbnb — Get the Data](https://insideairbnb.com/get-the-data/) |
| Ficheiro | `data/berlin_listings_2026-09-19.csv.gz` |
| Data de recolha | 19 de setembro de 2026 |
| Unidade de observação | Um anúncio (`id` do Airbnb) |
| Amostra de análise | 2000 observações (amostragem aleatória) |

O ficheiro `listings.csv.gz` contém a lista completa de anúncios recolhida pelo Inside Airbnb numa única data — não combinamos recolhas de momentos diferentes.

## Variáveis utilizadas

Seis variáveis quantitativas (dentro do limite de 4–6 do enunciado), cobrindo as dimensões preço, dimensão física, permanência e atividade:

1. `price` — preço por noite
2. `accommodates` — capacidade máxima de hóspedes
3. `bedrooms` — número de quartos
4. `minimum_nights` — estadia mínima
5. `availability_365` — disponibilidade anual
6. `reviews_per_month` — atividade / avaliações mensais

Variáveis categóricas de contexto: `room_type`, `neighbourhood_cleansed`. A variável `bathrooms` foi avaliada mas excluída por redundância com `bedrooms`/`accommodates`.

## Metodologia

O notebook `airbnb_berlim_projecto.ipynb` está organizado nas etapas do enunciado:

- **E1 — Enquadramento:** perguntas de investigação e destinatários das conclusões.
- **E2 — Exploração inicial:** análise univariada e bivariada das variáveis.
- **E3 — Preparação dos dados:** pipeline reprodutível (limpeza, tratamento de outliers, padronização) desde o ficheiro original até à matriz `X`.
- **E4 — PCA:** componentes principais sobre a matriz padronizada (equivalente à matriz de correlação).
- **E5 — Clustering:** comparação de **K-Means**, **hierárquico (Ward)** e **DBSCAN** sobre a mesma matriz e as mesmas observações.
- **E6 — Interpretação:** perfis dos grupos em unidades originais, implicações práticas, limitações e validação.
- **E7 — Etapa opcional:** HDBSCAN sobre três representações (matriz original, componentes PCA, UMAP) para testar o efeito da representação nos grupos.

## Principais resultados

A solução de referência (K-Means, k=3) identifica três perfis:

| Cluster | Perfil | Características |
|---|---|---|
| 0 (~70%) | **Mainstream** | Preço mediano ~126 USD/noite, 2–3 hóspedes, ~1 quarto, ~229 dias disponíveis/ano |
| 1 (~21%) | **Premium / grande capacidade** | ~295 USD/noite, ~6 hóspedes, ~2,5 quartos, quase só *entire home/apt* |
| 2 (~9%) | **Estadia longa / baixa atividade** | ~59 USD/noite, estadia mínima mediana ~92 noites, ~0,29 avaliações/mês |

Conclusões-chave:

- A **representação dos dados tem um efeito dominante** na segmentação — mais do que a escolha do algoritmo. O HDBSCAN encontrou 6 grupos na matriz original, 2 nos componentes PCA e 8 na representação UMAP.
- A estrutura robusta é o eixo grosseiro **preço–capacidade–permanência**; segmentações finas dependem do método e devem ser comunicadas com cautela.
- O DBSCAN fragmentou os dados (9–14 grupos, ~37% de ruído), indicando que não existe estrutura densa bem separada.

## Estrutura do projeto

```
├── airbnb_berlim_projecto.ipynb   # Notebook principal (todas as etapas)
├── data/
│   └── berlin_listings_2026-09-19.csv.gz
├── relatorio/
│   ├── Enunciado_Projeto_DMML_26_27_Airbnb.pdf
│   ├── Relatorio - DMML_26.pdf
│   └── Apresentacao - DMML_26.pdf
├── requirements.txt
└── README.md
```

## Como executar

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook airbnb_berlim_projecto.ipynb
```

## Reprodutibilidade

- `RANDOM_STATE = 42` fixo em todo o notebook.
- Pipeline determinístico desde o ficheiro original até à matriz final.
- Todas as decisões de preparação estão registadas em tabelas dentro do notebook.

## Autores

| Membro | Contribuição principal |
|---|---|
| Pedro Baptista | E1–E3: enquadramento, exploração e pipeline de preparação |
| Osvaldo Simão | E4–E7: PCA, clustering, interpretação e etapa opcional (HDBSCAN/UMAP) |
| Ambos | Revisão mútua do notebook, relatório e slides |

## Limitações

1. Amostra de 2000 anúncios de uma única data — não representa toda a cidade nem o tempo.
2. Preço anunciado ≠ receita; disponibilidade ≠ ocupação.
3. Variáveis de localização (bairro) não entraram nas distâncias.
4. Clustering é exploratório; os grupos não são "tipos reais" e dependem das variáveis e da métrica escolhidas.
