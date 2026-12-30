# AvittaEco2 — AVITTA Ecossistema (repositório curado)

Este é o repositório **curado** do Ecossistema AVITTA: um espaço dentro do app,
com regras próprias, onde a atividade e o material de estudo/trabalho acontecem
dentro da sala, sem depender de vigiar aplicativos externos.

## Como este repositório funciona

- O **laboratório** é o repositório `Eco-AVITTA`, alimentado pelo AI Studio:
  lá as funções nascem rápido, do jeito que o Studio gera.
- Aqui é o **AvittaEco2**: só entra o que foi auditado pela Clara e aprovado
  pelo Gilson, transferido **por marco** (função completa e testada), nunca
  commit a commit.
- É **deste** repositório que sai a publicação.

## Versão atual

- Base: Ecossistema AVITTA **0.3.0** vinda do Eco-AVITTA (commit `649d6d6`),
  já sem o PDF e a foto de teste que o Studio havia subido.
- Curadoria inicial: nome do pacote corrigido (`avitta-eco2`), arquivos
  exclusivos do AI Studio removidos (`metadata.json`, `.env.example`).

## Estrutura

- `src/App.tsx` — casca do app e guarda da sessão
- `src/components/` — sala de sessão, visualizador de PDF/material, escudo,
  mostrador giratório, cards de Acesso Guiado/Fixar app, histórico
- `src/utils/sessionRules.ts` — regras da sala (guarda de 10 s, emergência,
  modos online/offline), com testes ao lado
- `public/sw.js` — service worker rede-primeiro (atualização nunca fica presa
  em cache antigo)
