# atm328p_keyboard

Клавиатура 4×4 на ATmega328P — по I²C сама (ведущий) передаёт пакеты основному модулю
STM32F407 (ведомый `0x30`).
Общаться с пользователем по-русски.

## Перед работой

1. Прочитать `docs/DECISIONS.md` — состояние, открытые вопросы, принятые решения.
   **Не переспрашивать то, что там уже записано**, и не пересматривать принятые решения
   без новой причины.
2. Проект ведётся **только в Claude Code** (веб-чат по нему закрыт с 2026-10-03),
   поэтому журнал — единственное место, где хранится история.

## После работы

Каждое новое решение, измерение или факт о железе (частота, питание, фьюзы, схема)
записывать в `docs/DECISIONS.md`: обновить таблицу состояния и открытые вопросы,
добавить строку в хронологию с датой. Писать **почему**, а не только что.

## Git

- Репозиторий: https://github.com/granel2/atm328p_keyboard, ветка `main`. `gh` не установлен.
- Коммитить и пушить — когда пользователь просит. Сообщения коммитов — по-английски.
- В PowerShell `git push` выдаёт exit 255 из-за вывода в stderr — смотреть на текст, а не на код.

## Сборка и прошивка

- Сборка: `pio run` (рабочая) / `pio run -e clocktest` (тест частоты и питания) /
  `pio run -e uarttest` (тест модуля через UART 1 000 000 без STM32).
  pio: `%USERPROFILE%\.platformio\penv\Scripts\pio.exe`.
- Прошивка — пользователь шьёт сам через **PROGISP 1.72** (USBasp):
  `Load Flash` → `.pio\build\<env>\firmware.hex` → `Auto`.
- **Фьюзы не менять** и не предлагать «Set Fuses»/«Burn Bootloader», пока в DECISIONS.md
  не записаны прочитанные значения. Неверный фьюз тактирования блокирует чип.
- После правки `platformio.ini` или добавления файлов — `pio run -t compiledb` (для clangd).
- В PowerShell 5.1 не писать файлы через `Set-Content`/`-replace` — портит UTF-8 (кириллицу).

## Код

- `include/protocol.h` — протокол, общий с проектом STM32: без Arduino, только `stdint.h`.
  Любое изменение протокола — согласовать с обеими сторонами и записать в DECISIONS.md.
- `include/config.h` — ножки, раскладка, тайминги, значения по умолчанию.
- `src/main.cpp` — рабочая прошивка; `src/clocktest.cpp` — только окружение `clocktest`.

## Справочные материалы

- Склад: `E:\MEGAsync_R91\Mega_Git_R91\Claude_MyStock\STOCK.md` — **только читать**
  (ведётся через Cowork). Клавиатура — ID 18.
- Поиск по складу — скриптом: `python E:\MEGAsync_R91\Mega_Git_R91\Claude_MyStock\tools\find_stock.py слово` (фильтры: `--help`).
  `STOCK.md` целиком не читать.
- Datasheet'ы: `E:\MEGAsync_R91\Mega_Git_R91\Claude_MyStock\datasheets\`
  (txt-копии в `txt\` — искать grep'ом). Параметры брать оттуда, а не по памяти.
  Есть `stm32f407.pdf`, `keypad_4x4_membrane.pdf`. Datasheet ATmega328P — в проекте:
  `E:\MEGAsync_R91\Mega_Git_R91\Claude_MyStock\datasheets\ATmega48_88_168_328\8161D_ATmega328P_datasheet.pdf` (полный), `E:\MEGAsync_R91\Mega_Git_R91\Claude_MyStock\datasheets\ATmega48_88_168_328\8025_ATmega48-328_summary.pdf`.
- Проект основного модуля: `..\stm32f407_lan`.
