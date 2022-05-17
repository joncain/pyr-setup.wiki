
### Bring up the system

```
docker compose up -d
```

### Connect to the pyr container

```
docker exec -it pyr bash
```

### Create dummy app

Using the `core` engine as an example:

```
cd core
bundle install
bundle exec rake dummy_app
bundle exec rspec
```