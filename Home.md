# Estructuras de Datos y Algoritmos

# **Descarga**
https://github.com/jserodio/Estructuras-de-Datos-y-Algoritmos-2/releases/latest

## Requisitos:
http://www.7-zip.org/

Para instalar 7-zip en Ubuntu:
``sudo apt-get install p7zip-full``

Extraer:
``7z x gestion-peliculas.7z``

## Intrucciones
### WINDOWS
Instalar y actualizar Java.  

	Doble click en 'Win-ejecutame.bat'.
	
### Ubuntu GNU/Linux
Verificar que se tiene la ultima version de java (tiene que salir: openjdk version "1.8.0_91")  

		java -version
	
En caso de tener java antiguo, desintalar:  

		apt-get remove open openjdk-*
		apt-get autoremove
	
Instalar ultima versión:  

		add-apt-repository ppa:openjdk-r/ppa
		apt-get update
		apt-get install openjdk-8-jre
		
Ejecutar shell script:  

		./Lin-ejecutame.sh
