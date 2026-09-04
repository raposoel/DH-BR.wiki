# Instalação e Dependências

## Manifest

```
https://raw.githubusercontent.com/raposoel/DH-BR/refs/heads/main/module.json
```

## Passo a passo

1. No Foundry, aba **Add-on Modules** → **Install Module** → cole o manifest acima.
2. Instale também as duas dependências obrigatórias (tabela abaixo).
3. Dentro do seu Mundo, ative `daggerheart-br`, **Babele** e **libWrapper**.
4. Configuração → Idioma → selecione **Português (Brasil)**.

## Dependências obrigatórias

| Módulo | Por quê | Link |
| --- | --- | --- |
| **Babele** | Traduz o conteúdo dos compêndios em tempo de execução — sem ele, os itens de compêndio (armas, ancestralidades, domínios etc.) continuam em inglês, mesmo com o resto da interface traduzido. | [foundryvtt.com/packages/babele](https://foundryvtt.com/packages/babele) |
| **libWrapper** | Necessário pras automações extras (Dado de Matança e os recursos vizinhos em `matanza.js`) — sem ele ativo, essas automações específicas simplesmente não funcionam (o script detecta a ausência e avisa no console, mas não tem um modo alternativo). | [foundryvtt.com/packages/lib-wrapper](https://foundryvtt.com/packages/lib-wrapper) |

## Compatibilidade

- **Foundry VTT**: v14
- **Sistema Daggerheart (Foundryborne)**: verificado para v2.9.2

## Recomendações pós-instalação

- Apague os compêndios oficiais de "Character Options" em inglês do seu mundo,
  se possível — evita duplicidade na hora de criar personagem. Há uma macro
  pronta pra isso no compêndio do próprio módulo.
- Veja [[Problemas Conhecidos]] antes de rodar sua primeira sessão — tem dois
  passos manuais (Forma de Fera do Druida e Invocações) que não são óbvios.
