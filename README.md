# [АРХИВ] Практический тур "[Решись](https://cu.ru/events/bachelor-reshis)"

Решение задачи практического тура турнира. Реализован калькулятор спроса авиабилетов на основе смоделированного моделью прогноза + авторизация и визуализация данных.

## Запуск проекта
```bash
python -m venv .venv && source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

```bash
python run.py
```

## Зависимости
- fastapi
- uvicorn[standard]
- sqlalchemy
- python-jose[cryptography]
- passlib[bcrypt]
- bcrypt
- pandas

## Важное предупреждение

Проект учебный, создан для решения узкой задачи в короткий срок. Нормальные тесты и аудит безопасности не проводились.
