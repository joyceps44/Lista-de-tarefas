# 📋 Lista de Tarefas (To-Do List)

Este projeto é uma aplicação simples de lista de tarefas desenvolvida em **JavaScript puro**, que permite adicionar, marcar como concluída e remover tarefas. Além disso, as tarefas são salvas no **LocalStorage**, garantindo persistência mesmo após recarregar a página.  
Faz parte do curso em vídeo e ao vivo **Ada & Artemisia | Front-End** — Módulo **Desenvolvimento Web básico com JavaScript**.

---

## 🚀 Funcionalidades
- Adicionar novas tarefas.
- Validar o título da tarefa (mínimo de 3 caracteres).
- Marcar tarefas como concluídas (com `line-through`).
- Remover tarefas da lista.
- Persistência de dados usando **LocalStorage**.

---

## 🛠️ Conceitos Utilizados

### 1. **Manipulação do DOM**
- Uso de `document.querySelector` para selecionar elementos do HTML.
- Criação dinâmica de elementos (`document.createElement`).
- Inserção de elementos na página com `appendChild`.
- Alteração de estilos diretamente via `element.style`.

### 2. **Eventos**
- `addEventListener` para capturar ações do usuário:
  - **submit** no formulário para adicionar tarefas.
  - **change** no checkbox para marcar como concluída.
  - **click** no botão para remover tarefas.
- Uso de `event.preventDefault()` para evitar o comportamento padrão do formulário.

### 3. **Estruturas de Dados**
- Utilização de um **array de objetos** (`tasks`) para armazenar as tarefas:
  ```js
  tasks.push({
    title: taskTitle,
    done: false,
  })
