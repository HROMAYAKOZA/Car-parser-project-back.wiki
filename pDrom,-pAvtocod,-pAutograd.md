# Парсеры

#### Сохранение html-страницы
```python
def create_html(url: str) -> Response:
    """This function creates the **html code** of the page"""
    html_code = requests.get(url)
    return html_code
```
#### Обработка данных
Обработка данных под один формат
```python
def real_trans(tr: str) -> str:
    tr = tr.lower()
    if tr == "вариатор":
        tr = "Вариатор"
    elif tr == "механика" or tr == "механическая" or tr == "мкпп":
        tr = "МКПП"
    elif tr == "автомат" or tr == "автоматическая" or tr == "акпп":
        tr = "АКПП"
    elif tr == "робот":
        tr = "РКП"
    return tr

def privod(priv: str) -> str:
    priv = priv.lower()
    if "передний" in priv:
        priv = "Передний привод"
    elif "задний" in priv:
        priv = "Задний привод"
    elif "полный" or "4wd" in priv:
        priv = "Полный привод"
    return priv
```
### get_infoDrom
Принимает ссылку формата https://**CITY**.drom.ru/**CAR_BRAND**/**CAR_MODEL**/page**N**/ и возвращает список всех машин на странице в формате, необходимом для заполнения базы данных.
```python
def get_infoDrom(url: str) -> list:
    soup = BeautifulSoup(create_html(url).text, "html.parser")
    allCars = soup.findAll('a', class_="css-1oas0dk e1huvdhj1")
    info = []
    for car in allCars:
        try:
            ...
            info.append(
                [brand, model, year, price, city, motor, transmission, wd, km, href, img_url])
        except:
            print("Error with connection \"{}\"".format(url))
    return info
```
### get_infoAvtocod
Принимает ссылку формата https://cars.avtocod.ru/avto-s-probegom/**CAR_BRAND**/ и возвращает список всех машин на странице в формате, необходимом для заполнения базы данных.
```python
def get_infoAvtocod(url: str) -> list:
    soup = BeautifulSoup(create_html(url).text, "html.parser")
    allCars = soup.findAll('div', class_="cars-list__card cars-list__card--hoverable")
    info = []
    for car in allCars:
        try:
            ...
            info.append(
                [brand, model, year, price, city, motor, transmission, wd, km, href, img_url])
        except:
            print("Error with connection \"{}\"".format(url))
    return info
```
### get_infoAutograd
Принимает ссылку формата https://autograd-m.ru/cars/**CAR_BRAND**/ и возвращает список всех машин на странице в формате, необходимом для заполнения базы данных.
```python
def get_infoAutograd(url: str) -> list:
    soup = BeautifulSoup(create_html(url).text, "html.parser")
    allCars = soup.findAll('article',
                           class_="catalog__item catalog__item--vertical grid"
                                  "__col-3")
    info = []
    for car in allCars:
        try:
            ...
            info.append(
                [brand, model, year, price, city, motor, transmission, wd, km,
                 href, img_url])
        except:
            print("Error with connection \"{}\"".format(url))
    return info
```