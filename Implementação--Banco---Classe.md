
class Conta():
	<!-- Será adicionado os dados para a criação da conta --> 
	nome = ''
	sobrenome = ''
	cpf = ''
	email = ''
	telefone = ''
	numero_agencia = ''
	tipo_conta: ''
	numero_conta = ''
	saldo = 0.0
	extrato = []
	limite = 9000

	def __init__(self, nome, sobrenome, cpf, email, tipo_conta, telefone, numero_conta, saldo, extrato):
		self.nome = nome
		self.sobrenome = sobrenome
		self.cpf = cpf
		self.email = email
		self.telefone= telefone 
		self.tipo_conta = tipo_conta
		self.numero_conta = numero_conta
		self.saldo = saldo
		self.extrato = extrato

	def depositar(self):
		<!-- Será efetuada o depósito conforme o tipo de conta, sendo ele a variável valor -->
		
		numero_conta = input('Digite o número da conta destinatária:')
		valor = float(input(" Digite o valor do depósito"))
		self.saldo += valor
		if self.tipo_conta == 'corrente':
			if limite <= 9000:
				devedor = 9000 - limite
				self.saldo -= devedor
				limite += devedor
		return self.saldo
		<!-- Caso a conta seja do tipo poupança, o depósito apenas será somado ao saldo atual -->
		else tipo_conta = 'poupança':
			valorfinal += valor 
		return self.saldo

	def sacar(self):
		<!-- Será efetuado o saque da conta -->
		saque = float(input("Digite o valor do saque"))
		
		<!-- Será avaliado se é permitido o saque conforme seu saldo-->		
		if tipo_conta=='poupanca':
			if saque > self.saldo:
				print("Não há saldo suficiente")
			else:
		    	self.saldo -= saque
		elif tipo_conta == 'corrente':
			if saque > self.saldo:
				extra = saque - self.saldo
				limite -= extra
				self.saldo += extra
				self.saldo -= saque
			else:
				self.saldo -= saque





	