# teste_sistema_desconto

Teste 001: Validação de entrada de números negativos

Entrada: -1
Resultado esperado: Exibir uma mensagem de erro sem travar o sistema
Resultado obtido: O sistema não apresentou mensagem de erro e prosseguiu com o valor negativo

Teste 002: Entrada de valores com letras

Entrada: "a"
Resultado esperado: Exibir uma mensagem de erro sem travar o sistema
Resultado obtido: Comportamento conforme o esperado

Teste 003: Entrada de valores válidos

Entrada: 50
Resultado esperado: O sistema deve aceitar o valor sem apresentar erros
Resultado obtido: Funcionou conforme o esperado

Teste 004: Entrada de símbolos

Entrada: "@"
Resultado esperado: Exibir uma mensagem de erro sem travar o sistema
Resultado obtido: Comportamento conforme o esperado

Teste 005: Entrada vazia

Entrada: (vazia)
Resultado esperado: O sistema deve repetir a solicitação até que um valor seja informado
Resultado obtido: Ocorreu erro no sistema

Teste 006: Entrada de desconto negativo

Entrada: -1
Resultado esperado: Não aplicar desconto
Resultado obtido: Funcionou conforme o esperado

Teste 007: Entrada de desconto válida

Entrada: 10
Resultado esperado: O sistema deve aplicar 10% de desconto sobre o valor
Resultado obtido: O desconto não foi aplicado

Teste 008: Entrada de desconto com símbolo

Entrada: "@"
Resultado esperado: Exibir mensagem de erro
Resultado obtido: Comportamento conforme o esperado

Teste 009: Entrada de desconto vazia

Entrada: (vazia)
Resultado esperado: O sistema deve repetir a solicitação até que um valor seja informado
Resultado obtido: Ocorreu erro no sistema

Teste 010: Entrada de desconto com letra

Entrada: "A"
Resultado esperado: Exibir mensagem de erro sem travar o sistema
Resultado obtido: Comportamento conforme o esperado
