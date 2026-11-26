## Asignatura: Soluciona problemas de Visión Artificial
## Especialidad: Inteligencia Artificial
## Submódulo 3: Soluciona problemas de Visión Artificial
## Semestre: Tercer semestre de preparatoria
## IDE: Visual Studio Code
## Lenguaje: Python
## Librerías: OpenCV, NumPy, Matplotlib y Scikit-image
## Carpeta de trabajo: u3-p7-proce-img-img-0019
# Jesus Arriaga 0019 
##  Ejemplo 1: Cargar la imagen y visualizar su espectro
![alt text](image-1.png)
![alt text](image.png)
## Ejemplo 2: Aplicar el filtro Sobel X en el dominio de la frecuencia
![alt text](image-2.png)
![alt text](image-5.png)
## Ejemplo 3: Aplicar el filtro Sobel Y en el dominio de la frecuencia
![alt text](image-3.png)
![alt text](image-6.png)
## jemplo 4: Calcular la magnitud del gradiente y comparar
![alt text](image-4.png)
![alt text](image-7.png)
# Resultados generados automáticamente
![alt text](image-8.png)

##  Conclusión de la práctica
- El procesamiento de imágenes en el dominio de la frecuencia demuestra que una operación compleja como la detección de bordes puede realizarse mediante una simple multiplicación de matrices (gracias al Teorema de la Convolución), en lugar de recorrer píxel por píxel.

- Al combinar las respuestas direccionales de Sobel X y Sobel Y mediante la magnitud del gradiente, obtenemos una representación robusta de los contornos, un paso fundamental y obligatorio en cualquier sistema moderno de Visión Artificial (como el reconocimiento facial o los coches autónomos).