# Grafana & New Relic 🚀

Este repositorio contiene la plantilla JSON para desplegar un dashboard integral en Grafana, diseñado específicamente para monitorear la infraestructura de **Adobe Commerce** utilizando **New Relic** como fuente de datos principal.

## 🛠 Dependencias

Para asegurar el correcto funcionamiento del panel, es necesario cumplir con los siguientes requisitos:

* **Plugin de New Relic:** Se requiere el plugin oficial instalado en Grafana.
* **API Key de New Relic:** Es indispensable contar con una clave de API activa para que el DataSource pueda consultar las métricas.
    * Consulta la [documentación oficial](https://docs.newrelic.com/docs/apis/intro-apis/new-relic-api-keys/) para generar tu llave.

---

## 📥 Instrucciones de Importación

Siga estos pasos para integrar el dashboard en su instancia de Grafana:

1.  En el menú principal, navegue a **Dashboards** (Paneles de control).
2.  Haga clic en **New** (Nuevo) y seleccione **Import** (Importar).
3.  **Carga del archivo:**
    * Suba el archivo JSON incluido en este repo, o
    * Copie y pegue el contenido del JSON directamente en el cuadro de texto.
4.  **Configuración:**
    * Seleccione el *DataSource* de New Relic previamente configurado.
    * <small>*(Opcional) En este paso puede personalizar el nombre del panel, asignar una carpeta específica o modificar el UID.*</small>
5.  Haga clic en el botón **Import**.

---
## ⚙️ Personalización del Atributo (Tag) de Filtrado

Si su infraestructura en New Relic utiliza un atributo distinto al configurado por defecto (`Default_tag`), siga estos pasos para actualizar el dashboard:

1. **Acceder a la configuración**: En la parte superior derecha del dashboard, haga clic en el icono de **Settings** (rueda dentada).
2. **Navegar a Variables**: En el menú lateral izquierdo, seleccione la sección **Variables**.
3. **Seleccionar la variable**: Localice la variable llamada `tag_name` y haga clic sobre su nombre para editarla.
4. **Actualizar el valor**: 
   * Busque el apartado **Constant options**.
   * En el campo **Value**, reemplace el texto actual por el nombre exacto de su atributo en New Relic (por ejemplo: `application`, `env`, o `stage`).
5. **Guardar cambios**:
   * Haga clic en el botón **Apply** (o Update) al final de la página.
   * **IMPORTANTE**: Haga clic en el botón **Save dashboard** en la esquina superior derecha para que los cambios sean permanentes.

> **Nota**: Una vez actualizado, los selectores de **Entorno** e **Instancias** en la vista principal se recargarán automáticamente con los datos correspondientes al nuevo atributo.|

---
## 🖼 Vista Previa (Views)

### Adobe Commerce Metrics
Acceso al archivo: **[AdobeCommerceTemplate.json](./AdobeCommerceTemplate.json)**

<br>

<img src="/assets/newRelic.jpeg" alt="Vista Previa del Dashboard" width="80%">

---