* **EntityFrameworkCore**: objet-relational mapper (O/RM)
* **iPantryAppService**: interfaz para que la aplicación interactúe con HttpApi/Host
* **iPantryDomainService**:interfaz para interactuar con el dominio.
* **iOpenFoodFactsAPI**: interfaz para interactuar con la API de OpenFoodFacts.
* **iProductRepository**:  repositorio de Product para interactuar con su base de datos.
* **iUserRepository**:  repositorio de User para interactuar con su base de datos.
* **iPantryRepository**: repositorio de Pantry para interactuar con su base de datos.
* **OpenFoodFacts**: base de datos abierta sobre distintos alimentos.
* **Nutritional Profile**: objeto que almacena los ingredientes y puntajes nutricionales de un producto.
* **FoodPreferences**: entidad que lista los alérgenos e ingredientes no deseados del usuario.
* **FoodAlertManager**: servicio que alerta al usuario cuando un producto contiene elementos presentes en FoodPreferences.