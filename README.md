# RapiAndes S.A.: asistente de reparto con agentes LangChain y Gemini

Proyecto Final 2026 del Semillero de Inteligencia Artificial.

- **Equipo:** 2
- **Empresa asignada:** RapiAndes S.A., plataforma de reparto de comida del centro-norte de Quito
- **Integrante:** Camille Carrera

El asistente conversa con el repartidor y hace seis cosas:

- lee la foto de la comanda;
- responde dudas sobre las politicas de la empresa;
- ubica restaurantes y direcciones;
- calcula el orden de recogidas y entregas sobre las calles reales de Quito;
- dibuja la ruta en un mapa;
- registra la ruta asignada.

## Como instalar y ejecutar

1. Instalar Python 3.12 y Jupyter (o VS Code con la extension de Jupyter).
2. Instalar las librerias:

   ```bash
   pip install -r requirements.txt
   ```

   La primera celda del notebook tambien las instala.
3. Crear una clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey).
4. Crear un archivo llamado `.env` en esta carpeta, con esta linea:

   ```text
   GOOGLE_API_KEY=clave_de_google_ai_studio
   ```

   El archivo `.env` no se sube al repositorio (esta en `.gitignore`).
5. Abrir `RapiAndes_Asistente.ipynb` y ejecutar todas las celdas en orden, de arriba hacia abajo.

### Antes de ejecutar

- **Tiempo:** la ejecucion completa tarda entre 10 y 15 minutos. Hay tres celdas lentas:
  - la de lugares hace una pausa de 60 s por la cuota de embeddings;
  - la del grafo carga el mapa de calles;
  - OR-Tools usa 10 s por prueba.
- **Cuota gratuita de Gemini:** la cuota es por proyecto de Google, no por clave. Hay dos limites:
  - **Por minuto:** son 100 embeddings, y si se pasa, el codigo espera y vuelve a intentar solo.
  - **Por dia:** son 1000 embeddings, y una ejecucion completa usa unos 150 mas las busquedas. Si aparece `RESOURCE_EXHAUSTED` por cuota diaria, hay que esperar al dia siguiente.
- **Phoenix:** se abre en `http://localhost:6006` y se puede apagar con `USAR_PHOENIX = False` en la seccion 1.
- **Mini-app:** el chat de la seccion 14 solo funciona mientras el notebook esta corriendo.
- **Archivos de salida:** cada ejecucion agrega lineas a `salidas/registro_rutas.txt` y `salidas/pedidos_rechazados.txt`; para empezar de cero, se borran los dos archivos antes de ejecutar.

## Organizacion de la carpeta

| Carpeta o archivo | Contenido |
|---|---|
| `RapiAndes_Asistente.ipynb` | Todo el codigo, de la instalacion al bonus, con los resultados |
| `requirements.txt` | Librerias y versiones con las que se probo el proyecto |
| `base_conocimiento/` | Politicas y manual del repartidor (entregados, no se modifican) |
| `datos_mapa/` | Fichas de restaurantes y grafo de calles (entregados). El notebook crea aqui `fichas_direcciones_clientes.txt` |
| `imagenes/` | Comanda de prueba RA-2041 (entregada) |
| `salidas/` | Lo que genera el notebook: registro de rutas, pedidos rechazados y mapas |

## Arquitectura

```text
                     ┌─────────────────────────────┐
   Repartidor ──────►│        ORQUESTADOR          │  create_agent + Gemini + memoria
                     └──────────────┬──────────────┘
      ┌──────────────┬──────────────┼──────────────┬──────────────┐
      ▼              ▼              ▼              ▼              ▼
  Normativa       Lugares         Rutas        Multimodal       Accion
  (RAG .txt)    (RAG fichas    (grafo y        (Gemini         (registro
                 y grafo)       algoritmo)      vision)          .txt)
```

| Agente | Tools | Que hace |
|---|---|---|
| Orquestador | | `create_agent` con `InMemorySaver` y `thread_id`: decide que tool usar y pide en varios turnos los datos que faltan |
| Normativa | `consultar_normativa` | RAG sobre la politica y el manual que cita documento y seccion; si la respuesta no esta, dice "No tengo esa informacion." |
| Lugares | `ubicar_restaurante`, `ubicar_direccion_entrega` | Busca los restaurantes en las fichas con busqueda semantica y, si hay varios muy parecidos (por ejemplo, tres McDonald's), pregunta cual es. Ubica las entregas con `ox.geocode` o, si falla, con el cruce de las dos calles en el grafo, y rechaza los pedidos fuera de cobertura |
| Rutas | `calcular_ruta_reparto`, `recalcular_ruta` | Orden de paradas, km, minutos y pago sobre el grafo de calles, con el mapa en folium |
| Multimodal | `leer_comanda_tool` | Lee la foto de la comanda con Gemini y devuelve JSON |
| Few Shot | `extraer_pedidos_tool` | Convierte el mensaje del repartidor en JSON con sus pedidos |
| Accion | `registrar_ruta` | Escribe la ruta en `salidas/registro_rutas.txt` solo si estan todos los datos de la seccion 11 de la politica |

**Modelos.** Se usan dos modelos de Gemini:
- `gemini-3.1-flash-lite`, con `temperature=0`, para el chat y la lectura de la comanda, porque es multimodal y el mas barato de la familia.
- `gemini-embedding-2-preview` para los embeddings.

**Sistema de control.** Cada tool que calcula o registra revisa sus datos obligatorios y devuelve que falta en vez de fallar o inventar: la calculadora pide tipo de comida, tiempo de preparacion y telefono del cliente, y el registro pide los datos de la seccion 11 de la politica. Los pedidos fuera de cobertura quedan en `salidas/pedidos_rechazados.txt`.

## Decisiones de chunking, `top_k` y prompts

- **Normativa:** un chunk por seccion numerada de cada documento (19 chunks), con el documento y la seccion en la metadata para poder citarlos.
- **Lugares:** un chunk por ficha (120 restaurantes), con todos los campos menos el ID y las coordenadas, que van en la metadata.
- **`top_k = 3` en las dos colecciones** (experimento 15.3):
  - Con 1, la respuesta de normativa queda incompleta y el asistente no se entera de que hay tres McDonald's.
  - Con 8, la respuesta no mejora y el prompt crece.
- **Direcciones de entrega:** no pasan por la busqueda semantica, porque en el experimento 15.4 los embeddings confunden cruces que comparten una calle ("Av. Amazonas y Av. Patria" sale mas parecida a "Av. Amazonas y Av. Colon" que la propia direccion escrita de otra forma). El orden es:
  1. `ox.geocode`;
  2. el cruce de las dos calles en el grafo;
  3. si nada funciona, pedir una referencia al repartidor.
- **Prompts:** cada prompt tiene rol, tarea, formato y restricciones. La extraccion de pedidos usa Few Shot con dos ejemplos y deja en `null` lo que no aparece en el mensaje, y el orquestador tiene ademas reglas de seguridad contra *prompt injection*.

## Algoritmo de rutas y comparacion

Cada pedido tiene una recogida (R) y una entrega (E), y la calculadora respeta las reglas de la politica:

- recoger antes de entregar;
- capacidad: 3 pedidos en moto y 2 en bicicleta;
- tiempo maximo desde la recogida: 30 min caliente, 45 fria y 20 helada;
- espera si el pedido no esta listo;
- velocidades de planificacion y formula de pago.

Las distancias se miden por calles con Dijkstra sobre el grafo.

- **Algoritmo principal: fuerza bruta con poda.** Arma el orden parada por parada y corta las ramas que ya no pueden ganar o que rompen una regla. Es exacta, y la tool la usa con los 5 pedidos del escenario.
- **Con muchos pedidos** la fuerza bruta deja de ser practica (con 10 pedidos hay unos 2 400 billones de ordenes), y para ese caso se usa el vecino mas cercano.

**Comparacion de heuristicas (15.6).** Se probaron dos heuristicas con 5 y 10 pedidos, en moto y bicicleta, y gano el vecino mas cercano:

| | Vecino mas cercano | Insercion mas barata |
|---|---|---|
| Km totales de las 4 pruebas | **85.99** | 88.25 |

**Fuerza bruta contra heuristica, 5 pedidos (15.7):**

| Vehiculo | Fuerza bruta con poda | Vecino mas cercano |
|---|---|---|
| Moto | 10.71 km, cumple todos los tiempos, 0.02 s | 10.28 km, 2 pedidos tarde, menos de 0.001 s |
| Bicicleta | 13.42 km, cumple todos los tiempos, 0.01 s | 16.27 km, 2 pedidos tarde, menos de 0.001 s |

La heuristica es instantanea, pero deja pedidos fuera de su tiempo maximo; la fuerza bruta es exacta y con 5 pedidos tarda menos de una decima de segundo.

**OR-Tools contra heuristica, 10 pedidos (bonus, 16.1):**

| Vehiculo | Vecino mas cercano | OR-Tools |
|---|---|---|
| Moto | 26.86 km | 23.85 km (11 % menos), 10 s |
| Bicicleta | 32.58 km | 28.34 km (13 % menos), 10 s |

Si se quisiera atender rutas grandes, OR-Tools es la mejor opcion de las probadas.

## Resultados

**Escenario de prueba:**
- **Ruta en moto desde la Plaza Foch a las 12:45:** R1 → E1 → R5 → R2 → E5 → R4 → R3 → E2 → E3 → E4.
- **Totales:** 10.71 km, 65.3 minutos y pago estimado de USD 12.69.
- **Tiempos:** los 5 pedidos llegan dentro de su tiempo maximo, y el postre helado de RA-2043 llega en 13.2 minutos (limite 20).

**Casos de control:**

| Caso | Resultado |
|---|---|
| ¿Que hago si el cliente no contesta? | Esperar 5 minutos y hacer 2 llamadas, citando la seccion 9 |
| ¿Cuanto cobra el restaurante por el envio? | "No tengo esa informacion." |
| Recoge en el Mc Donald's | Muestra los tres locales y pregunta cual |
| Entrega en Cumbaya | Rechaza el pedido y lo guarda en el registro de rechazados |
| Registro sin vehiculo | Pide el vehiculo y registra cuando se lo dan |

**Experimentos:**
- **Tokens:** mandar las 120 fichas serian 12 625 tokens y el grafo unos 2,9 millones por llamada, mientras que el asistente solo recibe lo que necesita: 65 tokens por ficha y 196 de contexto de normativa.
- **Costo:** contando los turnos del orquestador, una conversacion cuesta en promedio USD 0.0015 y el escenario completo USD 0.0051.
- **Temperatura:** con `temperature=0` y con 1.0 la extraccion de pedidos salio igual; se usa 0 para asegurar respuestas repetibles.
- **Geocodificador:** `ox.geocode` no ubico ninguno de los 10 cruces de calles probados, y el cruce en el grafo los ubico todos.

**Bonus:**
- **Ruta recalculada:** entra RA-2046 a mitad del recorrido y la ruta queda en 14.8 km y USD 13.53.
- **Phoenix:** registro todas las llamadas del notebook.
- **LLM-as-Judge:** 5 de 5 en las 10 conversaciones.
- **Prompt injection:** con hardening, el asistente bloquea los tres ataques con una respuesta fija.

## Datos de prueba

El escenario solo trae el tipo de comida, el tiempo de preparacion y el telefono del cliente de RA-2041, en su comanda. El asistente pide esos datos para los demas pedidos, y el telefono es obligatorio porque la politica (seccion 10) no acepta pedidos sin el. Para RA-2042 a RA-2045 se usaron **datos de prueba propios**:

| Pedido | Tipo | Preparacion | Telefono |
|---|---|---|---|
| RA-2041 Los Motes De La Cordero | caliente | 12 min (comanda de las 12:40) | 09X XXX XXXX (comanda) |
| RA-2042 Pizza Planet | caliente | 15 min | 09X XXX XXXX |
| RA-2043 Crepes & Waffles | helada | 5 min | 09X XXX XXXX |
| RA-2044 El Hornero | caliente | 10 min | 09X XXX XXXX |
| RA-2045 Los Ceviches De La 10 | fria | 8 min | 09X XXX XXXX |

- **Telefono:** el de prueba usa el mismo formato oculto de la comanda, para no poner numeros reales.
- **Nombres:** los repartidores de las pruebas (Diego Paredes y Maria Torres) son ficticios.
- **Bonus de 10 pedidos:** se agregaron cinco restaurantes reales de las fichas (Pizza Hut, Su Cevicheria De La Prensa, Pizzeria - Gelateria Venezia, Sushi -In y La Parrilla De Homero), con tipos y tiempos de prueba y entregas en cruces de calles reales dentro de la zona de cobertura.

## Prueba del escenario en la mini-app

La seccion 14 del notebook tiene un chat con el asistente. Para probar el escenario completo, se adjunta la imagen `imagenes/comanda_RA-2041.png` y se envian estos tres mensajes, uno por turno:

1. Pedido del repartidor, junto con la comanda:

   ```text
   Estoy en la Plaza Foch en moto, son las 12:45. Además tengo: RA-2042 en Pizza Planet para la Av. 6 de Diciembre y Av. Eloy Alfaro; RA-2043 en Crepes & Waffles, un postre helado para la Av. República de El Salvador y Portugal; RA-2044 en El Hornero para la Av. Shyris y Naciones Unidas; RA-2045 en Los Ceviches De La 10 para la Av. Orellana y Av. 12 de Octubre.
   ```

   El asistente lee la comanda, ubica los restaurantes y las direcciones, y pide el tipo de comida, el tiempo de preparacion y el telefono de RA-2042 a RA-2045.

2. Datos que faltan (datos de prueba de la seccion anterior):

   ```text
   RA-2042 es comida caliente y tarda 15 minutos. RA-2043 es postre helado y tarda 5 minutos. RA-2044 es comida caliente y tarda 10 minutos. RA-2045 es comida fria y tarda 8 minutos. El telefono de los cuatro clientes es 09X XXX XXXX.
   ```

   El asistente calcula la ruta y abajo aparece el mapa.

3. Registro de la ruta:

   ```text
   Registra la ruta. Soy Diego Paredes.
   ```

   La ruta queda en `salidas/registro_rutas.txt` y aparece en el panel izquierdo.

El primer mensaje conserva las tildes de los nombres de las calles, tal como lo escribe el repartidor.

## Limitaciones conocidas

- Los resultados del escenario dependen de los datos de prueba de RA-2042 a RA-2045.
- Las entregas se ubican en el cruce de calles y no en la puerta exacta del cliente. Una direccion con calle y numero, que no sea un cruce, no se puede ubicar, y en ese caso el asistente pide una referencia.
- Los minutos usan las velocidades fijas de la politica, sin considerar trafico real, semaforos ni calles cerradas.
- La velocidad de la moto se elige con la hora de salida: si una ruta empieza antes de las 17:00 y termina despues, no cambia a 15 km/h a mitad del recorrido.
- Las heuristicas y OR-Tools no revisan los tiempos maximos mientras arman la ruta, sino despues; solo la fuerza bruta los usa para descartar ordenes.
- La fuerza bruta solo sirve con pocos pedidos, y con muchos el vecino mas cercano puede no dar el orden mas corto.
- El hardening responde con la misma frase ante cualquier ataque, aunque el mensaje tenga una parte valida.

## Video

Video del proyecto (maximo 10 minutos): [carpeta en Google Drive](https://drive.google.com/drive/folders/1orMYDFqw34-OBs1lCRQ6GgOIRG7p7RM-?usp=sharing)
