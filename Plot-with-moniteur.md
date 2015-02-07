
## moniteur

Monitor your asset size over time, in your browser, or using the provided HTTP API.

+ [kaelig/moniteur](https://github.com/kaelig/moniteur)

```shell
npm install -g moniteur
```

```shell
git clone git@github.com:kaelig/moniteur.git
cd moniteur
```

## Deploy to Heroku

You need a redis add-on. I recommend Redis Cloud.

+ [Redis Cloud | Add-ons | Heroku](https://addons.heroku.com/rediscloud)

```shell
echo web: DEBUG=moniteur:* NODE_ENV=production ./bin/moniteur serve > Procfile
heroku create
heroku addons:add rediscloud
heroku config:set DB_URL=redis://rediscloud:XXXX@pub-redis-XXXX.us-east-X-X.X.ec2.garantiadata.com:13714
git push heroku master
```

[![](http://i.imgur.com/zolDLVa.png?1)](https://monitoroom.herokuapp.com/)

+ [t32k/monitoroom](https://github.com/t32k/monitoroom)


