# Macros

O módulo inclui um compêndio de **Macros** prontas (`macros-br`) — arraste
qualquer uma delas pra sua barra de macros (hotbar) pra ter acesso rápido.

## Tamanho

Redimensiona o token selecionado, mantendo a proporção original da ficha.

**Como usar:** selecione um token e rode a macro. Abre uma janela com
botões **2x**, **3x**, **6x**, **9x**, **Base** (volta ao tamanho normal)
e um campo pra digitar um multiplicador customizado.

Clicar de novo no mesmo tamanho que já está ativo volta o token pro
tamanho original — funciona como um liga/desliga.

## Ficha Aleatória

Gera um Personagem novo, sorteando (ou deixando você escolher) cada parte
da construção — só usando conteúdo já traduzido pelo módulo.

**Como usar:** rode a macro. Uma janela pede pra você escolher, campo por
campo:

- Ancestralidade (1) e Ancestralidade (2) — pode deixar a segunda em
  "Nenhuma" pra uma ancestralidade pura, ou escolher as duas pra uma
  mista
- Comunidade
- Domínio — filtra a lista de Classe pra só mostrar classes daquele
  domínio
- Classe
- Subclasse

Qualquer campo pode ficar em **🎲 Aleatório**, inclusive todos ao mesmo
tempo (personagem 100% sorteado) ou só alguns (ex.: você escolhe a Classe,
o resto sorteia).

Depois de clicar em **Criar Personagem**, a ficha é criada dentro de uma
pasta chamada **"Personagens Aleatórios"**, já com uma arma e uma armadura
de nível 1 sugeridas no inventário.

Útil pra criar um NPC rápido, gerar um personagem de teste, ou dar uma
ideia de ponto de partida pra quem está sem inspiração na criação de
personagem.

## Atualizar Personagem

Sincroniza os itens de um Personagem já existente com a versão mais
recente do compêndio — útil quando uma carta ou habilidade é corrigida
num update do módulo, e você quer que personagens já criados recebam a
correção sem perder o progresso deles.

**Como usar:**

1. Rode a macro. Na primeira tela, escolha o **Personagem** a atualizar e
   de quais **compêndios** puxar a versão mais recente (por padrão, só os
   do próprio `daggerheart-br` vêm pré-marcados).
2. Clique em **Avançar** — nada é gravado ainda. Você vê uma tabela com
   cada item da ficha e o que aconteceria: **Será atualizado**, **Sem
   mudanças**, **Sem correspondência** ou **Ambíguo**.
3. Clique em **Aplicar** pra gravar só os itens marcados como "Será
   atualizado".

**O que é preservado**, mesmo nos itens atualizados: se a arma/armadura
está equipada, cartas na Mão ou na Reserva, quantidade de cargas de
recurso já usadas, anotações do Mestre, e cargas de ações já gastas. Só a
*definição* do item (nome, descrição, dano, alcance etc.) é trocada pela
versão nova — o *estado* daquela ficha específica não se mexe.

Itens **sem correspondência** (não achou no compêndio) ou **ambíguos**
(achou mais de um item parecido) nunca são tocados automaticamente —
precisam de olhar manual.

## Luzes com Opções

Aplica (ou remove) uma fonte de luz temática num token — sem precisar
configurar manualmente Brilho/Penumbra na ficha do token.

**Como usar:** selecione um ou mais tokens e rode a macro.

- Se o token **já está** com uma das luzes desta macro ativa, ela é
  desligada.
- Se **não está**, abre uma lista de opções — Lanterna, Tocha
  Tremeluzente, Lampião, Luz (Truque de Mágico), Vela, Tocha — clique
  numa pra aplicar.

Rodar em vários tokens ao mesmo tempo aplica a mesma escolha em todos.
