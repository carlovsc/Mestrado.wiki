Relatório Técnico - mathLib

Comparação de Frameworks:

Pytest: o framework mais popular de Python, focado em simplicidade e redução de código redundante. Sua grande vantagem é a Introspecção de AST, que fornece relatórios de erro detalhados sem APIs complexas.

Behave: Utiliza o Desenvolvimento Orientado a Comportamento (BDD) com a linguagem natural Gherkin (Given, When, Then). É ideal para alinhar o código com as expectativas de negócios.

Robot Framework: Uma ferramenta genérica que utiliza Keyword-Driven Testing. Gera relatórios HTML detalhados com gráficos automaticamente.Implementação: Explique que as funções (max, min, average, std_dev, size, sort, reverse) foram implementadas de raiz, sem bibliotecas externas.

Por que Pytest? Foi escolhido o Pytest por ser o padrão de excelência em Python. Ele utiliza a Introspecção de AST para fornecer relatórios de erro cirúrgicos sem precisar de APIs proprietárias. Além disso, seu sistema de Fixtures permite gerenciar o ciclo de vida dos testes de forma modular e eficiente.

Resultados:

================================================= test session starts =================================================

platform win32 -- Python 3.14.3, pytest-9.0.2, pluggy-1.6.0
rootdir: C:\Users\35191
plugins: anyio-4.12.1
collected 8 items

test_operacoes.py ........                                                                                       [100%]

================================================== 8 passed in 0.11s ==================================================

