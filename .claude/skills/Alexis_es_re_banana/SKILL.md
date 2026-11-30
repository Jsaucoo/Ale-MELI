---
name: Alexis_es_re_banana
description: Genera 6 prompts de imagen fotorrealistas (más uno opcional de temporada) para cualquier producto que el usuario quiera vender en Mercado Libre Argentina, cada uno con su idea de dónde y cómo usarlo para publicar y promocionar. Suma título, descripción, reglas de fotos de Mercado Libre y un plan de promoción. Usar cuando el usuario pida "prompts de imagen", "fotos para la publicación", "cómo promociono X en Mercado Libre" o nombre esta skill.
---

# Alexis_es_re_banana

Arma el kit de imágenes y promoción de **un producto** para Mercado Libre Argentina. El usuario después pega cada prompt en una IA de imagen (Gemini, ChatGPT, Copilot, Ideogram o Canva). Esta skill no genera imágenes: escribe los prompts y la estrategia.

Todo lo que se le muestra al usuario va en **español rioplatense y sin tecnicismos**. Los prompts van en **inglés**, porque las IA de imagen responden mejor así.

## 1. Datos que hacen falta

Pedí solo lo que falte, en **una sola pregunta**:

| Dato | Obligatorio | Para qué |
|---|:-:|---|
| Producto: marca, modelo y qué es | Sí | Todos los prompts |
| Para qué se usa y quién lo compra | Sí (inferilo si es obvio) | Fotos de uso y título |
| Qué trae la caja | No | Foto 2 |
| Característica más vendedora | No | Foto 5 |
| Costo por unidad y precio de venta | No | Margen y publicidad (paso 5) |
| En cuántos días repone | No | Advertencia de stock |

- **Nunca inventes datos técnicos** (amperes, medidas, compatibilidades, garantía). Si no los tenés, ponelos como `[verificar en la caja]`.
- **Nunca inventes costos.** Si no los dan, saltá los números del paso 5 y decí que hacen falta.
- Si el producto está en una lista de proveedor que ya está en `docs/` (por ejemplo, Presmar), podés tomar el costo de ahí y citar la fuente.

## 2. Las 6 imágenes (siempre en este orden)

| # | Foto | Uso en Mercado Libre |
|---|---|---|
| 1 | **Principal, fondo blanco** | Foto de portada. Obligatoria. Es una **edición de la foto real**, no una imagen inventada |
| 2 | **Contenido de la caja** | Muestra todo lo que recibe el comprador y evita preguntas |
| 3 | **En uso, uso principal** | La que más vende: el producto resolviendo el problema |
| 4 | **En uso, segundo público o situación** | Amplía a quién le sirve (por ejemplo, auto y moto, casa y viaje) |
| 5 | **Característica estrella en detalle** | Primer plano del diferencial (linterna, cierre, material, pantalla) |
| 6 | **Tamaño y escala** | El producto en la mano o junto a objetos conocidos |
| 7 | *(Opcional)* **Temporada** | Regalo (Navidad, Día del Padre o de la Madre), verano, vuelta a clases, Hot Sale |

**Orden de subida en la publicación:** 1 → 3 → 4 → 2 → 5 → 6 → 7.

## 3. Cómo escribir cada prompt (reglas aprendidas)

Toda foto de escena (de la 2 a la 7) usa estos bloques, en este orden:

1. **Apertura:** `Candid real-life photograph, not a render:` + escena concreta. Para la foto 2 usar `Professional e-commerce photo`.
2. **Producto fiel:** siempre `the [MARCA MODELO] (keep it identical to the attached reference photo)`. Recordarle al usuario que **adjunte una foto real** del producto.
3. **Uso con lógica física:** cuando el producto se conecta, enchufa, abrocha o encastra, fijá **posiciones explícitas** (izquierda/derecha, arriba/abajo), colores y qué va con qué. Prohibí lo incorrecto con frases tipo `the red clamp never touches the negative terminal`. Las IA se equivocan con las relaciones espaciales si no se les dice dónde está cada cosa.
4. **Pose natural:** el producto apoyado o usado, no flotando ni exhibido. Nada de dedos señalando la marca.
5. **Lighting:** luz con dirección y sombras desparejas (sol bajo de costado, nublado o sombra abierta). Nunca "luz de estudio pareja" en las fotos de uso.
6. **Camera and focus:** cámara en mano, altura de los ojos de la persona, lente (35 o 50 mm) y apertura (f/2.2–2.8). Foco en el punto exacto de la acción y fondo desenfocado de a poco. Encuadre un poco corrido.
7. **Texture:** colores naturales algo apagados, grano fino, desgaste real (polvo, rayones, piel con textura, manos no retocadas).
8. **Contexto argentino:** calles de barrio, veredas, autos y motos comunes en Argentina, diciembre en verano y sin nieve. Nunca buzones ni jardines de barrio de Estados Unidos.
9. **Avoid:** `CGI look, 3D render, plastic or glossy surfaces, perfectly clean, oversaturated, HDR halos, beauty-retouched skin, symmetrical composition, invented text, text or watermarks`.
10. **Formato:** `Square 1:1`.

**Foto 1:** siempre como edición:
```
Edit the attached photo: keep the [PRODUCT] exactly as it is (same shape, buttons, colors, labels and proportions, do not redraw or alter the product). Remove the background and replace it with a pure white seamless background (#FFFFFF). Center the product in a three-quarter front view, filling about 85% of a square 1:1 frame. Even soft studio lighting, a very subtle natural shadow under the product, sharp focus. No text, no added logos, no watermark, no props, no borders.
```

**Texto del producto:** las IA inventan las letras de las etiquetas. Pedí siempre `Do not invent any words: if you cannot reproduce the label perfectly, turn the product slightly so the label is seen at an angle and not readable`. Si el producto tiene una línea parecida de la misma marca (por ejemplo, NOCO Boost frente a NOCO Genius), avisá al usuario que revise que no aparezca el nombre equivocado.

## 4. Formato de salida

Para cada imagen, este bloque:

```
### Foto N · [Nombre]
**Idea:** qué muestra y por qué vende, en una o dos frases.
**Dónde usarla:** posición en la galería de Mercado Libre y si también sirve para Instagram, WhatsApp o Ads.
**Texto para redes (opcional):** un caption corto en español.
[prompt en un bloque de código]
```

Después de las 6 (o 7) fotos, agregá:

- **Correcciones rápidas:** frases para pegar en el mismo chat si la imagen sale artificial, con el producto distinto, con el texto mal o con las piezas mal ubicadas. También sirve recomendar la herramienta de selección de ChatGPT o una corrección por mensaje en Gemini.
- **Checklist antes de subir:**
  - Mínimo 1200 × 1200 px.
  - El producto idéntico al real.
  - Sin precio, "envío gratis", teléfono ni marcas de agua.
  - La foto 1 hecha a partir de una foto real.

## 5. Kit de publicación y promoción

1. **Título:** dos opciones de **60 caracteres como máximo** (contalos con un script). Marca y modelo primero, después qué es y para qué. Sin signos, sin "oferta" y sin mayúsculas sostenidas.
2. **Ficha técnica:** recordar completarla al 100%, porque alimenta los filtros de búsqueda.
3. **Descripción:** plantilla en texto plano con beneficios, qué incluye, garantía `[completar]` y envío.
4. **Números** (solo si hay costo):
   - Calculá con la misma lógica de `docs/calc_ganancia_meli.py`: comisión Clásica 14%, costo fijo $3.360 si el precio es menor a $33.000, envío gratis a cargo del vendedor desde $33.000 (~$7.790 hasta 1 kg; tramos más pesados estimados) y 21% de IVA sobre los cargos.
   - Mostrá:
     - Ganancia por unidad.
     - **ACOS de equilibrio** = ganancia ÷ precio.
     - **ACOS objetivo** = la mitad del de equilibrio.
     - Descuento máximo sin perder = ganancia ÷ (precio × (1 − 0,14 × 1,21)).
     - Presupuesto diario sugerido de Ads.
   - Si pierde plata al precio pensado, decilo claro y mostrá el precio para ganar 20%.
5. **Herramientas de MELI:**
   - Si el producto ya está publicado (`buscar_publicaciones`), usá `calcular_costos_venta` y `estrategia_publicidad` en lugar de la estimación.
   - Las acciones que modifican la cuenta siempre van con vista previa y esperan el "sí" del usuario.
6. **Plan de promoción:**
   - Días 1–3 sin publicidad, respondiendo preguntas en menos de 1 hora.
   - Después, Product Ads con el ACOS objetivo.
   - Revisión cada 3 días: subir si el ACOS es menor a la mitad del de equilibrio, pausar si lo supera.
   - Sin cuotas sin interés.
   - Si hay poco stock, usar la frase: "si prendés publicidad vas a quebrar stock en X días; si podés reponer antes, subí; si no, moderá".
   - Fuera de Mercado Libre: Instagram, WhatsApp y grupos de la zona. Y la skill `video-director` para un video vertical.

## 6. Guardar y entregar

- Guardar todo en `docs/prompts_imagen_<producto>.md` (nombre en minúsculas y con guiones bajos, por ejemplo `prompts_imagen_noco_gb40.md`). Si el archivo ya existe, actualizarlo en lugar de duplicarlo.
- Hacer commit y push a la rama de trabajo, y mandar el archivo con `SendUserFile`.
- En el chat, mostrar los prompts listos para copiar y un resumen de 3 o 4 líneas con los números clave y el próximo paso.

Ejemplo ya hecho con esta lógica: `docs/prompts_imagen_GB40.md` y `docs/guia_publicidad_GB40.md`.
