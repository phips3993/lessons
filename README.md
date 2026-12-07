# Пары: виджет расписания для iPhone

Виджет для [Scriptable](https://apps.apple.com/app/scriptable/id1405459188), который показывает следующую пару группы K9-25-1: предмет, кабинет, преподавателя, время и замены. Расписание раз в час берётся из Telegram-бота @DACTE_SCS_Bot с помощью GitHub Actions.

## Установка

1. Установи **Scriptable** из App Store.
2. В Scriptable нажми **+**, вставь код ниже и назови скрипт «Пары».
3. Сделай долгое нажатие на главном экране → **+** → **Scriptable** → средний размер.
4. Сделай долгое нажатие на виджет → «Изменить виджет» → **Script**: «Пары», **When Interacting**: Open URL, **Parameter**: `tg://resolve?domain=DACTE_SCS_Bot`.

```js
const URL = "https://raw.githubusercontent.com/phips3993/lessons/main/schedule-widget/widget.js";
const fm = FileManager.local();
const path = fm.joinPath(fm.documentsDirectory(), "pary-widget.js");
try {
  const code = await new Request(URL).loadString();
  if (code.includes("ListWidget")) fm.writeString(path, code);
} catch (e) {}
await eval("(async () => {\n" + fm.readString(path) + "\n})()");
```

## Как это работает

- `schedule-widget/fetch_schedule.py`: заходит в Telegram под аккаунтом владельца (сессия хранится зашифрованной), нажимает в боте «Сьогодні» и «Завтра» и разбирает пары, замены и отменённые пары в `schedule.json` в ветке `schedule-data`.
- `.github/workflows/schedule.yml`: фоновый процесс (keeper) запускает сбор каждый час с 6:07 до 22:07 по Киеву и сам себя перезапускает.
- `schedule-widget/widget.js`: сам виджет. Если бот не отвечает, виджет показывает последнее известное расписание с пометкой.
