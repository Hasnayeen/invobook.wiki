1. Clone the repository

```
git clone git@github.com:iluminar/goodwork.git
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

4. Run below command to start app server for the first time

```
./cmd up
```

Visit `localhost:port` in your browser to visit the app
> replace port with your `APP_PORT` variable

After first time whenever you want to start the server (if it is stopped) run below command

```
./cmd start
```


5. To stop the app server

```
./cmd stop
```

