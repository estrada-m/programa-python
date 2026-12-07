# programa-python
Jesus estrada Grupo(213022)_Fase5_JesusEstrada
"""
Nombre: Jesús David Estrada Martínez
Curso: Fundamentos de Programación (213022)
Actividad: Fase 5 - Evaluación Final POA
Problema 3: Control y reabastecimiento de inventario mediante matrices y funciones
"""

def calcular_cantidad_pedir(stock_actual, stock_minimo):
    """
    Determina la cantidad exacta a solicitar para un artículo según su stock.
    """
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    else:
        return 0


def generar_reporte_reabastecimiento(matriz_inventario):
    """
    Recorre la matriz de inventario e imprime el nombre del artículo
    junto con la cantidad exacta que debe solicitarse.
    """
    print("=" * 55)
    print(f"{'ARTÍCULO':<30} | {'CANTIDAD A PEDIR':<20}")
    print("=" * 55)

    for articulo in matriz_inventario:
        # Desempaquetado de columnas: [Código, Nombre, Stock actual, Stock mínimo]
        codigo = articulo[0]
        nombre = articulo[1]
        stock_actual = articulo[2]
        stock_minimo = articulo[3]

        cantidad_pedir = calcular_cantidad_pedir(stock_actual, stock_minimo)
        print(f"{nombre:<30} | {cantidad_pedir:<20}")

    print("=" * 55)


def main():
    # Matriz de inventario: [Código, Nombre, Stock actual, Stock mínimo requerido]
    inventario = [
        ["ART-001", "Teclado Mecánico RGB", 8, 15],
        ["ART-002", "Mouse Inalámbrico", 25, 20],
        ["ART-003", "Monitor 24 Pulgadas", 4, 10],
        ["ART-004", "Cable HDMI 2.0", 30, 30],
        ["ART-005", "Memoria USB 64GB", 12, 25],
        ["ART-006", "Audífonos Diadema", 18, 15]
    ]

    print("\nSISTEMA DE GESTIÓN DE INVENTARIO - REABASTECIMIENTO\n")
    generar_reporte_reabastecimiento(inventario)


# Punto de entrada del programa
if __name__ == "__main__":
    main()
