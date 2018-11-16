# Get  Postgres Image 

```js 
docker pull  postgres
```

# Run Postgres Container 

```js
docker run --rm --name feed-sys-postgres  -e POSTGRES_PASSWORD=root1234 -e POSTGRES_USER=root -e POSTGRES_DB=feedsys  -P --publish 127.0.0.1:5432:5432 postgres
```

It will show a log console. Leave it open for debugging

# Get Network IP for postgres 

```js
docker inspect feed-sys-postgres
```

Get to the end, and pick up the  "IPAddress": "172.17.0.3" (maybe different from  the given example)

```js

            "MacAddress": "02:42:ac:11:00:03",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "bd2654aa417b2573149d80ca443177cd3ad37656bb4421374bdd1b4a4ceb1187",
                    "EndpointID": "da2365799cdaba7bf7aa05510277b16b3a5e64b7087b128f187d4894b916832b",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:03",
                    "DriverOpts": null
                }
            }
```


# Set local ENV

Open ~/.profile in the go application container and update the following env

```
export DB_USER=root
export DB_PASSWORD=root1234
export DB_NAME=feedsys
export DB_HOST=172.17.0.3 
```
Then 

```
source ~/.profile
```
