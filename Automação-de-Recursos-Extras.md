# Automação de Recursos Extras

Alguns poderes do compêndio `Hope & Fear` gastam ou recuperam um recurso
(Foco, Favor, Decocções...) que pertence a **outro item**, não ao item que
tem a ação — por exemplo, uma postura que gasta Foco, sendo que o Foco em
si é rastreado num item separado. O sistema, nativamente, não permite isso
(uma Action só consegue mexer no recurso do próprio item dela). Este
script resolve isso nos itens que precisam.

## O que você vê na prática

Nada muda na forma de jogar — você usa a ação normalmente, pelo botão de
sempre. A diferença é que, por baixo, o recurso certo é debitado ou
restaurado no item certo, e uma mensagem de chat confirma quanto foi
gasto/recuperado e o valor atual.

## Itens já cobertos

Este comportamento já está configurado pros itens do `Hope & Fear` que
precisam dele — posturas e habilidades que gastam Foco, Favor ou
Decocções de forma cruzada entre itens. Se você notar um item que
**deveria** debitar um recurso assim e não está fazendo isso, é sinal de
que ele ainda não foi mapeado no script.

## Se um item não debitar certo

- Confira se o item realmente tem um recurso configurado (ícone/pip
  visível na ficha).
- Se o recurso não muda mesmo assim, ou a mensagem de chat não aparece,
  avise no repositório (issue) com o nome do item — a correção é só
  adicionar essa combinação à lista que o script já conhece, não exige
  mudança grande.

## Um bug do próprio sistema, à parte

Alguns itens específicos (Abraço Imortal, Diminua meus Inimigos, Ira do
Outro Mundo, Vingança Mortal) tinham um problema separado: o Foundry
travava ao tentar usar a ação, mesmo sem esse script. Foi corrigido
configurando um recurso "de mentirinha" nesses itens só pra satisfazer o
sistema — o script sabe disso e esconde esse recurso extra na ficha, pra
não confundir. Se algum desses itens mostrar um contador estranho que não
deveria estar ali, é esse ajuste que pode ter parado de funcionar depois
de um update.
