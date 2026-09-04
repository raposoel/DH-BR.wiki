# Transformação

Um novo tipo de item que representa uma transformação do personagem —
funciona como Classe, Ancestralidade ou Comunidade (concede Habilidades
automaticamente pra ficha), mas pode ser dada em **qualquer momento da
campanha**, não só na criação do personagem.

> ⚠️ Este recurso foi desenvolvido antes de uma leva de atualizações do
> sistema e ainda não passou por uma revisão completa depois delas. Se
> algo se comportar de forma estranha depois de atualizar o Daggerheart,
> é o primeiro lugar a checar — e vale reportar.

## Como conceder

Arraste o item de Transformação (do compêndio, ou de qualquer lugar) pra
dentro da ficha do Personagem, do mesmo jeito que faria com qualquer outro
item. As Habilidades vinculadas à Transformação são copiadas pra ficha
automaticamente.

## Onde aparece

- O **nome** da Transformação ativa aparece no cabeçalho da ficha, ao lado
  de Classe • Subclasse • Comunidade • Ancestralidade — clicável, abre a
  carta.
- As **Habilidades** concedidas por ela ganham uma seção própria na aba
  "Habilidades" da ficha, separada das demais.
- A própria carta de Transformação tem uma aba **Perguntas**, com espaço
  pra 6 respostas sobre a transformação (só texto livre, pra construir a
  história junto do grupo).

## Trocando de Transformação

Por padrão, só é permitida **uma Transformação ativa por vez**: dar uma
nova transformação ao personagem substitui a anterior automaticamente
(remove a antiga e as Habilidades que ela tinha concedido).

## Removendo habilidades da carta

Dentro da própria carta de Transformação, cada Habilidade listada tem um
ícone de lixeira — remove só aquela habilidade da lista (não apaga o item
do mundo/compêndio).

## Se algo não funcionar

- **Arrastar uma Habilidade nova pra dentro da carta não funciona**: essa
  é a parte mais sensível a updates do sistema — reporte com detalhes.
- **A seção não aparece na ficha do Personagem**, ou as habilidades caem
  de volta pro grupo genérico "Habilidades": sinal de que algo mudou na
  estrutura interna da ficha depois de um update do sistema.
- **O nome não aparece no cabeçalho**: mesma causa provável.

Em qualquer um desses casos, o script já foi desenhado pra "falhar quieto"
(sem travar o resto da ficha) em vez de quebrar tudo — mas o recurso em si
para de funcionar até ser ajustado. Reporte no repositório.
