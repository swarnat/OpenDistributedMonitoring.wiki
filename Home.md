Welcome to the OpenDistributedMonitoring wiki!

# Admin HTTP API

## Authentication

To authenticate sent a API Token in **AUTH** header to HTTP API.  
During installation the API Token "OpenDistributedMonitoring" is created.  
The API token is stored in table "apitoken" as sha256 hash of the real token and have an expiration date.  

```sh
curl 'http://localhost:4000/check' --header 'AUTH: OpenDistributedMonitoring'
```

## Endpoints

### `GET` /check

List all configured checks and return them JSON formatted

```sh
curl 'http://localhost:4000/check' --header 'AUTH: APIToken'
```

Response
```
[{"id":"a05351d3-c43e-5af8-a71d-1f3754262ed4","status":"success","type":"ssl","title":"Checktitle","options":{"url":"https://www.example.com","days":30},"interval":"0 0 0 * * *","failed":"0000-00-00 00:00:00","active":1}]
```

### `POST` /check

Create a new Check

```sh
curl --location --request POST 'http://localhost:4000/check' \
--header 'Content-Type: application/json' \
--data-raw '{"title":"Checktitle", "active": 1, "options": {"url":"https://www.example.com", "days": 14}, "type": "ssl", "interval": "0 0 0 * * *"}'
```

The interval is similar to crontab format, but with seconds as first element.

Response
```
[{"id":"a05351d3-c43e-5af8-a71d-1f3754262ed4","status":"success","type":"ssl","title":"Checktitle","options":{"url":"https://www.example.com","days":30},"interval":"0 0 0 * * *","failed":"0000-00-00 00:00:00","active":1}]
```

### `GET` /check/{id}

Get the single check details

```sh
curl 'http://localhost:4000/check/a05351d3-c43e-5af8-a71d-1f3754262ed4'
```

Response
```
{"id":"a05351d3-c43e-5af8-a71d-1f3754262ed4","status":"success","type":"ssl","title":"Checktitle","options":{"url":"https://www.example.com","days":30},"interval":"0 0 0 * * *","failed":"0000-00-00 00:00:00","active":1}
```

### `PATCH` /check/{id}

Update existing check.  
You can change columns: **active**, **title**, **options** and **interval**

```sh
curl --location --request PATCH 'http://localhost:4000/check//check/a05351d3-c43e-5af8-a71d-1f3754262ed4' \
--header 'Content-Type: application/json' \
--data-raw '{"title":"Checktitle 2", "active": 1, "options": {"url":"https://www.example.com", "days": 14}, "interval": "0 0 0 * * *"}'

```

Response

The new check details

```
{"id":"a05351d3-c43e-5af8-a71d-1f3754262ed4","status":"success","type":"ssl","title":"Checktitle","options":{"url":"https://www.example.com","days":30},"interval":"0 0 0 * * *","failed":"0000-00-00 00:00:00","active":1}
```

### `DELETE` /check/{id}

Delete an existing check.  

```sh
curl --location --request DELETE 'http://localhost:4000/check//check/a05351d3-c43e-5af8-a71d-1f3754262ed4'
```

Response

```
{"success":true}
```