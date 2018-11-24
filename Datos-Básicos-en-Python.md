- [x] DATOS: Numeros-->
- [x] DATOS: Textos-->
- [x] DATOS: Listas-->Listas=[1,2,"Hola",-15,3.14]-->ListasAnidadas= [[[1,2,3],[4,5,6],[7,8,9]]]
- [x] COLECCIONES: Tuplas-->tupla=(1,[1,2,3],"Hola",-15,3.14)
- [x] COLECCIONES: Conjuntos-->conjunto={1,2,3}
- [x] COLECCIONES: Diccionarios-->diccionario={'Rafael':'1','Eduardo':'2','Maria':'3'}
- [ ] COLECCIONES: Pilas y Colas

| - | Datos Básicos en Python | - |
| ------------- | ------------- | ------------- |
| Números | Textos  | Listas  |
| 3%2 | print("Hola tabulacion \tmundo nueva linea\n" , Las cadenas o textos son inmutables) | Seria como un vector numeros=[1,2,"Hola",-15,3.14] , las listas NO son Inmutables. ListasAnidadas=[[1,2,3],[4,5,6],[7,8,9]]|

valor=float(input("Lo que quiere que vea en terminal el usuario"))
        
```python 
#Comentarios con # 
#El . (punto) esta ligado al decimal y % es la operación modulo
>>>3%2 
1

#cadena de caracteres (Comillas simples o comillas dobles)
# "Hola mundo" 'Hola mundo' Tipo de cadena Raw=r
>>>print(r"C:\nombre\directorio")
'C:\nombre\directorio'
>>>print("Hola \tmundo\n")
Hola tabulacion 	mundo nueva linea

#Listas NO son INMUTABLES: Significa que numeros[0]=2 
#Y numeros-->numeros=[2,2,"Hola",-15,3.14]
#Unas lista tiene y puede usar el METODO
#llamado append que nos permite AÑADIR elementos el final de la lista
**append**
>>>numeros=[1,2,"Hola",-15,3.14]
>>> numeros
[1, 2, 'Hola', -15, 3.14]

#INDICES y SLICING en Python 
#Slicing: Es una tecnica que soporta multiples índices.
#Muy util para extraer porciones de otras cadenas
#Funcion len(palabra) da salida a la longitud
**len**
>>>palabra="Python"
>>> len(palabra)
6

#INDICES y SLICING se usan en las cadena de caracteres para suplir lo INMUTABLE 
#palabra[0]="N" envia error pero palabra="N"+palabra[1:]
#palabra='Nython'
>>>palabra="Python"
>>>palabra="N"+palabra[1:]
>>> palabra
'Nython'

```
