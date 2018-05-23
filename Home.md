Welcome to the restapi-with-angular-algaworks wiki!

Database MYSQL name=algamoneyapi

GET

localhost:8080/categories

localhost:8080/categories/1

localhost:8080/people

localhost:8080/people/1

localhost:8080/expenses

localhost:8080/expenses/16

localhost:8080/expenses?description=Conta de Luz

localhost:8080/expenses?size=3&page=6

POST

localhost:8080/categories

{
	"name": "Food"
}

localhost:8080/people

{
        "name": null,
        "address": {
            "street": "Rua dos Alfaces",
            "number": "10",
            "complement": null,
            "neighborhood": "Cambuí",
            "zipcode": "13.058-000",
            "city": "Campinas",
            "state": "SP"
        },
        "active": false
}

localhost:8080/expenses

{
    "description": "Aulas de Violino",
    "dueDate": "2018-01-27",
    "paymentDate": null,
    "value": 6500,
    "note": "Distribuição de lucros",
    "type": "INCOME",
    "category": {
        "id": 1,
        "name": "Recreation"
    },
    "people": {
        "id": 1,
        "name": "Bruno Souza",
        "address": {
            "street": "Rua dos Alecrins",
            "number": "10",
            "complement": null,
            "neighborhood": "Cambuí",
            "zipcode": "13.058-000",
            "city": "Campinas",
            "state": "SP"
        },
        "active": true
    }
}

PUT

localhost:8080/people/1

localhost:8080/categories/1

localhost:8080/people/1/active

localhost:8080/expenses/1

DELETE

localhost:8080/people/1

localhost:8080/categories/1

localhost:8080/expenses/1



