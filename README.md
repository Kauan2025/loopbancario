from sys import exit

while True:
    opção = int(input('''
======Selecione uma opção===== 
[0] SAIR 
[1] SACAR
[2] SALDO 

==============================

'''))  
    saldo = 12900
    
    if opção == 1:
        valor = float(input('\nQuanto você quer sacar?'))
        if saldo >= valor:
            print('''\nSacando...' 
Saque Concluído!\n''')
        else:
            print('\nSaldo Insuficiente!\n ')
    elif opção == 2:
        print(f'\nExibindo Saldo...R${saldo:.2f}!\n')
    elif opção == 0:
        print('\nRealizando seu LogOut...')
        exit('LogOut concluído!')
    else:
        print('''\nOPÇÃO INVÁLIDA
DIGITE UM OPÇÃO VÁLIDA \n''')
