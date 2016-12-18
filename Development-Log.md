# Development Log

[Dec. 18, 2016](#dec-18-2016)

## Dec. 18, 2016

 - created this repository. link is [here](https://github.com/sweeney2/heroku-demo).
 - created a heroku app. link is [here](https://calm-escarpment-45678.herokuapp.com/).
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

 - created a new Django project `herokudemo`.
 - created `Procfile` with contents:

    ```
    web: gunicorn herokudemo.wsgi --log-file -
    ```

 - modify `herokudemo/settings.py`
 - modify `herokudemo/wsgi.py`
 - create blank file `herokudemo/static/blank.txt`
 - create app `hello`
