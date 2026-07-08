📌 POST-MORTEM: El día que la página de Eco-Track se congeló por el tamaño de las fotos

• Contexto
Faltaban solo 3 días para el cierre del Sprint del proyecto "Eco-Track" (nuestra aplicación de mapas ecológicos). El equipo de redacción y diseño había terminado de armar toda la sección de la página de inicio para el gran lanzamiento y el ambiente estaba cargado de entusiasmo. 

• Problema
Al subir los cambios a la web de pruebas, la página se cayó por completo y tiraba un "Error 504 (Tiempo de espera agotado)". Nadie podía entrar a ver el sitio. Investigando el origen del problema de forma objetiva, descubrimos que las imágenes de alta resolución que se habían subido para el fondo de la pantalla pesaban 15 MB cada una. Al intentar cargar tres fotos tan gigantes al mismo tiempo, el servidor se saturó y colapsó el acceso.

 • Acciones tomadas 
En lugar de buscar quién había subido las fotos sin comprimir, nos reunimos en un hilo de Slack para resolverlo en equipo:
1. Optimización: Pasamos todas las imágenes por una herramienta de compresión web, bajando su peso de 15 MB a solo 200 KB sin perder calidad visual.
2. Reemplazo seguro: Subimos las nuevas imágenes livianas al sistema en una rama de trabajo separada llamada bugfix/imagenes-optimizadas.
3. Medida preventiva: Dejamos anotado en la guía del equipo que, a partir de ahora, ninguna imagen subida a la web puede superar el peso máximo de 500 KB.

• Aprendizajes
Este incidente nos enseño que la calidad técnica no está separada del diseño. Aprendimos que hacer un Post-Mortem centrado en encontrar la solución —y no en retar al que cometió el error— hace que el equipo solucione los problemas en 20 minutos en lugar de pasar horas discutiendo por chat.

🤝 Reflexión
Durante todo el proceso de corrección de este problema, apliqué la sinceridad radical (franqueza directa pero con empatía genuina). Al momento de dejar el comentario en el chat de mi compañero, evité usar frases acusadoras como "te olvidaste de achicar las fotos y rompiste la página". 

En su lugar, fui directa con el problema técnico y empática con su trabajo: "Qué lindo quedó el diseño visual de la portada. Noto que la página se cae porque las imágenes quedaron pesando 15 MB; sugiero que las pasemos por un compresor a 200 KB para que el sitio vuele. Qué opinás?". Esto protegió la seguridad psicológica del equipo, nadie se tomó la corrección como algo personal y pudimos cerrar la entrega a tiempo y con la mejor onda.
