# O-usu-rio-digitar-o-valor-do-produto-e-o-desconto-que-ser-dado.
O usuário digitará o valor do produto e o desconto que será dado.
preço = float (input( " qual o valor do produto: "))
desconto = float (input( " qual o desconto que será repassado ao clinte sobre o produto: "))
caldesconto = (preço * desconto/100)
pagar = preço - caldesconto
print (preço, desconto, "vai pagar",pagar)
