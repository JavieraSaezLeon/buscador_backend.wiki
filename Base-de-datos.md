## # Book-Crossing Dataset
La base de datos elegida contiene datos de miles de libros, en los cuales va el ISBN, nombre del autor, título del libro, año de publicación y editorial además de fotos de la portada y contraportada del libro, junto con reseñas de usuarios de todo el mundo.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS2pfzzLTe1GR1WddHMXxGSyvztMs78IIzxBWjVYhV_ihwVWKdk)

Posee 3 tablas 

### BX-Users
Contiene los usuarios, sus Ids, locacion y edad si es que están disponibles, sino son nulos.

### BX-Books
Libros identificados por sus respectivos ISBN. Contiene además información como : Titulo del libro, Autor, Año de publicacion, Editorial, obtenidos del servicio Web de Amazon. Se incluye también las portadas en imagenes.

### BX-Book-Ratings
Contiene la información del ranking del libro, del 1 al 10, siendo 10 la apreciación más alta dada por los usuarios.
