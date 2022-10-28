# Post authorize integration

Create transaction post authorize

Request:

```http
POST /v1/transactions/post-authorize
Authorization: Bearer {{YOUR_PUBLIC_KEY}}
X-Signature: {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
	"orderId":          10,
	"description":      "73655627-5a96-4979-a24e-8905f380076d"
}
```

Response:

```json
{
  "amount": "10",
  "orderId": "your-uniq-order-id",
  "status": "verification",
  "createdAt": "2022-01-27T11:18:13.637Z"
}
```

## Request fields

| name                   | type         | required | description                                                                    |
|------------------------|--------------|--------|--------------------------------------------------------------------------------|
| orderId                | string       | ✔️     | Your uniq transaction identificationc                                          |
| description            | string       | ❌      | Description max 1000 symbols                                                   |

## Response fields

| name      | type   | description                                         |
|-----------| ------ |-----------------------------------------------------|
| amount    | string | post authorize amount                               |
| orderId   | string | your uniq id                                        |
| status    | string | post authorize status                                       |
| createdAt | string | date and time of transaction creation in our system |
