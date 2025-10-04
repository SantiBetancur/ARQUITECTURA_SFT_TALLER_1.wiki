# Patrones de Django aplicados a la arquitectura.
## 1. Normalización de modelos 
Identificamos que algunos de los modelos del proyecto original tenían ciertos puntos de mejora en términos de rendimiento y usabilidad dentro del sistema ya que no estaban normalizados.

### Community_main_page App Models: 
El primer modelo que intervenimos fue el que maneja los productos (products) y la lista de favoritos (ProductUser):
<img width="1044" height="432" alt="Captura de pantalla 2025-10-02 203920" src="https://github.com/user-attachments/assets/b87c7d0e-ce4b-4a3a-a7bf-44a5c96f08ec" />
En este caso en particular habían bastantes detalles a mejorar así como seguir el patrón de nombramiento de modelos (products -> Product), también fue necesario normalizar el modelo para volverlo más legible en la relaciones y en los campos, para asegurar que las claves no primarias dependieran exclusivamente de una sola primary key.
<img width="864" height="790" alt="image" src="https://github.com/user-attachments/assets/677a225e-e7e6-4870-a40b-b411076a621b" />
#### **Mejoras implementadas con la normalización:**
> * Se eliminaron campos repetitivos y datos calculados almacenados
> * Todas las claves no primarias dependen completamente de la clave primaria
> * Se eliminaron dependencias transitivas
> * Mejor rendimiento: Las consultas serán más eficientes
> * Integridad de datos: Constraints apropiados (unique_together)
> * Flexibilidad: Fácil agregar nuevas funcionalidades

### CommunityPage App Models:

Se intervino el modelo que gestiona las comunidades "communities" ya que también presenta varios puntos de mejora como lo son:

> * Nombramiento del modelo
> * Campos calculados de manera ineficiente (sellers_count, products_count)
> * Relaciones ambiguas entre vendedores y comunidades.

<img width="585" height="248" alt="image" src="https://github.com/user-attachments/assets/3950ebb4-2022-4c96-bb62-1791feb98cb7" />

Estos modelos también sufrieron una normalización ya que habían bastantes puntos de mejora, como agregar parámetros para calcular la cantidad de vendedores y comunidades o mejorar las relaciones entre los modelos.
<img width="611" height="643" alt="image" src="https://github.com/user-attachments/assets/91f7e76a-d382-47a6-8afd-3683f19a09b4" />

#### **Mejoras implementadas con la normalización**

Se corrigieron los problemas antes mencionados, creando métodos para pre-calcular valores en seller_count y products_count, así como la creación de otro modelo "CommunitySeller" para normalizar la relación entre vendedores y comunidades.

***

