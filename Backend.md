# Carpetas
![image](https://user-images.githubusercontent.com/97109020/178172733-2659c78e-7e66-4503-9fc9-e1232308a629.png)

El backend costa de 3 carpetas
* Controller: Consta del aplicativo que sube la consulta de la API
* Routes: Rutas de las API
* Service: Carpeta que contiene el aplicativo de Querys y el de conexion a la DB
## Controller
![image](https://user-images.githubusercontent.com/97109020/178172894-2b79b028-6ba7-45b3-a3ce-95222114e742.png)

Recibe las consultas de la DB y la sube, este modulo esta conectado con las querys que se consultan a las DB(querysdb).
## Routes
![image](https://user-images.githubusercontent.com/97109020/178173029-1986acea-f081-40fd-8800-5df3deb917bf.png)

Consta de los nombres de las rutas que tendra cada GET, adicionalmente se debe escribir /api/ para consultar los GET.
## Service: Database
![image](https://user-images.githubusercontent.com/97109020/178173327-b816bc61-3598-4352-a6d9-cf2b071b8088.png)

Tiene la conexión a la base de datos y también mantiene la DB conectada mediante un intervalo de consulta de 4 segundos.
## Service: Querysdb
![image](https://user-images.githubusercontent.com/97109020/178173431-ee9127cf-7743-4a20-887f-c8d07e90dc65.png)

Modulo de consulta a la DB dada por la empresa, contiene 4 consultas, para:
* Consultar todos los productos
* Consultar productos por nombre
* Consultar nombre de las categorías
* Consultar productos por categorías

## Archivo APP
![image](https://user-images.githubusercontent.com/97109020/178173614-c4a0dee3-98bd-46b8-a260-7c2f60db9c2e.png)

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



