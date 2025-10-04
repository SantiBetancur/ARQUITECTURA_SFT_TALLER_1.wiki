# Vista previa del cambio realizado

![vista previa](https://github.com/user-attachments/assets/07a3465c-1120-45e0-8baa-193bcc74c2f0)

## Resumen

Se implementó el patrón Adapter para separar la lógica de la aplicación (vistas) de la integración concreta con la API de OpenAI que genera imágenes. El objetivo fue mejorar la organización del código, facilitar pruebas y permitir cambiar de proveedor con mínimo impacto.

## Motivación

- El proveedor de servicios de IA puede cambiar con el tiempo.
- No queremos que las vistas dependan directamente de una librería externa ni de claves API hardcodeadas.
- Necesitamos poder probar la lógica sin realizar llamadas de red.

## ¿Qué se cambió?

- Se añadió `publish_product/adapters.py` con:
  - `BaseImageGeneratorAdapter` (contrato común).
  - `OpenAIAdapter` (implementación concreta que usa el cliente OpenAI).
  - `DummyAdapter` (retorno de prueba para entornos locales/tests).
- Se refactorizó `publish_product/views.py` para que:
  - Busque un adaptador inyectado en `settings.IMAGE_GENERATOR_ADAPTER`.
  - Si no hay adaptador inyectado, use `OpenAIAdapter` cuando exista `settings.OPENAI_API_KEY`.
  - Caso contrario use `DummyAdapter`.
  - Delegue la generación de la imagen al adaptador (`generate_image(prompt)`).

## Diseño (contrato)

- Método esperado en el adaptador: `generate_image(prompt: str) -> Optional[str]`
- Comportamiento esperado:
  - Devuelve la URL de la imagen (string) si la generación fue exitosa.
  - Devuelve `None` si hubo algún fallo.

## Ventajas del patrón Adapter en este caso

- Separación de responsabilidades: las vistas solo manejan la lógica HTTP; la integración externa queda aislada.
- Testabilidad: se puede inyectar `DummyAdapter` o un mock para pruebas, evitando llamadas de red.
- Sustituibilidad: cambiar a otro proveedor de imágenes requiere solo crear un nuevo adaptador.
- Seguridad: evita tener claves API hardcodeadas en vistas.

## Cómo configurar

1. Para usar la API real de OpenAI, definir la variable de entorno con tu clave y exponerla en `settings.py`:

```python
import os
OPENAI_API_KEY = os.environ.get('OPENAI_API_KEY')
```

2. Alternativamente, en tests o entorno local, inyectar el adaptador de prueba:

```python
from publish_product.adapters import DummyAdapter
from django.conf import settings
settings.IMAGE_GENERATOR_ADAPTER = DummyAdapter()
```

## Cómo probar rápidamente

1. Levanta el servidor Django.
2. Accede a la vista de generación de imágenes y envía un prompt.
3. Si `OPENAI_API_KEY` está configurada, se intentará usar OpenAI; si no, verás la imagen de placeholder provista por `DummyAdapter`.

## Recomendaciones futuras

- Guardar imágenes con nombres únicos (UUID) para evitar sobrescribir.
- Añadir tests unitarios que inyecten `DummyAdapter` y verifiquen el flujo de la vista.
- Mover la variable `OPENAI_API_KEY` a variables de entorno y documentar en el README.

## Notas finales

El cambio facilita mantener la aplicación cuando surjan nuevas APIs de IA y reduce el coste de pruebas y mantenimiento.
