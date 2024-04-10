> Con este diagrama de componentes buscamos dar una visión general de la arquitectura del proyecto. El diagrama tiene como corazón el Backend Application el cual se ejecutaría en Cloud Run, este se comunica con Front Application que se encuentra en un Storage Bucket enviando los datos que han sido solicitados por los usuarios, además, el backend se comunica con el servicio Natural Language de Google para solicitar un Análisis emocional del usuario.
> Se puede observar que el diagrama corresponde a una arquitectura orientada a servicios de Google, en este caso Cloud Run, Storage Bucker, Cloud Functions y los otros servicios poseen modularidad para su funcionamiento independiente.


![Contenedores](https://github.com/garza3390/Proyecto2SOA/assets/26424509/e71a19d8-3f27-4313-bffd-c3ebcaca2a31)
