###Clase LUDescomposicion
* Variables 
    *double[][] LU;
    * int pibote2;
* Métodos
    * LUPSOLVE(Matriz temp)	
    * LUDescomposicion(Matriz A)

###Clase Matriz
* Variables
   - double [][] Matriz A;
   - double [][] Matriz temp;
   - int pibote;

* Métodos
    - Matriz obtenerL()
    - Matriz obtenerU()
    - Matriz ObtenerPibote()

###Clase Entorno Visual
* Variables
    - Jframe Ventana
    - Jpanel Panel
    - Jbutton (Botón Generar, botón Continuar, botón corregir, botón resolver, botón guardar)
    - cantidad Textfield dependiendo de la cantidad de ecuaciones
    - Jlabel para poner textos que se necesiten
* Métodos
    - mostrarPasos()
    - ActionListener() para los botones
    - ActionListener() para los Textfield
    - getKeyChar() para validar los Textfield