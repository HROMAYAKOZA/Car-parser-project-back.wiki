### selectAdsOfUser
Возвращает все объявлдения, добавленные пользователем в избранное.
```python
def selectAdsOfUser(userID):
    UA_query = UserAd.query.filter(UserAd.user_id == userID).all()
    favorites = []
    for item in UA_query:
        advert = Advertisement.query.filter(
            Advertisement.id == item.ad_id).first()
        temp = {'id': advert.id, 'price': advert.price,
                'brand': advert.brand, 'model': advert.model,
                'year': advert.year, 'km': advert.km, 'image': advert.img_url,
                'motor': advert.motor, 'transmission': advert.transmission,
                'wd': advert.wd, 'href': advert.href}
        favorites.append(temp)
    return favorites
```

### changeParOfUser
Изменяет логин и/или никнейм пользователя.
```python
def changeParOfUser(userID, nickname, login):
    user = Users.query.filter_by(id=userID).first()
    if not nickname:
        nickname = user.nickname
    if not login:
        login = user.login
    user.nickname = nickname
    user.login = login
    db.session.commit()
```