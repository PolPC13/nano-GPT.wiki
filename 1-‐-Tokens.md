# Explicar tokenización y cual seleccionamos para el modelo. 
onvertimos el texto en números, en tokens, y ahora tenemos secuencias como [23, 41, 38, 5] para representar "Hola".



Tokenización a Nivel de Carácter (Character-Level)

Para preparar nuestro dataset catalan_medieval_train.txt para el entrenamiento del modelo, hemos optado por una tokenización a nivel de carácter (character-level).

¿Qué es y por qué usarla? 💡

Este es el método de tokenización más fundamental. Simplemente, cada carácter individual del texto se convierte en un token. Esto incluye letras, números, signos de puntuación, espacios e incluso saltos de línea.

Por ejemplo, la frase MOT DEU se tokenizaría como los siguientes 7 tokens: 'M', 'O', 'T', ' ', 'D', 'E', 'U'.

Hemos elegido este método por tres razones principales:

Simplicidad Máxima: A diferencia de otros métodos como BPE, no requiere un "entrenamiento" previo del tokenizador. El vocabulario se crea de forma directa contando todos los caracteres únicos que existen en el dataset.

Cero Palabras Desconocidas (100% Robusto): Es imposible que el modelo encuentre un "token" que no conozca, ya que el vocabulario incluye todos los caracteres posibles del texto. Esto es especialmente útil para lenguas históricas como el catalán medieval, que contienen variaciones ortográficas y palabras que no existen en vocabularios modernos.

Ideal para Empezar: Es el enfoque que utiliza el propio nanoGPT en sus tutoriales base (como con el dataset de Shakespeare). Es fácil de implementar y proporciona una base sólida para el aprendizaje del modelo.

La principal desventaja es que las secuencias de tokens son más largas, lo que puede requerir más recursos computacionales, pero para un dataset de este tamaño es perfectamente manejable.