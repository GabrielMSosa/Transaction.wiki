
   #Transaccion habilitada 

Vemos en la imagen que no se crea la fila si hubo una inconsistencia ya que @Transactional empezo a funcionar 
![image](https://user-images.githubusercontent.com/86896491/178160323-cf3f99d7-f024-40d9-b158-ee74f290d9e5.png)

Tanto la tabla payment info con pasanger info 
![image](https://user-images.githubusercontent.com/86896491/178160359-4f0fbd3e-949e-4d4b-84e6-0403545e5aa3.png)


```
{
    "passengerInfo": {
        "name": "Gabriel",
        "email": "sosagabriel79@gmail.com",
        "source": "Argentina",
        "destination": "Brasil",
        "traveldate": "06-06-2022",
        "pickupitem": "4.0 PM",
        "arrivalTime": "6.0 PM",
        "fare": 18000.00
    },
    "paymentInfo": {
        "accountNo": "acc1",
        "cardType": "DEBIT"
    }
}


```

Endpoint http://localhost:8080/bookflighticket