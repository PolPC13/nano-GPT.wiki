# Explicar tokenización y cual seleccionamos para el modelo. 
...Este proceso de conversión se llama tokenización.
Tokenización del Dataset
Para preparar nuestro dataset catalan_medieval_train.txt para el entrenamiento del modelo, hemos optado por una tokenización de subpalabras mediante el algoritmo Byte-Pair Encoding (BPE).

¿Qué es y por qué usar BPE? 💡

Imagina que en lugar de tener un diccionario con todas las palabras completas del catalán medieval (lo que sería un vocabulario enorme), tenemos un conjunto de "bloques de construcción" o sílabas frecuentes. BPE analiza todo el texto y aprende cuáles son estos bloques más comunes.

Por ejemplo, podría aprender que "ció", "ment", "es", "en" son fragmentos muy frecuentes. Luego, una palabra como "corruscacions" podría descomponerse en ['corrusca', 'cions'].

Hemos elegido este método por tres razones clave:

Maneja Vocabulario Histórico y Raro: No necesitamos un tokenizador pre-existente para el catalán medieval. El algoritmo aprende las subpalabras directamente de nuestro propio dataset, adaptándose perfectamente a su ortografía y morfología únicas.

Evita el Problema de Palabras Desconocidas: Si el modelo se encuentra con una palabra que nunca ha visto, en lugar de fallar, puede construirla a partir de las subpalabras que ya conoce. Esto lo hace mucho más robusto.

Es el Estándar para Modelos GPT: Los modelos de la familia GPT (incluyendo nano-GPT) están diseñados para funcionar de manera óptima con este tipo de tokenización. Es más eficiente que tokenizar por caracteres y más flexible que hacerlo por palabras completas.

Consideración Clave: Tokens Especiales

Nuestra estructura de datos utiliza tokens especiales: <MOT>, <DEF>, <EX> y <END>. Es fundamental que el tokenizador los trate como unidades únicas e indivisibles. No queremos que <MOT> se divida en < , M, O, T, >.

Por lo tanto, al entrenar nuestro tokenizador BPE, los configuraremos como "tokens especiales" para preservar la estructura que hemos definido.