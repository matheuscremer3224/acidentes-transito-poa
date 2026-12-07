# Acidentes de trânsito em Porto Alegre — análise exploratória

Análise dos acidentes de trânsito registrados pela EPTC em Porto Alegre, com os dados abertos da Prefeitura, para apoiar decisões de segurança viária: onde, quando e em que tipo de acidente agir primeiro.

**Status:** em andamento. Dados carregados, explorados, limpos e conferidos com o dicionário de dados. Próxima etapa: responder às 6 perguntas com gráficos.

Notebook: [`analise_acidentes_poa.ipynb`](analise_acidentes_poa.ipynb)

## Problema

A equipe de segurança viária da Prefeitura tem verba limitada para fiscalização, campanhas e obras, e precisa saber onde e quando agir primeiro. Cada pergunta deste projeto apoia uma decisão:

| Pergunta | Decisão que ela apoia | Colunas usadas |
| --- | --- | --- |
| 1. Os acidentes estão subindo ou caindo ao longo dos anos? | Avaliar se as ações atuais estão funcionando | data |
| 2. Em que dias e horários há mais acidentes? | Quando colocar mais fiscalização nas ruas | dia_sem, hora |
| 3. Quais tipos de acidente são mais comuns e quais matam mais? | Que tipo de campanha fazer: pedestres, colisão etc. | tipo_acid, fatais |
| 4. Quais vias concentram mais acidentes? | Onde fazer obra, radar ou sinalização | log1 |
| 5. Qual o peso das motos nos acidentes com vítima fatal? | Se vale uma campanha específica para motociclistas | moto, fatais |
| 6. Em qual mês do ano ocorrem mais acidentes? | Em que meses reforçar fiscalização e fazer campanhas sazonais | data, convertida em mês |

## Dados

- **Fonte:** [Acidentes de Trânsito – Acidentes](https://dadosabertos.poa.br/dataset/d6cfbe48-ee1f-450f-87f5-9426f6a09328), Portal de Dados Abertos de Porto Alegre. Mantido pela Equipe Armazém de Dados de Mobilidade da EPTC (EAMOB/CIET), com atualização mensal.
- **Extração usada:** 04/12/2026, com **90.481 acidentes** de janeiro de 2021 a novembro de 2026 e **34 colunas**.
- **Uma linha = um acidente**, identificado pela coluna `idacidente`.

Colunas principais, segundo o dicionário de dados da EPTC:

| Coluna | O que é |
| --- | --- |
| `data`, `hora`, `dia_sem`, `noite_dia` | Quando o acidente aconteceu (data, hora, dia da semana e turno) |
| `log1`, `log2` | Rua do acidente e, se foi num cruzamento, a rua que cruza com ela |
| `regiao` | Zona da cidade segundo os postos de fiscalização da EPTC (não são bairros) |
| `tipo_acid` | Tipo do acidente (ex.: colisão, abalroamento, eventual) |
| `feridos`, `feridos_gr` | Número de feridos e de feridos graves |
| `mortes`, `morte_post`, `fatais` | Mortes no local, mortes em até 30 dias por causa do acidente, e o total das duas |
| `auto`, `moto`, `bicicleta`, `onibus_urb`, `caminhao` … | Quantos veículos de cada tipo se envolveram |
| `ups` | Unidade padrão de severidade: peso dado ao acidente conforme a gravidade |

## Método

Ferramentas: Python, pandas e matplotlib, no Google Colab.

**Limpeza e decisões**

- Coluna `data` convertida para data, com as colunas auxiliares `ano` e `mes`. A hora virou número inteiro (`hora_num`).
- Colunas de contagem (feridos, mortes, veículos) convertidas para número; valores vazios tratados como 0.
- Duplicados pelo `idacidente`: **nenhum** encontrado.
- **Vítimas fatais:** usada a coluna `fatais`, que segundo o dicionário de dados é `mortes` + `morte_post`. A regra foi conferida no código e bate em **100%** das linhas.
- Colunas quase vazias (`log2`, `predial1`, `queda_arr`, `consorcio`) não são usadas nas análises.
- O ano de 2026 está incompleto e não é comparado com os anos fechados.

**Qualidade dos dados: o que foi encontrado**

- Pelo menos um registro tem **data impossível (03/10/2202)**, provavelmente erro de digitação na fonte. Será removido antes das análises por ano e por mês.
- Cerca de **8%** dos acidentes não têm latitude e longitude, e **856** não têm hora. Eles ficam fora só das análises que dependem dessas colunas.

## Resultados

Em construção.

## Como rodar

1. Abra o notebook no [Google Colab](https://colab.research.google.com/) (Arquivo › Abrir notebook › GitHub, e cole o link deste repositório).
2. Clique em **Ambiente de execução › Executar tudo**. Os dados são baixados direto do portal da Prefeitura; não é preciso baixar nada.

## Autor

Matheus Bastos Cremer · estudante de Ciência de Dados · Porto Alegre
