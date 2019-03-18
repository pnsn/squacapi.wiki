# This page covers how this repo was initially built
1. Added requirements directory, then added django and djangorestframework requirements
1. Added Dockerfile with python-3.6-alpine
1. `docker build .`
1. Added docker-compose.yml file with single app service
1. `docker-compose build`
1. Create app: `docker-compose run app sh -c "django-admin.py  startproject app ." `
1. commited
1. added repo to circleci
1. added .circleci/config.yml
1. added and configured flake8 in app/.flake8
