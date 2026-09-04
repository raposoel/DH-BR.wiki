# Compêndios e Homebrew

## Compêndios traduzidos

Todos os compêndios de criação de personagem estão completos:

| Compêndio | Status |
| --- | --- |
| Ancestralidades | COMPLETO |
| Comunidades | COMPLETO |
| Classes e Subclasses | COMPLETO |
| Domínios | COMPLETO |
| Armas | COMPLETO |
| Armaduras | COMPLETO |
| Consumíveis & Tesouros | COMPLETO |

Ainda pendentes pra cobertura 100% do sistema: **Bestiários** (Adversários e
Ambientes), **Diários** e **Tabelas de Rolagem**.

## Conteúdo "Homebrew"

Registrado automaticamente por `module.js` ao carregar o mundo — não precisa
configurar nada manualmente. O script é idempotente (só adiciona o que ainda
não existe) e roda uma vez no hook `ready`, só pra quem é Mestre.

- **Domínios extras**: Sangue & Curinga.
- **Tipo de Adversário extra**: Colosso.
- **Fontes de atribuição**: "Hope & Fear" e "The Void" aparecem como opção
  no dropdown de fonte (`system.attribution.source`) de qualquer item —
  ambos conteúdo oficial da Darrington Press (ver [[Licença e Créditos]]).

### Sobre o domínio "Pavor"

Uma versão anterior do Homebrew também registrava um domínio customizado
chamado **Pavor**. O sistema oficial do Daggerheart adicionou depois um
domínio novo chamado **Dread**, cuja tradução natural pro Brasileiro é
também **"Pavor"** — criando uma colisão de nome entre o domínio oficial e
o Homebrew do módulo. Por isso o domínio caseiro "Pavor" foi removido do
registro; só **Sangue** e **Curinga** continuam sendo Homebrew.

### Onde isso mora tecnicamente

`game.settings.get('daggerheart', 'Homebrew')` — a chave salva às vezes
aparece como `'homebrew'` minúsculo dependendo da versão do sistema; o
script checa as duas. Ver [[Aprendizados Técnicos]] pra estrutura completa
do objeto `DhHomebrew` e o bug mais caro do projeto (`actions` do Homebrew
precisa ser **array**, não objeto).

## Registro de fontes de atribuição

Separado do Homebrew (que é configuração de Mundo, salva via
`game.settings`), `attributionSources` é um objeto de `CONFIG` em memória —
roda em **todo** cliente, não só no Mestre. "Hope & Fear" e "The Void"
entram como `values` dentro do próprio grupo `daggerheart` (não criam
categoria própria).
