# Inversión de Dependencias

En este proyecto, se aplicó el Principio de Inversión de Dependencias (DIP) en las vistas de profile_page y profile_edit del módulo profile_page. El objetivo fue desacoplar las vistas de las implementaciones directas de los modelos de Django, creando repositorios abstractos que definen interfaces, y separando la lógica de acceso a datos de la lógica de presentación.

### Cambios realizados

Estos son los cambios realizados en el proyecto para la realización de la inversión de dependencias.

---

### Creación de repositories.py

Se crearon interfaces y sus implementaciones concretas para manejar las entidades de usuario, vendedor y productos favoritos:

```python
# profile_page/repositories.py
from abc import ABC, abstractmethod
from typing import List, Optional
from django.contrib.auth.models import User
from Sellerprofile.models import Seller
from community_main_page.models import products, ProductUser

# ==== USER REPOSITORY ====
class IUserRepository(ABC):
    @abstractmethod
    def get_by_id(self, user_id: int) -> Optional[User]:
        pass

    @abstractmethod
    def exists_by_username(self, username: str) -> bool:
        pass

class DjangoUserRepository(IUserRepository):
    def get_by_id(self, user_id: int) -> Optional[User]:
        try:
            return User.objects.get(id=user_id)
        except User.DoesNotExist:
            return None

    def exists_by_username(self, username: str) -> bool:
        return User.objects.filter(username=username).exists()

# ==== SELLER REPOSITORY ====
class ISellerRepository(ABC):
    @abstractmethod
    def is_seller(self, user: User) -> bool:
        pass

    @abstractmethod
    def get_by_user(self, user: User) -> Optional[Seller]:
        pass

class DjangoSellerRepository(ISellerRepository):
    def is_seller(self, user: User) -> bool:
        return Seller.objects.filter(user_info=user).exists()

    def get_by_user(self, user: User) -> Optional[Seller]:
        return Seller.objects.filter(user_info=user).first()

# ==== PRODUCT REPOSITORY ====
class IProductRepository(ABC):
    @abstractmethod
    def get_favorites_by_user(self, user: User) -> List[products]:
        pass

class DjangoProductRepository(IProductRepository):
    def get_favorites_by_user(self, user: User) -> List[products]:
        favorite_products = ProductUser.objects.filter(user_info=user)
        product_ids = [fav.product_info_id for fav in favorite_products]
        return products.objects.filter(pk__in=product_ids)
```


**Beneficio:**

- Separa la lógica de acceso a datos de la vista, permitiendo cambiar la implementación sin modificar la lógica de presentación.

---

### Creación de container.py

Se implementó un contenedor de dependencias utilizando la librería dependency-injector, centralizando la creación de repositorios:

```python
# profile_page/container.py
from dependency_injector import containers, providers
from profile_page.repositories import DjangoUserRepository, DjangoSellerRepository, DjangoProductRepository

class Container(containers.DeclarativeContainer):
    user_repo = providers.Factory(DjangoUserRepository)
    seller_repo = providers.Factory(DjangoSellerRepository)
    product_repo = providers.Factory(DjangoProductRepository)
```

**Beneficio:**

- Centraliza las dependencias del módulo.
  
- Permite cambiar implementaciones de forma global sin tocar las vistas.
  
- Facilita testing con mocks o fakes al inyectar repositorios diferentes.

--- 

### Modificación de views.py

Se refactorizaron las vistas profile_page y profile_edit para que reciban los repositorios como parámetros (inyección de dependencias). También se integró el contenedor para usar las implementaciones por defecto:

```python
# profile_page/views.py
from django.shortcuts import render, redirect
from django.contrib.auth import get_user
from django.core.paginator import Paginator
from .forms import UserForm
from .repositories import IUserRepository, ISellerRepository, IProductRepository
from .container import Container

user_repo: IUserRepository = Container.user_repo()
seller_repo: ISellerRepository = Container.seller_repo()
product_repo: IProductRepository = Container.product_repo()

def profile_page(
    request, 
    user_id: int,
    user_repo: IUserRepository = user_repo,
    seller_repo: ISellerRepository = seller_repo,
    product_repo: IProductRepository = product_repo
):
    user = user_repo.get_by_id(user_id)
    context = {}

    if not user:
        return redirect('/')

    if user.is_authenticated:
        context['user'] = user
        is_seller = seller_repo.is_seller(user)
        context['is_seller'] = is_seller

        if is_seller:
            seller_instance = seller_repo.get_by_user(user)
            if seller_instance:
                context['seller_id'] = seller_instance.id
                context['seller'] = seller_instance

    favorite_products_details = product_repo.get_favorites_by_user(user)
    queryset_paginator = Paginator(favorite_products_details, 3)
    page_number = request.GET.get('page')
    page_obj = queryset_paginator.get_page(page_number)

    context['page_obj'] = page_obj
    return render(request, 'profile_page.html', context)


def profile_edit(
    request,
    user_id: int,
    user_repo: IUserRepository = user_repo,
    seller_repo: ISellerRepository = seller_repo
):
    try:
        context = {}
        user = get_user(request)
        U_User = user_repo.get_by_id(user_id)

        if not U_User:
            return redirect('/')

        form = UserForm(initial={'username': U_User.username, 'email': U_User.email})
        is_seller = seller_repo.is_seller(user)

        if user.is_authenticated:
            context['session_user'] = user.username

        if request.method == 'POST':
            if 'delete' in request.POST:
                if is_seller:
                    context['form'] = form
                    context['form_error'] = "No puedes eliminar tu cuenta si te encuentras registrado como vendedor"
                    return render(request, 'profile_edit.html', context)
                else:
                    U_User.delete()
                    return redirect('/logout/')

            if request.POST['password'] == request.POST['password_confirmation']:
                if request.POST['username'] != U_User.username:
                    if user_repo.exists_by_username(request.POST['username']):
                        context['form'] = form
                        context['form_error'] = "El usuario ingresado no está disponible"
                        return render(request, 'profile_edit.html', context)
                    else:
                        U_User.username = request.POST['username']
                        U_User.email = request.POST['email']
                        if request.POST['password']:
                            U_User.set_password(request.POST['password'])
                        U_User.save()
                        return redirect('/logout/')
                else:
                    U_User.email = request.POST['email']
                    if request.POST['password']:
                        U_User.set_password(request.POST['password'])
                    U_User.save()
                    return redirect('/logout/')
            else:
                context['form'] = form
                context['form_error'] = "La confirmación de la contraseña no coincide"
                return render(request, 'profile_edit.html', context)

        context['form'] = form
        return render(request, 'profile_edit.html', context)
    except Exception:
        return redirect('/')
```
 ---
 
### Beneficios de estos cambios

**Desacoplamiento:**

- Las vistas ya no dependen directamente de los modelos de Django.

- Cambiar la lógica de acceso a datos no requiere modificar las vistas.

**Testabilidad:**

- Se pueden inyectar repositorios falsos o mocks para pruebas unitarias, sin tocar la base de datos real.

**Mantenibilidad:**

- Cambios futuros en la forma de obtener usuarios, vendedores o productos solo afectan los repositorios.

- La vista se mantiene limpia y centrada en la presentación.

**Flexibilidad:**

- Se puede reemplazar completamente la implementación de repositorios usando el Container.

- Compatible con patrones de arquitectura más avanzados, como servicios o CQRS.
