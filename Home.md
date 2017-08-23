<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Trivia Programa Saludable</title>
	        <meta name="description" content="Trivia Programa SaludableS">

<!-- Latest compiled and minified JS -->
<script src="http://code.jquery.com/jquery.js"></script>


</head>
<body>
<h1>Trivia Programa Saludable</h1>
	<div id="pregunta"></div>
	<div id="respuestas"></div>

<input type="button" value="Aceptar" onclick="comprobar()">
	<script>
		var preguntas = [
		"Las grasas son malas para el organismo:",
		"El aceite de oliva tiene más calorías que otros aceites:",
		"El pan negro es más saludable que el blanco:",
		""

		];
		var respuestas = [
		["Las grasas son malas para el organismo, por lo tanto, para realizar una alimentación saludable","Las grasas son necesarias para el buen funcionamiento de nuetro metabolismo, sin embargo, es importante moderar el consumo de grasas."],
		["El acite de oliva contiene propiedades antioxidante y menos grasas nocivas, que son las grasas saturadas. por lo tanto, tiene menos calorias","Si bien el aceite de oliva contiene propiedades antioxidantes y menos grasas nocivas, que son las grasas saturadas, la cantidad de calorias es igual que otro aceite."],
		["Que el pan sea más oscuro no equivale a que contenga más fibra.Los estudios revelan que el contenido calorico de ambos tipos de pan es practiamente idéntico","El pan negro contiene más fibra que el pan blanco. Por lo tanto, el primer tipo de pan es mas saludable que el blanco."]

		];
jugar();

		var indicie_respuesta_correcta;

function jugar(){
			var indice_aleatorio = Math.floor(Math.random()*preguntas.length);


		var respuestas_posibles = respuestas[indice_aleatorio];


		var posiciones = [0,1,2,3];
		var respuestas_reordenadas = [];

		var ya_se_metio = false;
		for(i in respuestas_posibles){
			var posicion_aleatoria = Math.floor(Math.random()*posiciones.length);
			if(posicion_aleatoria==0 && ya_se_metio == false){
				indicie_respuesta_correcta =i;
				ya_se_metio = true;
			}
			respuestas_reordenadas[i] = respuestas_posibles[posiciones[posicion_aleatoria]];
			posiciones.splice(posicion_aleatoria, 1);
		}

		var txt_respuestas="";
		for(i in respuestas_reordenadas){
			txt_respuestas += '<input type="radio" name="pp" value="'+i+'"><label>'+respuestas_reordenadas[i]+'</label><br>';
		}

		document.getElementById("respuestas").innerHTML = txt_respuestas;
		document.getElementById("pregunta").innerHTML = preguntas[indice_aleatorio];

}
function comprobar(){
	var respuesta = $("input[type=radio]:checked").val();

	//alert(respuesta);
	//alert(indicie_respuesta_correcta);
	if(respuesta ==indicie_respuesta_correcta){
		alert("VERDADERO!!!");
	}else{
		alert("FALSO ");
	}
	jugar();
}
	</script>

</body>
</html>
