# Stack
## Backend
* Play Framework
* Java
* Mysql

## FrontEnd
* React Native

# Arquitectura (simplificada)

![](https://user-images.githubusercontent.com/13784250/84556451-785d6c00-ace8-11ea-898d-24eb6375908e.png)


# Desarrollo del proyecto

Se implemento un microservicio para realizar login cumpliendo con las siguientes caracteristicas:

1. Aislamiento
2. Autonomía
3. Alta cohesión
4. Comunicación asyncrona
5. Base de datos descentralizada
 
 
El repo de este proyecto esta se encuentra en: 

https://github.com/lstaleroc/login-micro-service

No hay necesidad de correrlo  localmente ya que este mismo se desplego en heroku, el servicio  responde a esta URL cuando se realiza un POST Request:

https://fast-dusk-96798.herokuapp.com/login

La estructura del body es la siguiente:

`JSON(application/json)`
`{`
 `"email" : "email@test.co",`
`"password" : "xxxxxxxxxx"`
`}`

**Como se esta utilizando un dyno(free) en heroku, cuando se haga el primer post, se demora unos segundos ya que al ser free, el servicio permanece en reposo.**

Se implemento una app sencilla en react native utilizando expo, ya que este "toolkit" permite desarrollar apps de una manera ágil y permitiendo generar un app híbrida (iOS / Android / Web).

Para utilizar la app (frontend) que se implemento es necesario descargar la aplicación de expo:

1. Descargar app:

[iOS](https://apps.apple.com/us/app/expo-client/id982107779)
 
[Android](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=en)

2. Se debe escanear el código QR de la siguiente url:

https://expo.io/@lstaleroc/login-app 

_En iOS el QR se ecanea desde la app nartiva de camera, en Android el QR se escanea desde la apliación de expo._

3. Posterior a esto se abrira la app de expo con el bundle implementado para el frontend.


# Prueba del proyecto

Los usuarios con los que se puede realizar la prueba son:

`{`
 `"email" : "cliffordj@yahoo.ca",`
 `"password" : "1234567890"`
 `}`

`{`
 `"email" : "luis.talero@test.co",`
 `"password" : "0987654321"`
 `}`

 Ingresando con estos usuarios y después de realizar el login respectivo se podrá visualizar la información completa de cada uno de estos.

# Consideraciones técnicas

- Play es un framework que implementa MVC para desarrollo de aplicaciones web pero también es posible implementar servicios rest y de alguna forma simular un microservicio (aunque el framework no esta pensado para esto).
- El acceso a la capa de datos se realiza por medio de un "Repository" lo que significa en otras palabras que estas estan expuestas por una interfaz.
- El acceso al servicio se realiza de forma async (CompletionStage).
- Se utilizo el patrón de dependency injection.
- Las contraseñas se encriptan utilizando (SHA-512)
- Todos los requests se hacen por HTPPS.
- Por default se habilitan los filtros de CSRF y CORS.