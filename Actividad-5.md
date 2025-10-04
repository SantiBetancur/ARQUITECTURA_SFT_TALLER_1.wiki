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

## Community_main_page Views
**View antes de aplicar el patrón:**

Esta view presentaba ciertos problemas no sólo por no implementar el patrón, si que además era ineficiente en la gestión del context para la template y en las queries de búsqueda.

`
def home(request):
    context = {}

    products_queryset = Product.objects.all()
    search_query = request.GET.get("search")

    #Search by product attrs
    if search_query:
       
            # Si el valor de búsqueda no es un número, busca coincidencias parciales en los campos 'name' y 'description'
            products_queryset = Product.objects.filter(
                Q(name__icontains=search_query) |
                Q(price__icontains=search_query)
            )

   
    #Pagination of the products queryset
    queryset_paginator =   Paginator(products_queryset, 9)
    page_number = request.GET.get('page')
    page_obj = queryset_paginator.get_page(page_number)
    context['page_obj'] = page_obj

    user = get_user(request)
    user_instance = None
    seller_instance = None
    if user.is_authenticated:
        user_instance = User.objects.get(id = user.id)
        context['session_user'] = user_instance.username
        is_seller = Seller.objects.filter(user_info = user_instance).exists()
        context['is_seller'] = is_seller
        
        if is_seller:
            seller_instance = Seller.objects.filter(user_info = user_instance).first()
            context['seller_id'] = seller_instance.id
            context['seller_name'] = seller_instance.name
    return render(request, "home.html", context)

`
**View implementada con el patrón de diseño:**
La view ahora se presenta más legible y escalable debido principalemente al correcto manejo del context y renderizado automático de las templates, adicionalmente corregimos los problemas de ineficiencia.

`
class HomeView(TemplateView):
    template_name = 'home.html'
    paginate_by = 9
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        request = self.request
        
        # Get the search query
        search_query = request.GET.get("search")
        products_queryset = Product.objects.all()
        
        if search_query:
            products_queryset = products_queryset.filter(
                Q(name__icontains=search_query) |
                Q(price__icontains=search_query)
            )
        
        # Pagination
        paginator = Paginator(products_queryset, self.paginate_by)
        page_number = request.GET.get('page')
        context['page_obj'] = paginator.get_page(page_number)
        
        # Authenticated user
        user = request.user  
        
        if user.is_authenticated:
            context['session_user'] = user.username
              
            try:
                seller = Seller.objects.select_related('user_info').get(user_info=user)
                context['is_seller'] = True
                context['seller_id'] = seller.id
                context['seller_name'] = seller.name
            except Seller.DoesNotExist:
                context['is_seller'] = False
        
        return context
`


