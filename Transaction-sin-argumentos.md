# @Transaction habilitada

Vemos en la imagen que no se crea la fila si hubo una inconsistencia ya que @Transactional empezo a funcionar 
![image](https://user-images.githubusercontent.com/86896491/178160323-cf3f99d7-f024-40d9-b158-ee74f290d9e5.png)

Tanto la tabla payment info con pasanger info 
![image](https://user-images.githubusercontent.com/86896491/178160359-4f0fbd3e-949e-4d4b-84e6-0403545e5aa3.png)






## funcionamiento normal
_Aca pondremos la informacion donde funciona normalmente_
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
        "fare": 10000.00
    },
    "paymentInfo": {
        "accountNo": "acc1",
        "cardType": "DEBIT"
    }
}

```

Esto genera el siguiente response como era de esperarse:

```
{
    "status": "SUCCESS",
    "totalFare": 10000.0,
    "pnrNo": "c44ab546",
    "passengerInfo": {
        "name": "Gabriel",
        "email": "sosagabriel79@gmail.com",
        "source": "Argentina",
        "destination": "Brasil",
        "traveldate": "06-06-2022",
        "pickupitem": "4.0 PM",
        "arrivalTime": "6.0 PM",
        "fare": 10000.0,
        "id": 4
    }
}
```



## Forzando el error
_En este apartado generaremos una excepcion y que permitirar poner en funcionamiento la transaccion provista por spring boot_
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




### Observaciones con @Trasactional sin argumentos 
Tambien vemos en el logs de spring boot que no se crea las filas en la tabla con el transaction habilitado 
```
Hibernate: select next_val as id_val from hibernate_sequence for update
Hibernate: update hibernate_sequence set next_val= ? where next_val=?
2022-07-10 15:57:36.839 ERROR 77520 --- [nio-8080-exec-2] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed; nested exception is com.example.transaction.exception.InsuficcienAmountExcepcion: insufficient fund...!] with root cause

```

Mientras que sin la anotacion @Transactional nos genera el siguiente logs

```
Hibernate: insert into passanger_info (arrival_time, destination, email, fare, name, pickupitem, source, traveldate, id) values (?, ?, ?, ?, ?, ?, ?, ?, ?)
2022-07-10 15:35:41.440 ERROR 69813 --- [nio-8080-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed; nested exception is com.example.transaction.exception.InsuficcienAmountExcepcion: insufficient fund...!] with root cause

```


