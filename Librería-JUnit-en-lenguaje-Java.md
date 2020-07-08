# Introducción
Cuando probamos un programa, lo ejecutamos con unos datos de entrada (casos de prueba) para verificar que el funcionamiento cumple los requisitos esperados. Definimos prueba unitaria como la prueba de uno de los módulos que componen un programa.
Los casos de prueba son clases o módulos que disponen de métodos para probar los métodos de una clase o módulo concreta/o. Así, para cada clase que quisiéramos probar definiríamos su correspondiente clase de caso de prueba. Mediante las suites podemos organizar los casos de prueba, de forma que cada suite agrupa los casos de prueba de módulos que están funcionalmente relacionados.

http://www.jtech.ua.es/j2ee/publico/lja-2012-13/sesion04-apuntes.html

# Métodos
A grandes rasgos, una clase de Test realizada para ser tratada por JUnit 4 tiene una estructura con 4 tipos de métodos:

* Método setUp: Asignamos valores iniciales a variables antes de la ejecución de cada test. Si solo queremos que se inicialicen al principio una vez, el método se debe llamar "setUpClass"
* Método tearDown: Es llamado después de cada test y puede servir para liberar recursos o similar. Igual que antes, si queremos que solo se llame al final de la ejecución de todos los test, se debe llamar "tearDownClass"
* Métodos Test: Contienen las pruebas concretas que vamos a realizar.
* Métodos auxiliares

http://www.juntadeandalucia.es/servicios/madeja/sites/default/files/historico/1.3.0/contenido-recurso-248.html
# Anotaciones mas utilizadas JUnit
* @Test: indica que el método que la contiene es un test: expected y timeout.
* @Before: ejecuta el método que la contiene justo antes de cada test.
* @After: ejecuta el método que la contiene justo después de cada test.
* @BeforeClass: ejecuta el método (estático) que la contiene justo antes del primer test.
* @AfterClass: ejecuta el método (estático) que la contiene justo después del último test.
* @Ignore: evita la ejecución del tests. No es muy recomendable su uso porque puede ocultar test fallidos. Si dudamos si el test debe estar o no, quizás borrarlo es la mejor de las decisiones.

https://blog.softtek.com/es/testing-unitario
