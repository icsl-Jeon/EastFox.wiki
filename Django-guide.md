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
      some_additional_field = serializers.SerializerMethodField(read_only=True)
      class Meta:
          model = ResponseModel
          fields = ['selected_field1', 'selected_field2', 'some_additional_field']
          exclude = []
      
          def get_some_additional_field(self, obj: ResponseModel):
              return obj.make_additional_field():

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

## Authentication with JWT


### Principle
* When we **POST** login with id / password, we get response including access and refresh tokens. For example, 

  - Request to `127.0.0.1:8000/user/login` with body
  
    ```json
    { "username": "jbs", "password": "jbs4235v" }
    ```
  
    
  * Response
  
    ```json
    {
        "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY2NTAzMDIxMywiaWF0IjoxNjY0OTQzODEzLCJqdGkiOiJmMjY4YjU3YjFkYzM0MTY5YjQzMjYzZThjZmE2ZTg0NyIsInVzZXJfaWQiOjF9.g1oY4bN2Wgaj7BvZJRmuAmCg_X-k0gxvcLVmiySblWw",
        "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjY3NTM1ODEzLCJpYXQiOjE2NjQ5NDM4MTMsImp0aSI6ImY3YzFmZTM3NGRkOTRiMTZiNzNlZTc5OWY0NWUxY2ZiIiwidXNlcl9pZCI6MX0.3TSV7Wr58LsEnA4L7SO4dPFCyst78TZeHjSlt17URKo",
    }
    ```
  
    

* The tokens contain such information as: 

  ```json
   {
        "token_type": "access",
        "exp": 1667535813,
        "iat": 1664943813,
        "jti": "f7c1fe374dd94b16b73ee799f45e1cfb",
        "user_id": 1
   }
  ```

  

* This should be used as header of GET request from frontend, which requires authentications. 


### Setting up 

#### Project level

 

* Install requirements.txt

  ```python
  tqdm
  django-cors-headers
  djangorestframework-simplejwt
  ```

  

* After creating app(user), <project>/settings.py 

  ```python
  INSTALLED_APPS = [
  	...
      'user', 
      ...
  ]
  ...
  REST_FRAMEWORK = {
      'DEFAULT_AUTHENTICATION_CLASSES': (
          'rest_framework_simplejwt.authentication.JWTAuthentication',
      )
  }
  ...
  
  from datetime import timedelta
  ...
  
  SIMPLE_JWT = {
      'ACCESS_TOKEN_LIFETIME': timedelta(days=30),
      'REFRESH_TOKEN_LIFETIME': timedelta(days=1),
      'ROTATE_REFRESH_TOKENS': False,
      'BLACKLIST_AFTER_ROTATION': False,
      'UPDATE_LAST_LOGIN': False,
  
      'ALGORITHM': 'HS256',
      'VERIFYING_KEY': None,
      'AUDIENCE': None,
      'ISSUER': None,
      'JWK_URL': None,
      'LEEWAY': 0,
  
      'AUTH_HEADER_TYPES': ('Bearer',),
      'AUTH_HEADER_NAME': 'HTTP_AUTHORIZATION',
      'USER_ID_FIELD': 'id',
      'USER_ID_CLAIM': 'user_id',
      'USER_AUTHENTICATION_RULE': 'rest_framework_simplejwt.authentication.default_user_authentication_rule',
  
      'AUTH_TOKEN_CLASSES': ('rest_framework_simplejwt.tokens.AccessToken',),
      'TOKEN_TYPE_CLAIM': 'token_type',
      'TOKEN_USER_CLASS': 'rest_framework_simplejwt.models.TokenUser',
  
      'JTI_CLAIM': 'jti',
  
      'SLIDING_TOKEN_REFRESH_EXP_CLAIM': 'refresh_exp',
      'SLIDING_TOKEN_LIFETIME': timedelta(minutes=5),
      'SLIDING_TOKEN_REFRESH_LIFETIME': timedelta(days=1),
  }
  
  ```

* <project>/urls.py

  ```python
  path('user/', include('user.urls')),
  ```



#### Code for app (a.k.a., user)

* <user>/urls.py

  ```python
  from django.urls import path
  
  from . import views
  
  urlpatterns = [
      path('login', views.LoginView.as_view())
  ]
  
  ```

  

* <user>/views.py

  ```python
  from rest_framework_simplejwt.serializers import TokenObtainPairSerializer
  from rest_framework_simplejwt.views import TokenObtainPairView
  
  
  class LoginSerializer(TokenObtainPairSerializer):
      @classmethod
      def get_token(cls, user):
          # The belows will be included in token of login response
          token = super().get_token(user)
          token['name'] = user.username
          return token
  
      def validate(self, attrs):
          # In addition to tokens, the belows included in login response
          data = super().validate(attrs)
          data['email'] = self.user.email
          data['username'] = self.user.username
          return data
  
  
  class LoginView(TokenObtainPairView):
      serializer_class = LoginSerializer
  
  ```

  