La Regla de **1/3 de Simpson** es un método de integración numérica que aproxima una integral definida reemplazando la función original por una parábola que pasa por tres puntos del intervalo. Esto permite estimar el área bajo la curva con buena precisión.

**1. El tipo de dato que devolverá la función integración**
Se espera un dato de tipo double, para lograr mayor precisión de 3 decimales o más.

**2. ¿Cuáles son los parámetros que recibe la función?**
La función va a recibir el índice a (limite superior) y  b (limite inferior) y la ( función f(x) -> orden superior )

FORMULA DE INTEGRACION ->

<img width="788" height="162" alt="Captura de pantalla 2025-11-27 013400" src="https://github.com/user-attachments/assets/b51499b5-3fcf-42e1-bb34-2554f84dcdc3" />


CODIGO EN SCALA 


FUNCION INTEGRACION ->
integracion(f, a, b): aplica la fórmula de Simpson para una función cualquiera.

<img width="445" height="125" alt="image" src="https://github.com/user-attachments/assets/c8a10eb1-754e-4fa4-b275-c0b020fdb66e" />

FUNCION PARA CALCULAR ERROR ->
errorAbs(exacto, aprox): calcula el error absoluto entre el valor real y el aproximado

<img width="425" height="60" alt="image" src="https://github.com/user-attachments/assets/08a25411-bf44-4f89-808a-91d8428d37c4" />

MAIN (Valores, funcione, presentación) -> 

<img width="620" height="613" alt="image" src="https://github.com/user-attachments/assets/fec67dbf-98d9-43a2-beb0-c0a471a39b9b" />

SALIDA -> 

<img width="596" height="117" alt="image" src="https://github.com/user-attachments/assets/aefbf197-cbb8-4add-99d4-0345aa4cbf4f" />


**CONCLUSION**

La implementación en Scala permitió aplicar correctamente la Regla de 1/3 de Simpson para aproximar integrales definidas. Se comprobó que la aproximación es bastante precisa al compararla con el valor exacto mediante el error absoluto. Este ejercicio demuestra la utilidad del método para integrar funciones que no pueden resolverse simbólicamente de forma sencilla.

