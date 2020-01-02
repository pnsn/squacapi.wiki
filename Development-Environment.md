To bootstrap dev env

```git clone https://github.com/pnsn/squacapi.git```

```./mg.sh 'loaddata load_all'```

```docker-compose up```

To rebuild app

```docker-compose build```

To rebuild db (drop existing db and rerun migrations)

```docker-compose --rebuild```
