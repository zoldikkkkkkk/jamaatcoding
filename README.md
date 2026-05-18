# Team Vault

Командная доска задач на [Obsidian](https://obsidian.md/).

## Как пользоваться

1. Открой [tasks.md](tasks.md) — это канбан.
2. Перетаскивай карточки между колонками мышкой.
3. Пиши задачи в колонке **Inbox**, бери в **В работе**, переводи в **Готово**.

## Синтаксис карточки

```
- [ ] Описание задачи 📅 2026-05-25 ⏫ @aziz #backend
```

- `@имя` — кому
- `📅 YYYY-MM-DD` — дедлайн
- `⏫` высокий · `🔼` средний · `🔽` низкий приоритет
- `#тег` — проект/направление (опционально)

## Синхронизация

Плагин **Obsidian Git** автоматически коммитит и пушит каждые 10 минут.
Чтобы засинхронизировать сейчас — `Ctrl+P` → `Obsidian Git: Create backup`.

## Подключение для нового участника

```powershell
git clone https://github.com/zoldikkkkkkk/jamaatcoding.git team-vault
```

Затем в Obsidian: **Open folder as vault** → выбрать папку → **Trust author and enable plugins**.
