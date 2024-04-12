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

> Métodos:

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