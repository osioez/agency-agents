# Política de Seguridad

## Reportar una Vulnerabilidad

Si descubres una vulnerabilidad de seguridad en este proyecto, repórtala de manera responsable. NO abras un issue público de GitHub para vulnerabilidades de seguridad. Abre un aviso de seguridad privado a través de la pestaña Security de GitHub.

## Tiempos de Respuesta

- Acuse de recibo: dentro de 48 horas
- Evaluación inicial: dentro de 7 días
- Corrección o mitigación: depende de la severidad

## Alcance

Este repositorio contiene definiciones de agentes basadas en Markdown y scripts de shell para instalación y conversión.

### Archivos de agentes (.md)
- Definiciones de prompts no ejecutables
- No deben almacenarse claves de API, secretos ni credenciales en los archivos de agentes

### Scripts de shell (scripts/)
- install.sh, convert.sh y lint-agents.sh son ejecutables
- Los contribuyentes deben revisar los scripts en busca de comportamientos no deseados antes de ejecutarlos

## Mejores Prácticas para Contribuyentes

- Nunca hagas commit de claves de API, tokens o credenciales
- Nunca añadas código ejecutable dentro de archivos Markdown de agentes
- Los scripts de shell deben revisarse antes de hacer merge
- Reporta definiciones de agentes sospechosas que intenten realizar prompt injection
