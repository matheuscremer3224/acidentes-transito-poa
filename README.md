# Acidentes de trânsito em Porto Alegre — análise exploratória

Análise de **90.865 acidentes de trânsito** registrados pela EPTC entre **01/01/2021** e **07/12/2026**, feita em Python com os dados abertos da Prefeitura de Porto Alegre, para apoiar decisões de segurança viária: onde, quando e em que tipo de acidente agir primeiro.

Notebook completo: [`notebooks/analise_acidentes_poa.ipynb`](notebooks/analise_acidentes_poa.ipynb)

## Problema

A equipe de segurança viária da Prefeitura tem verba limitada para fiscalização, campanhas e obras, e precisa saber onde e quando agir primeiro. Cada pergunta deste projeto apoia uma decisão:

| Pergunta | Decisão que ela apoia | Colunas usadas |
| --- | --- | --- |
| 1. Os acidentes estão subindo ou caindo ao longo dos anos? | Avaliar se as ações atuais estão funcionando | `data` |
| 2. Em que dias e horários há mais acidentes? | Quando colocar mais fiscalização nas ruas | `dia_sem`, `hora` |
| 3. Quais tipos de acidente são mais comuns e quais matam mais? | Que tipo de campanha fazer (pedestres, colisão etc.) | `tipo_acid`, `fatais` |
| 4. Quais vias concentram mais acidentes? | Onde fazer obra, radar ou sinalização | `log1` |
| 5. Qual o peso das motos nos acidentes com vítima fatal? | Se vale uma campanha específica para motociclistas | `moto`, `fatais` |
| 6. Acidentes à noite são mais graves que de dia? | Se vale reforçar iluminação, blitz e fiscalização noturna | `noite_dia`, `fatais`, `feridos_gr` |

## Principais resultados

- **Tendência (2021–2025)** — Entre os anos completos, os acidentes registrados **subiram 44,77%** (+5.550 ocorrências), passando de **12.398** em 2021 para **17.948** em 2025 (com recuo pontual em 2024 para **15.017**). O ano de 2026 (**16.055** até 07/12/2026) está incompleto e não entra na comparação direta. O crescimento no período indica necessidade de revisar e intensificar as ações de segurança viária.
- **Quando** — Os acidentes concentram-se nos dias úteis, com pico na **sexta-feira (15.423)** e na **quarta-feira (14.769)** — bem acima de **sábado (10.105)** e **domingo (7.389)** — e nas faixas das **8h** e das **17h–18h** (horários de entrada e saída do trabalho). Reforçar a fiscalização e a gestão de tráfego nesses períodos gera maior impacto.
- **Tipos mais comuns vs. mais letais** — **Colisão (37.421 acidentes; 32 fatais; 0,9 por 1.000)** e **abalroamento (33.109 acidentes; 122 fatais; 3,7 por 1.000)** lideram em volume, mas **atropelamento (4.086 acidentes)** tem de longe a maior letalidade: **37,2 vítimas fatais a cada 1.000 acidentes** e **152 mortes** no total — seguido por **queda (16,0 por 1.000; 37 fatais)** e **choque (15,7 por 1.000; 129 fatais)**. Campanhas e engenharia voltadas à travessia segura de pedestres atacam o tipo de acidente que mais mata.
- **Onde** — As 10 vias com mais registros somam **21.302 acidentes (23,44% do total)**, lideradas por **Av. Protásio Alves (3.759)**, **Av. Ipiranga (3.370)** e **Av. Assis Brasil (3.147)**. São corredores prioritários para estudos de sinalização, fiscalização eletrônica e intervenções viárias.
- **Motos** — Motocicletas aparecem em **30,5%** de todos os acidentes, mas em **53,3%** dos acidentes com vítima fatal. O peso desproporcional nos casos graves justifica campanhas e políticas específicas voltadas à proteção de motociclistas.
- **Turno (dia vs. noite)** — Os picos de volume ocorrem durante o dia (como mostra o mapa de calor), com **64.286 acidentes de dia** contra **26.579 à noite**. Porém, à noite há mais mortes em números absolutos (**249** vs **231**), a taxa de letalidade é **2,6x maior** (**9,37** vs **3,59** vítimas fatais por 1.000 acidentes; **0,90%** vs **0,35%** dos acidentes com morte) e a proporção de feridos graves quase triplica (**12,10%** vs **4,08%**). Mesmo com menos ocorrências registradas, quando um acidente acontece à noite ele tende a ser muito mais grave — o que reforça a importância de iluminação, blitz e controle de velocidade no período noturno.

![Acidentes por ano](imagens/acidentes_por_ano.png)
![Acidentes por dia e hora](imagens/mapa_dia_hora.png)
![As 10 vias com mais acidentes](imagens/top_vias.png)
![Letalidade por tipo](imagens/letalidade_por_tipo.png)

## Dados

- **Fonte:** [Acidentes de Trânsito – Acidentes](https://dadosabertos.poa.br/dataset/d6cfbe48-ee1f-450f-87f5-9426f6a09328), EPTC / Portal de Dados Abertos de Porto Alegre (licença CC-BY). Mantido pela Equipe Armazém de Dados de Mobilidade da EPTC (EAMOB/CIET), com atualização mensal.
- **Extração usada:** 14/12/2026, com **90.873 registros brutos** e **34 colunas** (**90.865 acidentes válidos** após a remoção de 8 datas impossíveis, posteriores à extração), cobrindo o período de **01/01/2021 a 07/12/2026**.
- **Uma linha = um acidente**, identificado pela coluna `idacidente`.

Colunas principais, segundo o dicionário de dados da EPTC:

| Coluna | O que é |
| --- | --- |
| `data`, `hora`, `dia_sem`, `noite_dia` | Quando o acidente aconteceu (data, hora, dia da semana e turno) |
| `log1`, `log2` | Rua do acidente e, se foi num cruzamento, a rua que cruza com ela |
| `regiao` | Zona da cidade segundo os postos de fiscalização da EPTC (não são bairros) |
| `tipo_acid` | Tipo do acidente (ex.: colisão, abalroamento, atropelamento, choque) |
| `feridos`, `feridos_gr` | Número de feridos e de feridos graves |
| `mortes`, `morte_post`, `fatais` | Mortes no local, mortes em até 30 dias por causa do acidente, e o total das duas |
| `auto`, `moto`, `bicicleta`, `onibus_urb`, `caminhao` … | Quantos veículos de cada tipo se envolveram |
| `ups` | Unidade padrão de severidade: peso dado ao acidente conforme a gravidade |

## Método

Python (**Pandas** e **Matplotlib**) no Google Colab.

**Limpeza e decisões**

- Coluna `data` convertida para data, com as colunas auxiliares `ano` e `mes`. A hora foi convertida para número inteiro (`hora_num`).
- Colunas de contagem (feridos, mortes, veículos) convertidas para número inteiro; valores vazios tratados como `0`.
- Duplicados pelo `idacidente`: **0** encontrados.
- **Datas impossíveis:** **7 registros** com data no futuro (como `03/10/2202`, erro de digitação na fonte) foram removidos antes das análises.
- **Vítimas fatais:** usada a coluna `fatais`, que segundo o dicionário de dados é `mortes` + `morte_post`. A regra foi conferida no código e bate em **100%** das linhas.
- **Letalidade:** calculada como vítimas fatais a cada **1.000 acidentes**, permitindo comparar categorias de tamanhos diferentes.
- Colunas quase vazias (`log2`, `predial1`, `queda_arr`, `consorcio`) não entram nas análises. Cerca de **8%** dos acidentes não têm latitude e longitude (`7.727`) e **858** não têm hora — esses registros ficam fora apenas das análises que dependem dessas colunas.

## Limitações

- Os dados consideram apenas acidentes registrados pela EPTC; acidentes sem registro ficam de fora.
- Não há dados de volume de trânsito por via, então "mais acidentes" não significa "via mais perigosa por veículo que circula".
- O ano de 2026 está incompleto (dados até 07/12/2026).
- A análise mostra associações estatísticas, não relações de causa e efeito.

## Como reproduzir

1. Abra [`notebooks/analise_acidentes_poa.ipynb`](notebooks/analise_acidentes_poa.ipynb) no [Google Colab](https://colab.research.google.com/) (**Arquivo › Abrir notebook › GitHub**, e cole o link deste repositório).
2. Clique em **Ambiente de execução › Executar tudo**. A planilha usada (extração de 14/12/2026) está guardada em `dados/`, então o resultado é sempre o mesmo, mesmo que o portal da Prefeitura atualize o arquivo.

## Autor

Matheus Bastos Cremer · estudante de Ciência de Dados · Porto Alegre — [LinkedIn](https://www.linkedin.com/in/matheus-bastos-cremer-072779165/)
