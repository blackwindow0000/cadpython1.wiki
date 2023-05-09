# Caderno Python

Este é o exemplo de código em python

`print("Ola Mundo")`

 *** 
## NovoTec 24/04/23

*CMD para entrar no windons (uma tela preta)
escrever o codigo:

``python --version``

*para sair: 
``exit()``

Escolhemos um nome para a variavel e da um valor para ela
exemplo:
* ``x=3``
``print(x)``
``3``

Não podemos começar uma variavel com letra maiuscula 
``* bibiGy=9``
``print(bibiGy)``
``9``

``identação``
``if 5>2:``
`` * (tab) print("cinco é maior que 2")``  

`dir exibir as pastas cd entrar nas pastas cd.. sair das pastas`

No python usamos o (TAB) em vez de { } que normalmente usamos em Javascript ou em outras linguagens de programação

``str()``(palavra ou frase) ``int()`` (inteiro) `float()` (real) imput(recebe os dados do usuário)

## NovoTec 25/04/23

# Exercicio de programação 

1_Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números 

## multiplicador.py

`num1=input("digite um numero inteiro:")
num2=input("digite outro numero inteiro:")
resultado=num1*num2
print("O resultado da multiplicação é:",result)
`
## somador.py

`num1=input("digite um numero:") num2=input("digite outro numero:") x=int(num1) y=int(num2) resultado=x*y print(resultado)`

## 2.2_idade.py

`print("Qual é a sua idade")
idade=input()
x=int(idade)
if x>=18:
    print("Você é maior de idade")
    if x<18:
        print("Você é menor de idade")`
# 26/04/23

## Imagens Renpy

 Hoje,adicionamos ao nosso jogo imagem do personagem e o cenario
 
 Personagem:
show "nome da imagem"

-primeiro baixamos um personagem em png,redimencionamos a imagem de acordo com o tamanho do jogo e adicionamos na pasta do jogo em imagens. 

-Logo após isso usamos o codigo "show"
 
 Cenario

scene "nome da imagem"

-baixamos o cenario em jpg,redimencionamos a imagem de acordo com o tamanho do jogo e adicionamos na pasta do jogo em imagens.

-Depois usamos "scene"

# 27/04/23

## 3 - Game RENPY

Questões:

3.1 ** O que é RENPY?**

R: Renpy é uma Engine(biblioteca) para criação de games do tipo visual novel, utiliza a linguagem python

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R: acessamos o site oficial do renpy, realizamos o download, em seguida, descompactamos a pasta zip do jogo, e instalamos, , descompactada e mandamos a pasta game para um pasta vazia em seguida, entramos na pasta renpy.exe e passamos pelas configurações iniciais, clicamos em criar novo projeto e seguimos os passos que é pedido um dos passos é selecionar uma pasta ( no caso a que criamos e jogamos a pasta game dentro), abrimos a pasta criada no vs code estúdio, lá é possível fazer as mudanças e os acréscimos no game.

3.3 - Qual o comando para criar um novo personagem?

R: define i = Character('nome')
 define s = Character('nome')

3.4 - Como exibir a fala do personagem?

R: é preciso anunciar qual personagem vai falar usando comando:

show  nome do personagem
em seguida digitar o "Character " que define o personagem e na mesma linha escrever dentro de aspas a fala

É preciso anunciar qual personagem vai falar usando a letra definida

 label start:

     f "olá eu sou o Fulano. Qual seu nome?"

     c "Meu nome é Ciclano, prazer em conhece-lo Fulano"

     "Eu sou o narrador, a fala é dita diretamente sem especificar o personagem"


## 28/04/23

4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R: A menu declaração permite apresentar uma escolha ao jogador:

s "Sure, but what's a "visual novel?""

menu:

`"It's a videogame.":`
    `jump game`

`"It's an interactive book.":`
    `jump book`
label game:

`m "It's a kind of videogame you can play on your computer or a console."`

`jump marry`
label book:

`m "It's like an interactive book that you can read on a computer or a console."`

`jump marry`
label marry:

`"And so, we become a visual novel creating` duo."


### 08/05/23

## 5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem-vindo[nome do usuário]``

   ``nome=input("Qual seu nome?")``

 `` print("Seja bem vindo",nome)``

## 5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * (F-32) / 9).

## 5.3 - Faça um programa que peça para o usuário digitar uma letra e verifique se a letra é vogal ou consoante 

`letra=input ("digite uma letra:")
print("voce digitou", letra) 
if letra=="a" :
    print ("voce digitou uma vogal")
elif letra=="e":
    print ("voce digitou uam vogal")
elif letra=="i":
    print("voce digitou uma vogal")
elif letra=="o":
    print("voce digitou uma vogal")
elif letra=="u":
    print("voce digitou uma vogal")
else:
    print("Voce digitou uma consoante")`

## outra forma de fazer esse programa

`letra=input("Digite uma letra:")
vogais=["a", "e", "i", "o", "u"]
if letra in vogais:
    print("A letra",letra,"é uma vogal")
else:
    print("A letra",letra,"é uma consoante")`