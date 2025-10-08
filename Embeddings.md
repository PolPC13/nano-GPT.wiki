# 2 - Embeddings

Aporta significado a los caracteres. "Casa" -> la asociamos al concepto de casa en nuestra mente, pero a nivel atómico la física no le estaria dando significado a la palabra. Con los embeddings, cojemos el texto, lo transformamos a tokens (una sequencia) y esta a un entendimiento enterno para nuestro modelo, en la capa de embeddigns. le damos significado a los numeros. 
Cómo lo hacemos? 
<img width="592" height="435" alt="image" src="https://github.com/user-attachments/assets/ce23c0cb-4eba-41b4-a50a-073e6b24d596" />
Attention Output. Vectores de significado. Las tablas de embeddings deben contener un tamaño del mismo tamaño que el vocabulario del dataset y luego las dimensiones para representar la riqueza (256).
Explicar positional encoding. porque la letra "a" en la palabra "casa" no esta representada por el mismo valor si luego aparece de nuevo en el texto? -> aplicando una suma a los vectores.
<img width="1018" height="661" alt="Captura de pantalla 2025-10-08 a las 17 04 59" src="https://github.com/user-attachments/assets/20b0cdf2-f478-40dd-bbb3-5b028ddda7ab" />

