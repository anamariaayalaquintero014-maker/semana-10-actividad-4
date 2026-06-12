# Cuestionario de la actividad

Responde con tus propias palabras. Puedes apoyarte en el proyecto, la consola del navegador y tu bitácora de corrección.

## Parte 1: Reconocimiento de errores

1. ¿Qué errores visuales identificaste al abrir por primera vez el sitio web? 
R: hay unas imagenes que no cargan los botones no fuencionan.
2. ¿Qué errores aparecieron en la consola del navegador?
R: aparece el error 404  Failed to load resource: the server responded with a status of 404 (Not Found)
app.js:4 Uncaught TypeError: Cannot read properties of null (reading 'addEventListener')
3. ¿Qué diferencia hay entre un error de HTML, un error de CSS y un error de JavaScript?
R: La diferencia está en qué parte de una página web se rompe. Los tres trabajan juntos, como una obra de teatro donde HTML construye el escenario, CSS lo decora y JavaScript hace que los actores se muevan. Cuando uno falla, el desastre tiene un estilo diferente.
4. ¿Por qué una imagen puede no cargar aunque el archivo exista dentro del proyecto?
R: puede ser que no este llamando a la imagen de la manera correcta y eso hace que no aparezca 
5. ¿Qué puede pasar si el nombre de una clase en HTML no coincide con el selector escrito en CSS?
R:  no va cargar correcatamente ya que no lo encontraria por tener un nombre diferente al que se llama 

## Parte 2: Diagnóstico técnico

6. ¿Qué herramienta del navegador usaste para revisar los errores?
R: LA CONSOLA DEL NAVEGADOR 
7. ¿Cómo verificaste si una ruta de imagen, CSS o JavaScript estaba bien escrita?
R: validando que este escrita complentamente igual en los dos archivos 
8. ¿Cómo comprobaste si los estilos CSS se estaban aplicando correctamente?
R: verificando que en los dos este correctamente escrito 
9. ¿Qué significa que JavaScript devuelva un error relacionado con `null`?
R: Significa que JavaScript esperaba encontrar un objeto, elemento o valor real, pero encontró null, o sea: nada. La nada, ese gran aporte de la humanidad al debugging.
null significa “valor vacío intencionalmente” o “no existe ningún valor aquí”.
10. ¿Por qué es importante revisar los identificadores `id`, las clases y los atributos `data-*`?
R: Porque esos atributos son los puntos de referencia que usa el navegador, CSS y JavaScript para encontrar elementos en la página. Si están mal escritos, duplicados o no coinciden, el código deja de funcionar. Es como intentar llamar a alguien por teléfono usando un número inventado y luego sorprenderse porque no contesta.

## Parte 3: Corrección y pruebas

11. Describe tres errores que corregiste y explica cómo los solucionaste.
R: no aparecia la imagin inicial por que el nombre estabadiferente en cada uno de los archivos se corrige poniendo el mismo nombre a los dos archivos 
12. ¿Qué pruebas realizaste después de corregir el código?
R: valide que no aparezca errores en la consola y que fuencione uno de los botones 
13. ¿Cómo verificaste que el formulario de reservas funcionaba correctamente?
R:dando el clic en elbotos y relizando una reserva 
14. ¿Qué comprobaste en la versión responsive o en pantalla pequeña?

15. ¿Qué evidencia demuestra que el sitio quedó funcionando mejor que al inicio? 
R: QUE GUARDA LA RESERVA 

## Parte 4: Reflexión

16. ¿Cuál fue el error más difícil de encontrar? ¿Por qué? 
R: darle la fuencionalidad al boton de reserva 
17. ¿Qué aprendiste sobre la relación entre HTML, CSS y JavaScript? 
R: QUE LA RELACION DE LOS TRES ES SIMETICA Y DEBE DE SER identica la informacion de los 3 
18. ¿Por qué es importante documentar los errores y soluciones?
R: PARA NO VOLVERLOS cometer y saber que se soluciono 
19. ¿Qué buenas prácticas aplicarías en tu próximo proyecto web?
R: resolver un problema a la vez 
20. ¿Cómo puede ayudarte esta actividad cuando desarrolles un proyecto real? 
R : ESTO ME AYUDA A VALIDAR  que errores puedo cometer en el momento de crear un proyecto y tambien la integracion de js css y html
