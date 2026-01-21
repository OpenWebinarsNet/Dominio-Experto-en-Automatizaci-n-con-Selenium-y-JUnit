A través del reporting con herramientas de terceros, como Allure, podemos enriquecer nuestros informes sustancialmente.
En esta herramienta encontramos algunas etiquetas para detallar mucho más nuestros test:

@Epic -> Funcionalidad a nivel "macro", el gran bloque que alberga, el módulo.
Ejemplo: Login Tests
 - Identifica todas las pruebas relacionadas con el Login en el sistema.
 - @Epic("Épica Login tests")

@Feature -> Subconjunto funcional de lo que estamos probando dentro de la Epic.
Ejemplo: Tests sobre Login inválidos
 - Identifica todas las pruebas relacionadas con la realización de Login inválidos.
 - @Feature("Login inválidos")
 
@Story -> Caso de uso de un flujo específico. Podemos vincularla con la historia de usuario
Ejemplo: Test - Login con usuario y password inválidas
- Identifica el Test que realiza esta operativa
- @Story("Usuario intenta realizar login en el sistema con usuario y password inválidos")

@Description -> Descripción en detalle de lo que hace el test.
Ejemplo: Usuario realiza login con usuario "usuario_invalido" y password "password_invalida"
- @Description("Login inválido con usuario 'usuario_invalido' y password 'password_invalida' ")

