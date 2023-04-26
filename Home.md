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