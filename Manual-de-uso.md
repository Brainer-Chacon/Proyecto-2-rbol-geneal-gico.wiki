# **Manual de uso**

El objetivo de esta sección de la wiki es ofrecer un manual de uso sobre cómo utilizar el programa. La explicación se presentará paso a paso, utilizando imágenes para que el usuario pueda comprenderlo de forma clara y sencilla.

### **1. Como agregar una persona**

Para agregar una nueva persona en el programa del árbol genealógico, es necesario ingresar la información solicitada en el siguiente apartado.

<img width="415" height="576" alt="image" src="https://github.com/user-attachments/assets/2512774c-44f3-4c2d-a597-e8808cdf175e" />

Tome en cuenta que para la mayoria de datos como cedula, nombre y imagen solamente tomara escribirlos directamente para poder ingresarlos, pero en casos especificos como para la fecha, coordenadas y edad, hay que ingresar los datos de manera correctas según lo pida el sistema.

Cabe aclarar que, para el caso de ingresar la imagen, primero se deberá cargar el archivo en la carpeta Resources y luego escribir el nombre del archivo en el apartado correspondiente. Solo se aceptan imágenes en formato .jpg y .png, no es necesario escribir el nombre de la imagen y ponerle .jpg o .png al final.

Por otro lado en la seccion de **hijo de:** se debe de colocar el nombre del nodo al cual este nodo es hijo de, en caso de no tener padre, se le puede colocar null.

Para la **edad** se debe de ingresar como un numero entero, en caso de usar cualquier otra forma se devolvera un mensaje de error por la consola.

Un ejemplo de error es el siguiente.

<img width="369" height="91" alt="Screenshot 2025-11-19 120920" src="https://github.com/user-attachments/assets/da3ac953-9cd6-4d6f-892d-129a6e3bdd0f" />

Para ingresar tanto las **coordenadas** se debera de escribir dentro del apartado de la siguiente manera, se escribe un numero y seguido de este una coma, para despues ingresar el siguiente numero. Para las coordenadas solo se requeriran dos numeros, en caso de ingresar más o menos de lo solicitado se devolvera un mensaje de error correspondiente.

En el caso de la **fecha** se requeriran tres numeros, dia, mes y año, estos solo pueden ir divididos por - o /, en caso de usar otra forma de separación, o colocar un digito mayor de lo permitido, se devolvera un mensaje de error correspondiente.

En esta imagen se puede ver un ejemplo de los datos ingresados correctamente.

<img width="345" height="577" alt="image" src="https://github.com/user-attachments/assets/fafa1e0b-faf1-43d1-a55f-72c10e9c8656" />

Ya teniendo agregado todos los datos necesarios solo se debera presionar el boton agregar logrando de esta manera crear un nuevo nodo que sera parte de tu arbol genealógico.

**FALTA IMAGEN DE PERSONA CREADA**

### **2. Formar un arbol genealogico**

Para formar un arbol genealogico se debe de agregar otros familiares, esto se agregan siguiendo el mismo proceso mostrado en el anterior paso donde se van creando paso por paso nuevos miembros de la familia, para crear nodos padre o hijo es necesario agregar el nombre del nodo padre al que el nodo hijo pertenece dentro de esta sección.

<img width="227" height="69" alt="image" src="https://github.com/user-attachments/assets/215d01e7-d079-462a-a759-5e128cee2ff0" />

Ingresando ahi el nombre el programa permite acomodar los nodos hijo indicando con una linea eso nodos hijos pertenecen a ese nodo padre y ordenandolos automaticamente.

En esta imagen podemos observar un ejemplo de como se puede observar un arbol genealogico formado con los datos correctamente ingresados.

**imagen**

### **3. Observar estadisticas**

Para observar estadisticas simplemente se debe dede de presionar el boton estadisticas, el cual se encuentra en la parte de arriba a la derecha.

<img width="213" height="51" alt="GUI STATBOT" src="https://github.com/user-attachments/assets/43e639ea-6df8-4660-b96b-a29810e8b1f3" />

Habiendo hecho esto simplemente se ingresa a este apartado y puede observar diferentes estadisticas relacionadas con la distancia que tiene cada nodo familiar entre cada uno.

En la siguiente imagen se puede observar un ejemplo del programa funcionando.

<img width="1043" height="564" alt="image" src="https://github.com/user-attachments/assets/91d84610-77fc-4693-8859-b531fa780399" />

En caso de intentar entrar a esta sección sin haber llenado el arbol con mas de dos personas, el programa se vera de la siguiente manera.

<img width="1037" height="564" alt="image" src="https://github.com/user-attachments/assets/a17c7963-14f8-419b-9ee9-fd06cd3475a6" />


### **4. Observar ubicación en el mapa**

Para observar el mapa simplemente se debe dede de presionar el boton mapa, el cual se encuentra en la parte de arriba a la derecha.

<img width="211" height="50" alt="GUI botmapa" src="https://github.com/user-attachments/assets/439a144d-dee5-4987-880a-b58a0f8ad084" />

Habiendo hecho esto simplemente se ingresa a este apartado y puede observar la ubicación en un mapa mundi de cada miembro del arbol genealógico.

<img width="1043" height="575" alt="image" src="https://github.com/user-attachments/assets/ffb9bfc1-ee26-4570-9b43-b4d844bc9230" />

Al presionar cualquiera de los íconos de persona, se mostrará una línea que lo conecta con sus familiares, junto con un texto que indica la distancia en kilómetros entre esa persona y los demás miembros de su familia. En caso de querer ocultar estas líneas, simplemente vuelva a presionar el mismo nodo y estas se eliminarán.

En esta imagen se puede ver un ejemplo de esto.

<img width="1052" height="579" alt="image" src="https://github.com/user-attachments/assets/184079ff-a50b-4d44-93b0-83f9affccfec" />


