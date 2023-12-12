### routes.py
Содерджит [роуты](Роуты(маршруты)) бекенд-сервера, запуска парсеров при первома запуске и вывод списка доступных фильтров по наличию параметров в базе данных.
```python
insert_ad_to_Advertisement(cities, 10) # первый запуск
cities_db = []
brands = []
models = []
years = []
transmissions = []
for ad in Advertisement.query.all():
    if not (ad.city in cities_db):
        cities_db.append(ad.city)
    if not (ad.brand in brands):
        brands.append(ad.brand)
    if not (ad.model in models):
        models.append(ad.model)
    if not (ad.year in years):
        years.append(ad.year)
    if not (ad.transmission in transmissions):
        transmissions.append(ad.transmission)

InfoLists = {"cities": cities_db, "brands": brands, "models": models, "years": years, "transmissions": transmissions} # список фильтров
```