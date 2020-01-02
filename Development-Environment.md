# To bootstrap dev env

```git clone https://github.com/pnsn/squacapi.git```

```./mg.sh 'loaddata fixtures_all'```

```docker-compose up```

The app uses docker-compose to manage the app and db environments. See ./docker-compose.yml for container specifics. 

The script mg.sh is just a wrapper around 

```docker-compose run --rm  app sh -c "python manage.py $1" ```

For example to run all tests

```./mg.sh 'test && flake8' ```

## To rebuild app

```docker-compose build```

## To rebuild db (drop existing db and rerun migrations)

```docker rm squacapi_db```

```docker volume prune```

```docker-compose up --rebuild```

## Postgres psql
 to run the psql env locally

```./db.sh```
