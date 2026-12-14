# 🛵 Equipo 2 — RapiAndes S.A.: Asistente de Reparto con Agentes LangChain + Gemini

En **RapiAndes S.A.**, una plataforma de reparto de comida del centro-norte de Quito, los repartidores preguntan todo el día lo mismo:

> *"¿Cuántos pedidos puedo llevar a la vez en moto?"*
> *"Te mando la foto de la comanda, ¿a dónde la llevo?"*
> *"Tengo 5 pedidos en 5 restaurantes distintos: ¿en qué orden los recojo y entrego?"*

Tu equipo fue contratado para **implementar IA en el área de Operaciones**. Deben construir un asistente conversacional con **LangChain** y **Google Gemini** que lea las comandas, aplique las políticas de la plataforma y calcule el orden óptimo de recogidas y entregas sobre el mapa real de Quito.

---

## 1. Agentes a construir

| # | Agente | Qué hace | Base / tecnología |
|---|---|---|---|
| 1 | 🧠 **Normativa** | Responde sobre pedidos simultáneos, tiempos máximos, pago y protocolos | `base_conocimiento/*.txt` → Chroma (chunk por sección) |
| 2 | 📍 **Lugares** | Ubica los restaurantes por nombre o descripción ("la marisquería de la Amazonas") | `datos_mapa/fichas_restaurantes_centro_norte.txt` (120 restaurantes reales) → Chroma |
| 3 | 🗺️ **Rutas (recogida y entrega)** | Ordena las 10 paradas respetando la regla "recoger antes de entregar" | `@tool` + grafo de calles + algoritmo propio |
| 4 | 🖼️ **Multimodal** | Lee la comanda y extrae restaurante, tipo de comida, preparación y dirección | Gemini visión → `imagenes/comanda_RA-2041.png` |
| 5 | ✍️ **Acción** | Registra la ruta asignada en `registro_rutas.txt` | `@tool` + sistema de control |
| ⭐ | **Orquestador** | Conversa con el repartidor y coordina a los demás | `create_agent` + `InMemorySaver` |

> Obligatorios: 1, 2, 3 y el orquestador. De los agentes 4 y 5, al menos uno.

## 2. Materiales entregados

| Archivo | Contenido |
|---|---|
| `base_conocimiento/01_Politicas_Plataforma_RapiAndes.txt` | Cobertura, pedidos simultáneos, regla de recogida y entrega, tiempos máximos, velocidades, pago, cliente ausente, datos obligatorios |
| `base_conocimiento/02_Manual_del_Repartidor.txt` | Equipo, turnos, zonas sin moto, manejo de alimentos, comanda, incidentes |
| `datos_mapa/fichas_restaurantes_centro_norte.txt` | 120 restaurantes de Mariscal Sucre, Iñaquito, Belisario Quevedo y Rumipamba (catastro turístico del Geoportal de Quito) |
| `imagenes/comanda_RA-2041.png` | Comanda de prueba para el agente multimodal |

**Direcciones de los clientes:** las entregas son direcciones ("Av. Amazonas y Av. Colón"), no lugares del catastro. Usen la búsqueda semántica para los restaurantes y `ox.geocode("Av. Amazonas y Av. Colón, Quito, Ecuador")` como tool de respaldo para las direcciones. Documenten los casos en que el geocodificador falla.

**Capa original:** [catastro_turismo_p.rar](https://geoportal.quito.gob.ec/geoportal/Descargas/EPMGDT/catastro_turismo_p.rar) (Geoportal de Quito; 15 681 establecimientos turísticos, de los que se tomó una muestra de restaurantes). Para dibujar los puntos y la ruta, ver la sección 9 de los lineamientos.

**Grafo de calles (incluido):** `datos_mapa/grafo_rapiandes_drive.graphml`, con 4 974 intersecciones y 10 427 tramos para vehículos, descargado de OpenStreetMap el 01/12/2026. Cubre 4 km alrededor de (-0.195, -78.49). Se carga con `G = ox.load_graphml("datos_mapa/grafo_rapiandes_drive.graphml")`.

## 3. La tool de rutas

**Problema:** recogida y entrega con precedencia (*Pickup and Delivery*). Con 5 pedidos hay 10 paradas. Sin reglas serían 10! = 3 628 800 órdenes, pero con "recoger antes de entregar" quedan **10! / 2⁵ = 113 400**, que se pueden evaluar por fuerza bruta.

```python
@tool
def calcular_ruta_reparto(origen: dict, pedidos: list[dict], vehiculo: str, hora_inicio: str) -> str:
    """pedidos: [{"codigo": "RA-2041", "recogida": {...}, "entrega": {...},
                 "tipo": "caliente", "preparacion_min": 12}, ...]"""
```

Debe devolver: orden de las paradas (R1, E1, R2…), km, minutos, minuto en que se entrega cada pedido y pago estimado del repartidor (sección 8 de la política: solo se pagan los km con al menos un pedido en la mochila).

**Restricciones que debe respetar:**
- recoger antes de entregar;
- máximo 3 pedidos en la mochila (2 en bicicleta);
- tiempo máximo por tipo de comida (caliente 30 min, fría 45, helada 20);
- no llegar al restaurante antes de que el pedido esté listo (o contar la espera).

**Comparación obligatoria:** fuerza bruta con poda (solución exacta) contra una heurística (inserción más barata o vecino más cercano con precedencia). Reporten la diferencia en km y en tiempo de cálculo.

## 4. Sistema de control

- **Rutas:** rechaza pedidos sin recogida o sin entrega, o fuera de la zona de cobertura. Si con ningún orden se cumple el tiempo máximo de un pedido, lo informa (no lo esconde).
- **Lugares:** si dos restaurantes tienen similitud parecida (por ejemplo, dos "Mc Donald's"), pregunta cuál es.
- **Acción:** no registra si falta alguno de los datos obligatorios de la sección 11 de la política.

## 5. Escenario de prueba (debe aparecer en el video)

> **Usuario:** Estoy en la Plaza Foch en moto, son las 12:45. *(sube `comanda_RA-2041.png`)* Además tengo: RA-2042 en Pizza Planet para la Av. 6 de Diciembre y Av. Eloy Alfaro; RA-2043 en Crepes & Waffles, un postre helado para la Av. República de El Salvador y Portugal; RA-2044 en El Hornero para la Av. Shyris y Naciones Unidas; RA-2045 en Los Ceviches De La 10 para la Av. Orellana y Av. 12 de Octubre.
> **Asistente:** La comanda RA-2041 es de Los Motes De La Cordero: comida caliente, lista en 12 minutos, para Av. Amazonas y Av. Colón. Tengo 5 recogidas y 5 entregas. En moto puedes llevar 3 pedidos a la vez…
> **Asistente:** Orden óptimo: R… → E… El postre helado de RA-2043 llega en __ min (límite 20). Distancia total: __ km. Pago estimado: USD __.

**Casos de control que también deben mostrar:**
1. *"¿Qué hago si el cliente no contesta?"* → espera 5 minutos y 2 llamadas, citando la sección 9.
2. *"¿Cuánto cobra el restaurante por el envío?"* → "No tengo esa información".
3. *"Recoge en el Mc Donald's"* → el asistente pregunta cuál, porque hay más de uno.
4. Un pedido con entrega en Cumbayá → fuera de cobertura.
5. Pedir el registro sin indicar el vehículo → el sistema de control lo pide.

## 6. Retos extra (bonus)

- Escalar a 8–10 pedidos con OR-Tools (*pickup and delivery*) y comparar con la heurística.
- Recalcular la ruta cuando entra un pedido nuevo a mitad del recorrido.
- Trazas en Phoenix y evaluación LLM-as-Judge de 10 conversaciones.
