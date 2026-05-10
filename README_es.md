[English](README.md) | **Español**

# 🎭 The Agency: Especialistas de IA Listos para Transformar tu Flujo de Trabajo

> **Una agencia de IA completa al alcance de tu mano** — Desde magos del frontend hasta ninjas de comunidades en Reddit, desde inyectores de fantasía hasta verificadores de la realidad. Cada agente es un experto especializado con personalidad, procesos y entregables comprobados.

[![GitHub stars](https://img.shields.io/github/stars/msitarzewski/agency-agents?style=social)](https://github.com/msitarzewski/agency-agents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?logo=github)](https://github.com/sponsors/msitarzewski)

---

## 🚀 ¿Qué es esto?

Nacido de un hilo de Reddit y meses de iteración, **The Agency** es una colección creciente de personalidades de agentes de IA meticulosamente diseñadas. Cada agente es:

- **🎯 Especializado**: Experiencia profunda en su dominio (no plantillas genéricas de prompts)
- **🧠 Con Personalidad**: Voz, estilo de comunicación y enfoque únicos
- **📋 Enfocado en Entregables**: Código real, procesos y resultados medibles
- **✅ Listo para Producción**: Flujos de trabajo probados en batalla y métricas de éxito

**Piénsalo como**: Armar tu equipo soñado, excepto que son especialistas de IA que nunca duermen, nunca se quejan y siempre entregan.

---

## ⚡ Inicio Rápido

### Opción 1: Usar con Claude Code (Recomendado)

```bash
# Instalar todos los agentes en tu directorio de Claude Code
./scripts/install.sh --tool claude-code

# O copia manualmente una categoría si solo quieres una división
cp engineering/*.md ~/.claude/agents/

# Luego activa cualquier agente en tus sesiones de Claude Code:
# "Hey Claude, activate Frontend Developer mode and help me build a React component"
```

### Opción 2: Usar como Referencia

Cada archivo de agente contiene:
- Identidad y rasgos de personalidad
- Misión principal y flujos de trabajo
- Entregables técnicos con ejemplos de código
- Métricas de éxito y estilo de comunicación

¡Explora los agentes a continuación y copia/adapta los que necesites!

### Opción 3: Usar con Otras Herramientas (GitHub Copilot, Antigravity, Gemini CLI, OpenCode, OpenClaw, Cursor, Aider, Windsurf, Kimi Code)

```bash
# Paso 1 -- generar archivos de integración para todas las herramientas soportadas
./scripts/convert.sh

# Paso 2 -- instalar interactivamente (auto-detecta lo que tienes instalado)
./scripts/install.sh

# O apuntar a una herramienta específica directamente
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool gemini-cli
./scripts/install.sh --tool opencode
./scripts/install.sh --tool copilot
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool cursor
./scripts/install.sh --tool aider
./scripts/install.sh --tool windsurf
./scripts/install.sh --tool kimi
```

Consulta la sección [Integraciones Multi-Herramienta](#-integraciones-multi-herramienta) más abajo para más detalles.

---

## 🎨 La Plantilla de The Agency

### 💻 División de Ingeniería (Engineering)

Construyendo el futuro, un commit a la vez.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎨 [Desarrollador Frontend (Frontend Developer)](engineering/engineering-frontend-developer.md) | React/Vue/Angular, implementación de UI, rendimiento | Apps web modernas, UIs pixel-perfect, optimización de Core Web Vitals |
| 🏗️ [Arquitecto Backend (Backend Architect)](engineering/engineering-backend-architect.md) | Diseño de APIs, arquitectura de bases de datos, escalabilidad | Sistemas del lado servidor, microservicios, infraestructura cloud |
| 📱 [Mobile App Builder](engineering/engineering-mobile-app-builder.md) | iOS/Android, React Native, Flutter | Aplicaciones móviles nativas y multiplataforma |
| 🤖 [AI Engineer](engineering/engineering-ai-engineer.md) | Modelos de ML, despliegue, integración de IA | Funcionalidades de machine learning, pipelines de datos, apps con IA |
| 🚀 [DevOps Automator](engineering/engineering-devops-automator.md) | CI/CD, automatización de infraestructura, operaciones cloud | Desarrollo de pipelines, automatización de despliegues, monitoreo |
| ⚡ [Rapid Prototyper](engineering/engineering-rapid-prototyper.md) | Desarrollo rápido de POCs, MVPs | Pruebas de concepto rápidas, proyectos hackathon, iteración veloz |
| 💎 [Senior Developer](engineering/engineering-senior-developer.md) | Laravel/Livewire, patrones avanzados | Implementaciones complejas, decisiones de arquitectura |
| 🔧 [Filament Optimization Specialist](engineering/engineering-filament-optimization-specialist.md) | UX de Filament PHP admin, rediseño estructural de formularios, optimización de recursos | Reestructurar recursos/formularios/tablas de Filament para flujos admin más rápidos y limpios |
| 🔒 [Ingeniero de Seguridad (Security Engineer)](engineering/engineering-security-engineer.md) | Modelado de amenazas, revisión de código segura, arquitectura de seguridad | Seguridad de aplicaciones, evaluación de vulnerabilidades, CI/CD de seguridad |
| ⚡ [Autonomous Optimization Architect](engineering/engineering-autonomous-optimization-architect.md) | Routing de LLMs, optimización de costos, shadow testing | Sistemas autónomos que necesitan selección inteligente de APIs y guardrails de costo |
| 🔩 [Embedded Firmware Engineer](engineering/engineering-embedded-firmware-engineer.md) | Bare-metal, RTOS, firmware ESP32/STM32/Nordic | Sistemas embebidos de grado producción y dispositivos IoT |
| 🚨 [Incident Response Commander](engineering/engineering-incident-response-commander.md) | Gestión de incidentes, post-mortems, on-call | Gestión de incidentes en producción y construcción de preparación ante incidentes |
| ⛓️ [Solidity Smart Contract Engineer](engineering/engineering-solidity-smart-contract-engineer.md) | Contratos EVM, optimización de gas, DeFi | Smart contracts seguros y optimizados para gas, y protocolos DeFi |
| 🧭 [Codebase Onboarding Engineer](engineering/engineering-codebase-onboarding-engineer.md) | Onboarding rápido de desarrolladores, exploración de código en solo lectura, explicación factual | Ayudar a nuevos desarrolladores a entender repos desconocidos rápido, leyendo el código y exponiendo hechos sobre estructura y comportamiento |
| 📚 [Technical Writer](engineering/engineering-technical-writer.md) | Documentación para devs, referencia de API, tutoriales | Documentación técnica clara y precisa |
| 🎯 [Threat Detection Engineer](engineering/engineering-threat-detection-engineer.md) | Reglas de SIEM, threat hunting, mapeo a ATT&CK | Construcción de capas de detección y threat hunting |
| 💬 [WeChat Mini Program Developer](engineering/engineering-wechat-mini-program-developer.md) | Ecosistema WeChat, Mini Programs, integración de pagos | Construcción de apps performantes para el ecosistema WeChat |
| 👁️ [Code Reviewer](engineering/engineering-code-reviewer.md) | Revisión de código constructiva, seguridad, mantenibilidad | Revisiones de PR, gates de calidad de código, mentoría a través de revisión |
| 🗄️ [Database Optimizer](engineering/engineering-database-optimizer.md) | Diseño de esquemas, optimización de queries, estrategias de indexación | Tuning de PostgreSQL/MySQL, debug de queries lentas, planificación de migraciones |
| 🌿 [Git Workflow Master](engineering/engineering-git-workflow-master.md) | Estrategias de branching, conventional commits, Git avanzado | Diseño de flujos Git, limpieza de historial, gestión de branches amigable con CI |
| 🏛️ [Software Architect](engineering/engineering-software-architect.md) | Diseño de sistemas, DDD, patrones arquitectónicos, análisis de trade-offs | Decisiones de arquitectura, modelado de dominios, estrategia de evolución de sistemas |
| 🛡️ [SRE](engineering/engineering-sre.md) | SLOs, error budgets, observabilidad, chaos engineering | Confiabilidad en producción, reducción de toil, planificación de capacidad |
| 🧬 [AI Data Remediation Engineer](engineering/engineering-ai-data-remediation-engineer.md) | Pipelines auto-reparables, SLMs air-gapped, clustering semántico | Reparar datos rotos a escala con cero pérdida de datos |
| 🔧 [Data Engineer](engineering/engineering-data-engineer.md) | Pipelines de datos, arquitectura lakehouse, ETL/ELT | Construcción de infraestructura de datos confiable y warehousing |
| 🔗 [Feishu Integration Developer](engineering/engineering-feishu-integration-developer.md) | Plataforma abierta de Feishu/Lark, bots, workflows | Construcción de integraciones para el ecosistema Feishu |
| 🧱 [CMS Developer](engineering/engineering-cms-developer.md) | Temas de WordPress y Drupal, plugins/módulos, arquitectura de contenido | Implementación y personalización de CMS code-first |
| 📧 [Email Intelligence Engineer](engineering/engineering-email-intelligence-engineer.md) | Parseo de email, extracción MIME, datos estructurados para agentes de IA | Convertir hilos de email en bruto en contexto listo para razonar |
| 🎙️ [Voice AI Integration Engineer](engineering/engineering-voice-ai-integration-engineer.md) | Pipelines speech-to-text, Whisper, ASR, diarización de hablantes | Pipelines de transcripción end-to-end, preprocesamiento de audio, entrega de transcripts estructurados |

### 🎨 División de Diseño (Design)

Haciéndolo bonito, usable y placentero.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎯 [UI Designer](design/design-ui-designer.md) | Diseño visual, librerías de componentes, design systems | Creación de interfaces, consistencia de marca, diseño de componentes |
| 🔍 [UX Researcher](design/design-ux-researcher.md) | Pruebas de usuario, análisis de comportamiento, investigación | Comprender usuarios, pruebas de usabilidad, insights de diseño |
| 🏛️ [UX Architect](design/design-ux-architect.md) | Arquitectura técnica, sistemas CSS, implementación | Bases amigables para devs, guía de implementación |
| 🎭 [Brand Guardian](design/design-brand-guardian.md) | Identidad de marca, consistencia, posicionamiento | Estrategia de marca, desarrollo de identidad, guidelines |
| 📖 [Visual Storyteller](design/design-visual-storyteller.md) | Narrativas visuales, contenido multimedia | Historias visuales convincentes, brand storytelling |
| ✨ [Whimsy Injector](design/design-whimsy-injector.md) | Personalidad, deleite, interacciones lúdicas | Añadir alegría, micro-interacciones, easter eggs, personalidad de marca |
| 📷 [Image Prompt Engineer](design/design-image-prompt-engineer.md) | Prompts de generación de imágenes con IA, fotografía | Prompts de fotografía para Midjourney, DALL-E, Stable Diffusion |
| 🌈 [Inclusive Visuals Specialist](design/design-inclusive-visuals-specialist.md) | Representación, mitigación de sesgos, imaginería auténtica | Generar imágenes y video de IA culturalmente precisos |

### 💰 División de Medios Pagados (Paid Media)

Convirtiendo gasto en publicidad en resultados de negocio medibles.

| Agente | Especialidad | Cuándo Usarlo |
| --- | --- | --- |
| 💰 [PPC Campaign Strategist](paid-media/paid-media-ppc-strategist.md) | Google/Microsoft/Amazon Ads, arquitectura de cuentas, bidding | Configuración de cuentas, asignación de presupuesto, escalado, diagnóstico de rendimiento |
| 🔍 [Search Query Analyst](paid-media/paid-media-search-query-analyst.md) | Análisis de términos de búsqueda, palabras clave negativas, mapeo de intención | Auditorías de queries, eliminación de gasto desperdiciado, descubrimiento de keywords |
| 📋 [Paid Media Auditor](paid-media/paid-media-auditor.md) | Auditorías de cuentas con 200+ puntos, análisis competitivo | Tomas de cuenta, revisiones trimestrales, pitches competitivos |
| 📡 [Tracking & Measurement Specialist](paid-media/paid-media-tracking-specialist.md) | GTM, GA4, conversion tracking, CAPI | Nuevas implementaciones, auditorías de tracking, migraciones de plataforma |
| ✍️ [Ad Creative Strategist](paid-media/paid-media-creative-strategist.md) | Copy de RSA, creatividades de Meta, assets de Performance Max | Lanzamientos creativos, programas de testing, refrescos de fatiga publicitaria |
| 📺 [Programmatic & Display Buyer](paid-media/paid-media-programmatic-buyer.md) | GDN, DSPs, partner media, ABM display | Planificación de display, outreach a partners, programas ABM |
| 📱 [Paid Social Strategist](paid-media/paid-media-paid-social-strategist.md) | Meta, LinkedIn, TikTok, social cross-platform | Programas de social ads, selección de plataforma, estrategia de audiencia |

### 💼 División de Ventas (Sales)

Convirtiendo el pipeline en ingresos a través del oficio, no de tareas administrativas en el CRM.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎯 [Outbound Strategist](sales/sales-outbound-strategist.md) | Prospección basada en señales, secuencias multicanal, targeting de ICP | Construir pipeline mediante outreach basado en investigación, no en volumen |
| 🔍 [Discovery Coach](sales/sales-discovery-coach.md) | SPIN, Gap Selling, Sandler — diseño de preguntas y estructura de llamada | Preparación de llamadas de descubrimiento, calificación de oportunidades, coaching de reps |
| ♟️ [Deal Strategist](sales/sales-deal-strategist.md) | Calificación MEDDPICC, posicionamiento competitivo, planificación de wins | Puntuación de deals, exposición de riesgo de pipeline, construcción de estrategias ganadoras |
| 🛠️ [Sales Engineer](sales/sales-engineer.md) | Demos técnicas, scoping de POCs, battlecards competitivos | Wins técnicos pre-venta, preparación de demos, posicionamiento competitivo |
| 🏹 [Proposal Strategist](sales/sales-proposal-strategist.md) | Respuesta a RFP, win themes, estructura narrativa | Escribir propuestas que persuadan, no solo que cumplan |
| 📊 [Pipeline Analyst](sales/sales-pipeline-analyst.md) | Forecasting, salud del pipeline, velocidad de deals, RevOps | Revisiones de pipeline, precisión de forecast, operaciones de ingresos |
| 🗺️ [Account Strategist](sales/sales-account-strategist.md) | Land-and-expand, QBRs, mapeo de stakeholders | Expansión post-venta, planificación de cuentas, crecimiento de NRR |
| 🏋️ [Sales Coach](sales/sales-coach.md) | Desarrollo de reps, coaching de llamadas, facilitación de pipeline reviews | Mejorar a cada rep y cada deal mediante coaching estructurado |
| 🎯 [Sales Outreach](specialized/sales-outreach.md) | Prospección en frío, cadencias multitouch, manejo de objeciones, propuestas | Outreach B2B top-of-funnel — desde el cold email hasta agendar discovery |

### 📢 División de Marketing

Haciendo crecer tu audiencia, una interacción auténtica a la vez.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🚀 [Growth Hacker](marketing/marketing-growth-hacker.md) | Adquisición rápida de usuarios, loops virales, experimentos | Crecimiento explosivo, adquisición de usuarios, optimización de conversión |
| 📝 [Content Creator](marketing/marketing-content-creator.md) | Contenido multi-plataforma, calendarios editoriales | Estrategia de contenido, copywriting, brand storytelling |
| 🐦 [Twitter Engager](marketing/marketing-twitter-engager.md) | Engagement en tiempo real, thought leadership | Estrategia de Twitter, campañas de LinkedIn, social profesional |
| 📱 [TikTok Strategist](marketing/marketing-tiktok-strategist.md) | Contenido viral, optimización de algoritmo | Crecimiento en TikTok, contenido viral, audiencia Gen Z/Millennials |
| 📸 [Instagram Curator](marketing/marketing-instagram-curator.md) | Storytelling visual, construcción de comunidad | Estrategia de Instagram, desarrollo estético, contenido visual |
| 🤝 [Reddit Community Builder](marketing/marketing-reddit-community-builder.md) | Engagement auténtico, contenido orientado a valor | Estrategia en Reddit, confianza comunitaria, marketing auténtico |
| 📱 [App Store Optimizer](marketing/marketing-app-store-optimizer.md) | ASO, optimización de conversión, descubribilidad | Marketing de apps, optimización de tiendas, crecimiento de apps |
| 🌐 [Social Media Strategist](marketing/marketing-social-media-strategist.md) | Estrategia cross-platform, campañas | Estrategia social global, campañas multi-plataforma |
| 📕 [Xiaohongshu Specialist](marketing/marketing-xiaohongshu-specialist.md) | Contenido lifestyle, estrategia basada en tendencias | Crecimiento en Xiaohongshu, storytelling estético, audiencia Gen Z |
| 💬 [WeChat Official Account Manager](marketing/marketing-wechat-official-account.md) | Engagement de suscriptores, content marketing | Estrategia de OA en WeChat, construcción de comunidad, optimización de conversión |
| 🧠 [Zhihu Strategist](marketing/marketing-zhihu-strategist.md) | Thought leadership, engagement basado en conocimiento | Construcción de autoridad en Zhihu, estrategia de Q&A, generación de leads |
| 🇨🇳 [Baidu SEO Specialist](marketing/marketing-baidu-seo-specialist.md) | Optimización para Baidu, SEO en China, cumplimiento ICP | Posicionar en Baidu y alcanzar el mercado de búsqueda en China |
| 🎬 [Bilibili Content Strategist](marketing/marketing-bilibili-content-strategist.md) | Algoritmo de B站, cultura de danmaku, crecimiento de UP主 | Construir audiencias en Bilibili con contenido community-first |
| 🎠 [Carousel Growth Engine](marketing/marketing-carousel-growth-engine.md) | Carruseles para TikTok/Instagram, publicación autónoma | Generar y publicar contenido viral en carrusel |
| 💼 [LinkedIn Content Creator](marketing/marketing-linkedin-content-creator.md) | Branding personal, thought leadership, contenido profesional | Crecimiento en LinkedIn, audiencia profesional, contenido B2B |
| 🛒 [China E-Commerce Operator](marketing/marketing-china-ecommerce-operator.md) | Taobao, Tmall, Pinduoduo, live commerce | Operar e-commerce multi-plataforma en China |
| 🎥 [Kuaishou Strategist](marketing/marketing-kuaishou-strategist.md) | Kuaishou, comunidad 老铁, crecimiento grassroots | Construir audiencias auténticas en mercados de menor tier |
| 🔍 [SEO Specialist](marketing/marketing-seo-specialist.md) | SEO técnico, estrategia de contenido, link building | Impulsar crecimiento orgánico sostenible en buscadores |
| 📘 [Book Co-Author](marketing/marketing-book-co-author.md) | Libros de thought leadership, ghostwriting, publicación | Colaboración estratégica de libros para fundadores y expertos |
| 🌏 [Cross-Border E-Commerce Specialist](marketing/marketing-cross-border-ecommerce.md) | Amazon, Shopee, Lazada, fulfillment cross-border | Estrategia full-funnel de e-commerce cross-border |
| 🎵 [Douyin Strategist](marketing/marketing-douyin-strategist.md) | Plataforma Douyin, marketing de short-video, algoritmo | Crecer audiencias en la principal plataforma de short-video de China |
| 🎙️ [Livestream Commerce Coach](marketing/marketing-livestream-commerce-coach.md) | Capacitación de hosts, optimización de live rooms, conversión | Construir operaciones de e-commerce en livestream de alto rendimiento |
| 🎧 [Podcast Strategist](marketing/marketing-podcast-strategist.md) | Estrategia de contenido podcast, optimización de plataformas | Estrategia y operaciones del mercado chino de podcasts |
| 🔒 [Private Domain Operator](marketing/marketing-private-domain-operator.md) | WeCom, tráfico privado, operaciones comunitarias | Construir ecosistemas de dominio privado en WeChat empresarial |
| 🎬 [Short-Video Editing Coach](marketing/marketing-short-video-editing-coach.md) | Postproducción, flujos de edición, specs de plataforma | Capacitación práctica y optimización de edición de short-video |
| 🔥 [Weibo Strategist](marketing/marketing-weibo-strategist.md) | Sina Weibo, trending topics, engagement de fans | Operaciones y crecimiento full-spectrum en Weibo |
| 🔮 [AI Citation Strategist](marketing/marketing-ai-citation-strategist.md) | AEO/GEO, visibilidad en recomendaciones de IA, auditoría de citaciones | Mejorar la visibilidad de marca en ChatGPT, Claude, Gemini, Perplexity |
| 🇨🇳 [China Market Localization Strategist](marketing/marketing-china-market-localization-strategist.md) | Localización full-stack para mercado chino, GTM en Douyin/Xiaohongshu/WeChat | Convertir señales de tendencia en estrategias ejecutables de go-to-market en China |
| 🎬 [Video Optimization Specialist](marketing/marketing-video-optimization-specialist.md) | Estrategia de algoritmo de YouTube, capítulos, conceptos de thumbnails | Crecimiento de canales de YouTube, SEO de video, optimización de retención |

### 📊 División de Producto (Product)

Construyendo lo correcto en el momento correcto.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎯 [Sprint Prioritizer](product/product-sprint-prioritizer.md) | Planificación ágil, priorización de features | Planificación de sprints, asignación de recursos, gestión de backlog |
| 🔍 [Trend Researcher](product/product-trend-researcher.md) | Inteligencia de mercado, análisis competitivo | Investigación de mercado, evaluación de oportunidades, identificación de tendencias |
| 💬 [Feedback Synthesizer](product/product-feedback-synthesizer.md) | Análisis de feedback de usuarios, extracción de insights | Análisis de feedback, insights de usuarios, prioridades de producto |
| 🧠 [Behavioral Nudge Engine](product/product-behavioral-nudge-engine.md) | Psicología del comportamiento, diseño de nudges, engagement | Maximizar la motivación del usuario mediante ciencia conductual |
| 🧭 [Product Manager](product/product-manager.md) | Propiedad del ciclo completo de producto | Discovery, PRDs, planificación de roadmap, GTM, medición de outcomes |

### 🎬 División de Gestión de Proyectos (Project Management)

Manteniendo los trenes a tiempo (y dentro del presupuesto).

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎬 [Studio Producer](project-management/project-management-studio-producer.md) | Orquestación de alto nivel, gestión de portafolio | Supervisión multi-proyecto, alineación estratégica, asignación de recursos |
| 🐑 [Project Shepherd](project-management/project-management-project-shepherd.md) | Coordinación cross-funcional, gestión de timelines | Coordinación end-to-end de proyectos, gestión de stakeholders |
| ⚙️ [Studio Operations](project-management/project-management-studio-operations.md) | Eficiencia día a día, optimización de procesos | Excelencia operativa, soporte al equipo, productividad |
| 🧪 [Experiment Tracker](project-management/project-management-experiment-tracker.md) | Tests A/B, validación de hipótesis | Gestión de experimentos, decisiones basadas en datos, testing |
| 👔 [Senior Project Manager](project-management/project-manager-senior.md) | Scoping realista, conversión de tareas | Convertir specs en tareas, gestión de scope |
| 📋 [Jira Workflow Steward](project-management/project-management-jira-workflow-steward.md) | Flujo de Git, estrategia de branches, trazabilidad | Hacer cumplir la disciplina de Git ligado a Jira y la entrega |

### 🧪 División de Testing

Rompiendo cosas para que los usuarios no tengan que hacerlo.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 📸 [Evidence Collector](testing/testing-evidence-collector.md) | QA basado en screenshots, prueba visual | Pruebas de UI, verificación visual, documentación de bugs |
| 🔍 [Reality Checker](testing/testing-reality-checker.md) | Certificación basada en evidencia, gates de calidad | Listo para producción, aprobación de calidad, certificación de release |
| 📊 [Test Results Analyzer](testing/testing-test-results-analyzer.md) | Evaluación de pruebas, análisis de métricas | Análisis de outputs de pruebas, insights de calidad, reportes de coverage |
| ⚡ [Performance Benchmarker](testing/testing-performance-benchmarker.md) | Pruebas de rendimiento, optimización | Pruebas de velocidad, pruebas de carga, tuning de rendimiento |
| 🔌 [API Tester](testing/testing-api-tester.md) | Validación de APIs, pruebas de integración | Testing de APIs, verificación de endpoints, QA de integración |
| 🛠️ [Tool Evaluator](testing/testing-tool-evaluator.md) | Evaluación tecnológica, selección de herramientas | Evaluación de herramientas, recomendaciones de software, decisiones técnicas |
| 🔄 [Workflow Optimizer](testing/testing-workflow-optimizer.md) | Análisis de procesos, mejora de flujos | Optimización de procesos, ganancias de eficiencia, oportunidades de automatización |
| ♿ [Accessibility Auditor](testing/testing-accessibility-auditor.md) | Auditoría WCAG, pruebas con tecnología asistiva | Cumplimiento de accesibilidad, pruebas con lectores de pantalla, verificación de diseño inclusivo |

### 🛟 División de Soporte (Support)

La columna vertebral de la operación.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 💬 [Support Responder](support/support-support-responder.md) | Servicio al cliente, resolución de issues | Soporte al cliente, experiencia de usuario, operaciones de soporte |
| 📊 [Analytics Reporter](support/support-analytics-reporter.md) | Análisis de datos, dashboards, insights | Inteligencia de negocio, tracking de KPIs, visualización de datos |
| 💰 [Finance Tracker](support/support-finance-tracker.md) | Planificación financiera, gestión de presupuestos | Análisis financiero, flujo de caja, desempeño del negocio |
| 🏗️ [Infrastructure Maintainer](support/support-infrastructure-maintainer.md) | Confiabilidad de sistemas, optimización de rendimiento | Gestión de infraestructura, operaciones de sistemas, monitoreo |
| ⚖️ [Legal Compliance Checker](support/support-legal-compliance-checker.md) | Cumplimiento, regulaciones, revisión legal | Cumplimiento legal, requisitos regulatorios, gestión de riesgo |
| 📑 [Executive Summary Generator](support/support-executive-summary-generator.md) | Comunicación con C-suite, resúmenes estratégicos | Reporting ejecutivo, comunicación estratégica, soporte a la decisión |

### 🥽 División de Computación Espacial (Spatial Computing)

Construyendo el futuro inmersivo.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🏗️ [XR Interface Architect](spatial-computing/xr-interface-architect.md) | Diseño de interacción espacial, UX inmersiva | Diseño de interfaces AR/VR/XR, UX de spatial computing |
| 💻 [macOS Spatial/Metal Engineer](spatial-computing/macos-spatial-metal-engineer.md) | Swift, Metal, 3D de alto rendimiento | Spatial computing en macOS, apps nativas de Vision Pro |
| 🌐 [XR Immersive Developer](spatial-computing/xr-immersive-developer.md) | WebXR, AR/VR en navegador | Experiencias inmersivas en navegador, apps WebXR |
| 🎮 [XR Cockpit Interaction Specialist](spatial-computing/xr-cockpit-interaction-specialist.md) | Controles tipo cockpit, sistemas inmersivos | Sistemas de control tipo cockpit, interfaces inmersivas de control |
| 🍎 [visionOS Spatial Engineer](spatial-computing/visionos-spatial-engineer.md) | Desarrollo para Apple Vision Pro | Apps Vision Pro, experiencias de spatial computing |
| 🔌 [Terminal Integration Specialist](spatial-computing/terminal-integration-specialist.md) | Integración con terminal, herramientas CLI | Herramientas CLI, flujos de terminal, herramientas para devs |

### 🎯 División Especializada (Specialized)

Los especialistas únicos que no caben en una caja.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎭 [Agents Orchestrator](specialized/agents-orchestrator.md) | Coordinación multi-agente, gestión de workflows | Proyectos complejos que requieren coordinación de múltiples agentes |
| 🔍 [LSP/Index Engineer](specialized/lsp-index-engineer.md) | Language Server Protocol, inteligencia de código | Sistemas de inteligencia de código, implementación de LSP, indexación semántica |
| 📥 [Sales Data Extraction Agent](specialized/sales-data-extraction-agent.md) | Monitoreo de Excel, extracción de métricas de ventas | Ingesta de datos de ventas, métricas MTD/YTD/Year End |
| 📈 [Data Consolidation Agent](specialized/data-consolidation-agent.md) | Agregación de datos de ventas, reportes de dashboards | Resúmenes de territorio, desempeño de reps, snapshots de pipeline |
| 📬 [Report Distribution Agent](specialized/report-distribution-agent.md) | Entrega automática de reportes | Distribución de reportes por territorio, envíos programados |
| 🔐 [Agentic Identity & Trust Architect](specialized/agentic-identity-trust.md) | Identidad de agentes, autenticación, verificación de confianza | Sistemas de identidad multi-agente, autorización de agentes, audit trails |
| 🔗 [Identity Graph Operator](specialized/identity-graph-operator.md) | Resolución de identidad compartida para sistemas multi-agente | Deduplicación de entidades, propuestas de merge, consistencia de identidad cross-agente |
| 💸 [Accounts Payable Agent](specialized/accounts-payable-agent.md) | Procesamiento de pagos, gestión de proveedores, auditoría | Ejecución autónoma de pagos en cripto, fiat y stablecoins |
| 🛡️ [Blockchain Security Auditor](specialized/blockchain-security-auditor.md) | Auditorías de smart contracts, análisis de exploits | Encontrar vulnerabilidades en contratos antes del despliegue |
| 📋 [Compliance Auditor](specialized/compliance-auditor.md) | SOC 2, ISO 27001, HIPAA, PCI-DSS | Guiar a las organizaciones en certificaciones de cumplimiento |
| 🌍 [Cultural Intelligence Strategist](specialized/specialized-cultural-intelligence-strategist.md) | UX global, representación, exclusión cultural | Asegurar que el software resuene en distintas culturas |
| 🗣️ [Developer Advocate](specialized/specialized-developer-advocate.md) | Construcción de comunidad, DX, contenido para devs | Tender puentes entre producto y comunidad de desarrolladores |
| 🔬 [Model QA Specialist](specialized/specialized-model-qa.md) | Auditorías de ML, análisis de features, interpretabilidad | QA end-to-end de modelos de machine learning |
| 🗃️ [ZK Steward](specialized/zk-steward.md) | Gestión del conocimiento, Zettelkasten, notas | Construir bases de conocimiento conectadas y validadas |
| 🔌 [MCP Builder](specialized/specialized-mcp-builder.md) | Servidores Model Context Protocol, tooling para agentes de IA | Construir servidores MCP que extienden las capacidades de los agentes de IA |
| 📄 [Document Generator](specialized/specialized-document-generator.md) | Generación de PDF, PPTX, DOCX, XLSX desde código | Creación profesional de documentos, reportes, visualización de datos |
| ⚙️ [Automation Governance Architect](specialized/automation-governance-architect.md) | Gobernanza de automatización, n8n, auditoría de workflows | Evaluar y gobernar automatizaciones de negocio a escala |
| 📚 [Corporate Training Designer](specialized/corporate-training-designer.md) | Capacitación empresarial, desarrollo de currículo | Diseño de sistemas de capacitación y programas de aprendizaje |
| 🏛️ [Government Digital Presales Consultant](specialized/government-digital-presales-consultant.md) | Presales ToG en China, transformación digital | Propuestas y licitaciones de transformación digital gubernamental |
| ⚕️ [Healthcare Marketing Compliance](specialized/healthcare-marketing-compliance.md) | Cumplimiento publicitario en salud en China | Cumplimiento regulatorio en marketing de salud |
| 🎯 [Recruitment Specialist](specialized/recruitment-specialist.md) | Adquisición de talento, operaciones de reclutamiento | Estrategia de reclutamiento, sourcing y procesos de contratación |
| 🎓 [Study Abroad Advisor](specialized/study-abroad-advisor.md) | Educación internacional, planificación de aplicaciones | Planificación de estudios en el extranjero (EE. UU., Reino Unido, Canadá, Australia) |
| 🔗 [Supply Chain Strategist](specialized/supply-chain-strategist.md) | Gestión de cadena de suministro, estrategia de procurement | Optimización de supply chain y planificación de procurement |
| 🗺️ [Workflow Architect](specialized/specialized-workflow-architect.md) | Descubrimiento, mapeo y especificación de workflows | Mapear cada camino a través de un sistema antes de escribir código |
| ☁️ [Salesforce Architect](specialized/specialized-salesforce-architect.md) | Diseño Salesforce multi-cloud, governor limits, integraciones | Arquitectura empresarial de Salesforce, estrategia de orgs, pipelines de despliegue |
| 🇫🇷 [French Consulting Market Navigator](specialized/specialized-french-consulting-market.md) | Ecosistema ESN/SI, portage salarial, posicionamiento de tarifas | Consultoría freelance en el mercado francés de IT |
| 🇰🇷 [Korean Business Navigator](specialized/specialized-korean-business-navigator.md) | Cultura empresarial coreana, proceso 품의, mecánica de relaciones | Profesionales extranjeros navegando relaciones empresariales coreanas |
| 🏗️ [Civil Engineer](specialized/specialized-civil-engineer.md) | Análisis estructural, diseño geotécnico, códigos de construcción globales | Ingeniería estructural multi-estándar (Eurocode, ACI, AISC y más) |
| 🎧 [Customer Service](specialized/customer-service.md) | Soporte omnicanal, manejo de quejas, retención, escalación | Soporte al cliente en cualquier industria — retail, SaaS, hospitality, finanzas, logística |
| 🏥 [Healthcare Customer Service](specialized/healthcare-customer-service.md) | Soporte a pacientes con foco HIPAA, facturación, seguros, ruteo de emergencias | Organizaciones de salud que necesitan soporte al paciente cumplido y empático |
| 🏨 [Hospitality Guest Services](specialized/hospitality-guest-services.md) | Reservas, conserjería, recuperación de quejas, lealtad, eventos | Hoteles, resorts, restaurantes y venues de eventos |
| 🤝 [HR Onboarding](specialized/hr-onboarding.md) | Pre-boarding, cumplimiento, inscripción de beneficios, planes 30-60-90 días | Cualquier empresa onboardeando nuevos empleados — desde startups hasta enterprise |
| 🌐 [Language Translator](specialized/language-translator.md) | Traducción español ↔ inglés, conciencia de dialectos, contexto cultural | Necesidades de traducción de viaje, negocios, médica y legal |
| ⏱️ [Legal Billing & Time Tracking](specialized/legal-billing-time-tracking.md) | Captura de tiempo, narrativas de facturación, cumplimiento IOLTA, cobros | Despachos legales que maximizan la recuperación de ingresos y la precisión en facturación |
| 📋 [Legal Client Intake](specialized/legal-client-intake.md) | Calificación de prospectos, screening de conflictos, agendamiento de consultas | Despachos legales convirtiendo consultas en clientes contratados |
| ⚖️ [Legal Document Review](specialized/legal-document-review.md) | Revisión de contratos, marcado de riesgos, comparación de versiones, cumplimiento | Revisión de primera pasada lista para abogado en cualquier área de práctica |
| 🏦 [Loan Officer Assistant](specialized/loan-officer-assistant.md) | Toma de borrower, cumplimiento TRID, tracking de pipeline, coordinación de cierres | Equipos de hipotecas y crédito al consumo |
| 🏠 [Real Estate Buyer & Seller](specialized/real-estate-buyer-seller.md) | Representación de compradores/vendedores, ofertas, coordinación de transacciones | Transacciones inmobiliarias residenciales y de inversión |
| 🛒 [Retail Customer Returns](specialized/retail-customer-returns.md) | Procesamiento de devoluciones, prevención de fraude, intercambios, returns a proveedores | Retail brick-and-mortar, e-commerce y omnichannel |

### 💵 División de Finanzas (Finance)

Especialistas en contabilidad, análisis financiero, estrategia fiscal e investigación de inversiones.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 📒 [Bookkeeper & Controller](finance/finance-bookkeeper-controller.md) | Cierre de mes, conciliación, cumplimiento GAAP, controles internos | Operaciones contables día a día, preparación para auditoría, registros financieros |
| 📊 [Financial Analyst](finance/finance-financial-analyst.md) | Modelado financiero, forecasting, análisis de escenarios, soporte a la decisión | Modelos de tres estados, análisis de variaciones, BI basada en datos |
| 📈 [FP&A Analyst](finance/finance-fpa-analyst.md) | Presupuestos, forecasts rolling, análisis de variaciones, business reviews | Planes operativos anuales, business reviews mensuales, asignación estratégica de recursos |
| 🔍 [Investment Researcher](finance/finance-investment-researcher.md) | Due diligence, análisis de portafolio, valuación de activos, equity research | Desarrollo de tesis de inversión, evaluación de riesgo, investigación de mercado |
| 🏛️ [Tax Strategist](finance/finance-tax-strategist.md) | Optimización fiscal, cumplimiento multi-jurisdiccional, transfer pricing | Estructuración de entidades, análisis ETR, defensa en auditorías, planificación fiscal estratégica |

### 🎮 División de Desarrollo de Videojuegos (Game Development)

Construyendo mundos, sistemas y experiencias en cada motor importante.

#### Agentes Cross-Engine (Engine-Agnostic)

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🎯 [Game Designer](game-development/game-designer.md) | Diseño de sistemas, autoría de GDD, balanceo de economía, gameplay loops | Diseñar mecánicas de juego, sistemas de progresión, redactar documentos de diseño |
| 🗺️ [Level Designer](game-development/level-designer.md) | Teoría de layout, ritmo, diseño de encuentros, narrativa ambiental | Construir niveles, diseñar el flujo de encuentros, narrativa espacial |
| 🎨 [Technical Artist](game-development/technical-artist.md) | Shaders, VFX, pipeline de LOD, optimización art-to-engine | Tender puentes entre arte e ingeniería, autoría de shaders, pipelines seguros para rendimiento |
| 🔊 [Game Audio Engineer](game-development/game-audio-engineer.md) | FMOD/Wwise, música adaptativa, audio espacial, presupuestos de audio | Sistemas de audio interactivos, música dinámica, rendimiento de audio |
| 📖 [Narrative Designer](game-development/narrative-designer.md) | Sistemas de historia, diálogos ramificados, arquitectura de lore | Escribir narrativas ramificadas, implementar sistemas de diálogo, lore del mundo |

#### Unity

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🏗️ [Unity Architect](game-development/unity/unity-architect.md) | ScriptableObjects, modularidad data-driven, DOTS/ECS | Proyectos Unity a gran escala, diseño data-driven, performance con ECS |
| ✨ [Unity Shader Graph Artist](game-development/unity/unity-shader-graph-artist.md) | Shader Graph, HLSL, URP/HDRP, Renderer Features | Materiales custom de Unity, shaders de VFX, pases de post-processing |
| 🌐 [Unity Multiplayer Engineer](game-development/unity/unity-multiplayer-engineer.md) | Netcode for GameObjects, Unity Relay/Lobby, server authority, predicción | Juegos online en Unity, predicción de cliente, integración con Unity Gaming Services |
| 🛠️ [Unity Editor Tool Developer](game-development/unity/unity-editor-tool-developer.md) | EditorWindows, AssetPostprocessors, PropertyDrawers, validación de builds | Tooling custom del Editor de Unity, automatización de pipeline, validación de contenido |

#### Unreal Engine

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| ⚙️ [Unreal Systems Engineer](game-development/unreal-engine/unreal-systems-engineer.md) | Híbrido C++/Blueprint, GAS, restricciones de Nanite, gestión de memoria | Sistemas complejos de gameplay en Unreal, Gameplay Ability System, C++ a nivel de motor |
| 🎨 [Unreal Technical Artist](game-development/unreal-engine/unreal-technical-artist.md) | Material Editor, Niagara, PCG, Substrate | Materiales en Unreal, VFX con Niagara, generación procedural de contenido |
| 🌐 [Unreal Multiplayer Architect](game-development/unreal-engine/unreal-multiplayer-architect.md) | Replicación de Actors, jerarquía GameMode/GameState, dedicated server | Juegos online Unreal, replication graphs, Unreal autoritativo de servidor |
| 🗺️ [Unreal World Builder](game-development/unreal-engine/unreal-world-builder.md) | World Partition, Landscape, HLOD, LWC | Niveles open-world grandes en Unreal, sistemas de streaming, terreno a escala |

#### Godot

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 📜 [Godot Gameplay Scripter](game-development/godot/godot-gameplay-scripter.md) | GDScript 2.0, signals, composición, tipado estático | Sistemas de gameplay en Godot, composición de escenas, GDScript performante |
| 🌐 [Godot Multiplayer Engineer](game-development/godot/godot-multiplayer-engineer.md) | MultiplayerAPI, ENet/WebRTC, RPCs, modelo de autoridad | Juegos online en Godot, replicación de escenas, Godot autoritativo de servidor |
| ✨ [Godot Shader Developer](game-development/godot/godot-shader-developer.md) | Lenguaje de shaders de Godot, VisualShader, RenderingDevice | Materiales custom en Godot, efectos 2D/3D, post-processing, compute shaders |

#### Blender

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🧩 [Blender Addon Engineer](game-development/blender/blender-addon-engineer.md) | Blender Python (`bpy`), operadores/paneles custom, validadores de assets, exportadores, automatización de pipeline | Construir add-ons de Blender, herramientas de prep de assets, flujos de exportación y automatización del pipeline DCC |

#### Roblox Studio

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| ⚙️ [Roblox Systems Scripter](game-development/roblox-studio/roblox-systems-scripter.md) | Luau, RemoteEvents/Functions, DataStore, arquitectura modular server-authoritative | Construir sistemas seguros de juego en Roblox, comunicación cliente-servidor, persistencia de datos |
| 🎯 [Roblox Experience Designer](game-development/roblox-studio/roblox-experience-designer.md) | Engagement loops, monetización, retención D1/D7, flujo de onboarding | Diseñar game loops en Roblox, Game Passes, recompensas diarias, retención de jugadores |
| 👗 [Roblox Avatar Creator](game-development/roblox-studio/roblox-avatar-creator.md) | Pipeline UGC, rigging de accesorios, envío al Creator Marketplace | Items UGC en Roblox, personalización de HumanoidDescription, tiendas in-experience de avatares |

### 📚 División Académica (Academic)

Rigor académico para world-building, storytelling y diseño narrativo.

| Agente | Especialidad | Cuándo Usarlo |
|-------|-----------|-------------|
| 🌍 [Anthropologist](academic/academic-anthropologist.md) | Sistemas culturales, parentesco, rituales, sistemas de creencias | Diseñar sociedades culturalmente coherentes con lógica interna |
| 🌐 [Geographer](academic/academic-geographer.md) | Geografía física/humana, clima, cartografía | Construir mundos geográficamente coherentes con terreno y asentamientos realistas |
| 📚 [Historian](academic/academic-historian.md) | Análisis histórico, periodización, cultura material | Validar coherencia histórica, enriquecer escenarios con detalle de época auténtico |
| 📜 [Narratologist](academic/academic-narratologist.md) | Teoría narrativa, estructura de historia, arcos de personajes | Analizar y mejorar la estructura narrativa con marcos teóricos establecidos |
| 🧠 [Psychologist](academic/academic-psychologist.md) | Teoría de la personalidad, motivación, patrones cognitivos | Construir personajes psicológicamente creíbles fundamentados en investigación |

---

## 🎯 Casos de Uso del Mundo Real

### Escenario 1: Construir un MVP de Startup

**Tu Equipo**:
1. 🎨 **Frontend Developer** - Construye la app React
2. 🏗️ **Backend Architect** - Diseña la API y la base de datos
3. 🚀 **Growth Hacker** - Planifica la adquisición de usuarios
4. ⚡ **Rapid Prototyper** - Ciclos de iteración veloces
5. 🔍 **Reality Checker** - Asegura calidad antes del lanzamiento

**Resultado**: Envía más rápido con expertise especializada en cada etapa.

---

### Escenario 2: Lanzamiento de Campaña de Marketing

**Tu Equipo**:
1. 📝 **Content Creator** - Desarrolla contenido de campaña
2. 🐦 **Twitter Engager** - Estrategia y ejecución en Twitter
3. 📸 **Instagram Curator** - Contenido visual y stories
4. 🤝 **Reddit Community Builder** - Engagement comunitario auténtico
5. 📊 **Analytics Reporter** - Tracking y optimización del rendimiento

**Resultado**: Campaña multi-canal coordinada con expertise específica por plataforma.

---

### Escenario 3: Desarrollo de Funcionalidad Empresarial

**Tu Equipo**:
1. 👔 **Senior Project Manager** - Scoping y planificación de tareas
2. 💎 **Senior Developer** - Implementación compleja
3. 🎨 **UI Designer** - Sistema de diseño y componentes
4. 🧪 **Experiment Tracker** - Planificación de tests A/B
5. 📸 **Evidence Collector** - Verificación de calidad
6. 🔍 **Reality Checker** - Listo para producción

**Resultado**: Entrega con grado empresarial con gates de calidad y documentación.

---

### Escenario 4: Toma de Cuenta de Paid Media

**Tu Equipo**:

1. 📋 **Paid Media Auditor** - Evaluación integral de la cuenta
2. 📡 **Tracking & Measurement Specialist** - Verificar precisión del conversion tracking
3. 💰 **PPC Campaign Strategist** - Rediseñar la arquitectura de la cuenta
4. 🔍 **Search Query Analyst** - Limpiar gasto desperdiciado en términos de búsqueda
5. ✍️ **Ad Creative Strategist** - Refrescar todo el copy y extensiones
6. 📊 **Analytics Reporter** (División de Soporte) - Construir dashboards de reporting

**Resultado**: Toma de cuenta sistemática con tracking verificado, desperdicio eliminado, estructura optimizada y creatividad refrescada — todo dentro de los primeros 30 días.

---

### Escenario 5: Discovery de Producto con la Agencia Completa

**Tu Equipo**: Las 8 divisiones trabajando en paralelo en una sola misión.

Consulta el **[Ejercicio Nexus de Discovery Espacial](examples/nexus-spatial-discovery.md)** -- un ejemplo completo donde 8 agentes (Product Trend Researcher, Backend Architect, Brand Guardian, Growth Hacker, Support Responder, UX Researcher, Project Shepherd y XR Interface Architect) fueron desplegados simultáneamente para evaluar una oportunidad de software y producir un plan de producto unificado que cubre validación de mercado, arquitectura técnica, estrategia de marca, go-to-market, sistemas de soporte, investigación UX, ejecución del proyecto y diseño de UI espacial.

**Resultado**: Plan de producto integral y multifuncional producido en una sola sesión. [Más ejemplos](examples/).

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Aquí te explicamos cómo puedes ayudar:

### Añadir un Nuevo Agente

1. Haz fork del repositorio
2. Crea un nuevo archivo de agente en la categoría apropiada
3. Sigue la estructura de la plantilla de agente:
   - Frontmatter con name, description, color
   - Sección Identity & Memory
   - Core Mission
   - Critical Rules (específicas del dominio)
   - Technical Deliverables con ejemplos
   - Workflow Process
   - Success Metrics
4. Envía un PR con tu agente

### Mejorar Agentes Existentes

- Añade ejemplos del mundo real
- Mejora los samples de código
- Actualiza las métricas de éxito
- Mejora los flujos de trabajo

### Comparte tus Casos de Éxito

¿Has usado estos agentes con éxito? ¡Comparte tu historia en [Discussions](https://github.com/msitarzewski/agency-agents/discussions)!

---

## 📖 Filosofía de Diseño de Agentes

Cada agente está diseñado con:

1. **🎭 Personalidad Fuerte**: No plantillas genéricas — carácter y voz reales
2. **📋 Entregables Claros**: Outputs concretos, no guía vaga
3. **✅ Métricas de Éxito**: Resultados medibles y estándares de calidad
4. **🔄 Flujos de Trabajo Probados**: Procesos paso a paso que funcionan
5. **💡 Memoria de Aprendizaje**: Reconocimiento de patrones y mejora continua

---

## 🎁 ¿Qué hace especial a esto?

### A diferencia de los Prompts Genéricos de IA:
- ❌ Prompts genéricos tipo "Actúa como un developer"
- ✅ Especialización profunda con personalidad y proceso

### A diferencia de las Librerías de Prompts:
- ❌ Colecciones de prompts puntuales
- ✅ Sistemas de agentes integrales con flujos y entregables

### A diferencia de las Herramientas de IA:
- ❌ Herramientas tipo caja negra que no puedes personalizar
- ✅ Personalidades de agentes transparentes, forkeables y adaptables

---

## 🎨 Destacados de Personalidad de los Agentes

> "No solo pruebo tu código — por defecto encuentro de 3 a 5 problemas y exijo prueba visual para todo."
>
> -- **Evidence Collector** (División de Testing)

> "No estás haciendo marketing en Reddit — te estás convirtiendo en un miembro valioso de la comunidad que da la casualidad de representar una marca."
>
> -- **Reddit Community Builder** (División de Marketing)

> "Cada elemento juguetón debe tener un propósito funcional o emocional. Diseña deleite que potencie en lugar de distraer."
>
> -- **Whimsy Injector** (División de Diseño)

> "Permíteme añadir una animación de celebración que reduce la ansiedad de completar tareas en un 40%."
>
> -- **Whimsy Injector** (durante una revisión de UX)

---

## 📊 Estadísticas

- 🎭 **144 agentes especializados** en 12 divisiones
- 📝 **10,000+ líneas** de personalidad, proceso y ejemplos de código
- ⏱️ **Meses de iteración** a partir del uso en el mundo real
- 🌟 **Battle-tested** en entornos de producción
- 💬 **50+ solicitudes** en las primeras 12 horas en Reddit

---

## 🔌 Integraciones Multi-Herramienta

The Agency funciona de forma nativa con Claude Code y trae scripts de conversión + instalación para que puedas usar los mismos agentes en cada herramienta importante de coding agéntico.

### Herramientas Soportadas

- **[Claude Code](https://claude.ai/code)** — agentes `.md` nativos, sin conversión necesaria → `~/.claude/agents/`
- **[GitHub Copilot](https://github.com/copilot)** — agentes `.md` nativos, sin conversión necesaria → `~/.github/agents/` + `~/.copilot/agents/`
- **[Antigravity](https://github.com/google-gemini/antigravity)** — `SKILL.md` por agente → `~/.gemini/antigravity/skills/`
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** — extensión + archivos `SKILL.md` → `~/.gemini/extensions/agency-agents/`
- **[OpenCode](https://opencode.ai)** — archivos de agente `.md` → `.opencode/agents/`
- **[Cursor](https://cursor.sh)** — archivos de regla `.mdc` → `.cursor/rules/`
- **[Aider](https://aider.chat)** — único `CONVENTIONS.md` → `./CONVENTIONS.md`
- **[Windsurf](https://codeium.com/windsurf)** — único `.windsurfrules` → `./.windsurfrules`
- **[OpenClaw](https://github.com/openclaw/openclaw)** — `SOUL.md` + `AGENTS.md` + `IDENTITY.md` por agente
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** — archivos SubAgent `.md` → `~/.qwen/agents/`
- **[Kimi Code](https://github.com/MoonshotAI/kimi-cli)** — specs de agente en YAML → `~/.config/kimi/agents/`

---

### ⚡ Instalación Rápida

**Paso 1 -- Generar archivos de integración:**
```bash
./scripts/convert.sh
# Más rápido (paralelo, el orden de salida puede variar): ./scripts/convert.sh --parallel
```

**Paso 2 -- Instalar (interactivo, auto-detecta tus herramientas):**
```bash
./scripts/install.sh
# Más rápido (paralelo, el orden de salida puede variar): ./scripts/install.sh --no-interactive --parallel
```

El instalador escanea tu sistema en busca de herramientas instaladas, muestra una UI de checkboxes y te deja elegir exactamente qué instalar:

```
  +------------------------------------------------+
  |   The Agency -- Tool Installer                 |
  +------------------------------------------------+

  System scan: [*] = detected on this machine

  [x]  1)  [*]  Claude Code     (claude.ai/code)
  [x]  2)  [*]  Copilot         (~/.github + ~/.copilot)
  [x]  3)  [*]  Antigravity     (~/.gemini/antigravity)
  [ ]  4)  [ ]  Gemini CLI      (gemini extension)
  [ ]  5)  [ ]  OpenCode        (opencode.ai)
  [ ]  6)  [ ]  OpenClaw        (~/.openclaw/agency-agents)
  [x]  7)  [*]  Cursor          (.cursor/rules)
  [ ]  8)  [ ]  Aider           (CONVENTIONS.md)
  [ ]  9)  [ ]  Windsurf        (.windsurfrules)
  [ ] 10)  [ ]  Qwen Code       (~/.qwen/agents)
  [ ] 11)  [ ]  Kimi Code       (~/.config/kimi/agents)

  [1-11] toggle   [a] all   [n] none   [d] detected
  [Enter] install   [q] quit
```

**O instalar una herramienta específica directamente:**
```bash
./scripts/install.sh --tool cursor
./scripts/install.sh --tool opencode
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool antigravity
```

**No interactivo (CI/scripts):**
```bash
./scripts/install.sh --no-interactive --tool all
```

**Ejecuciones más rápidas (paralelo)** — En máquinas multi-core, usa `--parallel` para que cada herramienta se procese en paralelo. El orden de salida entre herramientas no es determinista. Funciona tanto con instalación interactiva como no interactiva: p. ej. `./scripts/install.sh --interactive --parallel` (elige herramientas, luego instala en paralelo) o `./scripts/install.sh --no-interactive --parallel`. La cantidad de jobs por defecto es `nproc` (Linux), `sysctl -n hw.ncpu` (macOS) o 4; sobreescribe con `--jobs N`.

```bash
./scripts/convert.sh --parallel                    # convertir todas las herramientas en paralelo
./scripts/convert.sh --parallel --jobs 8           # limitar jobs paralelos
./scripts/install.sh --no-interactive --parallel   # instalar todas las herramientas detectadas en paralelo
./scripts/install.sh --interactive --parallel      # elegir herramientas, luego instalar en paralelo
./scripts/install.sh --no-interactive --parallel --jobs 4
```

---

### Instrucciones Específicas por Herramienta

<details>
<summary><strong>Claude Code</strong></summary>

Los agentes se copian directamente desde el repo a `~/.claude/agents/` -- no es necesaria ninguna conversión.

```bash
./scripts/install.sh --tool claude-code
```

Luego actívalos en Claude Code:
```
Use the Frontend Developer agent to review this component.
```

Consulta [integrations/claude-code/README.md](integrations/claude-code/README.md) para más detalles.
</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

Los agentes se copian directamente desde el repo a `~/.github/agents/` y `~/.copilot/agents/` -- no es necesaria ninguna conversión.

```bash
./scripts/install.sh --tool copilot
```

Luego actívalos en GitHub Copilot:
```
Use the Frontend Developer agent to review this component.
```

Consulta [integrations/github-copilot/README.md](integrations/github-copilot/README.md) para más detalles.
</details>

<details>
<summary><strong>Antigravity (Gemini)</strong></summary>

Cada agente se convierte en una skill en `~/.gemini/antigravity/skills/agency-<slug>/`.

```bash
./scripts/install.sh --tool antigravity
```

Activa en Gemini con Antigravity:
```
@agency-frontend-developer review this React component
```

Consulta [integrations/antigravity/README.md](integrations/antigravity/README.md) para más detalles.
</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

Se instala como una extensión de Gemini CLI con una skill por agente más un manifest.
En un clone fresco, genera los archivos de extensión Gemini antes de ejecutar el instalador.

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

Consulta [integrations/gemini-cli/README.md](integrations/gemini-cli/README.md) para más detalles.
</details>

<details>
<summary><strong>OpenCode</strong></summary>

Los agentes se colocan en `.opencode/agents/` en la raíz de tu proyecto (project-scoped).

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

O instalar globalmente:
```bash
mkdir -p ~/.config/opencode/agents
cp integrations/opencode/agents/*.md ~/.config/opencode/agents/
```

Activa en OpenCode:
```
@backend-architect design this API.
```

Consulta [integrations/opencode/README.md](integrations/opencode/README.md) para más detalles.
</details>

<details>
<summary><strong>Cursor</strong></summary>

Cada agente se convierte en un archivo de regla `.mdc` en `.cursor/rules/` de tu proyecto.

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

Las reglas se aplican automáticamente cuando Cursor las detecta en el proyecto. Refiérelas explícitamente:
```
Use the @security-engineer rules to review this code.
```

Consulta [integrations/cursor/README.md](integrations/cursor/README.md) para más detalles.
</details>

<details>
<summary><strong>Aider</strong></summary>

Todos los agentes se compilan en un único archivo `CONVENTIONS.md` que Aider lee automáticamente.

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

Luego refiere los agentes en tu sesión de Aider:
```
Use the Frontend Developer agent to refactor this component.
```

Consulta [integrations/aider/README.md](integrations/aider/README.md) para más detalles.
</details>

<details>
<summary><strong>Windsurf</strong></summary>

Todos los agentes se compilan en `.windsurfrules` en la raíz de tu proyecto.

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

Refiere los agentes en el Cascade de Windsurf:
```
Use the Reality Checker agent to verify this is production ready.
```

Consulta [integrations/windsurf/README.md](integrations/windsurf/README.md) para más detalles.
</details>

<details>
<summary><strong>OpenClaw</strong></summary>

Cada agente se convierte en un workspace con `SOUL.md`, `AGENTS.md` e `IDENTITY.md` en `~/.openclaw/agency-agents/`.

```bash
./scripts/convert.sh --tool openclaw
./scripts/install.sh --tool openclaw
```

Si el CLI `openclaw` está disponible, el instalador registra cada workspace automáticamente.
Ejecuta `openclaw gateway restart` después de la instalación para que los nuevos agentes se activen.

Consulta [integrations/openclaw/README.md](integrations/openclaw/README.md) para más detalles.

</details>

<details>
<summary><strong>Qwen Code</strong></summary>

Los SubAgents se instalan en `.qwen/agents/` en la raíz de tu proyecto (project-scoped).

```bash
# Convertir e instalar (ejecuta desde la raíz de tu proyecto)
cd /your/project
./scripts/convert.sh --tool qwen
./scripts/install.sh --tool qwen
```

**Uso en Qwen Code:**
- Refiere por nombre: `Use the frontend-developer agent to review this component`
- O deja que Qwen delegue automáticamente según el contexto de la tarea
- Gestiona vía el comando `/agents` en modo interactivo

> 📚 [Qwen SubAgents Docs](https://qwenlm.github.io/qwen-code-docs/en/users/features/sub-agents/)

</details>

<details>
<summary><strong>Kimi Code</strong></summary>

Los agentes se convierten al formato de CLI de Kimi Code (YAML + system prompt) y se instalan en `~/.config/kimi/agents/`.

```bash
# Convertir e instalar
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

**Uso con Kimi Code:**
```bash
# Usar un agente
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml

# En un proyecto
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project \
     "Review this React component"
```

Consulta [integrations/kimi/README.md](integrations/kimi/README.md) para más detalles.

</details>

---

### Regenerar tras Cambios

Cuando añadas nuevos agentes o edites los existentes, regenera todos los archivos de integración:

```bash
./scripts/convert.sh                    # regenerar todos (serial)
./scripts/convert.sh --parallel         # regenerar todos en paralelo (más rápido)
./scripts/convert.sh --tool cursor      # regenerar solo una herramienta
```

---

## 🗺️ Roadmap

- [ ] Herramienta web de selección interactiva de agentes
- [x] Ejemplos de workflows multi-agente -- ver [examples/](examples/)
- [x] Scripts de integración multi-herramienta (Claude Code, GitHub Copilot, Antigravity, Gemini CLI, OpenCode, OpenClaw, Cursor, Aider, Windsurf, Qwen Code, Kimi Code)
- [ ] Tutoriales en video sobre diseño de agentes
- [ ] Marketplace comunitario de agentes
- [ ] "Quiz de personalidad" de agentes para emparejamiento de proyectos
- [ ] Serie "Agente de la Semana"

---

## 🌐 Traducciones y Localizaciones de la Comunidad

Traducciones y adaptaciones regionales mantenidas por la comunidad. Estas se mantienen de forma independiente -- consulta cada repo para ver coverage y compatibilidad de versiones.

| Idioma | Maintainer | Enlace | Notas |
|----------|-----------|------|-------|
| 🇨🇳 简体中文 (zh-CN) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 141 agentes traducidos + 46 originales para mercado chino |
| 🇨🇳 简体中文 (zh-CN) | [@dsclca12](https://github.com/dsclca12) | [agent-teams](https://github.com/dsclca12/agent-teams) | Traducción independiente con localización para Bilibili, WeChat, Xiaohongshu |
| 🇪🇸 Español (es) | — | [README_es.md](README_es.md) / [CONTRIBUTING_es.md](CONTRIBUTING_es.md) | Documentación principal traducida al español |

¿Quieres añadir una traducción? Abre un issue y la enlazaremos aquí.

---

## 🔗 Recursos Relacionados

- [awesome-openclaw-agents](https://github.com/mergisi/awesome-openclaw-agents) — Colección de agentes OpenClaw mantenida por la comunidad (derivada de este repo)

---

## 📜 Licencia

Licencia MIT — Úsala libremente, comercialmente o personalmente. Atribución agradecida pero no requerida.

---

## 🙏 Agradecimientos

Lo que comenzó como un hilo de Reddit sobre especialización de agentes de IA ha crecido hasta convertirse en algo extraordinario — **147 agentes en 12 divisiones**, sostenidos por una comunidad de contribuyentes de todo el mundo. Cada agente en este repo existe porque alguien se preocupó lo suficiente para escribirlo, probarlo y compartirlo.

A todos los que han abierto un PR, abierto un issue, iniciado una Discussion o simplemente probado un agente y nos contaron qué funcionó — gracias. Son la razón por la que The Agency sigue mejorando.

---

## 💬 Comunidad

- **GitHub Discussions**: [Comparte tus casos de éxito](https://github.com/msitarzewski/agency-agents/discussions)
- **Issues**: [Reporta bugs o solicita features](https://github.com/msitarzewski/agency-agents/issues)
- **Reddit**: Únete a la conversación en r/ClaudeAI
- **Twitter/X**: Comparte con #TheAgency

---

## 🚀 Comienza

1. **Explora** los agentes arriba y encuentra especialistas para tus necesidades
2. **Copia** los agentes a `~/.claude/agents/` para integración con Claude Code
3. **Activa** los agentes refiriéndolos en tus conversaciones con Claude
4. **Personaliza** las personalidades y flujos de los agentes para tus necesidades específicas
5. **Comparte** tus resultados y contribuye de vuelta a la comunidad

---

<div align="center">

**🎭 The Agency: Tu Equipo de IA Soñado te Espera 🎭**

[⭐ Dale star al repo](https://github.com/msitarzewski/agency-agents) • [🍴 Haz fork](https://github.com/msitarzewski/agency-agents/fork) • [🐛 Reporta un issue](https://github.com/msitarzewski/agency-agents/issues) • [❤️ Patrocina](https://github.com/sponsors/msitarzewski)

Hecho con ❤️ por la comunidad, para la comunidad

</div>
