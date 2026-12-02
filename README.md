# Acidentes de trânsito em Porto Alegre — análise exploratória

Análise dos acidentes de trânsito registrados pela EPTC em Porto Alegre, com os dados abertos da Prefeitura, para apoiar decisões de segurança viária: onde, quando e em que tipo de acidente agir primeiro.

Projeto em andamento.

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
