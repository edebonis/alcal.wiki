Installing

clone the repository:

`git clone git@github.com:edebonis/alcal.git`

create virtualenv in python3

`mkvirtualenv -p $(which python3) alcal`

install the requirements

`pip install -r requirements.txt`

install postgresql and create a database sag with sag password (you can change it later)

`sudo apt-get install postgresql postgresql-contrib libpq-dev python-dev`


`su postgres`

`createdb sag`

`psql`

`create user sag with encrypted password 'sag'; `



make migrations

`./manage.py makemigrations`

migrate

`./manage.py migrate`