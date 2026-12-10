# IELTS Listening Studio V6 — Road to Band 9

Aplicación web estática e independiente, diseñada para estudio personal. Abre `index.html` (o publícala en un servidor HTTPS propio). No necesita instalar paquetes, base de datos ni una API. La interfaz está inspirada en el examen en computadora, no es una copia certificada. No hay autenticación incorporada: GitHub Pages generalmente es público; para mantener privacidad, usa el sitio local o un alojamiento con acceso restringido.

## Qué incluye
- 12 simulacros originales abreviados de la V4, 480 preguntas y sus claves propias. 4 partes por simulacro. No son Cambridge ni exámenes oficiales. Las grabaciones de práctica son sintéticas.
- Tus tres secciones auténticas aportadas mediante imágenes: National Arts Centre, Understanding the World's Oceans y Caveman Diet (30 preguntas). Cuestionarios reconstruidos de forma adaptable, imágenes originales, respuestas y tutor en español. Las claves de las secciones proceden del material consultado y las variantes registradas; no se certifica una corrección oficial para las tres.
- Un examen oficial de 40 preguntas de Access Arrangements: PDF remoto dentro de la página cuando el navegador lo admite, audio remoto enlazado, clave oficial y orientación propia por pregunta. Este material tiene tiempo adicional y repite cada parte, no es el examen estándar. Las pistas se basan en el cuadernillo y la clave, no en una escucha verificada del audio.
- Acceso directo al simulador oficial IELTS on Computer y catálogo de la V4 con 49 fichas externas. Los ejercicios externos no se republicaron; requieren el proveedor y pueden abrirse fuera de la aplicación. No son 60 exámenes oficiales integrados.

## Instalación: un solo ZIP y audio automático en la nube
1. Descomprime este único ZIP y conserva la carpeta oculta `.github` y `tools`. No hay un segundo ZIP de MP3.
2. Para publicar solo material que tengas derecho a alojar, sube el contenido a la raíz de un repositorio GitHub (rama main). Comprueba que `.github/workflows/pages.yml` esté incluido; si la interfaz web omite la carpeta oculta, usa GitHub Desktop o git.
3. En Settings > Pages > Build and deployment > Source selecciona **GitHub Actions**, no Deploy from a branch. En Actions, ejecuta **Listening Studio - build audio and deploy** > Run workflow (main). El flujo genera 48 MP3 en los servidores de GitHub, calcula sus marcas de tiempo y publica el sitio y los MP3. Una vez desplegado, abre el enlace que aparece en Settings > Pages. No necesitas configurar URLs de audio ni descargar otros archivos.
4. No se ha desplegado aún en una cuenta real. GitHub Pages puede ser público incluso con repositorio privado; no publiques cuadernillos protegidos sin autorización. Para uso estrictamente privado utiliza un alojamiento con control de acceso o ejecución local.
5. En local, abre index.html. Solo se incluye el primer MP3 de ejemplo; los demás ejercicios propios pueden usar la voz del navegador. Si quieres todos los MP3 sin conexión y tienes Python, espeak y ffmpeg instalados, ejecuta `python3 tools/build_audio.py` desde la carpeta. Los MP3 se guardan en audio/. No hace falta descargar otro paquete.
6. El audio del examen adaptado apunta al servidor de IELTS. Los enlaces candidatos de National Arts y Oceans no tienen reproducción verificada y Caveman requiere audio autorizado. Las grabaciones auténticas faltantes no se generan artificialmente. Se permite URL HTTPS o archivo propio. Las grabaciones de los 12 simulacros propios son sintéticas y abreviadas.

## Estudio
Practice: lee la guía en español antes del audio, responde, corrige una pregunta, una parte o todo. Usa el navegador numérico, marca preguntas y repite errores. Puedes avanzar/retroceder o variar velocidad en práctica. El tutor muestra variantes aceptadas, evidencia (en los mocks propios), orientación y reglas. Exam mode: aproximación de 32 minutos en los mocks completos, sin pistas ni reproducción repetida; la prueba adaptada conserva su audio especial. Las notas de Band son orientativas. Los ejercicios de 10 preguntas no producen Band. La app guarda resultados y respuestas en localStorage; exporta/importa tu progreso como JSON. No se sincroniza automáticamente entre equipos.

## Fuentes oficiales
- https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-listening
- https://ielts.org/take-a-test/preparation-resources/sample-test-questions/academic-test
- https://ielts.org/take-a-test/booking-your-test/access-arrangements
- https://ielts.idp.com/prepare/article-common-mistakes-ielts-listening
- https://demo-ielts.inspera.com/player/?assessmentRunId=131012334&context=exam

## Control de calidad
Se comprobó la sintaxis JS y se probó el HTML/CSS/JS incrustado en Chromium headless: entrada y corrección, selección de opciones, respuestas dobles, duplicados en pares, cambio de parte, diseño a 390px y ausencia de errores JS en esas pruebas. El entorno bloquea la navegación directa a archivos y sitios; no fue posible probar el despliegue real, la reproducción remota ni todos los dispositivos. No se subieron archivos a un almacenamiento externo. No se garantizan enlaces externos permanentes ni la carga de iframes. 

## Control V6
Se ejecutó el generador completo de 48 MP3 en el entorno de trabajo y se actualizaron las marcas temporales. Se corrigió el índice de los fragmentos por pregunta en las partes 2–4. No se ha ejecutado el flujo en GitHub ni se ha probado el audio oficial remoto.
