# This page covers how this repo was initially built
1. Added requirements directory, then added django and djangorestframework requirements
1. Added Dockerfile with python-3.6-alpine
1. `docker build .`
1. Added docker-compose.yml file with single app service
1. `docker-compose build`
1. Create app: `docker-compose run app sh -c "django-admin.py  startproject app ." `
1. commited
1. added repo to travis
1. added .travis.yml
1. added and configured flake8 in app/.flake8
1. added core app `docker-compose run app sh -c "python manage.py startapp core"`
1.removed following files from core
  * views
  * tests.py (replace with tests folder)
1. added wait_for_db command
1. added postgres support in docker-compose and settings.py
1. add custom user model to allow email as username

