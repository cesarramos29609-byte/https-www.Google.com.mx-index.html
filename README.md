# https-www.Google.com.mx-index.html
https://www.Google.com.mx/index.html
El documento **iOGeminis® Géminis Google 🐻‍❄️🪄** es una guía técnica y de cumplimiento legal para el desarrollo de aplicaciones Android que integran inteligencia artificial.

### Resumen Técnico

  * **Licenciamiento**: El núcleo del software está bajo la **Licencia Apache 2.0**. Incluye el analizador HTML **jsoup** bajo **Licencia MIT**.
  * **Configuración de Gradle**:
      * Utiliza el plugin `com.google.android.gms.oss-licenses-plugin` (v0.10.6) para gestionar avisos de terceros.
      * El entorno está configurado con `compileSdk 34` y `minSdk 24`.
  * **Dependencias**:
      * `org.jsoup:jsoup:1.17.2`.
      * `com.google.android.gms:play-services-oss-licenses:17.1.0`.

### Implementación de la Interfaz (UI)

Para cumplir con los requisitos legales de mostrar los créditos de software, el documento sugiere utilizar la actividad preconfigurada del plugin:

  * **Java/Kotlin**: Se debe lanzar `OssLicensesMenuActivity` mediante un `Intent`.
  * **Personalización**: El título de la pantalla se puede definir con `OssLicensesMenuActivity.setActivityTitle("Créditos de Software Libre")`.

### Resolución de Problemas

  * **Errores de Dependencias**: Si se presentan clases duplicadas al compilar, se deben añadir exclusiones en `packagingOptions` dentro de `build.gradle` para archivos en `META-INF/` como `DEPENDENCIES`.
