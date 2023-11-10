## [US06: Company client dashboard](https://github.com/saffog/bb-micro-frontend/wiki/User-stories#us06-company-client-dashboard)

**API Documentation**
**Endpoint:** `/api/corporate-products`
**Method:** `GET`
**Request:**

```
* `userId`: The user's unique identifier.
```

**Response:**

```json
{
  "userId":"usid098391",
  "products": [
    {
      "type":"corporate debit",
      "description":"Cuentas corporativas",
      "accounts": 
      [
        {
          "id":1,
          "type":"cheques",
          "number":"****7890",
          "description":"JJ & Asociados cheques",
          "amount":"$45,987.00",
          "icon":"credit"
        },
        {
          "id":2,
          "type":"inversiones",
          "number":"****7891",
          "description":"Evasión SAT",
          "amount":"$45,987.00",
          "icon":"other"
        }
      ]
    },
    {
      "type":"corporate credit",
      "description":"Tarjetas corporativas",
      "accounts": 
      [
        {
          "id":1,
          "type":"credito diamante",
          "number":"****7893",
          "description":"Alejandro Gómez",
          "amount":"$45,987.00",
          "icon":"credit"
        },
        {
          "id":2,
          "type":"credito gold",
          "number":"****7894",
          "description":"Alfonso Xochipa",
          "amount":"$45,987.00",
          "icon":"other"
        }
      ]
    },
    {
      "type":"corporate loans",
      "description":"Préstamos corporativos",
      "accounts": 
      [
        {
          "id":1,
          "type":"automotriz",
          "number":"****7895",
          "description":"Automotriz Pipó",
          "amount":"$45,987.00",
          "icon":"car"
        },
        {
          "id":2,
          "type":"hipotecario",
          "number":"****7896",
          "description":"Hipotecaría Fest",
          "amount":"$45,987.00",
          "icon":"house"
        }
      ]
    }
  ]
}
```

**Response Properties:**

* **`userId`** - The user's unique identifier.
* **`products`** - An array of the user's corporate products.

Each product object has the following properties:

* **`type`** - The type of product, such as `corporate debit`, `corporate credit`, or `corporate loans`.
* **`description`** - A description of the product.
* **`accounts`** - An array of the product's accounts.

Each account object has the following properties:

* **`id`** - The account's unique identifier.
* **`type`** - The type of account, such as `cheques`, `inversiones`, `credito diamante`, `credito gold`, `automotriz`, or `hipotecario`.
* **`number`** - The account number.
* **`description`** - A description of the account.
* **`amount`** - The current balance of the account.
* **`icon`** - An icon representing the account type.

**Example Usage:**

```
import axios from "axios";

const apiUrl = "https://api.example.com/api/corporate-products";

const userId = "usid098391";

axios.get(apiUrl, {
  params: {
    userId
  }
}).then(response => {
  console.log(response.data);
});
```

This code will make a GET request to the `/api/corporate-products` endpoint with the `userId` parameter set to `usid098391`. The response will be a JSON object with the user's corporate products.