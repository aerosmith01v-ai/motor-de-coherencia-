# Guía de navegación y mantenimiento

Esta guía ofrece un recorrido breve por el proyecto y explica dónde encontrar sus elementos principales.

## 1. Abrir la experiencia

La página publicada está disponible en:

<https://aerosmith01v-ai.github.io/motor-de-cuerencia-/>

También puedes abrir `index.html` localmente en un navegador moderno. Como es una página estática, no requiere instalar dependencias para consultarla.

## 2. Entender qué estás viendo

La aplicación es una visualización de una propuesta teórica. Úsala para explorar la interfaz y observar la respuesta a sus controles; no interpretes una animación o una curva dibujada como prueba de que el modelo describe la naturaleza.

Para que una comparación científica sea evaluable, el proyecto debería documentar, como mínimo:

- ecuaciones y unidades;
- origen y versión de los datos;
- valores de entrada y criterios para elegirlos;
- método de ajuste y métricas de error;
- comparación reproducible con modelos de referencia;
- limitaciones, incertidumbres y casos en que la propuesta no funciona.

## 3. Mapa de archivos

- **`index.html`**: página principal que se publica.
- **`README.md`**: resumen, enlaces y alcance del proyecto.
- **`docs/guia-de-navegacion.md`**: esta guía.
- **`Motor-Implosivo-Galaxias (1).html`**: HTML adicional conservado por separado; comprueba su contenido antes de tratarlo como fuente canónica.
- **`Meta AI - Your AI Assistant for Images, Shopping and More.html`**: HTML adicional que no es necesario para servir `index.html`.

Si alguno de los archivos HTML adicionales resulta ser una copia obsoleta o un artefacto de exportación, conviene identificarlo claramente y retirarlo en una limpieza revisada, para no confundirlo con la versión publicada.

## 4. Publicación y diagnóstico

El despliegue automatizado está definido en `.github/workflows/static.yml` y se ejecuta en GitHub Actions. Para comprobar una actualización:

1. Revisa que el cambio esté en la rama predeterminada.
2. Abre **Actions** y localiza la ejecución más reciente de “Deploy static content to Pages”.
3. Confirma que el trabajo haya terminado correctamente.
4. Abre la URL publicada y recarga sin caché si sigues viendo una versión anterior.
5. Si el trabajo falla, consulta sus registros y verifica la configuración de Pages antes de cambiar el flujo.

## 5. Criterios para futuras mejoras

- Mantener la navegación y los textos en español claro.
- Usar títulos descriptivos y enlaces con nombres comprensibles.
- Explicar cada control, unidad y resultado directamente en la interfaz.
- Distinguir resultados simulados, datos observacionales e interpretaciones.
- Añadir pruebas y documentación junto con cualquier cálculo nuevo.
- No afirmar validación empírica sin publicar un método reproducible.
