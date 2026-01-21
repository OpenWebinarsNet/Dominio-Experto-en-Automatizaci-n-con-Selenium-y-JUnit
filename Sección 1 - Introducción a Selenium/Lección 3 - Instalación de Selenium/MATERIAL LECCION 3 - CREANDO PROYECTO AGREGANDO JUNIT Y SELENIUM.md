
- Al crear el proyecto Maven podemos saltar la elección de Arquetipo Maven seleccionando la casilla "Create simple project". Sólo necesitaremos cumplimentar las casillas:
	- Group ID
	- Artifact ID
	- Name

- A continuación, cumplimentaremos nuestro pom.xml con la siguiente información:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>SeleniumJUnitProject</groupId>
  <artifactId>SeleniumJUnitProject</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <name>Selenium JUnit Project</name>
  
<!-- Aquí declaramos las PROPIEDADES que queremos setear en el proyecto
Principalmente lo usaremos para el versionado de las dependencias-->  
  <properties>
	<maven.compiler.source>21</maven.compiler.source>
	<maven.compiler.target>21</maven.compiler.target>
	<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
	<junit.jupiter.version>5.11.0</junit.jupiter.version>
	<logback.version>1.5.6</logback.version> 
	<selenium.java.version>4.35.0</selenium.java.version>
  </properties>

<dependencies>

	<!-- Dependencia de Appium (Wrapper de Selenium) -->
	<dependency>
		<groupId>org.seleniumhq.selenium</groupId>
		<artifactId>selenium-java</artifactId>
		<version>${selenium.java.version}</version>
	</dependency>

	<dependency>
		<groupId>org.junit.jupiter</groupId>
		<artifactId>junit-jupiter</artifactId>
		<version>${junit.jupiter.version}</version>
		<scope>test</scope>
	</dependency>         

	<!-- Dependencia para utilizar Logger dentro de nuestras clases -->
	<dependency>
		<groupId>ch.qos.logback</groupId>
		<artifactId>logback-classic</artifactId>
		<version>${logback.version}</version>
	</dependency>

	<!-- Esta dependencia no es necesaria para JUnit, únicamente para el Report con Allure -->
	<dependency>
		<groupId>io.qameta.allure</groupId>			
		<artifactId>allure-junit5</artifactId>			
		<version>2.27.0</version>			
		<scope>test</scope>		
	</dependency>
	
</dependencies>
	
	<build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.0</version>
                <configuration>
                	<useModulePath>false</useModulePath>
                </configuration>
            </plugin>
           
           <plugin>
		      <groupId>org.apache.maven.plugins</groupId>
		      <artifactId>maven-surefire-report-plugin</artifactId>
		      <version>3.2.5</version>
		      <configuration>
		        <outputName>junit-report</outputName>
		      </configuration>
		    </plugin>      
		    
		     <plugin>
				<groupId>io.qameta.allure</groupId>
				<artifactId>allure-maven</artifactId>
				<version>2.16.1</version>
				<configuration>
					<reportVersion>2.27.0</reportVersion>
				</configuration>
			</plugin>
		          
        </plugins>
    </build>
  
</project>
```