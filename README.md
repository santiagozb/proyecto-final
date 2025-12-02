# proyecto-final
SAFEKEY VAULT+ – README Oficial
1. Descripción General
SAFEKEY VAULT+ es un gestor de contraseñas desarrollado en Python bajo principios de programación básica, diseño modular, recursividad, manejo de archivos y cifrado simple. Permite guardar, cifrar, consultar, editar y eliminar contraseñas de forma segura mediante consola.
El sistema incluye:
•	Acceso con contraseña maestra
•	Cifrado con César o cifrado recursivo
•	Análisis de fortaleza de contraseñas
•	Generador de contraseñas seguras
•	Búsqueda inteligente (incluye búsqueda recursiva)
•	Registro de acciones en log
•	Validación recursiva de integridad de datos
•	Guardado y carga desde archivos

2. Instrucciones de Instalación
Requisitos
•	Python 3.8 o superior
•	No requiere librerías externas
Ejecución
Ejecute:
python main.py
3. Instrucciones de Uso
3.1 Inicio del programa
Al ejecutar el sistema:
1.	Se solicitará la contraseña maestra
2.	Si es la primera vez, se le pedirá crear una
3.	Si falla 3 veces, el sistema se bloquea
3.2 Menú principal
Una vez dentro, puede realizar:
A. Agregar contraseña nueva
•	Ingrese nombre del servicio (ej. "Gmail")
•	Ingrese usuario/correo
•	Ingrese la contraseña
•	Elija método de cifrado
•	El sistema analiza la seguridad
B. Consultar contraseñas
•	Listar servicios
•	Ver datos individuales
•	Descifrar contraseña bajo petición
C. Editar una contraseña
Permite modificar contraseña, usuario o servicio.
D. Eliminar contraseña
Elimina el registro y lo deja anotado en el log.
E. Generar contraseña segura
Puede elegir:
•	longitud
•	incluir mayúsculas
•	incluir números
•	incluir símbolos
F. Buscar contraseñas
El sistema permite:
•	búsqueda por servicio
•	búsqueda por usuario
•	búsqueda por coincidencia parcial (recursiva)
G. Log de acciones
Cada acción se registra con fecha simulada.
H. Revisión recursiva de integridad
El sistema:
•	detecta registros corruptos
•	reconoce métodos no válidos
•	corrige o elimina entradas dañadas

4. Estructura de Archivos
•	master.key → contraseña maestra cifrada
•	vault.txt → almacenamiento principal de contraseñas
•	log.txt → registro de acciones
•	config.dat (opcional) → datos secundarios

5. Casos de Prueba
A continuación se incluyen pruebas diseñadas para validar cada módulo.
Caso 1: Registro de nueva contraseña
Entrada:
•	Servicio: Gmail
•	Usuario: ejemplo@gmail.com
•	Contraseña: H0laMundo!23
•	Método cifrado: César
Resultado esperado:
•	Contraseña guardada cifrada
•	Registro agregado al log
•	Análisis de fortaleza → "Fuerte" o "Muy fuerte"

Caso 2: Consulta de contraseña existente
Entrada:
•	Servicio solicitado: Gmail
•	Solicitud de descifrado: Sí
Resultado esperado:
•	Se muestra usuario y contraseña original
•	Acción registrada en log

Caso 3: Edición de contraseña
Entrada:
•	Servicio: Gmail
•	Nueva contraseña: NuevoPass2024!
Resultado esperado:
•	Registro modificado en vault.txt
•	Cifrado actualizado
•	Acción en log

Caso 4: Eliminación de un registro
Entrada:
•	Servicio a eliminar: Discord
Resultado esperado:
•	Registro eliminado
•	Acción "Eliminada contraseña para 'Discord'" registrada

Caso 5: Generador de contraseñas
Entrada:
•	longitud: 16
•	incluir números: sí
•	incluir símbolos: sí
Resultado esperado:
•	contraseña aleatoria generada
•	sin caracteres repetidos más de 3 veces

Caso 6: Búsqueda recursiva por coincidencia parcial
Entrada:
•	Texto buscado: "mai"
Resultado esperado:
•	Coincidencia → Gmail

Caso 7: Integridad recursiva
Entrada:
•	archivo vault.txt con entradas corruptas simuladas
Resultado esperado:
•	Entradas inválidas removidas
•	Advertencias mostradas al usuario
