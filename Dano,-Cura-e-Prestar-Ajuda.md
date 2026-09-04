# Dano, Cura e Prestar Ajuda

Botões extras que aparecem direto no card de rolagem do chat, pra aplicar
dano/cura e ajudar aliados sem precisar abrir diálogos extras.

## Botões de Dano e Cura

Quando uma rolagem tem seção de **Dano** ou **Cura**, aparece uma linha de
botões logo abaixo do cabeçalho da seção (funciona com a seção aberta ou
fechada):

- **Dano**: `[-]` aplica o dano normal · `[2x]` aplica em dobro · `[½]`
  aplica pela metade
- **Cura**: `[+]` aplica a cura normal · `[2x]` aplica em dobro

Só clicar. O sistema calcula o valor final considerando resistências e
limiares de dano do alvo, igual faria com o botão nativo — os botões `2x`
e `½` só mudam o valor de entrada antes desse cálculo.

## Ações no dado individual

Clique num **dado específico** dentro da seção de Dano (com ela expandida)
pra abrir um menu com quatro opções:

- **Rerolar** — joga aquele dado de novo
- **Dobrar** — dobra o valor daquele dado
- **Rolar +** — soma mais dados ao total (pergunta quantos)
- **Remover** — risca aquele dado, tira ele do total

Atalho: **Shift+clique** no dado já pula direto pro Rerolar.

## Prestar Ajuda

Todo teste de Ação, Ataque ou Reação ganha um botão **Ajudar** logo abaixo
do resultado.

**Como funciona:**

1. Clique em **Ajudar**.
2. Escolha um dado (d4 até d12).
3. Isso gasta **1 Esperança** do seu personagem e soma o resultado no
   total da rolagem.

**Regras importantes:**

- Cada personagem só pode ajudar **uma vez** por rolagem.
- Se várias pessoas ajudarem na mesma rolagem, só a **maior** ajuda entra
  no total — as outras aparecem no resumo, mas não somam.
- A Esperança é gasta por **todo mundo** que tentar ajudar, mesmo que o
  resultado não seja o maior. É o risco de tentar ajudar, não uma garantia
  de que vai valer.

Depois de usada, a opção vira "Ajudou" (desabilitada) pra quem já ajudou
naquela rolagem, e um resuminho mostra quem está valendo no momento.

## Se algo não aparecer

Confira se o módulo está ativo e se você está numa versão do sistema
Daggerheart compatível com a atual do módulo (ver
[[Instalação e Dependências]]). Se os botões continuarem sumidos depois
disso, é provável que uma atualização do sistema tenha mudado algo — abra
uma issue no repositório.
