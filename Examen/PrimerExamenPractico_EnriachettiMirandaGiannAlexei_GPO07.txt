//Enriachetti Miranda Giann Alexei 
//Grupo:07
//Fecha:13/03/2026
//Primer Examen Parcial 
#include <stdio.h>
#include <stdlib.h>

int main()
{
	int n=0, nuevoTamano=0;//Declaracion de variables enteras y inicializarlas
	float *arregloCalificaciones, acumuladorCalificaciones=0,promedio=0;//declaracion de apuntador y variables 00reales
//1.-Pedir numero de usuarios.
	do {
		printf("\n\t¿Cuantos estudiantes desea ingresar?: ");
		scanf("%i",&n);//pide cuantos estudiantes registrar
		if(n <1) {//valida que el numero de estudiantes sea entero y mayor que cero
			printf("\n\tIngrese al menos un estudiante\n");
		}
	}	while(n<1);//Hace ciclo hasta que cumpla la condicion 

//2.-Reservar memoria mediante dinamicamente mediante malloc para almacenar calificaciones tipo float
	arregloCalificaciones=(float*)malloc(n * sizeof(float));//Declaracion de memoria dinamica  para el arreglo real de calificaciones
	if (arregloCalificaciones == NULL) {
		printf("\n\tError en el programa.\n");//Imprime un mensaje de alerta en caso de que no se haya declarado correctamente el arreglo en el malloc
		return 1;//termina el programa
	}

//3.- Capturar datos de las calificaciones y el promedio general
	for(int i=0; i<n; i++) {//ciclo para pedir las calificaciones
		printf("\n\tCalificacion del estudiante %i: ",i+1);
		scanf("%f",&arregloCalificaciones[i]);//registro de calificaciones en el arreglo
		acumuladorCalificaciones=acumuladorCalificaciones+arregloCalificaciones[i];//acumulador de calificaciones
	}
//4.- Mostrar todas las calificaciones y el promedio final
	promedio=acumuladorCalificaciones/n;//calculo de promedio
	printf("\n\tPromedio inicial: %.2f\n",promedio);
	
//5.-Preguntar al usuario si desea agregar mas estudiantes; si responde si, usar realloc()para ampliar el tamano del arreglo.
	do {
		printf("\n\t¿Deseas agregar mas estudiantes?(cantidad, 0 para no): ");//pregunta si quiere agregar mas estudiantes
		scanf("%i",&nuevoTamano);//registra los nuevos estudiantes
		if(nuevoTamano<0) {
			printf("\n\tIngrese un numero valido\n");
		}
	}	while(nuevoTamano<0);//ciclo que valida la condicion
	if(nuevoTamano>0) {//En caso de que el usuario quiera agregar mas se hatra lo siguiente
		float *ptr = (float *)realloc(arregloCalificaciones,(n+nuevoTamano) * sizeof(float));//redimension del arreglo y apuntador temporal
		if (ptr == NULL) {
			printf("\n\tError en el programa.\n");
			return 1;//Se envia mensaje de alerta y cierra el programa en caso de que no se haya registrado bien las el arreglo
		}
		
//6.-Capturar las nuevas calificaciones y recalcular el promedio total.
		arregloCalificaciones = ptr;//se declara el nuevo tamano del arreglo
		for(int i=n; i<(n+nuevoTamano); i++) {//ciclo para registro de los nuevos estudiantes
			printf("\n\tCalificacion del estudiante %i: ",i+1);
			scanf("%f",&arregloCalificaciones[i]);
			acumuladorCalificaciones=acumuladorCalificaciones+arregloCalificaciones[i];
		}
		n=n+nuevoTamano;//se guarda el nuevo tamaño de registro de estudiantes
	}
	printf("\n\t===Calificaciones Registradas==");
	for(int i=0; i<n; i++) {//se imprime en ciclo la lista de calificaciones
		printf("\n\tEstudiante %i: %.2f",i+1,arregloCalificaciones[i]);
	}
	promedio=acumuladorCalificaciones/n;//se calcula el promedio final

	printf("\n\tPromedio general: %.2f",promedio);//se imprime el promedio
	
//7.-Liberar la memoria utilizada al final del programa con free().
	free(arregloCalificaciones);//se libera la memoria para evitar fugas de memoria
	arregloCalificaciones = NULL;//se elimina la direccion de memoria 
	printf("\n\tMemoria liberada correctamente");
	return 0;
}
