<h1>Welcome to the WatsonConversation wiki!</h1>
<div>
	<h2>Preguntas Frecuentes</h2>
	<h3>¿Qué tipos de archivos puedo enviar?</h3>
	<p>Únicamente se pueden enviar archivos con extensión CSV, al momento de ser guardados asegurarse que tengan un encoding UTF-8 para que se consideren caracteres latinoamericanos.</p>
	<h3>¡Mi archivo tarda mucho en procesar!</h3>
	<p>La rápidez del programa y de la respuesta de Watson tarda dependiendo de la cantidad de preguntas que se le están mandando a la vez, un archivo de 10000 preguntas obviamente va a tardar mucho más que uno de 10</p>
	<h3>El CSV de respuesta generá caracteres raros en la nueva columna</h3>
	<p>Asegurate de tener al menos Java 9 instalado en tu computadora, a partir de está versión se consideran los caracteres latinoamericanos, evitando ese tipo de problemas</p>
	<h3>No me regresa una respuesta, a pesar de haberla formulado de muchas formas</h3>
	<p>La pregunta no está cargada en el sistema, por lo que no va a generar respuesta.</p>
	<h3>El campo de la descripción regresa cortado después de ser envíado. ¿Por qué?</h3>
	<p>Existe un límite al enviar información a Watson Assistant, después de 2000 caracteres no acepta más y termina el proceso, por lo que se va a cortar la descripción después de sobrepasar ese número.</p>
	<h3>¡No encuentro el CSV de respuesta!</h3>
	<p>La respuesta siempre se va a generar dónde se encuentra el mismo .jar, asegurate de tenerlo en una ubicación fácil de encontrar.</p>
	<h3>¿Hasta cuantas preguntas puedo envíar?</h3>
	<p>No existe límite en cuanto al programa se refiere, sin embargo Watson Assistant si, especialmente por estar utilizando un plan gratuito, así que 10,000 llamadas son las que se pueden hacer al mes.</p>
	<h3>Quiero hacer modificaciones a la estructura de la conversación</h3>
	<p>El workspace cargado en el programa es uno personal, no se puede editar por otras personas. Sin embargo el JSON del mismo se encuentra dentro del código fuente para poder ser cargado en el de los usuarios.</p>
	<h3>¡Ya no estoy recibiendo respuestas! ¿Qué pasa?</h3>
	<p>Muy probablemente ya se acabaron las llamadas mensuales que se otorgan a los usuarios grátis del servicio, de ser así lo mejor es esperarse hasta el 1ro del siguiente mes para realizar más consultas.</p>
	<h3>¿Se implementará 'x' proceso en el futuro?</h3>
	<p>Por ahora no se tienen planes de hacer mejoras o correcciones al programa o al workspace, implementaciones posibles a futuro se pueden leer en los Documentos oficiales.</p>