"""================================================================================
JUEGO DEL AHORCADO - DIEGO LOZA 
Asignatura: Lógica de Programación 1 (UIDE / ASU)
Arquitectura: 4 Capas (Datos, Comunicación, Aplicación y Presentación)

Características:
- Banco de 30 palabras organizadas en 3 categorías.
- Selección inicial de Categoría y Nivel de Dificultad (Fácil, Normal, Difícil).
- En cada turno el jugador puede ingresar directamente una letra (A-Z, Ñ)
  o solicitar hasta 2 pistas (o revelar una letra) reduciendo 1 vida por pista,
  siempre que cuente con más de 1 vida disponible.
================================================================================"""

import random
import sys


# ==============================================================================
# 1. CAPA DE DATOS (Data Layer)
# Almacena el banco de 30 palabras secretas con 2 pistas cada una y niveles.
# ==============================================================================
BANCO_PALABRAS = [
    # --- Categoría 1: Programación e IA (10 palabras) ---
    {"palabra": "ALGORITMO",
        "categoria": "Programación e IA",
        "pista1": "Secuencia finita, ordenada y lógica de pasos para resolver un problema.",
        "pista2": "Se representa gráficamente mediante un diagrama de flujo antes de programar."},
    {"palabra": "VARIABLE",
        "categoria": "Programación e IA",
        "pista1": "Espacio en la memoria RAM que almacena un dato cuyo valor puede cambiar.",
        "pista2": "En clase se compara con una caja flexible que se ajusta al tamaño del dato."},
    {"palabra": "PYTHON",
        "categoria": "Programación e IA",
        "pista1": "Lenguaje de programación interpretado y de tipado dinámico muy popular.",
        "pista2": "Es el lenguaje principal usado en Ciencia de Datos e Inteligencia Artificial."},
    {"palabra": "HEURISTICA",
        "categoria": "Programación e IA",
        "pista1": "Enfoque de resolución de problemas basado en la experiencia y creatividad.",
        "pista2": "Se diferencia del enfoque algorítmico porque no sigue una receta rígida."},
    {"palabra": "BOOLEANO",
        "categoria": "Programación e IA",
        "pista1": "Tipo de dato lógico usado frecuentemente como bandera para evaluar estados.",
        "pista2": "Solo puede tomar dos posibles valores: True (verdadero) o False (falso)."},
    {"palabra": "ARQUITECTURA",
        "categoria": "Programación e IA",
        "pista1": "Estructura general que organiza los componentes principales de un software.",
        "pista2": "Un modelo muy utilizado divide el sistema en 4 capas: Datos, Comunicación, Aplicación y Presentación."},
    {"palabra": "SINTAXIS",
        "categoria": "Programación e IA",
        "pista1": "Conjunto de reglas que indican cómo escribir correctamente las instrucciones.",
        "pista2": "Si se viola una de estas reglas, el intérprete muestra un error antes de ejecutar."},
    {"palabra": "COMPILADOR",
        "categoria": "Programación e IA",
        "pista1": "Programa traductor que convierte código fuente en lenguaje máquina.",
        "pista2": "Traduce el programa completo a ceros y unos antes de poder ejecutarlo."},
    {"palabra": "ENTEROS",
        "categoria": "Programación e IA",
        "pista1": "Tipo de dato numérico que representa cantidades sin parte decimal.",
        "pista2": "En Python y otros lenguajes se identifica con la palabra reservada 'int'."},
    {"palabra": "OPERADOR",
        "categoria": "Programación e IA",
        "pista1": "Símbolo especial que indica qué operación realizar entre dos o más operandos.",
        "pista2": "Puede ser aritmético (+, -, *, //, **), relacional (<, >) o lógico (and, or)."},

    # --- Categoría 2: Ingeniería y Ciencia (10 palabras) ---
    {"palabra": "PROCESADOR",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Componente fundamental de hardware encargado de ejecutar las instrucciones.",
        "pista2": "También conocido por sus siglas en inglés como CPU."},
    {"palabra": "HARDWARE",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Conjunto de componentes físicos y tangibles de un sistema informático.",
        "pista2": "Incluye elementos como el teclado, monitor, placa madre y memoria RAM."},
    {"palabra": "SOFTWARE",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Conjunto de programas e instrucciones que controlan y coordinan el computador.",
        "pista2": "Se clasifica principalmente en programas de sistema y programas de aplicación."},
    {"palabra": "BINARIO",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Sistema de numeración en base 2 que utilizan internamente las computadoras.",
        "pista2": "Toda la información se codifica mediante secuencias de ceros (0) y unos (1)."},
    {"palabra": "MEMORIA",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Espacio del computador donde se guardan datos e instrucciones temporal o permanentemente.",
        "pista2": "La versión RAM es volátil y pierde su contenido al apagar el equipo."},
    {"palabra": "CIBERSEGURIDAD",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Disciplina tecnológica dedicada a proteger sistemas, redes y datos digitales.",
        "pista2": "Busca prevenir accesos no autorizados, robos de información y ataques informáticos."},
    { "palabra": "SERVIDOR",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Computadora de alto rendimiento que gestiona recursos y servicios en una red.",
        "pista2": "Suele utilizar sistemas operativos como Linux o Windows Server para alojar sitios web."},
    {"palabra": "ALMACENAMIENTO",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Acción de conservar información de forma permanente en dispositivos no volátiles.",
        "pista2": "Se realiza en discos duros, unidades SSD, memorias USB o en la nube."},
    {"palabra": "ESTRUCTURA",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Disposición y orden de las partes dentro de un todo o sistema.",
        "pista2": "En programación define cómo se organizan los datos en memoria para usarlos eficientemente."},
    {"palabra": "INTERFAZ",
        "categoria": "Ingeniería y Ciencia",
        "pista1": "Medio visual o de texto que permite la comunicación entre el usuario y el sistema.",
        "pista2": "Las siglas GUI se refieren a su versión gráfica con íconos, botones y ventanas."},

    # --- Categoría 3: Cultura General (10 palabras) ---
    {"palabra": "ECUADOR",
        "categoria": "Cultura General",
        "pista1": "País sudamericano atravesado por la línea imaginaria que divide al planeta.",
        "pista2": "Su capital es Quito y alberga el archipiélago de las Islas Galápagos."},
    {"palabra": "ASTRONOMIA",
        "categoria": "Cultura General",
        "pista1": "Ciencia natural que estudia los cuerpos celestes y los fenómenos del universo.",
        "pista2": "Analiza planetas, estrellas, galaxias y cometas mediante telescopios."},
    {"palabra": "FILOSOFIA",
        "categoria": "Cultura General",
        "pista1": "Disciplina dedicada a la reflexión crítica sobre el conocimiento y la existencia.",
        "pista2": "Su nombre proviene del griego y significa literalmente 'amor por la sabiduría'."},
    {"palabra": "MONTAÑA",
        "categoria": "Cultura General",
        "pista1": "Elevación natural de gran altura sobre la superficie terrestre.",
        "pista2": "La cordillera de los Andes reúne algunas de las más altas de América."},
    {"palabra": "BIBLIOTECA",
        "categoria": "Cultura General",
        "pista1": "Espacio organizado donde se conservan y consultan colecciones de libros.",
        "pista2": "La más famosa de la antigüedad estuvo ubicada en la ciudad de Alejandría."},
    {"palabra": "ORQUESTA",
        "categoria": "Cultura General",
        "pista1": "Agrupación musical numerosa que interpreta obras sinfónicas en conjunto.",
        "pista2": "Cuenta con un director que coordina a todos los músicos, similar a un sistema operativo."},
    { "palabra": "GALAPAGOS",
        "categoria": "Cultura General",
        "pista1": "Archipiélago volcánico del océano Pacífico famoso por su biodiversidad única.",
        "pista2": "Inspiró a Charles Darwin para formular su teoría de la evolución."},
    {"palabra": "CONTINENTE",
        "categoria": "Cultura General",
        "pista1": "Gran extensión de tierra firme separada por océanos.",
        "pista2": "América, Europa, Asia, África, Oceanía y la Antártida son ejemplos de ello."},
    {"palabra": "LITERATURA",
        "categoria": "Cultura General",
        "pista1": "Arte que utiliza la palabra escrita u oral como medio de expresión.",
        "pista2": "Abarca géneros como la novela, la poesía, el cuento y el teatro."},
    {"palabra": "ENERGIA",
        "categoria": "Cultura General",
        "pista1": "Capacidad de un cuerpo o sistema para realizar un trabajo o producir cambios.",
        "pista2": "Según la física, no se crea ni se destruye, solo se transforma."}]

NIVELES = {"1": {"nombre": "Fácil", "vidas": 8},
    "2": {"nombre": "Normal", "vidas": 6},
    "3": {"nombre": "Difícil", "vidas": 5}}


# ==============================================================================
# 2. CAPA DE COMUNICACIÓN (Communication Layer)
# Filtra y recupera las categorías y palabras sin repetir durante la sesión.
# ==============================================================================

palabras_usadas_sesion = set()


def obtener_categorias():
    """Devuelve la lista ordenada de categorías disponibles en el banco."""
    categorias = []
    for item in BANCO_PALABRAS:
        if item["categoria"] not in categorias:
            categorias.append(item["categoria"])
    return categorias


def recuperar_palabra_secreta(categoria_elegida):
    """Selecciona aleatoriamente una palabra de la categoría elegida
    evitando repeticiones hasta agotar las palabras disponibles."""
    if categoria_elegida == "Todas":
        candidatas = BANCO_PALABRAS
    else:
        candidatas = [p for p in BANCO_PALABRAS if p["categoria"] == categoria_elegida]

    disponibles = [p for p in candidatas if p["palabra"] not in palabras_usadas_sesion]

    # Si ya se jugaron todas las palabras de esa categoría, reinicia el registro de esa categoría

    if not disponibles:
        for p in candidatas:
            palabras_usadas_sesion.discard(p["palabra"])
        disponibles = candidatas

    seleccion = random.choice(disponibles)
    palabras_usadas_sesion.add(seleccion["palabra"])
    return seleccion


# ==============================================================================
# 3. CAPA DE APLICACIÓN / LÓGICA (Application Layer)
# Mapeo a guiones, validación de letras, pistas con costo de vida y fin de juego.
# ==============================================================================
def pasar_palabra_a_guiones(palabra_secreta):
    """Convierte cada carácter de la palabra secreta en un guion bajo ('_')."""
    return ["_" for _ in palabra_secreta]


def validar_letra(letra, palabra_secreta, tablero_guiones):
    """
    Comprueba si la letra pertenece a la palabra secreta.
    Si existe, sustituye los guiones correspondientes y devuelve True.
    """
    acierto = False
    for i, caracter in enumerate(palabra_secreta):
        if caracter == letra:
            tablero_guiones[i] = letra
            acierto = True
    return acierto


def revelar_una_letra_oculta(palabra_secreta, tablero_guiones, letras_usadas):
    """
    Pista adicional opcional: elige una letra aún oculta y la revela en todo el tablero.
    """
    ocultas = [palabra_secreta[i] for i in range(len(palabra_secreta)) if tablero_guiones[i] == "_"]
    if not ocultas:
        return None
    letra_revelada = random.choice(ocultas)
    validar_letra(letra_revelada, palabra_secreta, tablero_guiones)
    if letra_revelada not in letras_usadas:
        letras_usadas.append(letra_revelada)
    return letra_revlada


def evaluar_victoria(tablero_guiones):
    """Devuelve True cuando no queda ningún guion bajo pendiente."""
    return "_" not in tablero_guiones


def evaluar_derrota(vidas_restantes):
    """Devuelve True cuando las vidas llegan a cero."""
    return vidas_restantes <= 0


# ==============================================================================
# 4. CAPA DE PRESENTACIÓN (Presentation Layer - User Interface)
# Menús interactivos, dibujo ASCII proporcional y bucle de partida en consola.
# ==============================================================================
def dibujar_ahorcado(errores, max_vidas):
    """Muestra la figura del ahorcado escalada proporcionalmente al nivel elegido."""
    etapas = [
        """+---+
           |   |
               |
               |
               |
               |
        =========
        """,
        """
           +---+
           |   |
           O   |
               |
               |
               |
        =========
        """,
        """
           +---+
           |   |
           O   |
           |   |
               |
               |
        =========
        """,
        """
           +---+
           |   |
           O   |
          /|   |
               |
               |
        =========
        """,
        """
           +---+
           |   |
           O   |
          /|\\  |
               |
               |
        =========
        """,
        """
           +---+
           |   |
           O   |
          /|\\  |
          /    |
               |
        =========
        """,
        """
           +---+
           |   |
           O   |
          /|\\  |
          / \\  |
               |
        =========
        """
    ]

    if errores <= 0:
        indice = 0
    elif errores >= max_vidas:
        indice = 6
    else:
        indice = min(5, max(1, round((errores / max_vidas) * 6)))

    print(etapas[indice])


def seleccionar_categoria():
    """Menú inicial para que el usuario elija la categoría de palabras."""
    categorias = obtener_categorias()
    print("\n--- SELECCIÓN DE CATEGORÍA ---")
    print("  0. Todas las categorías (30 palabras)")
    for idx, cat in enumerate(categorias, start=1):
        cantidad = sum(1 for p in BANCO_PALABRAS if p["categoria"] == cat)
        print(f"  {idx}. {cat} ({cantidad} palabras)")

    while True:
        opcion = input("\nElige el número de categoría: ").strip()
        if opcion == "0":
            return "Todas"
        if opcion.isdigit() and 1 <= int(opcion) <= len(categorias):
            return categorias[int(opcion) - 1]
        print("[!] Opción inválida. Ingresa un número del menú.")


def seleccionar_nivel():
    """Menú inicial para que el usuario elija el nivel de dificultad (vidas)."""
    print("\n--- SELECCIÓN DE NIVEL DE DIFICULTAD ---")
    for clave, info in NIVELES.items():
        print(f"  {clave}. {info['nombre']} ({info['vidas']} vidas)")

    while True:
        opcion = input("\nElige el número de nivel (1-3): ").strip()
        if opcion in NIVELES:
            return NIVELES[opcion]
        print("[!] Opción inválida. Ingresa 1, 2 o 3.")


def jugar_partida(categoria_elegida, nivel_info):
    """Ejecuta una partida completa del Juego del Ahorcado."""
    registro = recuperar_palabra_secreta(categoria_elegida)
    palabra_secreta = registro["palabra"]
    tablero_guiones = pasar_palabra_a_guiones(palabra_secreta)

    max_vidas = nivel_info["vidas"]
    errores = 0
    letras_usadas = []

    # Control de pistas desbloqueadas durante la partida

    pista1_usada = False
    pista2_usada = False

    print("\n" + "=" * 65)
    print(f"  NUEVA PARTIDA | Nivel: {nivel_info['nombre']} | Categoría: {registro['categoria']}")
    print("=" * 65)

    while True:
        vidas_restantes = max_vidas - errores
        dibujar_ahorcado(errores, max_vidas)

        # Palabra siempre en una sola línea clara
        print(f"  PALABRA SECRETA ({len(palabra_secreta)} letras):  " + " ".join(tablero_guiones))
        print(f"  VIDAS RESTANTES: {vidas_restantes} / {max_vidas}")
        print(f"  LETRAS USADAS  : {', '.join(letras_usadas) if letras_usadas else 'Ninguna'}")

        # Mostrar pistas ya desbloqueadas para referencia constante

        if pista1_usada:
            print(f"\n  [Pista 1]: {registro['pista1']}")
        if pista2_usada:
            print(f"  [Pista 2]: {registro['pista2']}")

        # Opciones de turno: siempre se puede elegir letra directamente o pedir pistas si hay vidas > 1

        print("\n" + "-" * 65)
        print("  ¿Qué deseas hacer?")
        print("   • Escribe una LETRA (A-Z, Ñ) directamente para adivinar.")

        if vidas_restantes > 1:
            estado_p1 = "Ya usada" if pista1_usada else "Disponible (-1 vida)"
            estado_p2 = "Ya usada" if pista2_usada else "Disponible (-1 vida)"
            print(f"   • Escribe [1] para Pista 1 (Definición)      -> {estado_p1}")
            print(f"   • Escribe [2] para Pista 2 (Pista adicional) -> {estado_p2}")
            print("   • Escribe [3] para Revelar una letra oculta  -> Disponible (-1 vida)")
        else:
            print("   • [Pistas bloqueadas]: Solo te queda 1 vida; debes ingresar una letra.")
        print("-" * 65)

        entrada = input("  Tu elección (Letra o 1/2/3): ").strip().upper()

        # --- Manejo de Pista 1 ---

        if entrada == "1":
            if pista1_usada:
                print("\n[!] Ya solicitaste la Pista 1 anteriormente.")
            elif vidas_restantes <= 1:
                print("\n[!] No tienes vidas suficientes para pedir una pista (necesitas al menos 2 vidas).")
            else:
                pista1_usada = True
                errores += 1
                print(f"\n[PISTA 1 DESBLOQUEADA] (-1 vida): {registro['pista1']}")
            continue

        # --- Manejo de Pista 2 ---

        if entrada == "2":
            if pista2_usada:
                print("\n[!] Ya solicitaste la Pista 2 anteriormente.")
            elif vidas_restantes <= 1:
                print("\n[!] No tienes vidas suficientes para pedir una pista (necesitas al menos 2 vidas).")
            else:
                pista2_usada = True
                errores += 1
                print(f"\n[PISTA 2 DESBLOQUEADA] (-1 vida): {registro['pista2']}")
            continue

        # --- Manejo de Pista 3 (Revelar letra oculta) ---

        if entrada == "3":
            if vidas_restantes <= 1:
                print("\n[!] No tienes vidas suficientes para revelar una letra (necesitas al menos 2 vidas).")
            else:
                errores += 1
                letra_extra = revelar_una_letra_oculta(palabra_secreta, tablero_guiones, letras_usadas)
                if letra_extra:
                    print(f"\n[LETRA REVELADA] (-1 vida): Se ha descubierto la letra '{letra_extra}'.")
                    if evaluar_victoria(tablero_guiones):
                        print("\n" + "=" * 65)
                        print(f"  ¡FELICIDADES, HAS GANADO! La palabra era: {palabra_secreta}")
                        print("=" * 65)
                        return True
            continue

        # --- Validación de letra ingresada directamente ---

        if len(entrada) != 1 or not entrada.isalpha():
            print("\n[!] Entrada no válida. Ingresa UNA sola letra (A-Z, Ñ) o elige 1, 2 o 3 para pistas.")
            continue

        if entrada in letras_usadas:
            print(f"\n[!] Ya intentaste con la letra '{entrada}'. Prueba con una diferente.")
            continue

        letras_usadas.append(entrada)

        # Evaluación de la letra en la Capa de Aplicación
        
        if validar_letra(entrada, palabra_secreta, tablero_guiones):
            print(f"\n[✓] ¡Bien hecho! La letra '{entrada}' SÍ está en la palabra.")
            if evaluar_victoria(tablero_guiones):
                print("\n" + "=" * 65)
                print(f"  ¡FELICIDADES, HAS GANADO! La palabra era: {palabra_secreta}")
                print(f"  Definición: {registro['pista1']}")
                print("=" * 65)
                return True
        else:
            errores += 1
            print(f"\n[X] Error: La letra '{entrada}' NO está en la palabra.")
            if evaluar_derrota(max_vidas - errores):
                dibujar_ahorcado(errores, max_vidas)
                print("=" * 65)
                print("  HAS PERDIDO. Se agotaron todas tus vidas.")
                print(f"  La palabra secreta era: {palabra_secreta}")
                print(f"  Definición: {registro['pista1']}")
                print("=" * 65)
                return False


def main():
    """Punto de entrada principal con control de sesión y manejo de excepciones."""
    partidas_jugadas = 0
    victorias = 0

    print("=" * 65)
    print("       JUEGO DEL AHORCADO - LÓGICA DE PROGRAMACIÓN (UIDE)")
    print(f"       Banco disponible: {len(BANCO_PALABRAS)} palabras con pistas")
    print("=" * 65)

    try:
        while True:
            categoria = seleccionar_categoria()
            nivel = seleccionar_nivel()

            gano = jugar_partida(categoria, nivel)
            partidas_jugadas += 1
            if gano:
                victorias += 1

            print(f"\nResumen de sesión -> Partidas: {partidas_jugadas} | Victorias: {victorias}")
            continuar = input("¿Deseas jugar otra partida? (S/N): ").strip().upper()
            if continuar != "S":
                print("\nGracias por jugar al Ahorcado. ¡Hasta pronto!")
                break
    except KeyboardInterrupt:
        print("\n\nJuego interrumpido por el usuario. ¡Hasta pronto!")
        sys.exit(0)


if __name__ == "__main__":
    main()
    
