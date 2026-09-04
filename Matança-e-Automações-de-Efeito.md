# Matança e Automações de Efeito

Um conjunto de efeitos extras pra homebrew de poderes — coisas como um
"Dado de Matança" que soma no ataque ou no dano, dano bônus configurável,
alcance de arma customizado, tipo de dano forçado, e mais. Servem pra
Mestres/criadores de conteúdo montarem poderes novos sem precisar de outro
módulo de automação por fora.

**Requer o módulo libWrapper ativo.**

## O que cada efeito faz

### Dado de Matança
- Aparece como opção extra na rolagem de ataque/ação **e** na de dano.
- Sempre 1d6.
- Some com o Rally do Bardo, se os dois estiverem disponíveis.
- **Some uma vez só**: depois de usado, o efeito que dava esse dado é
  consumido — precisa ser concedido de novo pra usar de novo.

### Dano Extra (Físico ou Mágico)
- Aparece como opção marcável na seção de dano.
- Pode ser um número fixo, um dado (`1d10`) ou uma fórmula (`2d6+1`).
- Ao marcar, soma o valor E aplica o tipo de dano correspondente.
- Fica disponível pra sempre (não se consome ao usar).

### Experiência Usa Estresse / Estresse Dobra Bônus
- Faz uma Experiência custar Estresse além do custo normal.
- Combinado com o segundo efeito, o bônus da Experiência entra em dobro
  quando pago com Estresse.

### Range de Arma Customizado
- Muda o alcance do ataque básico de uma arma equipada, sem precisar criar
  uma arma nova do zero.

### Tipo de Dano Forçado
- Marca o dano de uma rolagem como Físico ou Mágico, independente do tipo
  original da arma/ataque.

### Limiar Extra
- Faz o personagem receber dano como se estivesse sofrendo contra um
  limiar mais alto que o real (útil pra criaturas/efeitos que "ignoram"
  parte da resistência normal).

### Contador de Cartas de Domínio
- Mostra, automaticamente, quantas cartas de cada Domínio o personagem tem
  na mão e na reserva — não precisa contar na mão.

## Como conceder um efeito

Pela tela normal de **Active Effect** de qualquer item: ao digitar no
campo de chave do efeito, as opções deste módulo aparecem no autocomplete,
agrupadas em **"Customizado DH-BR"**. Escolha a que precisa e preencha o
valor (número, dado, fórmula ou o tipo pedido, dependendo do efeito).

## Avisos práticos

- Esses efeitos foram testados e confirmados funcionando em jogo.
- O **Range de Arma Customizado** e o **Tipo de Dano Forçado** não travam
  fisicamente nada — são mais uma "etiqueta" pro sistema calcular certo do
  que uma trava de regra. Cabe à mesa respeitar o alcance/tipo declarado.
- Se dois efeitos do mesmo tipo forem colocados no mesmo personagem,
  alguns **somam** (Dano Extra, Limiar Extra) e outros **não** — só o
  primeiro conta (Range Customizado, Tipo de Dano Forçado). Se um poder
  não estiver se comportando como esperado com múltiplos efeitos
  parecidos, é o primeiro lugar a checar antes de reportar bug.
- Se alguma dessas opções sumir do autocomplete ou parar de fazer efeito
  depois de uma atualização do sistema Daggerheart, reporte no
  repositório.
