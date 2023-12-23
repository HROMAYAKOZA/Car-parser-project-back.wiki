#### Страница результата парсера.
> /search_car
```python
@app.route('/search_car', methods=['POST'])
@login_required
def search_car():
    brand = request.form.get('brand')
    model = request.form.get('model')
    city = request.form.get('city')
    price_from = request.form.get('price_from')
    price_to = request.form.get('price_to')
    ads = sorted_selectFromADS(brand, model, city, price_from, price_to)
    return ads
```
*Возвращает результат парсера в виде двухмерного массива где один массив это одно объявление*

#### Выход из аккаунта
> /logout
```python
@app.route('/logout', methods=['POST', 'GET'])
@login_required
def logout():
    logout_user()
    return redirect(url_for('main'))
```