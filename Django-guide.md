
### 1. Initialize
```sh
pip install -r requirements.txt
cd backend
django-admin startproject <project_name> .
```
#### [Postgres instead of sqlite](https://sweetcode.io/django-postgresql-migration-from-sqlite/)

### 2. Create app 
```sh
cd backend
python manage.py makemigrations   
python manage.py migrate
python manage.py startapp <app_name>
python manage.py createsuperuser
```

### 3. Configure models using restframework
* Write the followings:

  #### <app_name>/models.py
  ```python
  from django.db import models
  from django.contrib.postgres.fields import ArrayField
  
  
  class ResponseModel(models.Model):
      name = models.CharField(max_length=200, default="")
      key_list = ArrayField(models.CharField(max_length=20, default=""), size=200, blank=True)
  ```
  #### <app_name>/serializers.py
  ```python
  from rest_framework import serializers
  from .models import ResponseModel
  
  
  class ResponseModelSerializer(serializers.ModelSerializer):
      class Meta:
          model = ResponseModel
          fields = '__all__'
          exclude = []
  ```
  
  #### <project_name>/settings.py
  ```python
  INSTALLED_APPS = [
      ...
      '<app_name>.apps.<app_name>Config',
      'corsheaders',
      'rest_framework',
      ...
  ]
  ```
* **Migrate**
  ```shell
  python manage.py makemigrations
  python manage.py migrate
  ```
  This should create tables such as `auth_group`, `auth_user`. 
* **Reflect to admin page**

   <app_name>/admin.py
   ```python
   from django.contrib import admin
   from .models import ResponseModel
   admin.site.register(ResponseModel)
   ```



### 4. View configuration 
* **views.py** with decoration
  ```python
  from rest_framework.decorators import api_view
  from rest_framework.response import Response
  # Decoration to view restframework UI
  @api_view(['GET', 'POST'])
  def connect_check(request):
      return Response("You're reaching connection check url.")

  @api_view(['GET'])
  def create_strategist(request):
      asset_pool = request.GET['asset_pool']
  ```
  We can test view with query = `http://127.0.0.1:8000/api/strategist/create_strategist?asset_pool=something&from_date=2019-01-02&to_date=2022-01-02&asset_pool=A,B,C`

* cd into app folder Make `url.py` 
  ```python
  from django.urls import path
  
  from . import views
  
  urlpatterns = [
      path('', views.index, name='index'),
  ] 
  ```

### 5. Run 
```shell
python manage.py runserver
```

### Postgres setup (Optional)

#### Installation 
* Linux
  ```shell
  echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" |
  sudo tee /etc/apt/sources.list.d/pgsql.list
  wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
  apt-get update
  apt-get install -y postgresql
  ```

#### Configure 
* Run psql:
  ```shell
  sudo -u postgres psql
  ```
* Create user and grant:
  ```postgresql
  CREATE DATABASE <projectname>;
  CREATE USER <projectuser> WITH PASSWORD 'password';
  GRANT ALL PRIVILEGES ON DATABASE <projectname> TO <projectuser>;
  ```

#### To django
* <project_name>/settings.py

  ```python
  DATABASES = {
      'default': {
          'ENGINE': 'django.db.backends.postgresql_psycopg2',
          'NAME': 'test',
          'USER': 'postgres',
          'PASSWORD': 'test123',
          'HOST': 'localhost',
          'PORT': '5432',
      }
  }
  ```

#### GUI TOOLS 
  *  [pgAdmin](https://www.pgadmin.org/download/pgadmin-4-apt/) 
