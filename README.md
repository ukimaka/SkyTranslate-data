# SkyTranslate-data

**База переводов и data-релизы для [SkyTranslate](https://github.com/ukimaka/SkyTranslate).**

Мод не требует пересборки для обновления переводов: он проверяет data-релизы этого репозитория при запуске и раз в 24 часа, сверяет SHA-256, делает бэкап и импортирует новые CSV.

## Состав

- `items_by_category/*.csv` — канон переводов: предметы, NPC, мобы, способности, статы, навыки и т.д.
- `glossary_draft.csv` — глоссарий терминов; `KEEP`-термины защищаются от перевода.
- `manifest.json` — `format_version`, `data_version`, лицензия, контрольные суммы.
- `index.txt` — список CSV-файлов для импорта из релизного ZIP (генерируется при публикации).

## Формат CSV

Основа — таблицы из NEU-REPO (MIT). Владелец ведёт их как обычные CSV; мод читает как есть:

- кодировка UTF-8 (BOM/без) или Windows-1251 (Excel);
- разделитель `,`, `;` или таб;
- кавычки RFC 4180, переносы строк внутри ячеек;
- колонки ищутся по имени без учёта регистра; лишние колонки игнорируются;
- пустой `ru` = перевод отсутствует. Непустой `ru_name`/`ru_lore` — ручной перевод (MANUAL), он никогда не перетирается LLM;
- `name_status` / `lore_status`: `TRANSLATED`/`MANUAL` — ручной, `REVIEW` — скрыт по умолчанию, `KEEP` — оставить оригинал, `TODO`/`NONE` без текста — нужен перевод.

## Публикация (для владельца)

В репозитории кода: `python3 tools/publish_data.py` (собирает `manifest.json`, ZIP, SHA-256, обновляет этот репозиторий и создаёт GitHub Release `data-<версия>`). Требуется GitHub-токен с правом **Contents: Read and write** для обоих репозиториев.

Релизные ассеты:

- `skytranslate-data-<data_version>.zip` — та же раскладка (`items_by_category/`, `glossary_draft.csv`, `index.txt`, `manifest.json`);
- `manifest.json` — метаданные и SHA-256 ZIP;
- `SHA256SUMS`.

## Лицензия

MIT. Английские ключи и часть данных основаны на NEU-REPO (MIT); см. `THIRD_PARTY_NOTICES.md` в репозитории кода. Hypixel SkyBlock — товарный знак Hypixel Inc.; проект не аффилирован с Hypixel.
