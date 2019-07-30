from conta import Conta

lista = []
dic = {}
tipo_de_conta = input('''TIPO DE CONTA:
1: CONTA CORRENTE
2: CONTA POUPANÇA \n''')
<!-- Será avaliado o tipo de conta, assim que escolhido, o sistema será executado -->
if tipo_de_conta == '1':
	tipo_conta = 'corrente'
else:
	tipo_conta = 'poupanca'

nome = input('NOME: \n')
sobrenome = input('SOBRENOME: \n')
cpf = input('CPF: \n')
email = input('E-MAIL: \n')
telefone = input('TELEFONE: \n')
numero_conta = input('NÚMERO DA CONTA: \n')
saldo = 0
extrato = []
conta = Conta(nome, sobrenome, cpf, email, tipo_conta, telefone, numero_conta, saldo, extrato)
lista += nome, sobrenome, cpf, email, tipo_conta, telefone, numero_conta, saldo, extrato

print(lista)
dic[numero_conta] = lista

elemento = dic['a']
print(elemento[1])


