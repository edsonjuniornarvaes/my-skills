# my-skills

App de estudo do Ignite (Rocketseat, 2022): introdução ao React Native CLI com TypeScript. Tela única para cadastrar e remover "skills" em uma lista, com saudação conforme o horário.

## Stack

- React Native 0.89 + React 19.3 + TypeScript (camada JS)
- Metro/Babel/Jest dos pacotes `@react-native/*` 0.89

## Como rodar

```bash
npm install
npm start          # Metro
npm run android    # ou npm run ios (exige ambiente nativo configurado)
npm test           # Jest
npm run typecheck  # tsc --noEmit
```

## Estrutura

```
App.tsx                  # StatusBar + Home
index.js                 # AppRegistry
src/
  pages/Home.tsx         # input, lista de skills, saudação por horário
  components/Button.tsx
  components/SkillCard.tsx
__tests__/App-test.js    # smoke test de renderização
android/ ios/            # projetos nativos (ver Status)
```

## Status

Projeto de estudo, sem publicação em lojas; as skills ficam só em memória (sem persistência). Em 2026-12-21 a camada JS foi atualizada de React Native 0.69/React 18 para 0.89/React 19.3 (Babel/Metro/Jest `@react-native/*`, TypeScript 7, teste ajustado para `act()`), com `npm install`, `tsc --noEmit` e Jest verdes.

**Atenção:** as pastas nativas `android/` e `ios/` continuam as do template RN 0.69 e **não foram regeneradas** — build nativo (`run-android`/`run-ios`) não foi validado e provavelmente exige recriar os projetos nativos a partir do template atual do React Native (ou migrar para Expo) antes de rodar em aparelho/emulador.
