# Setup

1. Clone the repository

```
git clone git@github.com:iluminar/goodwork.git
cd goodwork
```

2. Copy `.env` from `.env.example`

```
cp .env.example .env
```

3. Add below variables

`APP_PORT=` (whatever port you want to run the app)

`DB_HOST=db`

`DB_DATABASE=` (Add value as you wish)

`DB_USERNAME=` (^)

`DB_PASSWORD=` (^)

`DB_ROOT_PASSWORD=` (^)

`REDIS_HOST=redis`

`TRAVIS=false`

4. Install laravel dependencies

```
./cmd composer install
```

5. Run below command to start app server for the first time

```
./cmd up -d
```

Generate a app key

```
./cmd art key:generate
```


Visit `localhost:port` in your browser to visit the app
> replace port with your `APP_PORT` variable

After first time whenever you want to start the server (if it is stopped) run below command

```
./cmd start
```

6. Migrate db & seed

```
./cmd art migrate --seed
```

7. To stop the app server

```
./cmd stop
```


***
# Shortcuts for running command


* To run a artisan command

```
./cmd art "your command"
```

* To run a composer command

```
./cmd composer "your command"
```

* To run a phpunit command

```
./cmd test "your command"
```

* To run a npm command

```
./cmd npm "your command"
```

* To run a yarn command

```
./cmd yarn "your command"
```

* To run a mysql command

```
./cmd mysql "your command"
```