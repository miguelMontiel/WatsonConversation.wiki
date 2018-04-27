<div>
	<h2>¿Qué tipos de archivos puedo enviar?</h2>
	<p>Únicamente se pueden enviar archivos con extensión CSV, al momento de ser guardados asegurarse que tengan un encoding UTF-8 para que se consideren caracteres latinoamericanos.</p>
	<h2>¡Mi archivo tarda mucho en procesar!</h2>
	<p>La rápidez del programa y de la respuesta de Watson tarda dependiendo de la cantidad de preguntas que se le están mandando a la vez, un archivo de 10000 preguntas obviamente va a tardar mucho más que uno de 10</p>
	<h2>El CSV de respuesta generá caracteres raros en la nueva columna</h2>
	<p>Asegurate de tener al menos Java 9 instalado en tu computadora, a partir de está versión se consideran los caracteres latinoamericanos, evitando ese tipo de problemas</p>
	<h2>No me regresa una respuesta, a pesar de haberla formulado de muchas formas</h2>
	<p>La pregunta no está cargada en el sistema, por lo que no va a generar respuesta.</p>
	<h2>El campo de la descripción regresa cortado después de ser envíado. ¿Por qué?</h2>
	<p>Existe un límite al enviar información a Watson Assistant, después de 2000 caracteres no acepta más y termina el proceso, por lo que se va a cortar la descripción después de sobrepasar ese número.</p>
	<h2>¡No encuentro el CSV de respuesta!</h2>
	<p>La respuesta siempre se va a generar dónde se encuentra el mismo .jar, asegurate de tenerlo en una ubicación fácil de encontrar.</p>
	<h2>¿Hasta cuantas preguntas puedo envíar?</h2>
	<p>No existe límite en cuanto al programa se refiere, sin embargo Watson Assistant si, especialmente por estar utilizando un plan gratuito, así que 10,000 llamadas son las que se pueden hacer al mes.</p>
	<h2>Quiero hacer modificaciones a la estructura de la conversación</h2>
	<p>El workspace cargado en el programa es uno personal, no se puede editar por otras personas. Sin embargo el JSON del mismo se encuentra dentro del código fuente para poder ser cargado en el de los usuarios.</p>
	<h2>¡Ya no estoy recibiendo respuestas! ¿Qué pasa?</h2>
	<p>Muy probablemente ya se acabaron las llamadas mensuales que se otorgan a los usuarios grátis del servicio, de ser así lo mejor es esperarse hasta el 1ro del siguiente mes para realizar más consultas.</p>
	<h2>¿Se implementará 'x' proceso en el futuro?</h2>
	<p>Por ahora no se tienen planes de hacer mejoras o correcciones al programa o al workspace, implementaciones posibles a futuro se pueden leer en los Documentos oficiales.</p>