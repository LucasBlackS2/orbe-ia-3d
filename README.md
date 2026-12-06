# Orbe — Assistente de IA 3D (MVP)

Assistente de voz no navegador com uma esfera 3D animada (Three.js) que muda de cor e forma quando está **pronta**, **ouvindo**, **pensando** e **falando**.

## Funcionalidades
- Esfera 3D deformável com partículas, feita em Three.js
- Fala por voz (Web Speech API, pt-BR) ou digitação
- Respostas da IA pelo Google Gemini (`gemini-2.0-flash`)
- Leitura da resposta em voz alta (speechSynthesis)
- Histórico curto da conversa e botão de limpar

## Como rodar
1. Clone o repositório.
2. Abra o `index.html` no Chrome ou Edge (ou rode `npx serve .` e acesse `http://localhost:3000`).
3. Pegue uma chave grátis em https://aistudio.google.com/apikey e cole no campo da página.

A chave fica salva só no seu navegador (localStorage).

## Tecnologias
HTML, CSS, JavaScript, Three.js r128, Web Speech API, Gemini API.

## Próximos passos
- Reagir ao volume real do microfone
- Escolher voz e velocidade
- Versão React + TypeScript
