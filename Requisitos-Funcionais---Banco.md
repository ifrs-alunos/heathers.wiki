###  [RF01] Criar conta
* Entrada: Dados do cliente
* Comportamento: O usuário deverá adicionar seus dados e uma senha para fazer a conta e, após isso, deverá optar entre conta corrente e poupança
* Saída: Conta criada

### [RF02] Verificação de juros conta corrente
* Entrada: Conta cadastrada em conta corrente
* Comportamento: Nesta plataforma a taxa de juros é menor, porém a conta é limitada. Assim, conforme a quantidade que tenha no saldo, o juros será calculado
* Saída: Quantidade de juros da conta Corrente

### [RF03] Verificação de juros conta Poupança
* Entrada: Conta cadastrada em conta Poupança
* Comportamento: Nesta plataforma a taxa de juros é maior, porém a conta é ilimitada. Assim, conforme a quantidade que tenha no saldo, o juros será calculado
* Saída: Quantidade de juros da conta Poupança

### [RF04] Depósito em conta
* Entrada: Conta cadastrada
* Comportamento: O usuário poderá fazer depósitos em sua conta previamente cadastrada, somando ao saldo já existente
* Saída: Depósito concluído

### [RF05] Saque em conta
* Entrada: Conta cadastrada com saldo
* Comportamento: O usuário poderá efetuar, apenas se tiver saldo suficiente, saques em sua conta previamente cadastrada
* Saída: Saque concluído

### [RF06] Extrato da conta
* Entrada: Conta cadastrada
* Comportamento:O usuário poderá retirar extrato de sua conta até 30 dias após a movimentação que deseja retirar o extrato
* Saída: Extrato retirado

### [RF07] Saldo da conta
* Entrada: Conta cadastrada
* Comportamento: O usuário poderá verificar seu saldo total
* Saída: Saldo do cliente

### [RF08] Controle da lista de operações da ATM 
* Entrada: Lista de operações
* Comportamento: Sendo esta lista restrita ao administrador, ele poderá fiscalizar operações (extrato, saldo, transações) feitas pelos usuários listados
* Saída: Controle da lista de operações ATM

### [RF09] Anular conta
* Entrada: Conta que deseja anular
* Comportamento: Restrita ao administrador, o mesmo poderá anular a conta.
* Saída: Conta anulada

### [RF10] Cadastrar conta criada
* Entrada: Dados que o cliente forneceu para criação da conta
* Comportamento: Restrita ao administrador, o mesmo poderá cadastrar no banco a conta
* Saída: Conta cadastrada

### [RF11] Fazer transferência de conta 
* Entrada: Conta que deseja transferir 
* Comportamento: O usuário irá transferir dinheiro para conta desejada
* Saída: Transferência concluída