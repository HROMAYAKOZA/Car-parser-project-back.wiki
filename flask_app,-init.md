### flask_app.py
Создаёт задачу по актуализации объявлений раз в час и запускает основное приложение
```python
if __name__ == "__main__":
    scheduler.add_job(id='Task of updating the database', func=updatingADS,
                      trigger="interval", seconds=3600)
    scheduler.start()
    app.run(debug=True, use_reloader=False)

```
### \_\_init\_\_.py
Загружает из файла .env переменные POSTGRES_PASSWORD, HOST_NAME, SECRET_KEY, запускает приложение, настраивает ключи шифрования, подключается и создаёт базу данных, затем заполняет её.
```python
load_dotenv()
postgresql_password = os.getenv("POSTGRES_PASSWORD")
host_name = os.getenv("HOST_NAME")
secret_key = os.getenv("SECRET_KEY")
app = Flask(__name__)
CORS(app)
app.secret_key = secret_key
app.app_context().push()
app.config[
    'SQLALCHEMY_DATABASE_URI'] = 'postgresql://postgres:{}@{}:5432/carParser' \
    .format(postgresql_password, host_name)
db = SQLAlchemy(app)
manager = LoginManager(app)
scheduler = APScheduler()

from services import models

with app.app_context():
    db.create_all()

from services import routes
```