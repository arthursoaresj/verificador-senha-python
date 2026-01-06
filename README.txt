Projeto desenvolvido em Python com o objetivo de avaliar a força de uma senha informada pelo usuário, verificando se ela atende a critérios básicos de segurança. O programa fornece feedback visual no terminal e classifica a senha como fraca, média ou forte.
Funcionalidades

Verificação de:

✅ Tamanho mínimo da senha (8 caracteres)

✅ Presença de números

✅ Letras maiúsculas

✅ Letras minúsculas

✅ Caracteres especiais

Sistema de pontuação da senha

Feedback colorido no terminal para melhor experiência do usuário

Classificação final da senha:

❌ Fraca

⚠️ Média

✅ Forte

ESTRUTURA DO CÓDIGO:
import re

print('-='*20)
print('REQUISITOS PARA UMA SENHA FORTE: '
      '\n\033[33mTer pelo menos 8 caracteres '
      '\nTer letras maisculas e minusculas '
      '\nTer caracteres especiais.\033[m')
print('-='*20)


senha = input("Digite sua Senha: ")

tamanho = len(senha)
numeros = any(char.isdigit() for char in senha)
maiscula = any(char.isupper() for char in senha)
minuscula = any(char.islower() for char in senha)
especial = bool(re.search(r'[!@#$%^&*()=_+,.?:{}|<>]', senha))
pontuacao = 0


#VERIFICAR SE A SENHA TEM UM TAMANHO ADEQUADO
if tamanho >= 8:
    print (f'\033[32mSua senha tem pelo menos 8 caracteres! \033[0m')
    pontuacao += 1
else:
    print (f'\033[31mSua senha tem apenas {tamanho} caracteres! \033[0m')

#VERIFICAR SE A SENHA TEM NÚMEROS
if numeros:
    print ('\033[32mSua senha tem números!\033[0m')
    pontuacao += 1
else:
    print ('\033[31mSua senha não tem números!\033[0m')

#VERIFICAR SE TEM LETRAS MAIUSCULAS
if maiscula:
    print ('\033[32mSua senha tem letras maisculas!\033[0m')
    pontuacao += 1
else:
    print ('\033[31mSua senha não tem letras maisculas!\033[0m')

#VERIFICAR SE TEM LETRAS MINUSCULAS
if minuscula:
    print('\033[32mSua senha tem letras minusculas!\033[0m')
    pontuacao += 1
else:
    print('\033[31mSua senha não tem letras minusculas!\033[0m')

#VERIFICAR SE TEM LETRAS ESPECIAIS
if especial:
    print('\033[32mSua senha tem caracteres especiais!\033[0m')
    pontuacao += 1
else:
    print('\033[31mSua senha não tem caracteres especiais!\033[0m')

print('-='*20)

if pontuacao <=2:
    print('\033[31mSENHA FRACA\033[0m ❌')
elif pontuacao <5:
    print('\033[33mSENHA MÉDIA\033[0m ⚠️')
else:
    print('\033[32mSENHA FORTE\033[0m ✅')


👨‍💻 Autor
Desenvolvido por Arthur Guilherme