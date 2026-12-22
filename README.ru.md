### AI Engineer · LLM-агенты, Python

Пишу LLM-агентов на Python: агентный цикл, память, RAG, MCP — и контур качества вокруг них: голденсеты, LLM-as-a-judge, офлайн-эвалы, автотюн промптов.

[English](https://github.com/piofant) · [Сайт](https://piofant.github.io) · [Резюме](https://piofant.github.io/cv/engineer?utm_source=github) · [Telegram](https://t.me/piodao) · [LinkedIn](https://www.linkedin.com/in/lutsenko-vladimir)

#### ⭐ [bb-harness](https://github.com/piofant/bb-harness)

Мой рабочий харнесс для агентов Claude Code, Codex и Gemini:

- **Общий слой для моделей**: одни скиллы, MCP-мост (stdio и streamable HTTP, ленивый запуск серверов) и хуки при переходе между моделями
- **Автопереход Claude → Codex → Gemini и обратно** с переносом контекста и очереди
- **База знаний, которую агенты пополняют сами**: сбор заметок из сессий, сводчик в карточки с проверками качества, поиск, хук-подсказка
- **Инструкции агентам**: пайплайн spec → code → review → tests → e2e, независимое ревью, тестовая лестница
- **17 плагинов bb и серверная обвязка**: systemd, защита от OOM, сторож в Telegram, шифрованные бэкапы

#### Проекты

- [**skills**](https://github.com/piofant/skills) — скиллы для Claude Code и Codex: ресёрч, autoresearch, сборка презентаций
- [**diploma-skills**](https://github.com/piofant/diploma-skills) — 3 скилла для агентов под ВКР; autoresearch-петля против ИИ-детектора: 25,5% → 0%
- [**pupa**](https://github.com/piofant/pupa) — агент-афиша: собирает события из Telegram-каналов и учится на реакциях
- [**Савви**](https://t.me/savvi_agent) — агент для групповых чатов: память на pgvector, гибридный поиск BM25 + векторы
- [**kompege-kmu-evidence**](https://github.com/piofant/kompege-kmu-evidence) — AI-автопостинг с LLM-судьёй в Telegram-канале: ERR +59% YoY
- [**dracor-speech-profiles**](https://github.com/piofant/dracor-speech-profiles) — речевые профили персонажей русской драмы на корпусе DraCor
- [**lamp-lightshow**](https://github.com/piofant/lamp-lightshow) — светошоу под музыку для умной лампы через облачный API

#### Стек

Python (asyncio, aiogram, pytest) · MCP · RAG · LiteLLM · LLM-as-a-judge · GEPA · Langfuse · PostgreSQL + pgvector · Docker · Linux
