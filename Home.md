# Caderno Python
Este é o exemplo de código em python:

`print("Olá Mundo")`
Este é o exemplo de código em python para exibir uma mensagem na tela:

`print("Olá Mundo")`

No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version` 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digitar python:

`python`

Para sair do prompt do python digitar:

`exit()`

 Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números
https://github.com/lopeslima/caderno-da-melissa/blob/main/multiplicador.py

 Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade
https://github.com/lopeslima/caderno-da-melissa/blob/main/idade.py

Questões:
3.1 - O que é RENPY?

R: é uma ferramenta de construção de jogos que facilita a criação de, um sub-gênero de jogos de aventura onde o jogador assume o lugar do personagem principal, cuja, interações se dão mais por escolhas narrativas.

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R: Abra o Ren'Py, clique em "+ Create New Project"; Em seguida, coloque o nome do projeto e aperte Enter; Escolha "English" e clique em Continue; Irá abrir um painel pra você escolher como você deseja a interface da sua VN; Ao se decidir, clique novamente em Continue.

3.3 - Qual o comando para criar um novo personagem?

R: define b = Character

3.4 - Como exibir a fala do personagem?

R: # These display lines of dialogue.
     b "voce acabou de criar um jogo"

4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:  # aqui começa o menu
menu:


    "Claro,pode ser.":
        jump ir

    "hmm acho melhor não.":
        jump não

label ir:

    b "Vamos lá então vai ser legal, não é muito longe."

    jump marry

label não:

    b "tem certeza? não vamos demorar muiuto."

    jump marry

label marry:

    "O caminho é lindo ne?."
    # This ends the game.

## 5 - Exercícios Python

5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

r:https://github.com/profedney/cadpython/blob/main/5bemvindo.py

nome=input("Qual seu nome?")

print("Seja bem vindo",nome)

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9).

f=input("Qual a temperatura em graus Fahrenheit? ")

x=float(f)

print(x)

c = 5 * ((x-32) / 9)

print(c)

5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante
