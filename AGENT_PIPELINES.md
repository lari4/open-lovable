# Документация пайплайнов AI агента Open Lovable

## 📋 Оглавление
- [Введение](#введение)
- [Архитектура системы](#архитектура-системы)
- [Pipeline 1: Полная генерация кода](#pipeline-1-полная-генерация-кода)
- [Pipeline 2: Режим целевого редактирования](#pipeline-2-режим-целевого-редактирования)
- [Pipeline 3: Morph быстрое применение](#pipeline-3-morph-быстрое-применение)
- [Pipeline 4: Применение кода без стриминга](#pipeline-4-применение-кода-без-стриминга)
- [Вспомогательные процессы](#вспомогательные-процессы)

---

## Введение

Этот документ описывает все возможные пайплайны работы AI агента в Open Lovable. Каждый пайплайн представляет собой последовательность шагов от получения запроса пользователя до применения сгенерированного кода.

### Типы пайплайнов

1. **Полная генерация кода** - Создание новых React приложений с нуля
2. **Режим целевого редактирования** - Агентный поиск и точечные изменения существующего кода
3. **Morph быстрое применение** - Ультра-быстрые правки через Morph API
4. **Применение кода без стриминга** - Генерация без потокового вывода

### Ключевые компоненты

- **API Routes** - Эндпоинты для обработки запросов
- **Context Selector** - Выбор релевантного контекста
- **Intent Analyzer** - Анализ намерений пользователя
- **File Search Executor** - Агентный поиск файлов
- **Morph Fast Apply** - Интеграция с Morph API
- **Code Parser** - Парсинг XML выхода AI
- **Sandbox Manager** - Управление песочницами с кодом

---

## Архитектура системы

### Общая структура

```
┌─────────────┐
│   User UI   │
│  (Frontend) │
└──────┬──────┘
       │
       │ HTTP Request (prompt, context, mode)
       ▼
┌──────────────────────────────────────────────────────────┐
│                    API Layer                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  /api/generate-ai-code-stream                      │  │
│  │  /api/apply-ai-code-stream                         │  │
│  │  /api/apply-ai-code                                │  │
│  │  /api/analyze-edit-intent                          │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
       │
       │ Routing based on mode
       ▼
┌──────────────────────────────────────────────────────────┐
│              Processing Layer                             │
│                                                            │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Context   │  │   Intent     │  │    File      │     │
│  │  Builder   │  │  Analyzer    │  │   Search     │     │
│  └────────────┘  └──────────────┘  └──────────────┘     │
│                                                            │
└──────────────────────────────────────────────────────────┘
       │
       │ Prompt + Context
       ▼
┌──────────────────────────────────────────────────────────┐
│                 AI Model Layer                            │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │   GPT    │  │   Kimi   │  │  Claude  │  │ Gemini  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────┐   │
│  │            Morph API (optional)                   │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
       │
       │ Generated code (XML or edit blocks)
       ▼
┌──────────────────────────────────────────────────────────┐
│              Post-Processing Layer                        │
│                                                            │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │    XML     │  │    Morph     │  │   Sandbox    │     │
│  │   Parser   │  │   Merger     │  │   Writer     │     │
│  └────────────┘  └──────────────┘  └──────────────┘     │
│                                                            │
└──────────────────────────────────────────────────────────┘
       │
       │ Files written to sandbox
       ▼
┌──────────────┐
│   Sandbox    │
│  (WebContainer)│
└──────────────┘
```

### Точки принятия решений

```
User Request
     │
     ├─ Is Edit? ──┐
     │             │
     │             ├─ YES ─► Edit Mode Pipeline
     │             │         │
     │             │         ├─ Targeted Edit Enabled?
     │             │         │  │
     │             │         │  ├─ YES ─► Pipeline 2 (Intent Analysis + Search)
     │             │         │  │
     │             │         │  └─ NO ──► Pipeline 1 (with isEdit=true)
     │             │         │
     │             │         └─ Morph Enabled?
     │             │            │
     │             │            ├─ YES ─► Pipeline 3 (Morph Fast Apply)
     │             │            │
     │             │            └─ NO ──► Standard Edit
     │             │
     │             └─ NO ──► Pipeline 1 (Full Generation)
     │
     └─ Streaming? ─┐
                    │
                    ├─ YES ─► /api/generate-ai-code-stream
                    │         /api/apply-ai-code-stream
                    │
                    └─ NO ──► /api/apply-ai-code (Pipeline 4)
```

---

## Pipeline 1: Полная генерация кода

### Описание

Основной пайплайн для создания новых React приложений с нуля или генерации больших изменений. Используется когда `isEdit === false` или когда изменения требуют генерации множества файлов.

### Точка входа

- **API Route:** `/api/generate-ai-code-stream/route.ts`
- **Метод:** POST
- **Streaming:** Да (Server-Sent Events)

### Входные данные

```typescript
{
  prompt: string,              // Запрос пользователя
  model: string,               // AI модель (gpt-5, kimi, claude, gemini)
  isEdit: boolean,             // false для новой генерации, true для редактирования
  context?: {
    sandboxId: string,         // ID sandbox
    structure: string,         // Структура файлов
    manifest: FileManifest,    // Манифест проекта
    editIntent?: EditIntent    // Намерение редактирования (опционально)
  },
  conversationHistory?: Array  // История диалога
}
```

### Блок-схема пайплайна

```
┌─────────────────────────────────────────────────────────────┐
│ Step 1: Request Reception                                   │
│ POST /api/generate-ai-code-stream                           │
│ - Receive prompt, model, context                            │
│ - Validate inputs                                            │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 2: Context Building                                     │
│ lib/context-selector.ts: buildContext()                     │
│                                                               │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ A. Build conversation context:                         │  │
│ │    - Recent edits (last 5)                             │  │
│ │    - Recently touched files                            │  │
│ │    - Recent messages (last 10)                         │  │
│ │    - User preferences                                  │  │
│ │    → conversationContext (max 2000 chars)              │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                               │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ B. Build file structure context (if isEdit):           │  │
│ │    - All project files list                            │  │
│ │    - Component files with names                        │  │
│ │    - Component relationships                           │  │
│ │    - Entry point and routes                            │  │
│ │    → fileStructureContext                              │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                               │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ C. Build edit-specific instructions (if isEdit):       │  │
│ │    - SURGICAL EDIT INSTRUCTIONS                        │  │
│ │    - File count limits                                 │  │
│ │    - Do not recreate existing files                    │  │
│ │    → editInstructions                                  │  │
│ └───────────────────────────────────────────────────────┘  │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 3: System Prompt Assembly                              │
│ generate-ai-code-stream/route.ts:579-928                    │
│                                                               │
│ systemPrompt = [                                             │
│   Base Role + Conversation Context                           │
│   + CRITICAL RULES (DO/DON'T)                                │
│   + Component Relationships                                  │
│   + Package Usage Rules                                      │
│   + Website Cloning Requirements                             │
│   + (if isEdit) Edit Mode Rules                              │
│   + (if editContext) Targeted Edit Instructions              │
│   + UI/UX Rules                                              │
│   + Styling Rules (Tailwind)                                 │
│   + String/Syntax Rules                                      │
│   + Completion Rules                                         │
│   + Surgical Edit Rules                                      │
│   + (if morphEnabled) Morph Mode Instructions                │
│ ]                                                             │
│                                                               │
│ Total: ~629+ lines of instructions                           │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 4: Full Prompt Construction                            │
│                                                               │
│ fullPrompt = prompt (user request)                           │
│   + context.structure (file tree)                            │
│   + context.manifest.files (file contents)                   │
│   + editContext (if targeted mode)                           │
│                                                               │
│ messages = [                                                 │
│   { role: 'system', content: systemPrompt },                 │
│   { role: 'user', content: fullPrompt }                      │
│ ]                                                             │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 5: AI Model Selection                                  │
│                                                               │
│ Switch based on model prefix:                                │
│   - 'anthropic/' → anthropic(model)                          │
│   - 'openai/'                                                │
│     ├─ contains 'gpt-oss' → groq(model)                      │
│     └─ else → openai(model)                                  │
│   - 'google/' → googleGenerativeAI(model)                    │
│   - default → groq(model)                                    │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 6: Stream Generation                                   │
│ AI SDK streamText() with selected model                     │
│                                                               │
│ const result = streamText({                                  │
│   model: selectedModel,                                      │
│   messages: messages,                                        │
│   temperature: 0.7,                                          │
│   maxTokens: 8000                                            │
│ });                                                           │
│                                                               │
│ Output format expected: XML with <file> or <edit> blocks     │
└────────────┬────────────────────────────────────────────────┘
             │
             │ Stream chunks (SSE)
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 7: Client-Side Processing                              │
│ (Frontend handles streaming response)                        │
│                                                               │
│ For each chunk:                                              │
│   - Display to user in real-time                             │
│   - Accumulate full response                                 │
│                                                               │
│ When complete:                                               │
│   - Parse XML structure                                      │
│   - Extract <file> blocks                                    │
│   - Send to apply-ai-code API                                │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 8: Code Application                                    │
│ POST /api/apply-ai-code or /api/apply-ai-code-stream        │
│                                                               │
│ Parse and apply files (see Pipeline 4 for details)          │
└─────────────────────────────────────────────────────────────┘
```

### Данные между этапами

#### Этап 1 → Этап 2
```typescript
{
  prompt: "Create a landing page with header and hero",
  model: "moonshotai/kimi-k2-instruct-0905",
  isEdit: false,
  context: null
}
```

#### Этап 2 → Этап 3
```typescript
{
  conversationContext: `
## Conversation History (Recent)
### Recent Edits: (none)
### Recently Created/Edited Files: (none)
### Recent Messages: (none)
  `,
  fileStructureContext: null,  // null для новой генерации
  editInstructions: null
}
```

#### Этап 3 → Этап 4
```typescript
{
  systemPrompt: `You are an expert React developer...
🚨 CRITICAL RULES...
[~629 строк инструкций]`,

  fullPrompt: "Create a landing page with header and hero"
}
```

#### Этап 6 → Этап 7
```typescript
// Streaming chunks (SSE format)
"data: <file path=\"src/index.css\">\\n"
"data: @tailwind base;\\n"
"data: @tailwind components;\\n"
"data: @tailwind utilities;\\n"
"data: </file>\\n\\n"
"data: <file path=\"src/App.jsx\">\\n"
"data: import React from 'react';\\n"
"data: import Header from './components/Header';\\n"
// ... more chunks
```

### Особенности пайплайна

1. **Потоковая передача** - Пользователь видит код по мере генерации
2. **Большой контекст** - До 16,000 токенов доступно для генерации
3. **Полные файлы** - AI генерирует полные файлы, не фрагменты
4. **XML формат** - Выход структурирован как XML с тегами `<file>`
5. **Мульти-модель** - Поддержка 4+ различных AI моделей

### Примеры использования

#### Пример 1: Новое приложение
```
Вход:
  prompt: "Create a portfolio website with projects gallery"
  isEdit: false

Выход:
  <file path="src/index.css">...</file>
  <file path="src/App.jsx">...</file>
  <file path="src/components/Header.jsx">...</file>
  <file path="src/components/Hero.jsx">...</file>
  <file path="src/components/Projects.jsx">...</file>
  <file path="src/components/Footer.jsx">...</file>
```

#### Пример 2: Большое редактирование
```
Вход:
  prompt: "Add authentication with login and signup pages"
  isEdit: true
  context: { sandboxId, structure, manifest }

Выход:
  <file path="src/pages/Login.jsx">...</file>
  <file path="src/pages/Signup.jsx">...</file>
  <file path="src/components/AuthContext.jsx">...</file>
  <file path="src/App.jsx">[обновленный с маршрутами]</file>
```

### Ключевые файлы

- `app/api/generate-ai-code-stream/route.ts` - Главный обработчик
- `lib/context-selector.ts` - Построение контекста
- `config/app.config.ts` - Конфигурация моделей

---
