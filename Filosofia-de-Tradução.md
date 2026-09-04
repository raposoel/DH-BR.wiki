# Filosofia de Tradução

O `daggerheart-br` é um projeto de tradução **paralelo** ao trabalho oficial —
o objetivo é deixar o jogo o mais próximo possível do original em inglês,
sem inventar nada.

## Princípios

- **Sem "Pontos de"** — o texto fica mais limpo e mais perto do tom literário
  original. "Esperança", não "Pontos de Esperança".
- **Preserva construções que remetem à ficha física** — "marque uma
  Esperança", "limpe um Estresse" — porque é assim que o material original
  fala com quem joga, e trocar isso por uma linguagem mais "de sistema"
  perderia o tom.
- **Termos revisados quando a tradução oficial parecia duvidosa** — o
  exemplo mais citado é "Fadiga", ajustado pra algo mais fiel ao sentido
  original.
- **Sem inventar, só traduzir.** Qualquer número, dado ou fórmula vem do
  material em inglês; só o idioma muda. Isso vale tanto pra texto de regra
  quanto pra qualquer Homebrew registrado pelo módulo (ver
  [[Compêndios e Homebrew]]) — mecânica nova sempre é clonada de uma fonte
  real, nunca inventada do zero.

## Por que "Brasileiro" nas descrições, não "PT-BR"

O rótulo usado ao longo da documentação e da interface é **Brasileiro**,
não a sigla técnica "PT-BR" — é uma escolha deliberada de tom do projeto.

## Metodologia de validação (compêndios)

Resumo rápido — detalhes completos em [[Aprendizados Técnicos]]:

1. Nunca confiar só no tamanho/estrutura de arquivo de um pack — abrir de
   verdade com `classic-level` (a mesma lib que o Foundry usa) e contar
   entradas por prefixo de chave.
2. **Pack em inglês = autoridade mecânica; texto em Brasileiro = autoridade
   de idioma.** Números nunca são inventados; sempre clonados do pack
   oficial, só trocando nome/descrição.
3. Pareamento de texto PT com o item EN certo por **assinatura numérica**
   (patamar, dificuldade/limiares, PV/PF, tipo) em vez de confiar só no
   nome ou na posição no arquivo — ordem entre os dois pode divergir.
4. Grupos de risco: pares de habilidades sem nenhum dado numérico, do mesmo
   tipo, na mesma criatura — a validação automática por "impressão digital"
   de fórmula de dado não pega troca de posição nesses casos; exigem
   checagem manual.
