URLs de Consulta:
 - https://docs.junit.org/current/user-guide/#writing-tests-annotations

Resumen de etiquetas:

@Test -> Define que ese método será un test.
##### Aplica a Suite
@BeforeAll -> Se ejecuta ANTES de toda la SUITE (clase) de tests
@AfterAll -> Se ejecuta DESPUÉS de toda la SUITE (clase) de tests
@TestMethodOrder -> Permite organizar el orden de ejecución de los tests.
##### Aplica a Test
@BeforeEach -> Se ejecuta ANTES de cada TEST (método)
@AfterEach -> Se ejecuta DESPUÉS de cada TEST (método)
@Order(num) -> Orden que tendrá en la ejecución
##### Aplica a Suites y Tests
@Disabled -> Deshabilita el test (o la suite completa) cuando se ejecute la suite (aparecerá como "Skipped" en el reporte)
@DisplayName("nombre") -> Asigna un nombre al test o suite para hacerlo legible en el reporte


Por tanto, aunque el orden de ejecución de los tests es aleatorio, el orden de etiquetas sería:

Suite1Test.java
Suite2Test.java

-- Comienzan la ejecución --
Suite2Test.java ->
	@BeforeAll
			@BeforeEach
					@Test(2)
			@AfterEach
			@BeforeEach
					@Test(3)
			@AfterEach
			@BeforeEach
					@Test(1)
			@AfterEach
	@AfterAll

Suite1Test.java ->
	@BeforeAll
			@BeforeEach
					@Test1
			@AfterEach
			@BeforeEach
					@Test3
			@AfterEach
			@BeforeEach
					@Test2
			@AfterEach
	@AfterAll
-- Fin de la ejecución --













