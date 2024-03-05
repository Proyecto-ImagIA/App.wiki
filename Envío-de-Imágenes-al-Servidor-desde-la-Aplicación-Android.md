![Screenshot_20240305_184900](https://github.com/Proyecto-ImagIA/App/assets/122391569/2ee2d152-bfbc-4ce5-9f3b-ddde67b496f2)

Para enviar un POST al servidor desde la aplicación Android, se utiliza un formato JSON. Aquí tienes un ejemplo del formato JSON que se envía al servidor en Node.js:

```json
{
  "type": "imatge",
  "prompt": "Que ves en la foto?",
  "imatge": "BASE64_IMAGEN_AQUI"
}
```
Donde:

"type" indica el tipo de mensaje, en este caso, una imagen.
"prompt" es un mensaje opcional que puede ser mostrado al usuario en el servidor.
"imatge" es la imagen codificada en base64.
Este formato JSON se envía al servidor para procesamiento. Una vez que el servidor recibe y procesa el JSON, puede devolver una respuesta que la aplicación Android puede manejar.

## Detección de Doble Golpe en el Dispositivo 🥊📱
Para detectar un doble golpe en el dispositivo, se utiliza el acelerómetro. El acelerómetro es un sensor que mide la aceleración lineal del dispositivo en tres ejes: X, Y y Z.

**Medición de la Aceleración:** Cuando se mueve el dispositivo, el acelerómetro detecta cambios en la aceleración en los tres ejes. Estos cambios son representados como valores numéricos.

**Establecimiento de un Umbral de Aceleración:** Se establece un umbral de aceleración, que es un valor predefinido que indica cuánto debe cambiar la aceleración para considerar que se ha producido un golpe. Este valor puede variar según los requisitos de la aplicación.

**Detección del Golpe:** Cuando la aceleración medida supera el umbral establecido, se considera que se ha producido un golpe. En este caso, se registra el tiempo en el que se produjo el golpe.

**Verificación del Tiempo:** Después de detectar el primer golpe, el sistema espera un breve período de tiempo para detectar si se produce otro golpe. Si se detecta un segundo golpe dentro de este período de tiempo, se considera un doble golpe.

**Acción Desencadenada:** Cuando se detecta un doble golpe, se activa una acción específica en la aplicación. Por ejemplo, se puede tomar una foto o realizar cualquier otra acción definida por el desarrollador.





