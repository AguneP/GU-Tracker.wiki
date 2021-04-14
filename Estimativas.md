## Adição de Novos Jogos

Estimamos **3 meses** para adicionar novos jogos ao nosso software. A justificativa é que cada jogo tem suas regras e é necessário tempo para descobrir como elas interagem entre si e quais são importantes para o calculo dos caminhos ótimos.

## LOC dos Requisitos (Linhas de Código)

| #   | Descrição                                                                                                                          | LOC  | otimista | médio | pessimista |
| --- | ---------------------------------------------------------------------------------------------------------------------------------- | ---- | -------- | ----- | ---------- |
| 1   | O software deve permitir criar um login em um banco de dados                                                                       | 49   | 15       | 21    | 47         |
| 2   | O software deverá permitir o login do jogador usando o nosso cadastro                                                              | 47   | 10       | 50    | 72         |
| 3   | O software deverá permitir o login do jogador usando a identificação de cadastro da empresa do jogo                                | 38   | 10       | 34    | 82         |
| 4   | O software deverá apresentar as informações do jogo                                                                                | 267  | 65       | 305   | 317        |
| 5   | O software deverá permitir filtrar a progressão desejada                                                                           | 59   | 9        | 50    | 142        |
| 6   | O software deverá permitir o jogador definir metas de progressão                                                                   | 129  | 83       | 105   | 273        |
| 7   | O software deverá acompanhar a progressão do jogador                                                                               | 99   | 40       | 84    | 217        |
| 8   | O software deverá ser capaz de calcular o caminho ótimo de progressão do jogo                                                      | 444  | 50       | 433   | 884        |
| 9   | O software deverá mostrar o caminho otimizado de progressão ao jogador, para o estilo de jogo escolhido.                           | 49   | 35       | 40    | 100        |
| 10  | O software deverá descreve os diferentes caminhos ótimos com características qualitativas                                          | 77   | 16       | 32    | 317        |
| 11  | O software deverá permitir o jogador retirar metas préviamente estabelecidas                                                       | 27   | 10       | 25    | 50         |
| 12  | O software permitirá que o jogador armazene a sua própria progressão no jogo                                                       | 70   | 25       | 30    | 273        |
| 13  | O software deverá permitir o jogador selecionar as informações disponíveis no menu de sobreposição                                 | 68   | 22       | 50    | 184        |
| 14  | O software deverá apresentar suas funcionalidades em sobreposição a tela do jogo (Menu de auxílio Ex.: MSI afterburner e Pure ref) | 203  | 26       | 230   | 273        |
| 15  | O software deverá permitir que o jogador faça download de sua progressão armazenada                                                | 17   | 10       | 10    | 50         |
| 16  | O software deverá confirmar a identificação (ID) do jogador com a empresa de jogos                                                 | 17   | 10       | 11    | 50         |
| 17  | O software deverá emitir relatório referente ao estilo e preferência dos jogadores à empresa de jogos                              | 28   | 11       | 26    | 50         |
| SUM | Linhas de código estimadas                                                                                                         | 1686 |

## Funcionários

Com 1686 LOC, e supondo que um desenvolvedor escreve 620 linha de código em um mês.

| LOC/pm | Salário/pessoa | Pessoas | Custo do Projeto |
| :----: | :------------: | :-----: | :--------------: |
|  620   |  R$ 4.000,00   | 2,7     |   R$ 10.879,57   |

Para **somente a escrita do código** do software, vamos precisar de 3 pessoas.


## Custos

- Comprar máquina (Banco de Dados + Hospedagem): R$ 20.000,00 ~ R$ 30.000,00
- Alugar máquina (Banco de Dados + Hospedagem): R$ 7.000,00/mês
- Salário: Em uma equipe de 3 pessoas, R$ 4.000,00 por desenvolvedor em um período de 5 meses. Total: R$ 60.000,00

- Custo Total(Compra): R$ 80.000,00 ~ R$ 90.000,00
- Custo Total(Alugar): R$ 60.000,00 + 7.000,00/mês = R$95.000,00 (5 meses)