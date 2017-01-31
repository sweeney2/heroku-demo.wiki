# Contents

+ [Dec. 18, 2016](#dec-18-2016)
+ [Dec. 21, 2016](#dec-21-2016)

## Dec. 18, 2016

 - created this repository. link is [here](https://github.com/sweeney2/heroku-demo)
 - created a heroku app. link is [here](https://calm-escarpment-45678.herokuapp.com/)
 - created `runtime.txt` with contents:

    ```
    python-3.5.2
    ```

 - created and activated a Python virtualenv:

    ```bash
    virtualenv cam2-env
    source cam2-env/bin/activate
    ```

 - created `requirements.txt` with contents:

    ```
    dj-database-url==0.4.1
    Django==1.10.4
    gunicorn==19.6.0
    psycopg2==2.6.2
    whitenoise==3.2.2
    ```

 - created a new Django project `herokudemo`
 - created `Procfile` with contents:

    ```
    web: gunicorn herokudemo.wsgi --log-file -
    ```

 - modified `herokudemo/settings.py`
 - modified `herokudemo/wsgi.py`
 - created blank file `herokudemo/static/blank.txt`
 - created app `hello`


## Dec. 18, 2016

 - picked a Bootstrap theme. link is [here](https://startbootstrap.com/template-overviews/grayscale/)
 - created a Django app `hello`
 - configured the base and admin urls
 - copied in the Bootstrap theme
 - modified static content of `index.html`
 - added a dynamic component (JavaScript string reversal)
 - create Google Maps API key (project name 'CAM2 Website')
 - install API key and point default map to Purdue