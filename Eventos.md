## Eventos

Consulta la documentación de Culqi en [`https://apidocs.culqi.com/#/eventos`](https://apidocs.culqi.com/#/eventos)

### Listar


```python
event_list = culqi.event.list(
    data={
        "limit": 1,
    },
    headers={
        "Accept-Encoding": "identity",
    },
)

display(event_list)
```

    {
        "status": 200,
        "data": {
            "paging": {
                "previous": null,
                "next": null,
                "cursors": {
                    "before": null,
                    "after": null
                },
                "remaining_items": 0
            },
            "items": []
        }
    }


### Leer


```python
event_id = "sample_event_id"
event = culqi.event.read(id_=event_id)

display(event)
```

    {
        "status": 400,
        "data": {
            "object": "error",
            "type": "parameter_error",
            "merchant_message": "No existe el evento que intentas consultar: 'sample_event_id' o tiene un formato inválido."
        }
    }
