# Ahorcado
un juego sencillo de C#

## docs: identificar violaciones SOLID en Juego.cs

1. Violacion del Principio de Responsabilidad Única
	El problema es que la clase Juego hace muchas cosa

2. Violación del Principio de Abierto/Cerrado(OCP)
	El problema aqui es que si quiero cambiar la forma en la que se eligen las palabras, tengo que modificar el código interno de la clase Juego

3. Violación del Principio de Inversion de Dependencias(DIP)
	El problema es que la clase juego depende de implementaciones concretas en lugar de abstracciones

4. Violación del Principio de Segregación de Interfaces(ISP)
	Aunque aqui no se usen interfaces, la logica de entrada y la de salida estan mezcladas en un solo flujo
