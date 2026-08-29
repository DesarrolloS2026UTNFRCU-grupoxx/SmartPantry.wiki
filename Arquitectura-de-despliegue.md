Arquitectura adoptada: monolito en capas basado
en ABP Application (Layered)

# Características
## Único Backend desplegable, un repositorio, y un Pipeline

## Separación lógica entre Presentación, Aplicación, Dominio e Infraestructura.

## Aplicación
Coordina casos de uso.
Application Service coordina repositories e integración
Confirma las unidades de trabajo

## Dominio
Contiene el modelo y las reglas.
Domain Service Opera con los objetos del dominio.

## EntityFrameworkCore 
Resuelve persistencia.Implementea los repositories.

## HttpApi/Host
Expone la API.

## Angular
Implementa la interfaz.Presenta las vistas y formularios.

---
- No se utilizan microservicios ni módulos desplegables de manera independiente.
- Ventaja principal: menor complejidad para desarrollar, probar y desplegar durante la cursada
- Riesgo principal: acoplamiento interno si no se respetan las responsabilidades de cada capa.