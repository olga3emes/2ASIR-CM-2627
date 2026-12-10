Reto integrador: Git, GitHub y Redes

**Práctica de control de versiones, colaboración y documentación de infraestructura**

# Contexto
Trabajas como administrador/a de sistemas en una empresa ficticia llamada NetSolutions. El equipo necesita documentar y desplegar una pequeña infraestructura de red utilizando Git y GitHub para controlar versiones y colaborar.
# Objetivos
Utilizar Git de forma profesional.

Trabajar con repositorios remotos en GitHub.

Documentar una infraestructura de red.

Gestionar ramas y resolver conflictos.

Aplicar buenas prácticas de colaboración.
# Situación inicial
Debéis crear un repositorio llamado:

`red-empresa`

La empresa quiere documentar:

Topología de red.

Direccionamiento IP.

Configuración de VLANs.

Configuración de routers y switches.

Procedimiento de copias de seguridad.
# 1. Crear el repositorio
Crear un repositorio público en GitHub.

Clonarlo en vuestro equipo.

Crear la siguiente estructura:

`red-empresa` `├── README.md` `├── docs` `│   ├── topologia.md` `│   ├── direccionamiento.md` `│   └── vlanes.md` `├── configuraciones` `│   ├── router.txt` `│   └── switch.txt` `└── backups`

Realizar el primer commit:

`git add .` `git commit -m "Estructura inicial del proyecto"` `git push origin main`
# 2. Documentación de la red
Completar los archivos Markdown.
## Topología
La empresa dispone de:

1 router

2 switches

3 VLANs

20 PCs

Crear un esquema en texto:

`Internet` `    |` `  Router ` `    |` `  Switch Core ` `   /     \` `SW1      SW2`
## Direccionamiento
Definir:

| **Red** | **VLAN** | **Gateway** |
| --- | --- | --- |
| 192.168.10.0/24 | Administración | 192.168.10.1 |
| 192.168.20.0/24 | Ventas | 192.168.20.1 |
| 192.168.30.0/24 | Soporte | 192.168.30.1 |
# 3. Trabajo con ramas
Crear una rama:

`git checkout -b vlanes`

Modificar el archivo:

`docs/vlanes.md`

Añadiendo:

`# VLAN 10 - Administración` `# VLAN 20 - Ventas` `# VLAN 30 - Soporte`

Subir la rama:

`git push origin vlanes`
# 4. Pull Request
Desde GitHub:

Crear Pull Request.

Revisar cambios.

Hacer merge con main.
# 5. Simulación de conflicto
El alumno A modifica:

`VLAN 20 - Departamento Comercial`

El alumno B modifica:

`VLAN 20 - Ventas Nacionales`

Ambos hacen commit y push. Resolver el conflicto generado:

`<<<<<<< HEAD` `VLAN 20 - Departamento Comercial` `=======` `VLAN 20 - Ventas Nacionales` `>>>>>>> rama`

Explicar la solución adoptada.
# 6. Etiquetado de versiones
Crear la versión estable:

`git tag -a v1.0 -m "Versión estable de la infraestructura"` `git push origin v1.0`
# Desafío avanzado
Crear una rama:

`git checkout -b seguridad`

Añadir un archivo:

`docs/seguridad.md`

Documentando:

Política de contraseñas.

VLAN de gestión.

Acceso SSH.

ACLs básicas.

Copias de seguridad.

Fusionar la rama con main mediante Pull Request.
# Entregables
URL del repositorio GitHub.

Capturas de pantalla de la creación del repositorio, clonado, commits realizados, creación de ramas, Pull Request, resolución de conflictos y tag v1.0.

Documento PDF explicando los pasos realizados.
# Rúbrica (10 puntos)


| **Criterio** | **Puntos** |
| --- | --- |
| Creación correcta del repositorio | 1 |
| Estructura de carpetas | 1 |
| Uso de commits descriptivos | 2 |
| Gestión de ramas | 2 |
| Pull Request correctamente realizado | 1 |
| Resolución de conflictos | 2 |
| Tag de versión | 1 |
## Bonus (+1)
Implementar un diagrama de red con draw.io, exportarlo a PNG y añadirlo al repositorio mostrando las VLAN y los enlaces troncales.
