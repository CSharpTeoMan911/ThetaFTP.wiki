# Configure the rate limiter

The app's rate limiter, is an IP based limiter, and has the purpose of limiting the amount of requests that the server can process with the purpose of scaling the usage according with the server specifications, as well as protecting the server against DDos attacks.

## Set the server maximum number of requests per minute (appsettings.json / appsettings.Development.json)

The server application comes pre-configured by default to accept a maximum number of 10000 requests per minute. You can set the maximum number of requests by modifying the field below.

```
...
 "maximum_number_of_requests_per_minute": 10000,
...
```

## Set the maximum number of queued requests

The server application comes pre-configured by default to queue a maximum number of 10000 requests. Queued requests are the requests that cannot be processed at the moment, and thus placed in a queue to be processed when the server will be available. You can set the maximum number of queued requests by modifying the field below.

```
...
 "maximum_number_of_queued_requests": 10000,
...
```



    