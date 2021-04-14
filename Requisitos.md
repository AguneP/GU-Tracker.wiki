| #   | Descrição                                                                                                                          | Tipo | Dependencia        | Esforço | Criticidade | Risco       |
| --- | ---------------------------------------------------------------------------------------------------------------------------------- | ---- | ------------------ | ------- | ----------- | ----------- |
| 1   | O software deve permitir criar um login em um banco de dados                                                                       | RF   |                    | MEDIO   | ALTO        | BAIXO       |
| 2   | O software deverá permitir o login do jogador usando o nosso cadastro                                                              | RF   |                    | BAIXO   | ALTO        | BAIXO       |
| 3   | O software deverá permitir o login do jogador usando a identificação de cadastro da empresa do jogo                                | RF   | RF1                | BAIXO   | ALTO        | BAIXO       |
| 4   | O software deverá apresentar as informações do jogo                                                                                | RF   | RF1, RF2           | MEDIO   | ALTO        | ALTO        |
| 5   | O software deverá permitir filtrar a progressão desejada                                                                           | RF   | RF1, RF2, RF3      | BAIXO   | MEDIO       | MEDIO/BAIXO |
| 6   | O software deverá permitir o jogador definir metas de progressão                                                                   | RF   | RF1, RF2, RF4      | BAIXO   | MEDIO       | MEDIO/ALTO  |
| 7   | O software deverá acompanhar a progressão do jogador                                                                               | RF   | RF1, RF2, RF3, RF4 | ALTO    | ALTO        | ALTO        |
| 8   | O software deverá ser capaz de calcular o caminho ótimo de progressão do jogo                                                      | RF   | RF1, RF2, RF4, RF5 | ALTO    | ALTO        | ALTO        |
| 9   | O software deverá mostrar o caminho otimizado de progressão ao jogador, para o estilo de jogo escolhido.                           | RF   | RF1, RF2           | ALTO    | ALTO        | MEDIO       |
| 10  | O software deverá descreve os diferentes caminhos ótimos com características qualitativas                                          | RNF  | RF8                | ALTO    | MEDIO       | BAIXO       |
| 11  | O software deverá permitir o jogador retirar metas préviamente estabelecidas                                                       | RF   | RF1, RF2, RF5      | BAIXO   | MEDIO       | BAIXO       |
| 12  | O software permitirá que o jogador armazene a sua própria progressão no jogo                                                       | RF   | RF1                | MEDIO   | BAIXO       | BAIXO       |
| 13  | O software deverá permitir o jogador selecionar as informações disponíveis no menu de sobreposição                                 | RF   | RF1, RF2           | BAIXO   | BAIXO       | BAIXO       |
| 14  | O software deverá apresentar suas funcionalidades em sobreposição a tela do jogo (Menu de auxílio Ex.: MSI afterburner e Pure ref) | RNF  | RF12               | MEDIO   | BAIXO       | ALTO        |
| 15  | O software deverá permitir que o jogador faça download de sua progressão armazenada                                                | RF   | RF1                | BAIXO   | BAIXO       | BAIXO       |
| 16  | O software deverá confirmar a identificação (ID) do jogador com a empresa de jogos                                                 | RF   | RF1, RF2           | BAIXO   | ALTO        | BAIXO       |
| 17  | O software deverá emitir relatório referente ao estilo e preferência dos jogadores à empresa de jogos                              | RF   | RF1, RF2           | BAIXO   | ALTO        | BAIXO/MEDIO |

