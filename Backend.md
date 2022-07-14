# Carpetas
![image](https://user-images.githubusercontent.com/97109020/178172733-2659c78e-7e66-4503-9fc9-e1232308a629.png)

El backend costa de 3 carpetas
* Controller: Consta del aplicativo que sube la consulta de la API
* Routes: Rutas de las API
* Service: Carpeta que contiene el aplicativo de Querys y el de conexion a la DB
## Controller
![image](https://user-images.githubusercontent.com/97109020/178906713-83712f83-d07c-4ea6-852d-d3dafc392582.png)

Recibe las consultas de la DB y la sube, este modulo esta conectado con las querys que se consultan a las DB(querysdb).
## Routes
![image](https://user-images.githubusercontent.com/97109020/178906765-5f4e84f0-0172-4329-9204-1f2c56429618.png)

Consta de los nombres de las rutas que tendra cada GET, adicionalmente se debe escribir /api/ para consultar los GET.
## Service: Database
![image](https://user-images.githubusercontent.com/97109020/178906898-41276d73-1a8a-411c-a009-187c4a0b366d.png)

Tiene la conexión a la base de datos y también mantiene la DB conectada mediante un intervalo de consulta de 4 segundos.
## Service: Querysdb
![image](https://user-images.githubusercontent.com/97109020/178907016-111bb8d9-df26-46e7-9ffa-554a9b5e2ac1.png)

Modulo de consulta a la DB dada por la empresa, contiene 4 consultas, para:
* Consultar todos los productos
* Consultar productos por nombre
* Consultar nombre de las categorías
* Consultar productos por categorías

## Archivo APP
![image](https://user-images.githubusercontent.com/97109020/178907142-b120eb83-39d4-47be-b931-1a61a7e713d7.png)

Archivo general app:
* Permite Cors
* Redirecciona si no existe ruta
* Hace el deploy directo con el Frontend

# API
https://bsale-test-js.herokuapp.com/api/products
![image](https://user-images.githubusercontent.com/97109020/178173792-878bbe4a-9dba-4e8b-8ac0-f8a2b2a82be1.png)

Extrae todos los productos sin condición.

https://bsale-test-js.herokuapp.com/api/product/papas
![image](https://user-images.githubusercontent.com/97109020/178173855-672f469d-4559-484d-8220-ec65d4eef235.png)

Extrae todos los productos que tengan relación con el nombre ingresado, en este ejemplo "papas".

https://bsale-test-js.herokuapp.com/api/categories
![image](https://user-images.githubusercontent.com/97109020/178173945-8e681f89-b9b6-4c1c-a6d7-88616daf717d.png)

Extrae todos los nombres de las categorías, esto se usa en el menú categorías.

https://bsale-test-js.herokuapp.com/api/category/pisco
![image](https://user-images.githubusercontent.com/97109020/178174063-ce7a1033-e11e-4ea9-8154-45e6f2ee126f.png)

Extrae todos los productos que tengan relación con la categoría ingresada, en este ejemplo "pisco".



