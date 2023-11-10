## US01: Landing page

![](https://github.com/saffog/bb-micro-frontend/blob/main/assets/MF_%20Landing%20page.png)

## US02: Personal client login ideal Access

![](https://github.com/saffog/bb-micro-frontend/blob/main/assets/MF_%20Personal%20Login.png)

## US03: Company client login ideal Access

![](https://github.com/saffog/bb-micro-frontend/blob/main/assets/MF_%20Empresa%20Login.png)

## US04: Internet Banking menu frame

![](https://github.com/saffog/bb-micro-frontend/blob/main/assets/MF_%20Landing%20Page%20IB.png)

## US05: Personal client dashboard

![](https://github.com/saffog/bb-micro-frontend/blob/main/assets/MF_%20Personal%20Dashboard.png)

## US06: Company client dashboard

### Diagrama
![](https://github.com/saffog/bb-micro-frontend/blob/main/assets/MF_%20Empresarial%20Dashboard.png)

### Estructura de datos

La API devolverá la siguiente estructura de datos:

```json
{
  "userId": "usid098391",
  "products": [
    {
      "type": "corporate debit",
      "description": "Cuentas corporativas",
      "accounts": [
        {
          "id": 1,
          "type": "cheques",
          "number": "****7890",
          "description": "JJ & Asociados cheques",
          "amount": "$45,987.00",
          "icon": "credit"
        },
        {
          "id": 2,
          "type": "inversiones",
          "number": "****7891",
          "description": "Evasión SAT",
          "amount": "$45,987.00",
          "icon": "other"
        }
      ]
    },
    {
      "type": "corporate credit",
      "description": "Tarjetas corporativas",
      "accounts": [
        {
          "id": 1,
          "type": "credito diamante",
          "number": "****7893",
          "description": "Alejandro Gómez",
          "amount": "$45,987.00",
          "icon": "credit"
        },
        {
          "id": 2,
          "type": "credito gold",
          "number": "****7894",
          "description": "Alfonso Xochipa",
          "amount": "$45,987.00",
          "icon": "other"
        }
      ]
    },
    {
      "type": "corporate loans",
      "description": "Préstamos corporativos",
      "accounts": [
        {
          "id": 1,
          "type": "automotriz",
          "number": "****7895",
          "description": "Automotriz Pipó",
          "amount": "$45,987.00",
          "icon": "car"
        },
        {
          "id": 2,
          "type": "hipotecario",
          "number": "****7896",
          "description": "Hipotecaría Fest",
          "amount": "$45,987.00",
          "icon": "house"
        }
      ]
    }
  ]
}
```

## JSON Documentation

This JSON object represents a user's corporate products, including debit accounts, credit cards, and loans.

### `userId`

The user's unique identifier.

### `products`

An array of the user's corporate products.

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

### Example Usage

The following example shows how to use the JSON object to get the user's corporate debit accounts:

