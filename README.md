# Исследование Советского городского поселения

Проект объединяет расчёт градостроительных показателей кварталов и интерактивное размещение школ для МО «Советское городское поселение».

## Состав проекта

- `blocksnet_sovetsky.ipynb` — воспроизводимый pipeline BlocksNet: подготовка кварталов, плотность, морфотипы, доступность и обеспеченность школами/детсадами.
- `data/sovetsky/` — сохранённые входные GeoJSON, граф дорожной сети и результаты расчёта.
- `dashboard.html` — готовый автономный HTML-дашборд с картой и таблицами.
- `dashboard.py` — генератор HTML-дашборда из сохранённых результатов; он не выполняет повторный расчёт pipeline.
- `school-placement/` — веб-приложение для интерактивного размещения новых школ.
- `green_blue/` — дополнительные расчёты зелёно-синей инфраструктуры.

## Требования

Используйте Python 3.10–3.12. Для BlocksNet и IduEdu рекомендуется Python 3.12.

```powershell
cd C:\Users\User\ai-course\Sovetsky
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name sovetsky-blocksnet --display-name "Python 3.12 (Sovetsky BlocksNet)"
```

## Запуск расчётов и notebook

Откройте `blocksnet_sovetsky.ipynb` в VS Code или Jupyter и выберите ядро `Python 3.12 (Sovetsky BlocksNet)`. Выполняйте ячейки сверху вниз.

В notebook расчётный этап управляется переключателем `RUN_ANALYSIS`. Не используйте «Выполнить все» до проверки входных слоёв. Готовые сохранённые данные уже находятся в `data/sovetsky/`.

## Запуск дашборда

Собрать дашборд заново из сохранённых результатов:

```powershell
python dashboard.py
```

Откроется файл `dashboard.html`. Для карты через Folium нужен интернет; встроенные диаграммы Plotly доступны локально.

Для HTTP-сервера:

```powershell
python -m http.server 8766 --bind 127.0.0.1
```

Затем откройте http://127.0.0.1:8766/dashboard.html.

## Публикация на GitHub Pages

Workflow `Deploy Sovetsky Pages` публикует отдельные страницы:

- Главная навигация: <https://annamironets.github.io/Sovetsky/>
- Кварталы, морфотипы и доступность сервисов: <https://annamironets.github.io/Sovetsky/blocksnet/>
- Размещение школ: <https://annamironets.github.io/Sovetsky/school-placement/> при наличии настроенного расчётного API
- Водно-зелёный каркас: <https://annamironets.github.io/Sovetsky/green-blue/>

На карте зелёно-водного каркаса лесной фонд отображается насыщенной зелёной заливкой, рекреационные зоны — янтарной; переключатель слоёв показывает количество загруженных полигонов.

После нового расчёта обновите результаты в `data/sovetsky/`, запустите `python dashboard.py` и отправьте обновлённый `dashboard.html` в `main`. Pages использует только статические файлы. Для интерактивного расчёта размещения школ нужен отдельный Python API и переменная `SCHOOL_PLACEMENT_API_URL`; статическая страница при этом сохраняется отдельным маршрутом.

## Размещение школ

```powershell
cd school-placement
python -m pip install -r requirements.txt
python app.py
```

Откройте http://127.0.0.1:8765.

Подробная документация приложения размещения школ находится в `school-placement/README.md`.

## Данные

Все расчётные исходники сохранены локально в `data/sovetsky/`; проект не требует платных сервисов или языковой модели. Ячейки ноутбука могут обращаться к OpenStreetMap только при ручном запуске этапа загрузки отсутствующих данных.
