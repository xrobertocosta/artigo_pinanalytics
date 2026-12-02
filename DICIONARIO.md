# Dicionário de dados

A base reúne registros históricos de pontuação dos bois-bumbás Caprichoso e
Garantido no Festival Folclórico de Parintins. Os arquivos foram extraídos
em 1º de dezembro de 2026, às 20h55.

## Notas por quesito

Arquivo `notas_rows (2).csv`.

Cada linha contém as notas dos dois bois para um quesito, em uma noite de
uma edição. A combinação `ano`, `noite` e `n_item` identifica a observação
para fins analíticos. O campo `id` identifica tecnicamente o registro.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador técnico do registro. |
| `ano` | Inteiro | Ano de realização da edição, como `2024`. |
| `noite` | Inteiro | Número da noite, de `1` a `3`. A validade da noite depende da edição. |
| `bloco` | Texto | Bloco de julgamento. `A` corresponde a Comum/Musical, `B` a Cênico-Coreográfico e `C` a Artístico. |
| `n_item` | Inteiro | Número do quesito na apuração. |
| `item` | Texto | Denominação do quesito. |
| `nc_1`, `nc_2`, `nc_3` | Decimal | Notas individuais do Caprichoso, em pontos, nas três posições de julgamento do bloco. |
| `nc_d` | Decimal | Nota do Caprichoso descartada conforme a regra aplicável à edição. |
| `nc_f` | Decimal | Pontuação válida do Caprichoso no quesito e na noite, após o descarte. |
| `ng_1`, `ng_2`, `ng_3` | Decimal | Notas individuais do Garantido, em pontos, nas três posições de julgamento do bloco. |
| `ng_d` | Decimal | Nota do Garantido descartada conforme a regra aplicável à edição. |
| `ng_f` | Decimal | Pontuação válida do Garantido no quesito e na noite, após o descarte. |
| `created_at` | Data e hora com fuso | Data e hora de criação do registro no banco. |

Os campos das notas individuais identificam posições de julgamento. A base
não apresenta os nomes dos jurados nesses campos. As pontuações `nc_f` e
`ng_f` são específicas de cada quesito e noite. Os ajustes por penalidade
são registrados no arquivo de impugnações.

## Impugnações e penalidades

Arquivo `impugnacao_rows.csv`.

Cada registro informa os descontos em pontos por agremiação, edição e
noite. A relação com o arquivo de notas usa `ano` e `noite`.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | UUID | Identificador técnico do registro de impugnação. |
| `ano` | Inteiro | Ano da edição à qual se aplica o desconto. |
| `noite` | Inteiro | Noite à qual se aplica o desconto. |
| `imp_c` | Decimal | Pontos a descontar do total do Caprichoso na noite. |
| `imp_g` | Decimal | Pontos a descontar do total do Garantido na noite. |
| `created_at` | Data e hora com fuso | Data e hora de criação do registro. |
| `updated_at` | Data e hora com fuso | Data e hora da última atualização registrada. |

Um desconto igual a zero significa ausência de desconto para aquela
agremiação no registro. Uma nota ausente ou inválida deve ser tratada
conforme os critérios de [metodologia](METODOLOGIA.md).
