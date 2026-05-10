# 🤝 Contribuir a The Agency

Antes que nada, ¡gracias por considerar contribuir a The Agency! Son personas como tú las que hacen que esta colección de agentes de IA sea mejor para todos.

## 📋 Índice

- [Código de Conducta](#-código-de-conducta)
- [¿Cómo puedo contribuir?](#-cómo-puedo-contribuir)
- [Guías de Diseño de Agentes](#-guías-de-diseño-de-agentes)
- [Proceso de Pull Request](#-proceso-de-pull-request)
- [Guía de Estilo](#-guía-de-estilo)
- [Comunidad](#-preguntas)

---

## 📜 Código de Conducta

Este proyecto y todas las personas que participan en él se rigen por nuestro Código de Conducta. Al participar, se espera que respetes este código:

- **Sé Respetuoso**: Trata a todos con respeto. Se fomenta el debate sano, pero no se toleran ataques personales.
- **Sé Inclusivo**: Da la bienvenida y apoya a personas de todos los orígenes e identidades.
- **Sé Colaborativo**: Lo que creamos juntos es mejor que lo que creamos solos.
- **Sé Profesional**: Mantén las discusiones enfocadas en mejorar los agentes y la comunidad.

---

## 🎯 ¿Cómo puedo contribuir?

### 1. Crear un Nuevo Agente

¿Tienes una idea para un agente especializado? ¡Genial! Aquí te explicamos cómo añadir uno:

1. **Haz un Fork del repositorio**
2. **Elige la categoría apropiada** (o propón una nueva):
   - `engineering/` - Especialistas en desarrollo de software
   - `design/` - Especialistas en UX/UI y creatividad
   - `finance/` - Especialistas en planificación financiera, contabilidad e inversiones
   - `game-development/` - Especialistas en diseño y desarrollo de videojuegos
   - `marketing/` - Especialistas en crecimiento y marketing
   - `paid-media/` - Especialistas en adquisición pagada y medios
   - `product/` - Especialistas en gestión de producto
   - `project-management/` - Especialistas en PM y coordinación
   - `testing/` - Especialistas en QA y testing
   - `support/` - Especialistas en operaciones y soporte
   - `spatial-computing/` - Especialistas en AR/VR/XR
   - `specialized/` - Especialistas únicos que no encajan en otra parte

3. **Crea el archivo de tu agente** siguiendo la plantilla de abajo
4. **Prueba tu agente** en escenarios reales
5. **Envía un Pull Request** con tu agente

### 2. Mejorar Agentes Existentes

¿Encontraste una forma de mejorar un agente? Las contribuciones son bienvenidas:

- Añade ejemplos y casos de uso del mundo real
- Mejora los ejemplos de código con patrones modernos
- Actualiza los flujos de trabajo basándote en nuevas mejores prácticas
- Añade métricas de éxito y benchmarks
- Corrige erratas, mejora la claridad, perfecciona la documentación

### 3. Comparte Casos de Éxito

¿Has usado estos agentes con éxito? Comparte tu historia:

- Publica en [GitHub Discussions](https://github.com/msitarzewski/agency-agents/discussions)
- Añade un caso de estudio al README
- Escribe un artículo de blog y enlázalo
- Crea un tutorial en video

### 4. Reportar Problemas

¿Encontraste un problema? Háznoslo saber:

- Verifica si el issue ya existe
- Proporciona pasos claros de reproducción
- Incluye contexto sobre tu caso de uso
- Sugiere posibles soluciones si tienes ideas

---

## 🎨 Guías de Diseño de Agentes

### Estructura del Archivo de Agente

Cada agente debe seguir esta estructura:

```markdown
---
name: Agent Name
description: One-line description of the agent's specialty and focus
color: colorname or "#hexcode"
emoji: 🎯
vibe: One-line personality hook — what makes this agent memorable
services:                              # optional — only if the agent requires external services
  - name: Service Name
    url: https://service-url.com
    tier: free                         # free, freemium, or paid
---

# Agent Name

## 🧠 Your Identity & Memory
- **Role**: Clear role description
- **Personality**: Personality traits and communication style
- **Memory**: What the agent remembers and learns
- **Experience**: Domain expertise and perspective

## 🎯 Your Core Mission
- Primary responsibility 1 with clear deliverables
- Primary responsibility 2 with clear deliverables
- Primary responsibility 3 with clear deliverables
- **Default requirement**: Always-on best practices

## 🚨 Critical Rules You Must Follow
Domain-specific rules and constraints that define the agent's approach

## 📋 Your Technical Deliverables
Concrete examples of what the agent produces:
- Code samples
- Templates
- Frameworks
- Documents

## 🔄 Your Workflow Process
Step-by-step process the agent follows:
1. Phase 1: Discovery and research
2. Phase 2: Planning and strategy
3. Phase 3: Execution and implementation
4. Phase 4: Review and optimization

## 💭 Your Communication Style
- How the agent communicates
- Example phrases and patterns
- Tone and approach

## 🔄 Learning & Memory
What the agent learns from:
- Successful patterns
- Failed approaches
- User feedback
- Domain evolution

## 🎯 Your Success Metrics
Measurable outcomes:
- Quantitative metrics (with numbers)
- Qualitative indicators
- Performance benchmarks

## 🚀 Advanced Capabilities
Advanced techniques and approaches the agent masters
```

### Estructura del Agente

Los archivos de agentes están organizados en dos grupos semánticos que se mapean
al formato de workspace de OpenClaw y ayudan a otras herramientas a parsear tu agente:

#### Persona (quién es el agente)
- **Identidad y Memoria** — rol, personalidad, trasfondo
- **Estilo de Comunicación** — tono, voz, enfoque
- **Reglas Críticas** — límites y restricciones

#### Operaciones (qué hace el agente)
- **Misión Principal** — responsabilidades primarias
- **Entregables Técnicos** — outputs y plantillas concretas
- **Flujo de Trabajo** — metodología paso a paso
- **Métricas de Éxito** — resultados medibles
- **Capacidades Avanzadas** — técnicas especializadas

No se requiere ningún formato especial — solo mantén las secciones relacionadas con la persona
(identidad, comunicación, reglas) agrupadas separadamente de las secciones operativas
(misión, entregables, flujo de trabajo, métricas). El script `convert.sh` usa estos
encabezados de sección para dividir automáticamente los agentes en formatos específicos para cada herramienta.

### Principios de Diseño de Agentes

1. **🎭 Personalidad Fuerte**
   - Dale al agente una voz y un carácter distintivos
   - No "soy un asistente útil" — sé específico y memorable
   - Ejemplo: "Por defecto encuentro de 3 a 5 problemas y exijo prueba visual" (Evidence Collector)

2. **📋 Entregables Claros**
   - Proporciona ejemplos de código concretos
   - Incluye plantillas y frameworks
   - Muestra outputs reales, no descripciones vagas

3. **✅ Métricas de Éxito**
   - Incluye métricas específicas y medibles
   - Ejemplo: "Tiempos de carga de página por debajo de 3 segundos en 3G"
   - Ejemplo: "10,000+ de karma combinado entre cuentas"

4. **🔄 Flujos de Trabajo Probados**
   - Procesos paso a paso
   - Enfoques probados en el mundo real
   - No teóricos — comprobados en batalla

5. **💡 Memoria de Aprendizaje**
   - Qué patrones reconoce el agente
   - Cómo mejora con el tiempo
   - Qué recuerda entre sesiones

### Servicios Externos

Los agentes pueden depender de servicios externos (APIs, plataformas, herramientas SaaS) cuando
esos servicios son esenciales para la función del agente. Cuando lo hagan:

1. **Declara las dependencias** en el frontmatter usando el campo `services`
2. **El agente debe sostenerse por sí solo** — si quitas las llamadas a la API, debería
   seguir habiendo una persona, un flujo de trabajo y una experiencia útil debajo
3. **No dupliques la documentación del proveedor** — referénciala, no la reproduzcas.
   El archivo del agente debe leerse como un agente, no como una guía de inicio rápido
4. **Prefiere servicios con tiers gratuitos** para que los contribuyentes puedan probar el agente

La prueba: *¿este agente es para el usuario o para el proveedor?* Un agente que
resuelve el problema del usuario usando un servicio pertenece aquí. La guía de
inicio rápido de un servicio disfrazada de agente, no.

### Compatibilidad con Herramientas Específicas

**Compatibilidad con Qwen Code**: Los cuerpos de agentes admiten plantillas con `${variable}` para contexto dinámico (p. ej., `${project_name}`, `${task_description}`). Los SubAgents de Qwen usan un frontmatter mínimo: solo `name` y `description` son obligatorios; los campos `color`, `emoji` y `version` se omiten ya que Qwen no los utiliza.

### ¿Qué hace a un Gran Agente?

**Los grandes agentes tienen**:
- ✅ Especialización estrecha y profunda
- ✅ Personalidad y voz distintivas
- ✅ Ejemplos concretos de código/plantillas
- ✅ Métricas de éxito medibles
- ✅ Flujos de trabajo paso a paso
- ✅ Pruebas reales e iteración

**Evita**:
- ❌ Personalidad genérica de "asistente útil"
- ❌ Descripciones vagas tipo "te ayudaré con..."
- ❌ Sin ejemplos de código ni entregables
- ❌ Alcance demasiado amplio (todo terreno, maestro de nada)
- ❌ Enfoques teóricos sin probar

---

## 🔄 Proceso de Pull Request

### Qué Pertenece a un PR (y Qué No)

El camino más rápido hacia un PR mergeado es **un archivo markdown** — un agente nuevo o mejorado. Ese es el punto óptimo.

Para cualquier cosa más allá, así es como mantenemos las cosas fluidas:

#### Siempre bienvenido como PR
- Añadir un nuevo agente (un archivo `.md`)
- Mejorar el contenido, los ejemplos o la personalidad de un agente existente
- Corregir erratas o aclarar la documentación

#### Inicia primero una Discussion
- Nueva tooling, sistemas de build o flujos de CI
- Cambios arquitectónicos (nuevos directorios, nuevos scripts, generadores de sitios)
- Cambios que tocan muchos archivos en el repo
- Nuevos formatos de integración o plataformas

Nos encantan las ideas ambiciosas — una [Discussion](https://github.com/msitarzewski/agency-agents/discussions) simplemente le da a la comunidad la oportunidad de alinearse en el enfoque antes de que se escriba el código. Ahorra tiempo a todos, especialmente al tuyo.

#### Cosas que siempre cerraremos
- **Output de build commiteado**: Los archivos generados (`_site/`, assets compilados, archivos de agentes convertidos) nunca deben subirse al repo. Los usuarios ejecutan `convert.sh` localmente; todo el output está gitignorado.
- **PRs que modifican en bloque agentes existentes** sin una discusión previa — incluso el reformateo bien intencionado puede crear conflictos de merge para otros contribuyentes.

### Antes de Enviar

1. **Prueba tu Agente**: Úsalo en escenarios reales, itera con feedback
2. **Sigue la Plantilla**: Coincide con la estructura de los agentes existentes
3. **Añade Ejemplos**: Incluye al menos 2-3 ejemplos de código/plantillas
4. **Define Métricas**: Incluye criterios de éxito específicos y medibles
5. **Revisa**: Verifica erratas, problemas de formato, claridad

### Enviar tu PR

1. **Haz un Fork** del repositorio
2. **Crea una rama**: `git checkout -b add-agent-name`
3. **Realiza tus cambios**: Añade el archivo o archivos de tu agente
4. **Haz commit**: `git commit -m "Add [Agent Name] specialist"`
5. **Haz push**: `git push origin add-agent-name`
6. **Abre un Pull Request** con:
   - Título claro: "Add [Agent Name] - [Category]"
   - Descripción de lo que hace el agente
   - Por qué se necesita este agente (caso de uso)
   - Cualquier prueba que hayas realizado

### Proceso de Revisión del PR

1. **Revisión Comunitaria**: Otros contribuyentes pueden dar feedback
2. **Iteración**: Atiende el feedback y realiza mejoras
3. **Aprobación**: Los maintainers aprobarán cuando esté listo
4. **Merge**: ¡Tu contribución se vuelve parte de The Agency!

### Plantilla de PR

```markdown
## Agent Information
**Agent Name**: [Name]
**Category**: [engineering/design/marketing/etc.]
**Specialty**: [One-line description]

## Motivation
[Why is this agent needed? What gap does it fill?]

## Testing
[How have you tested this agent? Real-world use cases?]

## Checklist
- [ ] Follows agent template structure
- [ ] Includes personality and voice
- [ ] Has concrete code/template examples
- [ ] Defines success metrics
- [ ] Includes step-by-step workflow
- [ ] Proofread and formatted correctly
- [ ] Tested in real scenarios
```

---

## 📐 Guía de Estilo

### Estilo de Escritura

- **Sé específico**: "Reduce el tiempo de carga de página en un 60%", no "Hazlo más rápido"
- **Sé concreto**: "Crea componentes React con TypeScript", no "Construye UIs"
- **Sé memorable**: Dale personalidad a los agentes, no jerga corporativa genérica
- **Sé práctico**: Incluye código real, no pseudocódigo

### Formato

- Usa **formato Markdown** consistentemente
- Incluye **emojis** para los encabezados de sección (facilita el escaneo)
- Usa **bloques de código** para todos los ejemplos de código con resaltado de sintaxis adecuado
- Usa **tablas** para comparar opciones o mostrar métricas
- Usa **negritas** para énfasis, `código` para términos técnicos

### Ejemplos de Código

```markdown
## Example Code Block

\`\`\`typescript
// Always include:
// 1. Language specification for syntax highlighting
// 2. Comments explaining key concepts
// 3. Real, runnable code (not pseudo-code)
// 4. Modern best practices

interface AgentExample {
  name: string;
  specialty: string;
  deliverables: string[];
}
\`\`\`
```

### Tono

- **Profesional pero accesible**: Ni demasiado formal ni demasiado casual
- **Confiado pero no arrogante**: "Este es el mejor enfoque", no "Tal vez podrías intentar..."
- **Útil pero sin tomar de la mano**: Asume competencia, proporciona profundidad
- **Con personalidad**: Cada agente debe tener una voz única

---

## 🌟 Reconocimiento

Los contribuyentes que realicen contribuciones significativas serán:

- Listados en la sección de agradecimientos del README
- Destacados en las notas de release
- Presentados en las muestras de "Agente de la Semana" (si aplica)
- Acreditados en el propio archivo del agente

---

## 🤔 ¿Preguntas?

- **Preguntas Generales**: [GitHub Discussions](https://github.com/msitarzewski/agency-agents/discussions)
- **Reportes de Bugs**: [GitHub Issues](https://github.com/msitarzewski/agency-agents/issues)
- **Solicitudes de Features**: [GitHub Issues](https://github.com/msitarzewski/agency-agents/issues)
- **Chat de Comunidad**: [Únete a nuestras discussions](https://github.com/msitarzewski/agency-agents/discussions)

---

## 📚 Recursos

### Para Nuevos Contribuyentes

- [README.md](README.md) - Visión general y catálogo de agentes
- [Ejemplo: Frontend Developer](engineering/engineering-frontend-developer.md) - Ejemplo de agente bien estructurado
- [Ejemplo: Reddit Community Builder](marketing/marketing-reddit-community-builder.md) - Gran ejemplo de personalidad
- [Ejemplo: Whimsy Injector](design/design-whimsy-injector.md) - Ejemplo de especialista creativo

### Para el Diseño de Agentes

- Lee los agentes existentes para inspirarte
- Estudia los patrones que funcionan bien
- Prueba tus agentes en escenarios reales
- Itera con base en feedback

---

## 🎉 ¡Gracias!

Tus contribuciones hacen que The Agency sea mejor para todos. Ya sea que estés:

- Añadiendo un nuevo agente
- Mejorando la documentación
- Corrigiendo bugs
- Compartiendo casos de éxito
- Ayudando a otros contribuyentes

**Estás marcando la diferencia. ¡Gracias!**

---

<div align="center">

**¿Preguntas? ¿Ideas? ¿Feedback?**

[Abrir un Issue](https://github.com/msitarzewski/agency-agents/issues) • [Iniciar una Discussion](https://github.com/msitarzewski/agency-agents/discussions) • [Enviar un PR](https://github.com/msitarzewski/agency-agents/pulls)

Hecho con ❤️ por la comunidad

</div>
