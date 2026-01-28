Projeto desenvolvido em Python com o objetivo de avaliar a força de uma senha informada pelo usuário, verificando se ela atende a critérios básicos de segurança. O programa fornece feedback visual no terminal e classifica a senha como fraca, média ou forte.
Funcionalidades

Verificação de:

✅ Tamanho mínimo da senha (8 caracteres)

✅ Presença de números

✅ Letras maiúsculas

✅ Letras minúsculas

✅ Caracteres especiais

✅ Terminal gráfico para melhor compreensão

Sistema de pontuação da senha

Feedback colorido no terminal para melhor experiência do usuário

Classificação final da senha:

❌ Fraca

⚠️ Média

✅ Forte

ESTRUTURA DO CÓDIGO:
from tkinter import *
import re

janela = Tk()
janela.columnconfigure(0, weight=1)
janela.title('Verificador de Senhas')
janela.geometry('400x450')

texto_titulo = Label(
    janela,
    text='Verificador de Senhas Forte',
    font=('Arial', 12, 'bold'),
    anchor='center',
    justify='center')

texto_titulo.grid(column=0, row=0, pady=15, sticky='nsew')

requisitos_titulo = Label(
    janela,
    text=(
        'REQUISITOS PARA UMA SENHA FORTE:\n'
        '• Pelo menos 8 caracteres\n'
        '• Letras maiúsculas e minúsculas\n'
        '• Números\n'
        '• Caracteres especiais'
    ),
    justify='center',
    anchor='center'
)
requisitos_titulo.grid(column=0, row=1, padx=20, pady=10, sticky='nsew')


def verificar_senha():
    senha = entrada.get()

    lista = []
    pontuacao = 0

    tamanho = len(senha)
    numeros = any(char.isdigit() for char in senha)
    maiscula = any(char.isupper() for char in senha)
    minuscula = any(char.islower() for char in senha)
    especial = bool(re.search(r'[!@#$%^&*()=_+,.?:{}|<>]', senha))

    texto_resposta['text'] = ''
    texto_resposta2['text'] = ''

    if tamanho >= 8:
        pontuacao += 1
    else:
        lista.append('• Mínimo de 8 caracteres')

    if numeros:
        pontuacao += 1
    else:
        lista.append('• Precisa conter números')

    if maiscula:
        pontuacao += 1
    else:
        lista.append('• Precisa conter letras maiúsculas')

    if minuscula:
        pontuacao += 1
    else:
        lista.append('• Precisa conter letras minúsculas')

    if especial:
        pontuacao += 1
    else:
        lista.append('• Precisa conter caracteres especiais')

    if lista:
        texto_resposta['text'] = '\n'.join(lista)
    else:
        texto_resposta['text'] = 'Senha atende a todos os requisitos 🎉'

    if pontuacao <= 2:
        texto_resposta2.config(
            text='SENHA FRACA ❌',
            fg='#d90429'  # vermelho
        )
    elif pontuacao < 5:
        texto_resposta2.config(
            text='SENHA MÉDIA ⚠️',
            fg='#f77f00'  # laranja
        )
    else:
        texto_resposta2.config(
            text='SENHA FORTE ✅',
            fg='#2b9348'  # verde
        )


texto_entrada = Label(janela, text= 'Digite sua senha')
texto_entrada.grid(column=0, row=2, padx=0, pady=0)

entrada = Entry(janela, show='*', width=30, justify='center')
entrada.grid(column=0, row=3, pady=5)

botao = Button(
    janela,
    text='Verificar senha',
    width=20,
    bg='#4361ee',
    fg='white',
    activebackground='#3a0ca3',
    activeforeground='white',
    relief='flat',
    command=verificar_senha)
botao.grid(column=0, row=4, pady=15)

texto_resposta = Label(janela, text= '')
texto_resposta.grid(column=0, row=5, padx=10, pady=10)

texto_resposta2 = Label(janela, text= '')
texto_resposta2.grid(column=0, row=6, padx=10, pady=10)


janela.mainloop()


👨‍💻 Autor
Desenvolvido por Arthur Guilherme