## Versão dos dados e do código

A base foi extraída em 01/12/2026 às 20h55. A versão de referência
do PinANALYTICS está identificada pelo
[commit f7f62e1](https://github.com/092roberto/pinanalytics_client/commit/f7f62e131b5cd7b1aed432c7e98f14948ccad7e8).

## Recorte analítico

Foram analisadas 17 edições: 2007, 2008, 2009, 2010, 2011, 2012,
2013, 2014, 2015, 2017, 2018, 2019, 2022, 2023, 2024, 2025 e 2026.

Em 2007, foram consideradas a primeira e a terceira noites. A segunda
foi anulada por mau tempo. Em 2014, foram consideradas a primeira e
a segunda noites. A terceira foi anulada pelo mesmo motivo.

## Notas e penalidades

O arquivo `notas_rows (2).csv` contém as notas, os descartes e as
pontuações por quesito. O arquivo `impugnacao_rows.csv` contém as
penalidades por edição, noite e agremiação. Quando há penalidade
registrada, o PinANALYTICS desconta o valor da pontuação final da
agremiação na noite correspondente. Nas edições com noite anulada,
a aplicação exibe um alerta no topo da página com o motivo.
