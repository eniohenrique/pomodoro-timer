# Pomodoro Timer

Aplicação web para organizar sessões de foco por tarefa, com temporizador e histórico de ciclos.

[![Demo](https://img.shields.io/badge/Demonstração-GitHub%20Pages-238636?style=for-the-badge&logo=github&logoColor=white)](https://eniohenrique.github.io/pomodoro-timer/)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

## Funcionalidades
- Criação de ciclos com nome da tarefa e duração.
- Contagem regressiva e interrupção de sessões.
- Histórico com status concluído, interrompido ou em andamento.
- Armazenamento local via `localStorage`.

## Stack
React 18, TypeScript, Vite, Styled Components, React Router, React Hook Form, Zod e date-fns.

## Desenvolvimento local
Com Node.js e npm instalados:
```bash
git clone https://github.com/eniohenrique/pomodoro-timer.git
cd pomodoro-timer
npm ci
npm run dev
```
Abra a URL apresentada pelo Vite.

```bash
npm run build
npm run preview
```
O build está configurado para a pasta `build/`.

## Estrutura
- `src/pages/Home/`: formulário e temporizador.
- `src/pages/History/`: histórico e status dos ciclos.
- `src/components/`, `src/layouts/`, `src/styles/`: componentes e estilos.

## Próximos passos
Melhorar persistência e recuperação de ciclos após recarregar a página; adicionar testes de validação, temporizador e histórico. A demonstração acima é a URL já registrada no projeto; build e disponibilidade não foram testados nesta revisão.

## English
A React and TypeScript productivity app with task-based focus sessions, countdown, and session history using browser storage.
