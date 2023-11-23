**Descripción:**
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente:
![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/b9d446cb-05ac-4413-8e76-2867d5aca230)

En donde:
  ̄x  corresponde  ̄x  a: ![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/6a0f6db5-0631-4ca7-9ea1-389b82b9a973)

Un ejemplo de aproximación es el siguiente:
![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/75c91f74-0a4c-44ad-8cff-c0a570db59ee)
Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:
-----------CODIGO---------
def Integral(f: Double => Double,a: Double, b: Double): Double = {
  val x_ = (a + b) / 2
  val res = (b - a) * (f(a) + 4 * f(x_) + f(b)) / 6
  res
}

**1. El tipo de dato que devolverá la función _integracion_**
f representa la funcion que se esta integrando, por eso recibe un double y devuelve otro double
**2. ¿Cuáles son los parámetros que recibe la **función**?**
La funcion ,a y b  que representan los limites
**2. Aproxima el valor de las siguientes integrales definidas usando la función**
**integracion creada en el paso 1**

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/ea4a2866-30ad-4af9-9d02-da404789cf77)

def function1(x: Double): Double = (-x * x) + (8 * x) - 12
val valorEsperado1 = 7.33
val valorObtenido1 = Integral(function1, 3, 5)
val error1 = calcularError(valorEsperado1, valorObtenido1)

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/9920eb85-f640-4fc2-811b-369e1457e27a)

def function2(x: Double): Double = 3 * (x*x)
val valorEsperado2 = 8.0
val valorObtenido2 =Integral(function2, 0, 2)
val error2 = calcularError(valorEsperado2, valorObtenido2)

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/14fc3dd0-3899-4beb-b920-2d6a8fbe48cf)

def function3(x: Double): Double = x + 2 * x * x - (math.pow(x,3)) + 5 * Math.pow(x, 4)
val valorEsperado3 = 3.333
val valorObtenido3 = Integral(function3, -1, 1)
val error3 = calcularError(valorEsperado3, valorObtenido3)

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/76365072-9081-42d5-a8d0-7c5d5d0a64c5)

def function4(x: Double): Double = {
  val p1 = 2 * x + 1 // Numerador
  val p2 = Math.pow(x, 2) + x // Denominador
  val result = p1 / p2
  result
}
val valorEsperado4 = 1.09861
val valorObtenido4 =Integral(function4, 1, 2)
val error4 = calcularError(valorEsperado4, valorObtenido4)

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/bde69cfd-fac9-4062-815b-921b9b010155)

def function5(x: Double): Double = Math.pow(2.71828, x)
val valorEsperado5 = 1.71828
val valorObtenido5 = Integral(function5, 0, 1)
val error5 = calcularError(valorEsperado5, valorObtenido5)

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/f83789b2-780a-49ea-873f-ac4d07fe8fdf)

def function6(x: Double): Double = 1 / (math.sqrt(x - 1))
val valorEsperado6 = 0.828427
val valorObtenido6 = Integral(function6, 2, 3)
val error6 =calcularError(valorEsperado6, valorObtenido6)

![image](https://github.com/CristinaFeijoo/ConsultaPRFR/assets/115591738/a8846454-fccf-4249-b4ac-e74e46c51a49)

def function7(x: Double): Double = {
  val denominador = 1 + Math.pow(x, 2)
  val result = 1 / denominador
  result
}
val valorEsperado7 = 0.785398
val valorObtenido7 = Integral(function7, 0, 1)
val error7 =calcularError(valorEsperado7, valorObtenido7)

**---------Se presentan todos los ejercicios con su error de aproximación----------**
println("Error Ejercicio 1:  "+error1)
println("Error  Ejercicio 2: "+error2)
println("Error  Ejercicio 3: "+error3)
println("Error  Ejercicio 4: "+error4)
println("Error  Ejercicio 5: "+error5)
println("Error  Ejercicio 6: "+error6)
println("Error  Ejercicio 7: "+error7)


