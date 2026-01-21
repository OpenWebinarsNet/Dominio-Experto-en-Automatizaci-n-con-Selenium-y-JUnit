URLs de Consulta:
- Web práctica para Drag and Drop:
	- https://www.globalsqa.com/demo-site/draganddrop/


Es importante recalcar una vez más acerca de la diferencia de funcionalidades entre el uso de Actions y "acciones de los propios elementos".
Aunque lo comentamos durante la lección en vídeo, animo a realizar pruebas sobre los comportamientos que pueden replicar nuestros scripts cuando utilizamos Actions sobre un elemento y las acciones propias del elemento.
Recordad que Actions es un mero autómata que realizará "click" acciones sobre las coordenadas, indistintamente a la concatenación de acciones que eso conlleve. A diferencia de éste, el "click()" al que llamamos desde un método, esperará a que esas "consecuencias" (que pueden ser desde la carga de la siguiente página, hasta que se complete el redireccionamiento que pueda conllevar la navegación del envío de un formulario).
Por tanto, es recomendable usar "click()" desde un elemento, si nuestra intención es continuar un flujo de navegación, y reservar el uso de Actions a las acciones que necesitemos realizar SOBRE la página en cuestión (como podría ser el propio Drag And Drop).