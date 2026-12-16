# PreppBase · descargas

Aquí se publica el APK de la beta de PreppBase para que la app se pueda
actualizar sola desde **Ajustes → Actualizar la app**.

- Cada versión es una publicación («release») con dos archivos:
  - `PreppBase-<versión>-beta.apk`: la app.
  - `ultima.json`: qué versión es y la huella SHA-256 del APK. La app la
    comprueba antes de instalar.
- Lo publica automáticamente el flujo «APK beta» del repositorio de la app.
  No hay que subir nada a mano.
- Aquí no hay código de la app.

Android solo instala la actualización si va firmada con la misma firma que
la app que ya tienes instalada.
