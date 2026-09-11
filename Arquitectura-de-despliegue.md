# Arquitectura adoptada
Monolito en capas basado en ABP Application (Layered)

# Características
## Único Backend desplegable, un repositorio, y un Pipeline
Depende de un único motor que gestiona la lógica y el acceso a los datos de la aplicación, posee un repositorio donde se almacena el source code de la aplicación y un pipeline, que es una serie de etapas y procesos conectados para lograr una mayor eficiencia en el desarrollo.

## Separación lógica entre Presentación, Aplicación, Dominio e Infraestructura.
### Presentación
Es la parte que decide cómo entra la información al sistema y cómo sale. No decide qué hacer con esa información, solo la traduce de un formato a otro.

### Aplicación
- Coordina casos de uso. Es decir que determina lo que hace el sistema, no como lo muestra ni de donde saca los datos. 
- Application Service coordina repositories e integración
- Confirma las unidades de trabajo

### Dominio
Contiene el modelo y las reglas de negocio.
Domain Service Opera con los objetos del dominio.

### Infraestructura
Implementa las interfaces que pide la capa de aplicación, resolviendo el "cómo" concreto: base de datos, servicios externos, etc.

#### EntityFrameworkCore 
- Resuelve persistencia.
- Implementa los repositorios.

#### HttpApi/Host
- Expone la API.

#### Angular
Implementa la interfaz de usuario. Presenta las vistas y formularios.

## Uso de microservicios
No se utilizan microservicios ni módulos desplegables de manera independiente.

# Ventajas y Riesgos
## Ventajas
Menor complejidad para desarrollar, probar y desplegar durante la cursada
## Riesgos
Acoplamiento interno si no se respetan las responsabilidades de cada capa.


[Código del Diagrama de Componentes](https://www.plantuml.com/plantuml/uml/LT71IWCn483XUvuYzAI7HPfircjNrr91iBP7yH3IGOBTJ4YcbRwzqwI7U5h-V7EOOLUPRABJV1GEvuW10idFCNoVZZPzIPkbMxQo8OfZz0yRp5HPjJp6UFJEaiTGLRSwuMpz3VeMNW9vkgoJdU4Nqyyp9gXJffrwiXacc2nXhZgq-XuXh14FQ-levez2tDtBnRXzbJl8jBW-mlBwvlzDyq0XLMXh0wKBNxA7TFOE2kc6wXcjzetk86BsXEbIo9GLzXzlSah-3AakmPilkuvt0Vuu9OHJd5g0vjISFMSleB-bvZG23AVXD1qC0eRE3SL02L3TzTmLX0F_opy0)

![Diagrama de Componentes](https://cdn-0.plantuml.com/plantuml/png/LT71IWCn483XUvuYzAI7HPfircjNrr91iBP7yH3IGOBTJ4YcbRwzqwI7U5h-V7EOOLUPRABJV1GEvuW10idFCNoVZZPzIPkbMxQo8OfZz0yRp5HPjJp6UFJEaiTGLRSwuMpz3VeMNW9vkgoJdU4Nqyyp9gXJffrwiXacc2nXhZgq-XuXh14FQ-levez2tDtBnRXzbJl8jBW-mlBwvlzDyq0XLMXh0wKBNxA7TFOE2kc6wXcjzetk86BsXEbIo9GLzXzlSah-3AakmPilkuvt0Vuu9OHJd5g0vjISFMSleB-bvZG23AVXD1qC0eRE3SL02L0Tdxk2SE1V-GS0)

[Código del Diagrama de Despliegue](https://www.plantuml.com/plantuml/uml/JOyn2uD038Nt_8fmkmMhKoUrhNIoWcwbGzeB8jWxkJk5_lj6RQ4Pahptu0l9V20NfjU09_RZq7CtCHYh6IkQkIDj7P974s-csTy0fHfsSo_PAg8eMcVUrBlgtEBHEiOtvaKDTm1DWHxa6LMnT868OxrQiSc6LTUH3PRMQYpf6RvX2c1YeSjLFA2wj6tTA12nMCblIVyooDXeUUO3)

![Diagrama de Despliegue](https://cdn-0.plantuml.com/plantuml/png/JOyn2y9038Nt_8fmUuNQJavjnU9K2-qc3j4B8kX5xiw2_zxqgc269Eyz-4Ag4Cd7r-CEJYnZHnDVoOf72kZonNJh8w3Mm7wwQPP4bcLfraE_wdOZRiKplh5kUZW1M8fqfi1echahH1q99c6B1MiEJtROYbXiwHA_OGdWSgNhLToWsOzZFnXGCLl5Rod_iegTrGS-)
