# Pandas (AI Piscine)

- `ex00/requirements.txt` — зависимости для окружения.
- `ex01/first_dataframe.py` — создание DataFrame двумя способами и проверка типов.
- `ex02/power_consumption.py` — обработка датасета электричества (все 11 пунктов).
- `ex03/ecommerce.py` — ответы на 12 вопросов по e-commerce датасету.
- `ex04/missing_values.py` — заполнение пропусков двумя подходами.
- `data/` — нужные датасеты для `ex02`, `ex03`, `ex04`.

## Запуск

Рекомендуется Python `3.9+`.

### 1) Создать и активировать venv

Windows (PowerShell):

```powershell
py -3 -m venv ex00
.\ex00\Scripts\Activate.ps1
```

Linux/macOS:

```bash
python3 -m venv ex00
source ex00/bin/activate
```

### 2) Установить библиотеки

```bash
pip install -r ex00/requirements.txt
```

### 3) Запустить упражнения

```bash
python ex01/first_dataframe.py
python ex02/power_consumption.py
python ex03/ecommerce.py
python ex04/missing_values.py
```

## Примечания для аудита

- В `ex02` используется `drop(..., axis=1, inplace=True)`, `set_index(..., inplace=True)`, `pd.to_numeric(..., errors="coerce")`, `dropna(inplace=True)`, `loc`.
- Для пункта с 88888-й строкой используется `iloc[88887]` (индексация с нуля).
- В `ex03` решения сделаны через Pandas-операции (`mean`, `value_counts`, булевы фильтры, `apply`).
- В `ex04`:
  - сначала конвертация числовых колонок в `float`,
  - затем заполнение пропусков по стратегиям задания,
  - отдельно решение с медианой через `fillna`.

Телеграм: @yersultan01
Tomorrow school: @syersult
