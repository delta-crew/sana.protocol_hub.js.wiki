# Welcome to the sana.protocol_hub.js wiki!

## Setting up MDS

```
apt-get install                 \
            libapache2-mod-wsgi         \
            libapache2-mod-jk           \
            python-cjson                \
            python-django               \
            python-django-piston        \
            python-django-extra-views   \
            python-mysqldb              \
            python-libxml2              \
            python-lxml                 \
            python-django-extensions    \
            python-imaging              \
            sqlite3                     \
            javascript-common           \
            libjs-jquery-ui             \
            libjs-jquery-timepicker     \
            git

git clone https://github.com/SanaMobile/sana.mds.git

cd sana.mds
mkdir -p cache/static
mkdir -p cache/media

ln -s src/manage.py src/mds/
```

Change the DATABASES value in the `settings.py` file to look like

```
    DATABASES = {
        'default': {
            'NAME': '/var/local/db/sqlite.db',
            'ENGINE': 'django.db.backends.sqlite3',
            'USER': '',
            'PASSWORD': ''
        },
    }
```

Setup the app
```
cd src/mds
./manage.py syncdb
./manage.py runserver
```
