# Guía: cómo publicar y promocionar el NOCO GB40 en Mercado Libre

Fecha: 30/11/2026 · Producto del grupo A4 del plan de diciembre (`plan_inversion_diciembre.html`) · Prompts de imagen en `prompts_imagen_GB40.md`

> ⚠️ Estos números están calculados a mano: la cuenta todavía no tiene publicaciones, y la herramienta oficial de publicidad (`estrategia_publicidad`) necesita la publicación creada. **Apenas publiques el GB40, pedime que corra la herramienta** con el código MLA y el número pasa a ser exacto.

---

## Paso 0 · Los números que mandan

| Concepto | Monto |
|---|---:|
| Precio de venta (sugerido Presmar) | **$388.632** |
| Tu costo (mayorista Presmar + IVA) | $268.022 |
| Mercado Libre se lleva (14% comisión + envío ~$9.500 + IVA) | $77.329 |
| **Ganancia por unidad, sin publicidad** | **$43.281 (11,1%)** |

**Lo que sale de esos números:**

| Regla | Valor | Qué significa |
|---|---:|---|
| **ACOS de equilibrio** | **11,1%** | Si la publicidad cuesta más del 11,1% de lo que vendés, perdés plata |
| **ACOS objetivo** (usar la mitad del margen en publicidad) | **5,6%** | Hasta ~$21.600 de publicidad por cada GB40 vendido |
| **Descuento máximo sin perder** (sin publicidad) | **13%** | Si además tenés publicidad prendida, no pases del **5%** |
| Cuotas sin interés | ❌ No ofrecer | Las paga el vendedor y se comen el margen |

---

## Paso 1 · Antes de publicar (hoy, 30/11)

- [ ] Buscar "NOCO GB40" en Mercado Libre y anotar los **3 precios más bajos de vendedores con reputación verde**.
  - Si están **más de 8% por debajo de $388.632**, no conviene. Pedirle mejor precio a Presmar o no comprar.
- [ ] Confirmar con Presmar **en cuántos días podés reponer**. Lo necesito para la herramienta de publicidad.
- [ ] Verificar los datos técnicos en la caja o la ficha de Presmar antes de copiar la ficha: amperes, motores compatibles, peso y protección al agua.

## Paso 2 · Crear la publicación

**Tipo:** Clásica. Premium obliga a ofrecer cuotas sin interés.

**Título** (máximo 60 caracteres; marca y modelo primero, sin signos ni "oferta"):
```
Arrancador Bateria Noco Gb40 Boost 1000a Auto Moto Linterna
```
Alternativa con foco en regalo (a partir del 1/12):
```
Arrancador Noco Gb40 Boost Plus 1000a 12v Auto Moto Portatil
```

**Ficha técnica:** completarla al 100%. Mercado Libre la usa para los filtros de búsqueda. Una ficha incompleta aparece menos.

**Fotos (mínimo 6):**
1. Principal: **foto real** del producto con fondo blanco, sin texto ni logos agregados. Es obligatorio y Mercado Libre penaliza la foto principal que no cumple.
2. Producto con sus accesorios (pinzas y cable USB).
3. En uso: pinzas conectadas a la batería de un auto.
4. En uso con una moto.
5. La linterna encendida de noche.
6. Medidas, o el producto en la mano para mostrar el tamaño.
7. (Opcional) El producto en un contexto de regalo navideño.

> Las imágenes con IA (ver `prompts_imagen_GB40.md`) sirven para **probar ideas y para fotos secundarias o redes**. La foto principal tiene que ser del producto real. Una foto que no coincide con lo que recibe el comprador genera reclamos.

**Descripción** (texto plano, se puede pegar tal cual y ajustar):
```
NOCO GB40 Boost Plus – Arrancador de batería portátil 12V, 1000A

Arrancá tu auto o moto en segundos, sin otro vehículo ni cables largos.

✔ Para motores nafteros de hasta 6.0 L y diésel de hasta 3.0 L (verificar en ficha)
✔ Hasta ~20 arranques por carga
✔ Protección contra chispas e inversión de polaridad: seguro de usar
✔ Linterna LED con modos de emergencia
✔ Salida USB para cargar el celular en la ruta
✔ Compacto: entra en la guantera

INCLUYE: arrancador, pinzas para batería, cable USB de carga.

GARANTÍA: [completar según Presmar] meses.
ENVÍO: despachamos en el día hábil si comprás antes de las [hora].

¿Es un regalo? Consultanos y lo enviamos sin factura a la vista del destinatario.
```

**Stock:** 1 unidad, según el plan Recomendado.

**Envío:** Mercado Envíos. Si estás en una zona con **Flex**, activarlo, porque las entregas en el día suman en la búsqueda.

## Paso 3 · Días 1 a 3: sin publicidad (30/11 al 2/12)

- Responder cada pregunta **en menos de 1 hora**: mejora la posición en las búsquedas.
- Mirar las visitas. Si en 3 días tiene **menos de 30 visitas**, revisar el título y la foto principal antes de pagar publicidad.

## Paso 4 · Prender Mercado Ads (jueves 3/12)

1. En Mercado Libre: **Publicidad → Product Ads → Crear campaña**.
2. Nombre: `Regalos A4 diciembre` (después se le suman los Midland).
3. **ACOS objetivo: 6%**.
4. **Presupuesto diario: $3.000**.
   - Por qué: $3.000 × 7 días = $21.000 por semana, que es justo lo que podés gastar por cada GB40 vendido. Si vende **1 por semana o más**, la publicidad se paga sola.
5. Agregar solo la publicación del GB40 (y los otros A4 cuando estén).

## Paso 5 · Seguimiento cada 3 días

| Si el ACOS real es… | Qué hacer |
|---|---|
| **Menor a 5%** y vende | Subir el presupuesto un 20% |
| **Entre 5% y 11%** | Mantener |
| **Mayor a 11%** | Bajar el presupuesto a la mitad o pausar: estás perdiendo plata |
| Sin ventas después de 7 días con publicidad | Pausar y revisar el precio frente a la competencia |

⚠️ **Stock:** con 1 sola unidad, **si prendés publicidad vas a quebrar stock con la primera venta**. Si Presmar repone en pocos días, dejá la publicidad prendida y reponé. Si no, pausá la publicidad apenas se venda, así no pagás clics sin stock.

## Paso 6 · Promociones de Mercado Libre

- Cuando llegue una invitación (Black Friday, Navidad, oferta del día), pedime que corra `estrategia_promociones` antes de aceptar.
- Regla rápida: con publicidad prendida, **no aceptar descuentos mayores al 5%**. Sin publicidad, el máximo es 13%.

## Paso 7 · Fuera de Mercado Libre (gratis)

- **Instagram:** posteo y story "Regalo para el que tiene auto o moto" con el link a la publicación.
- **WhatsApp y grupos de motos y autos de la zona:** misma foto y link.
- **Video corto:** con las skills de video que instalamos (`video-director`) se puede armar un video vertical de 15 segundos para Reels y Stories.

## Calendario del GB40

| Fecha | Acción |
|---|---|
| Lun 30/11 | Chequeo de competencia y publicación |
| 30/11 – 2/12 | Sin publicidad, responder rápido |
| **Jue 3/12** | Prender Product Ads a $3.000/día con ACOS 6% |
| 6/12, 9/12, 12/12, 15/12 | Revisar el ACOS y ajustar con la tabla del paso 5 |
| ~18/12 | Corte de regalos. Cambiar el título a "para la ruta / viaje de verano" |
