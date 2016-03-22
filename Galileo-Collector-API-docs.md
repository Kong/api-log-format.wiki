In connection with the API log format (ALF) that Mashape uses for internal storage, we also employ that format when populating your account via Kong or any of the language agents. Outlined below is a breakdown of the endpoint needed to send data to your Galileo account.

### Server Address

We use a special collector service for collecting Galileo ALF data, which is located within the same DNS namespace as the rest of the Galileo services. You can find that at:

```
https://collector.galileo.mashape.com/
```

### Authentication

Each time you send an ALF record to the collector, it verifies the `service-token` listed in the root of the ALF record. This should match the service token from your Galileo Dashboard, as shown here:

![Service Token in nav bar](https://i.imgur.com/RTqX41m.png)

Not providing this, or providing an invalid token, will result in either a `207 MIXED` response. See responses below for more information.

### Endpoints
#### `POST /1.0.0/batch`

The `batch` endpoint allows for multiple ALF records to be sent at a single time. The size of the batch will depend on the amount of data you are sending with it, ALFs with full request bodies will be larger than ALFs without, for example. A good rule of thumb is

- 1000 ALF records

***or***

- Between 20mb and 100mb of total data

[`< ALF Object >`](https://github.com/Mashape/api-log-format)

##### Expected input

```
[
  < ALF Object >,
  < ALF Object >,
  < ALF Object >,
  ...
]
```

##### Responses
###### `200` - Successful

If all ALF records were accepted by the collector and were passed along for aggregation and analytics, you will receive the following response:

```
Valid ALFs: 100/100 saved
```
###### `207` - Partial failure

If you get a `207` status, some of the ALF records were dropped. If you receive a `200` or `207` response, do not try sending the entire batch again as a whole, as the records were received properly. The `207` response can occur for a few different reasons:

- Invalid Service Token

This happens if your service token is invalid. Check your token in the ALF records and try to resend those particular ALFs.

- Rate Limiting

This happens when you've reached the limit of calls per day allowed on your Galileo pricing plan. To increase this limit, visit the [Galileo Pricing Page](http://getgalileo.io/pricing/) or contact support@mashape.com for more information

- ALF record misconstructed

This happens when you send a record that doesn't match the ALF spec. Any validation errors are in response body with the index of the invalid ALF. Take another look at the current ALF version, verify that your records are matching, and try resending those particular records again.

##### Special cases

If you lose connection with the collector (the request times out, or errors out, or anything bad happens at the network level), then you won’t get an http code, and you’ll have to resend the data. Suggested retry is 30 seconds.