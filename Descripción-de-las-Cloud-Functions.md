# Frontend Cloud function:

> Nombre: [frontend-function](https://console.cloud.google.com/functions/details/us-central1/frontend-function?env=gen1&project=frontend-cloud-function)

> Descripción: Corresponde a la vista del usuario, lo utiliza para solicitar información al backend. En la arquitectura permite interacción entre el usuario de Storage Bucket con Cloud Run en su backend.

> Métodos:

> generarListaPlatos(platos, contenedorId): Esta función toma una lista de objetos de platos (como entradas, platosPrincipales o postres) y un identificador con el objetivo de generar una lista de elementos en el contenedor especificado.

> recomendarPlato(): Esta función selecciona aleatoriamente un plato de la lista proporcionada.


# Backend Cloud Function:

### Food Recommendation Cloud function:

> Nombre: [reccomendation-function](https://console.cloud.google.com/functions/details/us-central1/reccomendation-function?env=gen1&project=frontend-cloud-function)

> Descripción: Envía los datos solicitados respecto a las recomendaciones del menú. Permite la comunicación del servicio cloud run hacia el storage bucket.

> Métodos: rec_function1

> Nombre: [reccomendation-function2](https://console.cloud.google.com/functions/details/us-central1/reccomendation-function2?env=gen1&project=frontend-cloud-function)

> Descripción: Envía los datos solicitados respecto a las recomendaciones del menú. Permite la comunicación del servicio cloud run hacia el storage bucket.

> Métodos: rec_function2



### Hour RecoMmendation cloud function:

> Nombre: [reccomendation-hour-function](https://console.cloud.google.com/functions/details/us-central1/reccomendation-hour-function?env=gen2&project=frontend-cloud-function)

> Descripción: Envía los datos solicitados respecto a las horas disponibles del Restaurante. Permite la comunicación del servicio cloud run hacia el storage bucket.

> Métodos:  get_available_hours(request): Carga y envía la base de datos


### Feedback cloud function:

> Nombre:

> Descripción:

> Métodos:

### Feelings Analysis Cloud Function

> Nombre: [get_f](https://us-central1-frontend-cloud-function.cloudfunctions.net/get_f)

> Descripción: Se encarga de analizar el sentimiento de un texto utilizando el servicio de Google Cloud Natural Language API. 

> Métodos: get_f(request): Toma como entrada un texto proporcionado como parámetro en la solicitud y devuelve la emoción con base en el puntaje y la magnitud del sentimiento detectado en formato JSON.

# Papel de las Cloud Functions en SOA:

> Las funciones cloud de frontend y backend descritas en esta sección trabajan juntas para proporcionar una experiencia de usuario completa y gestionar la lógica de MY RESTaurant. Dentro de una arquitectura orientada a servicios las funciones de frontend y backend desempeñan un papel crucial. Por un lado, el frontend maneja solicitudes como la visualización del menú del restaurante y la selección de opciones por parte de los usuarios. Mientras tanto, el backend es el responsable de procesar estas solicitudes, interactuar con la base de datos para recuperar información sobre el menú y las reservas, y proporcionar respuestas adecuadas al frontend, proporcionando, en conjunto, una manera eficiente y escalable de gestionar la operación de MY RESTaurant, además de implementar la lógica de la aplicación e integrarse con servicios externos (como la API) para ofrecer una experiencia de usuario completa y satisfactoria.