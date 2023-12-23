### sorted_selectFromADS
Возвращает список машин из базы данных с учётом фильтров.
```python
def sorted_selectFromADS(brand, model, city, price_from, price_to):
    ...
    return Advertisement.query.filter(
        Advertisement.brand == brand,
        Advertisement.model == model,
        Advertisement.city == city,
        Advertisement.price.cast(Integer) >= int(price_from),
        Advertisement.price.cast(Integer) <= int(price_to),
    ).all()
```

### insert_ad_to_Advertisement
Заполняет базу данных данными из парсера с учётом выбираемого города.
```python
def insert_ad_to_Advertisement(city_list, hmta) -> None:
    for city in city_list:
        count = 0
        for url in city:
            ads = []
            if re.findall(r".drom.ru/", url):
                ads = get_infoDrom(url)
            elif re.findall(r"https://autograd-m.ru", url):
                ads = get_infoAutograd(url)
            elif re.findall(r"https://cars.avtocod.ru", url):
                ads = get_infoAvtocod(url)
            print(ads)
            for ad in ads:
                advert = Advertisement.query.filter_by(href=ad[9]).first()
                if not advert and count < hmta:
                    newAd = Advertisement(brand=ad[0], model=ad[1], year=ad[2],
                                          price=ad[3], city=ad[4], motor=ad[5],
                                          transmission=ad[6], wd=ad[7],
                                          km=ad[8], href=ad[9], img_url=ad[10])
                    db.session.add(newAd)
                    db.session.commit()
                    count += 1
                else:
                    break
            count = 0
            continue
```

### get_statusAD
Функция для проверки актуальности объявления.
```python
def get_statusAD(html: Response, url: str) -> BeautifulSoup:
    soup = BeautifulSoup(html.text, "html.parser")
    if re.findall(r".drom.ru/", url):
        status = soup.find("div", class_="e1jb3i2p0 css-14asbju e1u9wqx22")
        return status
    elif re.findall(r"https://autograd-m.ru", url):
        status = soup.find("div", class_="not-found__block")
        return status
    elif re.findall(r"https://cars.avtocod.ru", url):
        status = soup.find("div", class_="wrap")
        return status
```

### updatingADS
Проверка актуальности объявлений в базе данных.
```python
def updatingADS() -> None:
    app.app_context().push()
    ads = Advertisement.query.all()
    for ad in ads:
        url = ad.href
        html = create_html(url)
        try:
            status = get_statusAD(html, url)
            if status is not None:
                deleteAD = Advertisement.query.filter_by(href=url).first()
                print(deleteAD.href)
                href = str(deleteAD.href)[:-13]
                print(href)
                insert_ad_to_Advertisement([href], 1)
                db.session.delete(deleteAD)
                db.session.commit()
            else:
                print("{} - is active".format(ad.id))
        except:
            db.session.delete(url)
            db.session.commit()
```
