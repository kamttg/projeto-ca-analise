# Concessão de benefícios do INSS associados a saúde mental no período de antes, durante e depois da pandemia de COVID-19 no Brasil

Análise das concessões de benefícios do INSS com diagnóstico de **transtornos mentais e comportamentais (CID-10 F00–F99)** de **janeiro/2019 a dezembro/2025**, comparando os períodos **pré-pandemia, durante e pós-pandemia** de COVID-19.

> Projeto desenvolvido a partir de um projeto em grupo do programa Códigos do Amanhã, uma iniciativa do EBANX em parceria com a How Education com foco em Análise de Dados, IA e Big Data. Veja [Origem do projeto e créditos](#origem-do-projeto-e-créditos).

**Ferramentas:** Python (pandas, matplotlib, seaborn, geopandas) · Jupyter Notebook · VS Code

---

## Principais resultados

| | Pré-pandemia<br>jan/2019–fev/2020 | Durante<br>mar/2020–abr/2023 | Pós-pandemia<br>mai/2023–dez/2025 |
|---|---:|---:|---:|
| Concessões por mês (média) | 21.984 | 25.123 | 52.779 |
| Variação em relação ao pré | — | +14,3% | **+140,1%** |
| Participação de menores de 18 anos | 6,1% | 13,3% | **18,0%** |
| Participação de mulheres | 55,4% | 53,9% | 55,1% |

* **O grande aumento veio depois da pandemia.** Durante a pandemia, a média mensal ficou 14,3% acima do pré-pandemia. No pós-pandemia, mais que dobrou (+140,1%).
* **Transtornos globais do desenvolvimento (F84, que inclui o autismo)** foram de 721 para 7.626 concessões por mês, cerca de **10 vezes mais**. O aumento anda junto com o do BPC, benefício voltado a pessoa com deficiência (de 2.443 para 13.553 concessões por mês) e com a participação de menores de 18 anos, que triplicou (+11,9 pontos percentuais).
* **Ansiedade (F41) passou a ser o diagnóstico mais frequente:** de 3.961 para 11.720 concessões por mês (+196%), à frente de **episódios depressivos (F32)**, que caíram 7,7% durante a pandemia e subiram 78,6% no pós.
* **O perfil por sexo muda conforme o diagnóstico:** mulheres são cerca de 70% das concessões por ansiedade, depressão e transtorno bipolar (F41, F32, F33 e F31). Já nas ligadas a álcool e outras drogas (F10 e F19), os homens são mais de 90%.
* **Por habitante**, Santa Catarina (34,1), Rio Grande do Sul (31,0) e Distrito Federal (29,8) têm as maiores taxas anuais por 10 mil habitantes; a média do Brasil é 19,9. Os maiores crescimentos do pré para o pós-pandemia estão em estados do Norte e do Nordeste (ex.: Amapá +361%, Acre +280%, Paraíba +261%), que partiam de taxas mais baixas.

> As conclusões são **descritivas**: os dados mostram *o que* mudou, e não *por que* mudou. Causas como a pandemia, mudanças de regras no INSS ou filas de perícia precisam de outras fontes para serem confirmadas.

![Concessões mensais](graficos/4_1_evolucao_mensal.png)

![Média mensal por período](graficos/4_2_media_por_periodo.png)

![Média mensal por grupo de CID e período](graficos/5_2_cid_por_periodo.png)

![Faixa etária](graficos/6_1_faixa_etaria.png)

![Taxa anual por 10 mil habitantes, por UF](graficos/8_4_mapa_taxa_por_uf.png)

Todos os gráficos estão na pasta [`graficos/`](graficos/) e no [NB05](notebooks/05_analise_e_graficos.ipynb).

---

## Períodos da pandemia

Os períodos seguem as datas da **Organização Mundial da Saúde (OMS)**: a COVID-19 foi caracterizada como pandemia em **11/03/2020**, e o fim da Emergência de Saúde Pública foi declarado em **05/05/2023**.

| Período | Meses | Duração |
|---|---|---:|
| Pré-pandemia | jan/2019 a fev/2020 | 14 meses |
| Durante | mar/2020 a abr/2023 | 38 meses |
| Pós-pandemia | mai/2023 a dez/2025 | 32 meses |

A série usa só anos completos (2019 a 2025). Como os períodos têm durações diferentes, as comparações usam **média mensal** e **percentuais**, e não totais.

---

## Dados

| Fonte | Uso |
|---|---|
| [INSS — Benefícios Concedidos](https://dados.gov.br/dados/conjuntos-dados/inss-beneficios-concedidos) (Portal Brasileiro de Dados Abertos) | um arquivo por mês, jan/2019 a dez/2025 (84 meses) |
| CID-10, capítulo V — tabela de categorias do DATASUS | nomes dos grupos de diagnóstico |
| IBGE — Censo Demográfico 2022 (SIDRA, tabela 4709) | população por UF, para as taxas por habitante |
| IBGE — malhas e localidades (servicodados.ibge.gov.br) | mapas |

**Base final:** 2.951.381 concessões com CID F, 11 colunas: ano, mês, período da pandemia, espécie do benefício, grupo e descrição do CID, sexo, idade, faixa etária, UF e município de residência.

**LGPD:** os dados são públicos e não identificam pessoas. A data de nascimento é usada só para calcular a idade e não fica na base tratada.

---

## Etapas (notebooks)

| Notebook | O que faz |
|---|---|
| [NB01 — Preparação 2019–2020](notebooks/01_preparacao_base_inss_2019_2020.ipynb) | Lê os CSVs brutos de 2019–2020 e usa como base para padronizar layouts diferentes entre os meses e salva um arquivo tratado por ano, conferindo mês a mês o que foi gravado |
| [NB02 — Recorte de saúde mental](notebooks/02_recorte_saude_mental_2019_2020.ipynb) | Filtra o CID F, classifica o período da pandemia e confere as contagens com o NB01 |
| [NB03 — Consolidação](notebooks/03_consolidacao_serie_historica.ipynb) | Junta os recortes de todos os anos, aplica a mesma padronização a todos, fica só com jan/2019–dez/2025 e para com erro se faltar algum mês |
| [NB04 — Conferência com os brutos](notebooks/04_conferencia_brutos_x_base.ipynb) | Compara, mês a mês, a base final com os arquivos brutos do INSS |
| [NB05 — Análise e gráficos](notebooks/05_analise_e_graficos.ipynb) | Evolução no tempo, diagnósticos, perfil, sazonalidade e geografia |

---

## Qualidade dos dados: problemas encontrados e como foram resolvidos

| Problema | Solução |
|---|---|
| Na primeira versão do tratamento, a gravação mês a mês fez sumir meses inteiros de 2019 e 2020, sem nenhuma mensagem de erro | Gravação conferida: depois de salvar, o arquivo é relido e as contagens de cada mês são comparadas com o que foi processado |
| O INSS muda o layout entre os meses: número de colunas, nome das colunas, formato da competência (`janeiro/2019`, `201905`), encoding, CSV ou XLSX, espécie como código (`31`) em vez de nome | Leitura que reconhece cada variação e converte tudo para um padrão único |
| Os recortes de cada período foram tratados em notebooks diferentes, com pequenas diferenças (ex.: 26 grafias diferentes para as espécies de benefício) | Padronização única no NB03, para todos os anos |
| Uma perda parcial de linhas não aparece nas outras conferências | NB04: **2019–2022 e 2025 batem 100% com os brutos**; em 2023–2024 a diferença é de 14 registros em 1,1 milhão (0,001%) |
| De 3% a 7% das concessões a partir de 2021 vêm sem município ("00000-Zerada") | Ficam como `NAO INFORMADO` e fora das análises por UF e município (está indicado nos gráficos) |

**Decisões de método:**
* O **amparo social ao idoso** foi excluído pois é concedido por idade, e não por algum transtorno do CID F.
* Abril/2020 (agências do INSS fechadas) e abril/2022 são quedas reais, conferidas nos arquivos brutos, e não erro de tratamento. Essa queda se deu a greve dos servidores do INSS, que teve início em março de 2022 e foi encerrada em 23 de maio de 2022, o que levou ao aumento da fila de perícias para conseguir o benefício, aumento de benefícios sob análise e consequentemente o aumento do tempo de espera.

---

## Origem do projeto e créditos

<!-- Confira e ajuste com as suas palavras -->
Este projeto nasceu de um trabalho em grupo (4 integrantes) do programa Códigos do Amanhã, em que cada integrante tratou um período dos dados do INSS. Esta versão é individual:

* **Feito por mim:** tratamento dos dados de 2023–2024; revisão e reescrita dos notebooks de preparação, consolidação e análise; notebook de conferência com os dados brutos (NB04); nova definição dos períodos (datas da OMS) e da série (contendo apenas anos completos); ajuste nos gráficos e organização deste repositório.
* **Feito por colegas do grupo:** os recortes de saúde mental de 2021–2022 e 2025–2026, usados no NB03, e as primeiras versões dos notebooks de preparação e análise e a versão inicial dos gráficos.

**Uso de IA:** este projeto contou com apoio de IA (Claude e ChatGPT e Copilot) para escrever, revisar e documentar o código. As decisões de análise, a validação dos resultados e a interpretação são de origem própria.

---

## Como rodar

**Utilize** Python 3.11 ou mais novo e o [VS Code](https://code.visualstudio.com/) (ou o [Cursor](https://cursor.com/)) com as extensões **Python** e **Jupyter**.

1. Baixe o projeto (botão **Code → Download ZIP** no GitHub) ou clone:
   ```bash
   git clone https://github.com/kamttg/projeto-codigos-do-amanha-analise.git
   ```
2. Abra a pasta do projeto no VS Code ou no Cursor e crie o ambiente com as bibliotecas: **Ctrl+Shift+P → Python: Create Environment → Venv**, marcando o `requirements.txt`. Ou, pelo terminal:
   ```bash
   python -m venv .venv
   ```
   ```bash
   # Windows
   .venv\Scripts\activate
   # Mac ou Linux
   source .venv/bin/activate
   ```
   ```bash
   pip install -r requirements.txt
   ```
3. Coloque os dados nas pastas (eles não estão no GitHub, por causa do tamanho):
   * **NB01 e NB02:** os arquivos mensais do INSS de 2019 e 2020 em `dados/brutos/<ano>/` (ex.: `dados/brutos/2019/beneficios-concedidos-01-2019.csv`).
   * **NB03:** os recortes `saude_mental_inss_2021_2022.csv`, `saude_mental_inss_2023_2024.csv` e `saude_mental_inss_2025_2026.csv` em `dados/tratados/`. O de 2019–2020 é gerado pelo NB02.
   * **NB04:** os arquivos mensais do INSS de 2019 a 2025 em `dados/brutos/<ano>/`.
   * **Só a análise (NB05):** a base `saude_mental_inss_serie_historica.csv`, gerada pelo NB03, em `dados/tratados/`.
4. Abra um notebook, clique em **Select Kernel** (canto superior direito) e escolha o ambiente criado. Depois, **Run All**.

O NB05 baixa do IBGE a malha dos municípios do Paraná (seção 8.5), para isso, se mantenha conectado a internet.

```
projeto-codigos-do-amanha-analise/
├── notebooks/            # os 5 notebooks, na ordem
├── dados/
│   ├── brutos/           # arquivos mensais do INSS (não vão para o GitHub)
│   ├── tratados/         # bases geradas pelos notebooks (não vão para o GitHub)
│   └── referencia/       # nomes da CID-10, população do Censo 2022 e mapa das UFs
├── relatorios/           # planilhas de conferência geradas pelos notebooks
├── graficos/             # gráficos em PNG gerados pelo NB05
└── requirements.txt      # bibliotecas usadas
```

---

## Limitações

* A idade é calculada como ano da concessão menos ano de nascimento (pode ficar 1 ano acima da idade exata).
* A taxa por habitante usa a população do Censo 2022 para toda a série.
* A base mostra **concessões** (benefícios novos), e não o total de pessoas recebendo benefício.
