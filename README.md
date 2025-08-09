
# CapIntel AI (GPT-5 • OFFLINE READY)

**Работает даже без интернета:** если Yahoo недоступен, загружаются локальные CSV (в комплекте для QQQ/AMD/AAPL).  
В UI видно источник: `Yahoo (..)` или `Local CSV`.

## Запуск
1) `pip install -r requirements.txt`
2) `.streamlit/secrets.toml`:
```
OPENAI_API_KEY = "sk-..."
```
3) `streamlit run app.py`

## Заметки
- Локальные CSV лежат в `data/` и обновляются просто заменой файлов в этом каталоге.
- Логика ИИ и авто-горизонт сохранены, стратегия не раскрывается.
