# -Eliminaci-n-de-cursos-uso-de-listas-funciones-y-modularizaci-n
 Eliminación de cursos, uso de listas, funciones y modularización
#4. Contar cursos aprobados y reprobados
def contar_aprobados_reprobados():
    aprobados = 0
    reprobados = 0
    for nota in notas:
        if nota >= 61:
            aprobados += 1
        else:
            reprobados += 1
    print(f"\n Aprobados: {aprobados}")
    print(f"Reprobados: {reprobados}")
    
#5. Buscar curso por nombre (búsqueda lineal)

def busqueda_curso_lineal():
    nombre = input("Ingrese el nombre del cursos a buscar: ").strip()
    for i in range(len(cursos)):
        if cursos[i].lower() == nombre.lower():
            print(f"\nCurso encontrado: {cursos[i]} - Nota: {notas[i]}")
            return
    print("Curso no encontrado")
    
   
#6. Actualizar Nota 
def actualizar_nota():
    nombre = input("Ingrese el nombre del curso: ").strip()
    
   if nombre in cursos:
        i = cursos.index(nombre)
        print(f"Nota actual de {nombre}: {notas[i]}")
        
   try:
            nueva = float(input("Ingrese la nueva nota: "))
            if 0 <= nueva <= 100:
                
   historial_cambios.append(f"{nombre} | Nota anterior: {notas[i]} | Nueva nota: {nueva}")
               notas[i] = nueva
               print("Nota Actualizada")
            else:("la Nota debe estar entre 0 y 100")
        except ValueError:
            print("Ingrese un número válido") 
    else:
        ("Curso no encontrado")    
        
#7. Eliminar Curso
def eliminar_curso():
    mostrar_cursos()    
    try:
        pos = int(input("Ingrese el número de cursos a eliminar: ")) - 1 
        if 0 <= pos < len(cursos):
            eliminado = cursos.pop(pos)
            nota_eliminada = notas.pop(pos)
            print(f" Curso '{eliminado}' eliminado (nota {nota_eliminada}).")
        else:
            print("Número Inválido")   
    except ValueError:
        print("Debe ingresar un número válido")
