# Acidentes de trânsito em Porto Alegre — análise exploratória

Análise de **90.474 acidentes de trânsito** registrados pela EPTC entre **01/01/2021** e **30/11/2026**, feita em Python com os dados abertos da Prefeitura de Porto Alegre, para apoiar decisões de segurança viária: onde, quando e em que tipo de acidente agir primeiro.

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

- **Tendência (2021–2025)** — Entre os anos completos, os acidentes registrados **subiram 44,8%** (de **12.398** em 2021 para **17.947** em 2025, com leve recuo pontual em 2024 para 15.017). O ano de 2026 (**15.665** até novembro) está incompleto e não entra na comparação direta. O avanço contínuo indica necessidade de revisar e intensificar as ações de segurança viária.
- **Quando** — Os acidentes concentram-se nos dias úteis, com pico na **sexta-feira (15.335 registros)** e nas faixas das **8h** e das **17h–18h** (horários de entrada e saída do trabalho). Reforçar a fiscalização e a gestão de tráfego nesses períodos gera maior impacto.
- **Tipos mais comuns vs. mais letais** — **Colisão (37.189)** e **abalroamento (33.019)** são os mais frequentes, mas **atropelamento** tem de longe a maior taxa de letalidade (**37,1 vítimas fatais a cada 1.000 acidentes** e **151 mortes** no total). Campanhas e engenharia voltadas à travessia segura de pedestres salvam mais vidas por real investido.
- **Onde** — As 10 vias com mais registros somam **21.217 acidentes (23,5% do total)**, lideradas pela **Av. Protásio Alves (3.750)**, **Av. Ipiranga (3.360)** e **Av. Assis Brasil (3.136)**. São corredores prioritários para estudos de sinalização, fiscalização eletrônica e intervenções viárias.
- **Motos** — Motocicletas aparecem em **30,5%** de todos os acidentes, mas em **53,3%** dos acidentes com vítima fatal. O peso desproporcional justifica campanhas específicas voltadas à proteção de motociclistas.
- **Turno (dia vs. noite)** — Embora a noite concentre menos acidentes (**26.477** vs **63.997** de dia), sua taxa de letalidade é **2,6x maior** (**9,37** vs **3,59** vítimas fatais por 1.000 acidentes) e a proporção de acidentes com feridos graves quase triplica (**12,07%** vs **4,07%**). Iluminação, blitz e controle de velocidade à noite atacam os casos mais severos.

![Acidentes por ano](imagens/acidentes_por_ano.png)
![Acidentes por dia e hora](imagens/mapa_dia_hora.png)
![As 10 vias com mais acidentes](imagens/top_vias.png)
![Letalidade por tipo](imagens/letalidade_por_tipo.png)

## Dados

- **Fonte:** [Acidentes de Trânsito – Acidentes](https://dadosabertos.poa.br/dataset/d6cfbe48-ee1f-450f-87f5-9426f6a09328), EPTC / Portal de Dados Abertos de Porto Alegre (licença CC-BY). Mantido pela Equipe Armazém de Dados de Mobilidade da EPTC (EAMOB/CIET), com atualização mensal.
- **Extração usada:** 04/12/2026, com **90.481 registros brutos** e **34 colunas** (**90.474 acidentes válidos** após a remoção de 7 datas futuras impossíveis), cobrindo o período de **01/01/2021 a 30/11/2026**.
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
- Colunas quase vazias (`log2`, `predial1`, `queda_arr`, `consorcio`) não entram nas análises. Cerca de **8%** dos acidentes não têm latitude e longitude (`7.661`) e **856** não têm hora — esses registros ficam fora apenas das análises que dependem dessas colunas.

## Limitações

- Os dados consideram apenas acidentes registrados pela EPTC; acidentes sem registro ficam de fora.
- Não há dados de volume de trânsito por via, então "mais acidentes" não significa "via mais perigosa por veículo que circula".
- O ano de 2026 está incompleto (dados até 30/11/2026).
- A análise mostra associações estatísticas, não relações de causa e efeito.

## Como reproduzir

1. Abra [`notebooks/analise_acidentes_poa.ipynb`](notebooks/analise_acidentes_poa.ipynb) no [Google Colab](https://colab.research.google.com/) (**Arquivo › Abrir notebook › GitHub**, e cole o link deste repositório).
2. Clique em **Ambiente de execução › Executar tudo**. Os dados são baixados automaticamente do portal oficial da Prefeitura.

## Autor

Matheus Bastos Cremer · estudante de Ciência de Dados · Porto Alegre — [LinkedIn](https://www.linkedin.com/in/matheus-bastos-cremer-072779165/)
