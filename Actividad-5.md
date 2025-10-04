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

#### Modelos normalizados:

<img width="611" height="643" alt="image" src="https://github.com/user-attachments/assets/91f7e76a-d382-47a6-8afd-3683f19a09b4" />

#### **Mejoras implementadas con la normalización**

Se corrigieron los problemas antes mencionados, creando métodos para pre-calcular valores en seller_count y products_count, así como la creación de otro modelo "CommunitySeller" para normalizar la relación entre vendedores y comunidades.

***

## 2. Refactor de algunas Views para seguir un patrón Class-Based Views.
**Nota: por temas de tiempo no aplicamos esta refactorización a todas la views ya que el proyecto tiene ciertas views con bastantes líneas de código por lo que seleccionamos las views menos complejas para aplicar el patrón**

### Home View
**View antes de aplicar el patrón:**

Esta view presentaba ciertos problemas no sólo por no implementar el patrón, si que además era ineficiente en la gestión del context para la template y en las queries de búsqueda.

<img width="588" height="607" alt="image" src="https://github.com/user-attachments/assets/7466e40b-ed98-4f50-9ba8-bf61ff77f841" />

**View implementada con el patrón de diseño:**
La view ahora se presenta más legible y escalable debido principalemente al correcto manejo del context y renderizado automático de las templates, adicionalmente corregimos los problemas de ineficiencia.

<img width="658" height="659" alt="image" src="https://github.com/user-attachments/assets/9ab7a62a-1a96-4501-8a4a-f10d33336942" />

### ProductDetailView

Esta view también presentaba problemas de legibilidad, escalabilidad principalmente por el incorrecto manejo del context.
**Versión sin el patrón:**

<img width="975" height="647" alt="image" src="https://github.com/user-attachments/assets/6c32c75a-6960-4bc0-8ee7-85e9c2b1d2df" />

**Versión con el patrón:**

<img width="519" height="781" alt="image" src="https://github.com/user-attachments/assets/8aa77491-6590-4604-8318-a41685c42dfa" />
<img width="459" height="229" alt="image" src="https://github.com/user-attachments/assets/cd398503-ffb9-4cf6-b1bf-64c3d29e9821" />

# Mejoras conseguidas con la aplicación de los patrones en la arquitectura:

Las mejoras más evidentes fueron la legibilidad y escalabilidad del código debido a que el proyecto es de un tamaño considerable por lo que al tener bastantes funcionalidades se volvió necesario aplicar este tipo de patrones en la arquitectura para poder garantizar que otros desarrolladores puedan seguir agregándo funcionalidades en un futuro.

Por otro lado también pudimos observar una ligera mejora en el rendimiento general del sitio cuando accedíamos a las partes afectadas directamente por el refactoring, algo que será más evidente entre más llena esté la base de datos.



