### QUESTÕES DISCURSIVAS ###


## Questão 01 - O que precisamos fazer para adicionar um script na seção *<head>*de uma página HTML e definir que ele só deve ser executado ao finalizar o carregamento da página? ##

## Questão 01 - O que precisamos fazer para adicionar um script na seção <head> de uma página HTML e definir que ele só deve ser executado ao finalizar o carregamento da página?
Adicionar a tag <script> dentro da seção <head> apontando para o arquivo JavaScript com o atributo src.

Incluir o atributo booleano *defer* na mesma tag (<script src="index.js" defer></script>), que instrui o navegador a baixar o script em paralelo à leitura do HTML e executá-lo somente após o documento terminar de carregar.

## Questão 02 - Considere os métodos de seleção de elementos do DOM (Document Object Model) em JavaScript listados abaixo. Relacione cada método à definição correta.

I. document.getElementById()
B. Retorna um único elemento do DOM com base no valor do atributo id.

II. document.querySelector()
C. Retorna o primeiro elemento do DOM que corresponde ao seletor CSS especificado.

III. document.getElementsByTagName()
A. Retorna todos os elementos do DOM que possuem o mesmo nome de tag especificado.

## Questão 03 - Qual método foi utilizado para adicionar a classe input-erro ao campo de entrada no trecho acima? O que é esse atributo classList?
O método usado é o .add() (com "input-erro" como argumento).

O classList é a propriedade do DOM que retorna a coleção (DOMTokenList) das classes CSS de um elemento HTML, permitindo adicionar (.add()), remover (.remove()) ou alternar (.toggle()) classes de forma prática.

## Questão 04 - O que o método createElement() faz e que informação ele precisa receber como argumento?
O método document.createElement() cria um novo elemento HTML na memória do navegador, e ele precisa receber como argumento obrigatório uma string com o nome da tag HTML que será criada (como "div", "li", "span" ou "button").

## Questão 05 - Em JavaScript, ao manipular elementos do DOM, os atributos innerText e innerHTML são frequentemente utilizados. Qual das alternativas abaixo descreve corretamente a diferença entre esses dois atributos?
letra B.

a — innerText somente exibe o conteúdo HTML do elemento, enquanto innerHTML somente exibe o texto visível ao usuário.
## b — innerText retorna ou define apenas o texto visível ao usuário, enquanto innerHTML retorna ou define o conteúdo HTML do elemento, incluindo tags
c — innerText é utilizado apenas para leitura, enquanto innerHTML pode ser utilizado tanto para leitura quanto para modificação do conteúdo do elemento.
d — Ambos os atributos são sinônimos e podem ser usados de forma intercambiável para manipular texto e HTML.

## Questão 06 - O evento de clique foi definido de que forma para os elementos span e btnExcluir (qual atributo foi usado e o que precisamos passar para esse atributo)?
O atributo usado foi o onclick.

Foi passada uma função (anônima ou arrow function), que guarda o código que só vai rodar no momento em que o usuário clicar no elemento.
