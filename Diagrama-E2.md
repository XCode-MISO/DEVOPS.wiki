## Deployment diagram

```mermaid
architecture-beta
    group api(cloud)[AWS]
    group dbcloud(cloud)[Private Cloud]


    service db(database)[Database] in dbcloud
    service a1(server)[Entrega02appcontainer_env_AllatOnce] in api

    db:L -- R:a1
```

### Sequence diagram
```mermaid
sequenceDiagram
    actor User
    participant BlackListed
    participant DB
    User->>BlackListed: get /blacklisted/<email> or post email to blacklist
    alt token is invalid
      BlackListed->>User: return error
    else token is valid
      BlackListed->>DB: get or post email
    end
    DB->>BlackListed: email with cancelation reason
    BlackListed->>User: email with cancelation reason
```