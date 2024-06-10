First, clone the repo.
```
git clone https://github.com/Sycration/CZ4R
cd CZ4R
```

To configure, copy `.devcontainer/.env.template` to `.devcontainer/.env` and modify the values in there to your liking. Don't set the username and password to something important, you will delete this account soon. You can find the required `TZ` (timezone) string at this site [https://en.wikipedia.org/wiki/List_of_tz_database_time_zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

Next, to run CZ4R, use `docker-compose`. If you don't have docker, see here [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)

```
docker-compose up -d
```

If you want to run CZ4R without docker, this is possible too, just set the environment variables seen in `.devcontainer/.env.template` yourself, and point it at an instance of Postgresql 14.

The web UI will be exposed on port 3000 by default.

[Next page](https://github.com/Sycration/CZ4R/wiki/First-run)