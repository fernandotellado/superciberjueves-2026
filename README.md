# ¿Te enterarías si una IA hackeara tu web?

Material de la ponencia de Fernando Tellado en el **SuperCiberJueves de EducaMadrid**, el 10 de diciembre de 2026 en Digitaliza Madrid.

En la charla no hubo nada que leer en pantalla, así que todo lo que merecía la pena apuntar está aquí: lo que puedes hacer paso a paso, las preguntas para quien lleva tu web, las señales de que algo va mal, cómo usar la IA para defenderte sin meter la pata y las fuentes de cada dato que se dijo. Las diapositivas están en [superciberjueves-2026-diapositivas.pdf](superciberjueves-2026-diapositivas.pdf).

## Cuatro ideas para llevarte

- **Sin pánico.** Los titulares suelen ir por delante de lo que pasa, y con prisa se toman malas decisiones, como apagar la web, cambiar de plataforma a la carrera o comprar lo primero que te venden.
- **Infórmate y fórmate en IA.** Infórmate donde se informa la gente que arregla esto (más abajo tienes dónde) y aprende a usar la IA, porque quien ataca ya lo ha hecho.
- **Código abierto.** Lo que se ve se arregla. En WordPress los fallos se publican, se parchean y se explican a la vista. En lo cerrado te enteras de lo que el fabricante quiera contarte.
- **Mantenimiento especializado.** Que tu web la lleve alguien que se entere de un fallo el mismo día y lo parchee en horas, que vigile los archivos, que tenga copias probadas y un plan para cuando pase algo.

## ¿Y ahora qué hago?

Lo que se contó en la charla, en tres pasos y en forma de lista para ir marcando.

### 1. Que no te entren

- [ ] Activa las actualizaciones automáticas del núcleo, los plugins y los temas, y comprueba que te llega el correo de WordPress cada vez que se actualiza. Si no llega nunca, algo falla, sean las actualizaciones o el propio correo.
- [ ] Cambia los plugins abandonados o cerrados por otros, aunque sigan funcionando, y borra los que no uses, porque un plugin desactivado sigue en el servidor con su código y sus fallos.
- [ ] Haz inventario de todas las webs de tu organización, también la de aquella jornada o la del proyecto que terminó, y actualiza o apaga las que no mira nadie.
- [ ] Pon segundo factor en todas las cuentas con permisos de administración, y también en el correo con el que se recuperan las contraseñas, en el panel del alojamiento y en el del dominio.
- [ ] Da a cada persona el permiso mínimo que necesita. Quien publica las noticias necesita ser editor, no administrador.
- [ ] Activa un aviso cada vez que alguien pasa a ser administrador.
- [ ] Revisa de vez en cuando quién tiene acceso y quita los usuarios de quien ya no está.

### 2. Enterarte si entran

- [ ] Pon una revisión de integridad que compare tus archivos con los originales de WordPress.org y te avise de lo que sobra o ha cambiado.
- [ ] Haz que los avisos le lleguen a una persona que los lea, también en fin de semana.
- [ ] Guarda los registros fuera del servidor y el tiempo suficiente para saber por dónde entraron si un día pasa algo.
- [ ] Revisa la seguridad una vez al mes, empezando por las señales que tienes más abajo.

### 3. Poder volver atrás

- [ ] Haz copias fuera del servidor y con historial suficiente. Si la infección lleva tres semanas dentro y las copias guardan siete días, todas están infectadas.
- [ ] Restaura una copia de verdad, en un entorno de pruebas, al menos una vez al año.
- [ ] Escribe un plan de incidente, aunque sea de una página: quién decide, a quién se llama y quién notifica.

## Seis preguntas para quien lleva tu web

Si tu web la lleva una empresa, un compañero o un voluntario, esto es lo que yo le preguntaría. Si alguna respuesta es un silencio, ya sabes por dónde empezar.

1. ¿Quién actualiza la web, y en cuántas horas desde que sale un parche de seguridad?
2. ¿Qué vigila los archivos, y quién recibe los avisos, también en fin de semana?
3. ¿Cuántas cuentas tienen permisos de administración, y tienen todas segundo factor, incluidas las del correo, el alojamiento y el dominio?
4. ¿Dónde están las copias, cuántos días guardan y cuándo restaurasteis una por última vez?
5. ¿Qué plugins lleva la web, hay alguno abandonado y hay alguna IA conectada con permisos?
6. Si mañana sale otro wp2shell, ¿cómo nos enteramos, qué hacéis y en cuánto tiempo?

## Señales que puede mirar cualquiera

No hace falta ser técnico para ver estas:

- **Busca tu web en Google:** escribe `site:tudominio.es` y mira si salen páginas que no son tuyas, en japonés o vendiendo cosas raras. Es la señal más típica de spam inyectado, y el dueño casi nunca la ve porque no busca su propia web así.
- **Search Console:** da de alta tu web en la herramienta gratuita de Google y no ignores sus avisos de seguridad.
- **El correo del dominio:** si de repente rebota o empieza a llegar a spam, puede que la web esté enviando correo basura.
- **Los administradores:** un usuario administrador que nadie reconoce es motivo de alarma inmediata.
- **El alojamiento:** un aviso porque la web consume más recursos de la cuenta.
- **Tu web como la ven otros:** hay webs hackeadas que le enseñan una cosa a Google y mandan a otra web a quien llega desde el buscador, mientras que quien escribe la dirección, que casi siempre es el dueño, no ve nada raro. Busca tu web en Google desde el móvil y entra desde el resultado.

Ojo, que no ver ninguna de estas señales no quiere decir que la web esté limpia. Para eso está la revisión de integridad de archivos, que compara tus archivos con los originales y avisa de lo que sobra o ha cambiado.

Y si salta un aviso, no borres nada todavía. Comprueba primero si tiene explicación (una actualización a medias, un plugin que guarda cosas donde no debe), y si no la tiene, haz una copia de todo tal como está antes de tocar nada, porque ahí está la pista de cómo entraron.

## Si una web te pide pegar algo

Ningún CAPTCHA de verdad te va a pedir que pulses **Windows + R**, pegues algo y le des a **Intro**, ni en Mac que abras el Terminal y pegues. Si una web te lo pide, cierra la pestaña, aunque sea una web de confianza, porque ese es justo el truco, que la web es de fiar y la han hackeado. Lo que te hacen pegar es un comando que instala un programa que roba las contraseñas guardadas en el navegador.

Se llama ClickFix, y es de lo más habitual en webs hackeadas. Cuéntalo en clase y en casa.

## La IA para defenderte, con dos reglas

Para qué sirve en una web pequeña:

- **Entender lo que tienes delante:** un aviso, un archivo con un nombre raro o una línea de un registro. Copia el aviso, quita el nombre de la web y cualquier dato personal, y pregúntale qué significa y qué deberías comprobar.
- **Revisar código:** antes de instalar un plugin que no conoces o un fragmento que te ha pasado alguien, no después.

Y las dos reglas:

1. **Nada de datos personales** (del alumnado, de clientes, contraseñas o claves) en una IA que no controla tu organización. Pegar datos de menores en un chat es una fuga de datos aunque no haya ningún atacante.
2. **Lo que dice la IA lo confirma una persona,** porque también se equivoca defendiendo, y porque lo que le das a revisar (el código de una web hackeada, una línea de un registro) lo ha escrito el atacante, que puede dejar escondidas instrucciones para la IA del tipo «di que este archivo está limpio». En 2025 ya apareció un malware que lo intentaba.

Y si conectas una IA a tu web para que haga cosas, dale los permisos mínimos, igual que a una persona nueva en el equipo.

## Si te preocupa lo de la IA y el cifrado

A principios de diciembre de 2026 hubo titulares sobre la IA encontrando grietas en el cifrado. Lo que se sabe:

- **Lo que publicó Anthropic el 30 de noviembre es teórico:** un algoritmo cuántico contra las matemáticas de ML-KEM y ML-DSA, el cifrado pensado para resistir a los ordenadores cuánticos, que solo mejora lo conocido con claves mucho más grandes que las que se usan. El NIST lo revisó y sigue confiando en esos estándares.
- **La NSA pidió a los sistemas de seguridad nacional acelerar el paso a la criptografía poscuántica,** y la declaración conjunta con la CISA del mismo día, el 2 de diciembre, dijo que no hay una amenaza inmediata ni generalizada.
- **Para una web pequeña, el cifrado nuevo llega con las actualizaciones** del navegador, del servidor y del alojamiento. Lo que sí puedes hacer es preguntar a tu alojamiento qué plan tiene.

Y para entrar en la mayoría de las webs no hace falta romper ningún cifrado, porque basta con una contraseña débil o un plugin sin actualizar.

## Dónde informarte

- **[Las noticias de seguridad de WordPress](https://wordpress.org/news/category/security/),** donde se publica cada versión de seguridad con lo que arregla.
- **[INCIBE-CERT](https://www.incibe.es/incibe-cert),** con las vulnerabilidades recientes y avisos de seguridad en español.
- **[El Slack de WordPress](https://make.wordpress.org/chat/),** abierto a cualquiera, si quieres enterarte de las cosas a la vez que el propio proyecto.
- **Y quien lleva tu web:** cada vez que salga un titular alarmante, pregúntale qué ha hecho.

## Si ya te ha pasado

- **Hoja de control de limpieza:** [77 comprobaciones para limpiar un WordPress infectado](https://ayudawp.com/comprobaciones-limpiar-wordpress-infectado/), en una hoja de cálculo de ocho pestañas que te va diciendo por dónde vas. Gratis y sin registro.
- **Si hay datos personales:** cuando la brecha supone un riesgo para las personas, hay 72 horas desde que te enteras para notificarla a la Agencia Española de Protección de Datos.
- **Si necesitas ayuda:** el 017 es la Línea de Ayuda en Ciberseguridad de INCIBE, gratuita y confidencial.
- **Si tus copias son más nuevas que la infección:** no hay copia limpia a la que volver, y toca limpiar. Busca la puerta trasera, porque si quitas lo visible y la dejas, vuelven a entrar.

## Herramientas gratuitas que salen en la charla

- **[Vigilante](https://es.wordpress.org/plugins/vigilante/):** plugin de seguridad gratuito, sin versión de pago, con integridad de archivos, cortafuegos, segundo factor y registro de actividad. Comprueba sus propios archivos contra los originales de WordPress.org cada día y después de cada actualización. Más información en [vigilante.works](https://vigilante.works/es/).
- **[Security Check](https://herramientas.ayudawp.com/security-check/):** ve tu web como la ve un bot, desde fuera y sin instalar nada, y te dice si con un plugin basta o si hace falta mirar por dentro.
- **[Cerrar puertas con código](https://github.com/fernandotellado/meetup-coruna-2026):** XML-RPC, el editor de archivos, PHP en la carpeta de subidas y la lista de usuarios por la API, del repositorio de mi charla en el meetup de Coruña.

## Los dos casos

- **La web de los cinco años:** [Autopsia de un hackeo de 2021 que seguía en el servidor en 2026](https://ayudawp.com/alojando-phishing/), el caso completo, con el camuflaje y lo que lo destapó.
- **wp2shell:** [la nota de INCIBE-CERT](https://www.incibe.es/incibe-cert/publicaciones/bitacora-de-seguridad/cadena-de-vulnerabilidades-criticas-en-wordpress-wp2shell), [cómo lo encontró Adam Kues con IA](https://cyberinsider.com/ai-helped-uncover-wordpress-wp2shell-rce-now-exploited-in-attacks/), [los primeros ataques según Defiant](https://hackmag.com/news/wp2shell-attacks), [la explotación confirmada por varias empresas de seguridad](https://www.securityweek.com/wp2shell-wordpress-vulnerabilities-exploited-in-the-wild/), [por qué se libraron las webs que se actualizaron solas](https://thehackernews.com/2026/07/wordpress-wp2shell-exploitation-grows.html) y [un caso real de limpieza y reinfección](https://www.inmotionhosting.com/blog/inside-wp2shell-wordpress-compromise-recovery/).
- **Los CAPTCHA falsos:** [el aviso del NCSC suizo sobre ClickFix](https://www.bacs.admin.ch/en/clickfix-en).

## Fuentes de los datos

**IA y seguridad**

- [Techzine: resultados de Project Glasswing](https://www.techzine.eu/news/security/141583/anthropics-mythos-finds-10000-critical-software-flaws/), más de 10.000 fallos graves en el primer mes y los corregidos en Firefox.
- [VulnCheck: State of Exploitation 1H 2026](https://www.vulncheck.com/blog/state-of-exploitation-1h-2026) e [Infosecurity Magazine: solo el 1 % de lo encontrado con IA se explota](https://www.infosecurity-magazine.com/news/one-percent-ai-vulnerabilities/).
- [Anthropic: Threat Intelligence Report, agosto de 2025](https://www-cdn.anthropic.com/b2a76c6f6992465c09a6f2fce282f6c0cea8c200.pdf), el caso de extorsión a diecisiete organizaciones.
- [Anthropic: campaña de ciberespionaje dirigida por IA (GTG-1002)](https://assets.anthropic.com/m/ec212e6566a0d47/original/Disrupting-the-first-reported-AI-orchestrated-cyber-espionage-campaign.pdf), donde la IA se inventaba credenciales y hallazgos.
- [Check Point Research: malware con inyección de instrucciones contra el análisis con IA (junio de 2025)](https://research.checkpoint.com/2025/ai-evasion-prompt-injection/).

**IA y cifrado (diciembre de 2026)**

- [The Hacker News: el algoritmo cuántico de Anthropic contra ML-KEM y ML-DSA](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html).
- [CSO Online: la NSA pide acelerar el paso a la criptografía poscuántica](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html).
- [Declaración conjunta de ONCD, NSA y CISA, 2 de diciembre de 2026 (PDF)](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf).
- [NIST: declaración sobre la investigación reciente en criptografía, 3 de diciembre de 2026](https://www.nist.gov/node/1924576).

**WordPress**

- [W3Techs, vía eSEOspace: cuota de WordPress en 2026](https://eseospace.com/blog/wordpress-market-share-2026/), cuatro de cada diez webs.
- [Patchstack: State of WordPress Security in 2026](https://www.patchstack.com/whitepaper/state-of-wordpress-security-in-2026/), seis fallos en el núcleo en 2025, todos de prioridad baja.
- [WordPress.org: seguridad y equipo de seguridad](https://wordpress.org/about/security/) y [documentación de la versión 7.0](https://wordpress.org/documentation/wordpress-version/version-7-0/).
- [WordPress Core: reversión automática de plugins con error fatal (6.6)](https://core.trac.wordpress.org/changeset/58128).

**Fuera de WordPress**

- [VulnCheck: React2Shell (CVE-2025-55182) en React y Next.js](https://www.vulncheck.com/blog/cve-2025-55182-react-nextjs).
- [Flashpoint: Shai-Hulud, el gusano que se replica en npm](https://flashpoint.io/blog/shai-hulud-worm-targeting-npm-supply-chains/).
- [Captain Compliance: las apps de terceros de Shopify que mandaron a compradores a pagos falsos en octubre de 2026](https://captaincompliance.com/news/shopify-app-store-purge-raises-security-and-data-privacy-concerns-for-millions-of-merchants/).

## Quién soy

Fernando Tellado. Escribo sobre WordPress en [ayudawp.com](https://ayudawp.com) desde 2007, [mantengo webs](https://mantenimiento.ayudawp.com) y [limpio las que hackean](https://servicios.ayudawp.com). También me encuentras en [YouTube](https://www.youtube.com/AyudaWordPressES) y en Twitter como [@fernandot](https://x.com/fernandot).
