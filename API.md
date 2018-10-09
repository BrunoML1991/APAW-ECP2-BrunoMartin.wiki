# Introducción:  
Se va a crear una mini API-REST en la que se va a ir añadiendo nuevas consultas. A continuación se listan las distintas versiones de la API que se van a ir creando:  
# 1º API  

### POST /reviews
#### Parámetros del cuerpo
- `title`: String (**requerido**)
- `text`: String
- `rating`: int (**requerido**)
#### Respuesta
- 200 OK
  - `id`: String
  - `date`: LocalDateTime
- 403 BAD_REQUEST  

# 2º API  
### PUT /reviews/{id}
#### Parámetros del cuerpo
- `title`: String (**requerido**)
- `text`: String
- `rating`: int (**requerido**)
#### Respuesta
- 200 OK
    - `date`: LocalDateTime
- 403 BAD_REQUEST
- 404 NOT_FOUND  
# 3º API  
### POST /iconicCharacters
#### Parámetros del cuerpo
- `name`: String (**requerido**)
- `role`: String
#### Respuesta
- 200 OK
    - `id`: String
- 403 BAD_REQUEST
# 4º API 
### POST /videogames
#### Parámetros del cuerpo
- `title`: String (**requerido**)
- `synopsis`: String
- `category`: Category
- `company`: String
- `iconicCharacterId`: String (**requerido**)
#### Respuesta
- 200 OK
  - `id`: String
- 403 BAD_REQUEST
- 404 NOT_FOUND
# 5º API 
### DELETE /videogame/{id}
#### Respuesta
- 200 OK
- 404 NOT_FOUND
# 6º API 
### GET /videogame
#### Respuesta
- 200 OK
  - `[ {id:String,title:String} ]`
- 404 NOT_FOUND
# 7º API 
### PATCH /videogames/{id}/category
#### Parámetros del cuerpo
- `category`: Category (**requerido**)
#### Respuesta
- 200 OK
- 403 BAD_REQUEST
- 404 NOT_FOUND
# 8º API 
### GET /reviews/search?q=rating:>=7
#### Respuesta
- 200 OK
  - `[ {id:String,title:String,rating:int} ]`
- 403 BAD_REQUEST
