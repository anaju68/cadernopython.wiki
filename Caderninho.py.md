# Caderno python
# 1- Olá mundo 
exemplo de código em python:

`print("olá mundo")`

Nenhum sistema operacional Windows ou interpretador Python deve ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version `

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digite python:

`python`

Para sair do prompt do python digite:

`exit()`

identação no python (TAB) significa um bloco de código, em outras linguagens de programação é representado como essas chaves { },em python usa-se a identação(TAB)
# 2 - Exercícios de programação
1.1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números

https://github.com/anaju68/cadernopython/blob/main/multiplicador.py

2.2 - Faça um programa que pergunte ao usuário sua idade, o programa responda se ele é de maior ou menor de idade

https://github.com/anaju68/cadernopython/commit/fa11f20aedde6210d4daeda94b6a22f1098543fd

# 3 - Jogo RENPY

Perguntas:

3.1 - **O que é RENPY?**

R:Ren'Py é um mecanismo de novela visual - usado por milhares de criadores de todo o mundo - que ajuda você a usar palavras, imagens e sons para contar histórias interativas que rodam em computadores e dispositivos móveis. Podem ser romances visuais e jogos de simulação de vida. A linguagem de script fácil de aprender permite que qualquer pessoa escreva romances visuais grandes com eficiência, enquanto seu script Python é suficiente para jogos de simulação complexos.


3.2 - **Como feito para instalar e criar um novo jogo no RENPY?**

R:Para o usuario estar fazendo a instalação do Ren'py,será necessário ir até o [site do jogo](https://www.renpy.org/) e realizar o download do software e sendo assim, podendo criar um novo projeto 
 com editor instalado.

Depois de baixar o Ren'Py, você deseja extraí-lo e executá-lo.

No Windows, clique duas vezes no arquivo executável que você baixou. Ele extrairá o Ren'Py em uma pasta chamada renpy-<version>. Você pode mudar para essa pasta e executar renpy.exe. (O arquivo renpy.exe pode ser apresentado como renpy se as extensões estiverem ocultas.)

Crie um novo projeto escolhendo "Criar novo projeto" no iniciador.

O iniciador solicitará um nome de projeto. Como "A pergunta" já foi respondida, você deve inserir algo diferente, como "Minha pergunta" e digitar enter.


3.3 - **Qual o comando para criar um novo personagem?**

R: sendo colocado a função do `Define`, criando uma variável do personagem que deseja, e sendo assim pode dar um nome para esse personagem, utilizando a função `Character()` para o nomear.

define s = `Character`("nome do seu personagem")
define m = `Character`("nome do personagem")

3.4 - **Como exibir a fala do personagem?**

R:é preciso anunciar qual personagem vai falar usando o comando:

show nome do personagem
em seguida digite o "`Character`" que define o personagem e na mesma linha escreva dentro de aspas a fala

`"And so, we become a visual novel creating` duo."


# 4 - Menu interativo RENPY
**4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:**

R: A menu declaração permite apresentar uma escolha ao jogador:

s "Claro, mas o que é um "romance visual?""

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

# 5 - Exercícios Python
5.1 - **Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].**

r: https://github.com/anaju68/cadernopython/blob/main/bem%20vindo.py

`nome=input("Qual seu nome?")`

`print("Seja bem vindo",nome)`

5.2 - **Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.**

R: https://github.com/anaju68/cadernopython/blob/main/fahrenheit.py

`C = 5 * ((F-32) / 9).`

5.3 - **Faça um programa que peça para o usuário digite uma letra e verifique se a letra é vogal ou consoante**

R:https://github.com/anaju68/cadernopython/blob/main/seravogal.py

`letrinha=input("Digite uma letra:\n")`
`if letrinha=="a":`
    `print("Você digitou uma vogal")`
`elif letrinha=="e":`
    `print("Você digitou uma vogal")`
`elif letrinha=="i":`
    `print("Você digitou uma vogal")`
`elif letrinha=="o":`
    `print("Você digitou uma vogal")`
`else:`
    `print("Você digitou uma consoante")`
