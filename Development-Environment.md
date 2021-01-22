# To bootstrap dev env

```git clone https://github.com/pnsn/squacapi.git```

The app uses docker-compose to manage the app and db environments. See ./docker-compose.yml for container specifics. 

Run docker-compose to build out the containers and run migrations

```docker-compose up```

Run bootstrap_db to bootstrap data for a dev env. This will stub out all data in the /fixtures/fixtures_all.yml as well as make days=n number of days of hourly measurements for a small set of channels and metrics. 

```docker-compose run --rm  app sh -c "python manage.py bootstrap_db days=7" ```

or 

```./mg.sh 'boostrap_db days=7```


The script mg.sh is a helper script for docker-compose commands and is of the form:

```docker-compose run --rm  app sh -c "python manage.py $1" ```

For example to run all tests

```./mg.sh 'test && flake8' ```




In docker 





## To rebuild app

```docker-compose build```

## To rebuild db (drop existing db and rerun migrations)

```docker rm squacapi_db```

```docker volume prune```

```docker-compose up --rebuild```

## Postgres psql
 to run the psql env locally

```./db.sh```
