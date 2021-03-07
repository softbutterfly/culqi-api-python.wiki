# Inicialización

Para inicializar el cliente necesitamos la llave pública y la llave privada que nos dan en Culqi al crear nuestro comercio. Suponiendo que hemos colocado nuestras llaves en un archivo `.env`, procedemos a cargarlas de la siguiente manera.


```python
import os
import json
from uuid import uuid4
from copy import deepcopy
from dotenv import load_dotenv

load_dotenv();
```

Asumiendo que nuestras llaves fueron almacenadas en las variables de entorno `API_PUBLIC_KEY` y `API_PRIVATE_KEY`, inicializamos el cliente así


```python
from culqi import Culqi

public_key = os.environ.get("API_PUBLIC_KEY")
private_key = os.environ.get("API_PRIVATE_KEY")

culqi = Culqi(public_key=public_key, private_key=private_key)
```
