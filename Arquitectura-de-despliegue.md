Arquitectura adoptada: monolito en capas basado
en ABP Application (Layered)

# Único Backend desplegable, un repositorio, y un Pipeline
# Separación lógica entre Presentación, Aplicación, Dominio e Infraestructura.
# Aplicación: coordina casos de uso.
# Dominio: contiene el modelo y las reglas.
# EntityFrameworkCore resuelve persistencia.
# HttpApi/Host expone la API.
# Angular implementa la interfaz.
- No se utilizan microservicios ni módulos desplegables de manera independiente.
- Ventaja principal: menor complejidad para desarrollar, probar y desplegar durante la cursada
- Riesgo principal: acoplamiento interno si no se respetan las responsabilidades de cada capa.