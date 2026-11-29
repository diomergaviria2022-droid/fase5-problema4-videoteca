# fase5-problema4-videoteca
Solución Problema 4 - Videoteca Digital - Fase 5 UNAD
"""
Curso: Fundamentos de Programación (Código: 213022)
Fase 5 - Evaluación Final POA
Problema 4: Videoteca Digital - Criterios de popularidad y actualidad

Estudiante: Diomer Stiven Gaviria Marin
"""

# Matriz del catálogo: [Título, Año de lanzamiento, Calificación (1 a 10), Género]
# Se incluyen al menos 7 títulos
catalogo = [
    ["Inception", 2010, 8.8, "Ciencia Ficción"],
    ["Interstellar", 2014, 8.6, "Ciencia Ficción"],
    ["The Dark Knight", 2008, 9.0, "Acción"],
    ["Parasite", 2019, 8.6, "Drama"],
    ["Dune", 2021, 8.0, "Ciencia Ficción"],
    ["Oppenheimer", 2023, 8.3, "Biografía"],
    ["Barbie", 2023, 6.9, "Comedia"],
    ["Spider-Man: Across the Spider-Verse", 2023, 8.7, "Animación"],
    ["Everything Everywhere All at Once", 2022, 7.9, "Ciencia Ficción"],
    ["The Batman", 2022, 7.8, "Acción"],
]


def contar_titulos_que_cumplen(matriz, umbral_calificacion, anio_limite):
    """
    Función que cuenta cuántos títulos cumplen simultáneamente:
    - Calificación >= umbral_calificacion
    - Año de lanzamiento >= anio_limite

    Parámetros:
        matriz (list): Lista de listas con formato [Título, Año, Calificación, Género]
        umbral_calificacion (float): Valor mínimo de calificación exigido
        anio_limite (int): Año mínimo de lanzamiento exigido

    Retorna:
        int: Cantidad de títulos que cumplen ambos criterios
    """
    contador = 0

    # Estructura de repetición para recorrer toda la matriz
    for pelicula in matriz:
        # Desempaquetado de la fila
        titulo = pelicula[0]
        anio = pelicula[1]
        calificacion = pelicula[2]
        genero = pelicula[3]

        # Estructura de control: verifica ambos criterios al mismo tiempo
        if calificacion >= umbral_calificacion and anio >= anio_limite:
            contador = contador + 1
            # Opcional: se puede imprimir cada título que cumple (útil para verificación)
            # print(f"  - {titulo} ({anio}) - Calificación: {calificacion}")

    return contador


def mostrar_informe(matriz, umbral, anio_limite, total):
    """
    Muestra el informe final con los resultados.
    """
    print("=" * 60)
    print("INFORME DE TÍTULOS QUE CUMPLEN CRITERIOS")
    print("Videoteca Digital - Popularidad y Actualidad")
    print("=" * 60)
    print(f"Umbral de calificación definido : {umbral}")
    print(f"Año límite establecido          : {anio_limite}")
    print(f"Total de títulos en el catálogo : {len(matriz)}")
    print("-" * 60)
    print(f"Número total de títulos que cumplen ambos criterios: {total}")
    print("=" * 60)


# ===================== PROGRAMA PRINCIPAL =====================
if __name__ == "__main__":
    # Definición de los umbrales (criterios de negocio)
    UMBRAL_CALIFICACION = 8.0   # Calificación mínima
    ANIO_LIMITE = 2015          # Año mínimo de lanzamiento

    # Llamada a la función que realiza el conteo
    total_cumplen = contar_titulos_que_cumplen(
        catalogo,
        UMBRAL_CALIFICACION,
        ANIO_LIMITE
    )

    # Generación del informe de salida
    mostrar_informe(catalogo, UMBRAL_CALIFICACION, ANIO_LIMITE, total_cumplen)
