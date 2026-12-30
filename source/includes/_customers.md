# Customers

## user/status

> &gt;&gt;&gt; Script

```python
[...]
import requests

work_provider_user_id = "12345"

response = requests.get(
    f'https://api.zego.com/v1/user/status/?workProviderUserId={work_provider_user_id}',
    headers={'Authorization': AUTHORIZATION_CODE},
)

print(json.loads(response.content))

```

> &lt;&lt;&lt; Customer / User has a valid product output


```python
{
  "status": "ENABLED",
  "detail": "Valid integrated insurance product found",
  "policyId": "ABC123",  # maintained for backwards compatibility
  "customerNumber": "ABC123",
  "cover_class_of_use": "Carriage of Goods for Hire & Reward",
  "cover_level": "Third Party (TPO)",
  "vehicle_registration": "VY7 JC3"
}
```

> &lt;&lt;&lt; Customer / User does not have a product linked

```python
{
  "status": "DISABLED",
  "detail": "No integrated insurance product linked to <WORK_PROVIDER_NAME>",
  "policyId": "ABC123",  # maintained for backwards compatibility
  "customerNumber": "ABC123",
}
```


Supply a `customerNumber` **OR** `workProviderUserId` and receive status information about that particular Customer/User. If a Customer/User hasn't consented to sharing their information with the requester then the same error message will be received as when the Customer/User is not found.


### Request

Method | URL |
------ | ----|
GET | v1/user/status/?customerNumber=<A-Z0-9: customerNumber>
GET | v1/user/status/?workProviderUserId=<str: workProviderUserId>
[Deprecated] GET | v1/user/status/?policyId=<A-Z0-9: policyId>
[Deprecated] GET | v1/user/status/?driverId=<str: driverId>


### Response

Status | Response |
------ | ---------|
200 | {"status":"DISABLED", "policyId": <str: policyId>, "customerNumber": <str: customerNumber>, "detail": <str>}
200 | {"status":"ENABLED", "policyId": <str>, "customerNumber": <str>, "cover_class_of_use": <str>, "cover_level": <str>,  "detail": <str>}
200 | {"status":"ENABLED", "policyId": <str>, "customerNumber": <str>, "cover_class_of_use": <str>, "cover_level": <str>,  "detail": <str>, "vehicle_registration": <str>}
400 | {"error":"INVALID_DATA"}
401 | {"error":"MISSING_AUTH"}
401 | {"error":"INVALID_KEY"}
404 | {"error":"INVALID_CUSTOMER"}

<aside class="notice">
  <code>vehicle_registration</code> will only be returned if the Customer/User policy covers a vehicle.
</aside>


## validate/customer-number

> &gt;&gt;&gt; Script

```python

[...]
import requests

customer_number = "ABC12"

response = requests.get(
    'https://api.zego.com/v1/validate/customer-number/{}'.format(customer_number),
    headers={'Authorization': AUTHORIZATION_CODE},
)

print('Response status code: ', response.status_code)

```

> &lt;&lt;&lt; Output


```
Response status code: 204
```


Validate a Zego customer number exists (additionally validate that it matches a given email address).

### Request

Method | URL |
------ | ----|
GET | v1/validate/customer-number/&lt;A-Z0-9: customerNumber&gt;
GET | v1/validate/customer-number/&lt;A-Z0-9: customerNumber&gt;?email=&lt;str: emailAddress&gt;


### Response

Status | Response |
------ | ---------|
204 |
401 | {"error":"MISSING_AUTH"}
401 | {"error":"INVALID_KEY"}
404 | {"error":"INVALID_CUSTOMER"}
404 | {"error":"INVALID_CUSTOMER_EMAIL"}

