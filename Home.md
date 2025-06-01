🚨 ¿Para qué sirve?
Script de emergencia diseñado para administradores y desarrolladores que necesitan recuperar rápidamente un sitio WordPress cuando:

Un plugin o tema causa un error crítico (pantalla blanca de la muerte)
El sitio no responde y no puedes acceder al panel de administración
Necesitas hacer mantenimiento directo por SSH sin usar cPanel
Requieres diagnosticar problemas sin acceso web
🎯 Características principales
Gestión de Plugins
Ver listado completo de plugins instalados
Desactivar/reactivar plugins individualmente (por número o nombre)
Desactivar TODOS los plugins de emergencia con un clic
Sistema de respaldo automático antes de cambios masivos
Método seguro: renombra carpetas agregando 's' al final
Gestión de Temas
Listar todos los temas instalados
Desactivar temas problemáticos selectivamente
Forzar activación de temas por defecto (Twenty*)
Selección por número o nombre de tema
No requiere permisos especiales de WP-CLI
Diagnóstico y Reparación
Ver los últimos 20 errores de WordPress
Activar/desactivar modo DEBUG con un clic
Reparar permisos de archivos automáticamente
Limpiar todos los tipos de caché (transients, object cache, W3TC, WP Super Cache)
Verificar integridad de archivos core de WordPress
Opción de reinstalar WordPress core preservando contenido
Sistema de Respaldos
Backup individual de carpeta plugins
Backup individual de carpeta themes
Backup completo de wp-content
Confirmación antes de crear backups con tamaño estimado
Nombrado automático con timestamp
Almacenamiento organizado en ~/wp-backups
💻 Requisitos
Servidor Linux con WordPress instalado
Acceso SSH al servidor
WordPress instalado en /opt/bitnami/wordpress (ajustable)
Usuario con permisos sudo
Bash shell
🔧 Instalación
# Conectar por SSH
ssh -i tu-llave.pem usuario@tu-servidor

# Descargar el script
wget https://raw.githubusercontent.com/tu-usuario/tu-repo/main/wordpress-emergency.sh

# Dar permisos de ejecución
chmod +x wordpress-emergency.sh

# Ejecutar
./wordpress-emergency.sh
📖 Uso
El script presenta un menú interactivo con 17 opciones organizadas en categorías:

==================================
   WordPress Emergency Script     
==================================

GESTIÓN DE PLUGINS:
  1. Ver todos los plugins
  2. Desactivar UN plugin específico
  3. Reactivar UN plugin específico
  4. Desactivar TODOS los plugins
  5. Restaurar todos los plugins

GESTIÓN DE TEMAS:
  6. Ver todos los temas
  7. Cambiar tema activo
  8. Desactivar tema problemático
  9. Activar tema por defecto

DIAGNÓSTICO Y REPARACIÓN:
  10. Ver últimos errores
  11. Activar/Desactivar DEBUG
  12. Reparar permisos
  13. Limpiar caché
  14. Verificar integridad

RESPALDOS:
  15. Backup de plugins
  16. Backup de temas
  17. Backup completo wp-content

  0. Salir
🛡️ Características de seguridad
Confirmaciones: Solicita confirmación antes de acciones destructivas
Respaldos automáticos: Crea backups con timestamp antes de cambios masivos
Sin eliminación: Nunca borra archivos, solo los renombra
Validación: Verifica existencia de archivos/carpetas antes de operar
Permisos seguros: Mantiene permisos correctos de WordPress
🎨 Interfaz mejorada
Códigos de color para mejor legibilidad:

🟢 Verde: Operaciones exitosas
🟡 Amarillo: Información importante
🔴 Rojo: Errores y advertencias
Características adicionales:

Menú numerado fácil de navegar
Mensajes claros de confirmación
Indicadores de progreso
⚙️ Personalización
Puedes ajustar las rutas editando las variables al inicio del script:

WP_PATH="/opt/bitnami/wordpress"        # Ruta de WordPress
PLUGINS_PATH="$WP_PATH/wp-content/plugins"
THEMES_PATH="$WP_PATH/wp-content/themes"
BACKUP_DIR="$HOME/wp-backups"           # Directorio de respaldos
🚀 Casos de uso comunes
1. Plugin causó pantalla blanca
Opción 2: Desactivar el plugin problemático
O Opción 4: Desactivar todos los plugins
2. Tema roto el sitio
Opción 8: Desactivar tema problemático
WordPress activará automáticamente un tema por defecto
3. Necesitas ver qué está fallando
Opción 11: Activar modo DEBUG
Opción 10: Ver últimos errores
4. Mantenimiento preventivo
Opción 15-17: Crear respaldos
Opción 12: Reparar permisos
Opción 13: Limpiar caché
📝 Notas importantes
Diseñado específicamente para instalaciones Bitnami en AWS Lightsail
Compatible con otras instalaciones ajustando las rutas
No requiere herramientas adicionales (no necesita cPanel, Webmin, etc.)
Alternativa ligera a paneles de control pesados
Ideal para emergencias cuando el acceso web no funciona
🤝 Contribuciones
Las contribuciones son bienvenidas. Por favor:

Fork el proyecto
Crea tu rama de características (git checkout -b feature/NuevaCaracteristica)
Commit tus cambios (git commit -m 'Agregar nueva característica')
Push a la rama (git push origin feature/NuevaCaracteristica)
Abre un Pull Request
📄 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para más detalles.

👨‍💻 Autor
Creado para la comunidad de WordPress por desarrolladores que han sufrido demasiadas pantallas blancas de la muerte.

🙏 Agradecimientos
Comunidad WordPress
Equipo Bitnami
Usuarios de AWS Lightsail
⭐ Si este script te salvó el día, considera darle una estrella al repositorio!