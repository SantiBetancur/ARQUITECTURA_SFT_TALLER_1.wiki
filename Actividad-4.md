# Patrones de Django aplicados a la arquitectura.

## 1. Normalización de modelos 

Identificamos que algunos de los modelos del proyecto original tenían ciertos puntos de mejora en términos de rendimiento y usabilidad dentro del sistema ya que no estaban normalizados.

### Community_main_page View Models: 

El primer modelo que intervenimos fue el que maneja los productos (products) y la lista de favoritos (ProductUser):

<img width="1044" height="432" alt="Captura de pantalla 2025-10-02 203920" src="https://github.com/user-attachments/assets/b87c7d0e-ce4b-4a3a-a7bf-44a5c96f08ec" />

En este caso en particular habían bastantes detalles a mejorar así como seguir el patrón de nombramiento de modelos (products -> Product), también fue necesario normalizar el modelo para volverlo más legible en la relaciones y en los campos, para asegurar que las claves no primarias dependieran exclusivamente de una sola primary key.

<img width="864" height="790" alt="image" src="https://github.com/user-attachments/assets/677a225e-e7e6-4870-a40b-b411076a621b" />


**Mejoras implementadas con la normalización:**

> * Se eliminaron campos repetitivos y datos calculados almacenados
> * Todas las claves no primarias dependen completamente de la clave primaria
> * Se eliminaron dependencias transitivas
> * Mejor rendimiento: Las consultas serán más eficientes
> * Integridad de datos: Constraints apropiados (unique_together)
> * Flexibilidad: Fácil agregar nuevas funcionalidades


