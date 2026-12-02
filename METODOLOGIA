# Metodologia

A base padronizada reúne registros de apuração do Festival Folclórico de
Parintins. O PinANALYTICS consulta esses registros, calcula os indicadores
e apresenta os resultados em painéis interativos.

## Extração e versão do código

- Origem dos dados: PostgreSQL hospedado no Supabase.
- Extração: 1º de dezembro de 2026, às 20h55.
- Arquivos: `notas.csv` e `impugnacao.csv`.
- Código de referência: [commit f7f62e1 do PinANALYTICS](https://github.com/092roberto/pinanalytics_client/commit/f7f62e131b5cd7b1aed432c7e98f14948ccad7e8).

## Recorte analítico

Foram analisadas 17 edições: 2007, 2008, 2009, 2010, 2011, 2012, 2013,
2014, 2015, 2017, 2018, 2019, 2022, 2023, 2024, 2025 e 2026. Aplique
essa lista ao filtrar o CSV, que também contém edições fora do recorte.

| Edição | Tratamento na análise |
|---|---|
| 2007 | Foram usadas a 1ª e a 3ª noites. A 2ª foi anulada por mau tempo. |
| 2010 | Foram preservadas as pontuações válidas da apuração, cujo descarte foi definido por sorteio de jurado. |
| 2014 | Foram usadas a 1ª e a 2ª noites. A 3ª foi anulada por mau tempo. |
| 2016 | Os registros integram o acervo, mas a edição ficou fora do recorte devido às regras excepcionais de julgamento e apuração. |

Para as demais edições do recorte, foram usadas as noites consideradas
válidas nas respectivas apurações. Nas edições com noite anulada, o
PinANALYTICS exibe um alerta no topo da página com o motivo da anulação.

## Coleta e conferência

Os registros foram obtidos de mapas de apuração, publicações jornalísticas
e gravações das apurações. A extração envolveu a conversão de tabelas em PDF
e a transcrição de notas divulgadas nas fontes. O Microsoft Excel auxiliou
na padronização e na conferência antes do armazenamento no banco.

As notas individuais e os totais foram confrontados entre as fontes
disponíveis. Quando houve divergência, prevaleceu a informação sustentada
pelo registro audiovisual da apuração, conforme o procedimento do artigo.
Fontes com apenas o resultado final serviram para conferir os totais.
Duplicidades ou valores ausentes exigem retorno à fonte antes da inclusão
nos cálculos. Notas ausentes não são preenchidas com zero.

## Unidade de análise

A unidade de análise é a pontuação de uma agremiação em um quesito, noite
e edição. Cada linha do CSV contém duas observações, uma para o Caprichoso
e outra para o Garantido. Para comparar um quesito em uma edição, somam-se
as pontuações válidas das mesmas noites para os dois bois.

## Indicadores

### Diferença de pontuação final por edição

Para cada agremiação, some as pontuações válidas dos quesitos de cada
noite válida. Quando houver penalidade, desconte do total da respectiva
agremiação na noite correspondente. O vínculo com a tabela `impugnacao`
usa o ano e a noite. Aplique o desconto uma vez ao total da noite.

Some os totais ajustados das noites válidas de cada agremiação e calcule:

**Diferença final = total do Caprichoso − total do Garantido**

Resultado positivo indica vantagem do Caprichoso. Resultado negativo
indica vantagem do Garantido. O valor absoluto é a margem em pontos.

### Frequência de empates

Para cada quesito e edição, compare os totais de Caprichoso e Garantido
nas mesmas noites válidas. A comparação exige pontuações das duas
agremiações em todas as noites válidas da edição e registros sem
duplicidade. Há empate quando a diferença, arredondada para uma casa
decimal, é igual a zero.

**Percentual de empates = (comparações empatadas ÷ comparações válidas) × 100**

Na leitura por bloco, o numerador e o denominador são calculados sobre os
quesitos do bloco no período selecionado.

### Vantagem acumulada por quesito

Para cada quesito, calcule a diferença entre os totais válidos do
Caprichoso e do Garantido em cada edição e some essas diferenças nas
edições selecionadas. O saldo é expresso em pontos brutos, sem
normalização pelo número de noites válidas. Os descontos registrados por
agremiação e noite são aplicados aos totais da noite.

## Conferência com o artigo

| Resultado | O que comparar |
|---|---|
| Tabela 1 e Figura 2 | Totais das duas agremiações e diferença final em cada uma das 17 edições. |
| Figura 3 | Contagem de quesitos vencidos, perdidos e empatados por edição sob a perspectiva do Caprichoso. O artigo registra 17 empates em 21 comparações em 2024, equivalentes a 80,95%. |
| Figura 4 | Saldos acumulados por quesito. O artigo registra +4,00 pontos em Tribos Indígenas e −2,70 pontos em Apresentador, pela regra Caprichoso menos Garantido. |

Os indicadores descrevem as pontuações do recorte. A comparação histórica
depende da cobertura documental e das regras de julgamento e apuração
aplicáveis a cada edição. Consulte o [dicionário](DICIONARIO.md) e as
[fontes documentais](FONTES.md) para interpretar os arquivos.
