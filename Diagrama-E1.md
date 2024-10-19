## Deployment diagram

```mermaid
architecture-beta
    group api(cloud)[AWS]
    group dbcloud(cloud)[Private Cloud]


    service db(database)[Database] in dbcloud
    service a1(server)[Immutable] in api
    service a2(server)[AllatOnce] in api
    service a3(server)[TrafficSplitting] in api
    service a4(server)[Rolling] in api

    db:L -- R:a1
    db:L -- R:a2
    db:L -- R:a3
    db:L -- R:a4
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