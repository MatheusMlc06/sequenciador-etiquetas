# 🏷️ Sequenciador de Etiquetas

Demo de um sistema de **sequenciamento e impressão de etiquetas para linha de montagem automotiva**. Cada veículo que entra na linha recebe uma sequência, e cada posto de abastecimento (para-choques, mantas, baterias, cortinas, spoilers…) imprime as etiquetas das peças daquele carro na ordem exata em que ele vai passar.

> Recriação de portfólio, feita do zero com dados fictícios. A versão que desenvolvi em produção rodava em **ColdFusion + Oracle**, gerando PDFs com cfdocument e enviando direto para impressoras Zebra.

## Funcionalidades

- **Fila de produção** em tempo real (simulação de entrada de veículos, manual ou automática)
- **Postos/impressoras configuráveis**: ativar/desativar e definir quantidade por lote
- **Geração de etiquetas** por posto com modelo, versão, cor, peça, sequência e **código de barras**
- **Reimpressão** individual ou por intervalo de sequências
- **Impressão** com layout próprio para etiqueta (CSS de impressão)
- Indicadores: veículos na fila, etiquetas geradas, impressoras ativas, última sequência

## Problemas reais que resolvi na versão de produção

- **Race condition** quando dois postos geravam a mesma sequência ao mesmo tempo (resolvido com lock por UUID)
- **Ordenação de sequência** entre tipos de peça diferentes do mesmo lote
- **Filtro de peças obsoletas** para não imprimir etiqueta de item descontinuado
- **QR code** com receita completa (sequência + peça + cor + código) para leitura no posto

## Como rodar

Abra o index.html no navegador. Não precisa de servidor nem banco; os dados ficam no localStorage.

## Tecnologias

HTML · CSS · JavaScript · JsBarcode · localStorage
*(original: ColdFusion 2023 · Oracle · cfdocument · impressoras Zebra)*

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
