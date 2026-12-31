---
title: "Ataque al Registro Civil: lo que se sabe, lo que no y qué hacer mientras tanto"
date: 2026-12-30
lang: es
description: "El 26 de diciembre de 2026 atacaron los sistemas del Registro Civil de Ecuador. Todavía no está claro si se filtraron datos personales, pero ya puedes tomar medidas para protegerte."
categories: [seguridad]
tags: [privacidad, seguridad, datos-personales, ecuador]
---

Cuatro días después del ataque hay dos versiones que se contradicen, y ninguna se puede comprobar desde afuera. Esto es lo que se sabe al 30 de diciembre.

Una aclaración: que el Registro Civil diga algo está confirmado. Que sea cierto es otra cosa, y por eso lo señalo aparte.

## Qué pasó, en orden

<figure>
  <picture>
    <source media="(min-width: 48rem)" srcset="{{ '/assets/img/registro-civil/linea-de-tiempo.svg' | relative_url }}">
    <img src="{{ '/assets/img/registro-civil/linea-de-tiempo-movil.svg' | relative_url }}" alt="Línea de tiempo del caso, de mayo a diciembre de 2026. El texto que sigue detalla cada fecha.">
  </picture>
  <figcaption>Elaboración propia con comunicados oficiales y prensa. Información al 30 de diciembre de 2026.</figcaption>
</figure>

### Mayo de 2026: el antecedente

- **Confirmado.** A inicios de mayo se ofrecieron en foros millones de registros atribuidos a entidades públicas, entre ellas el Registro Civil. La institución negó que la falla fuera suya ([Radio Pichincha][rp-mayo]).
- **Sin verificar.** Un monitor privado, Vecert Analyzer, sostuvo que esos datos venían en realidad del Ministerio de Salud ([Radio Pichincha][rp-mayo]). Otros medios lo describen como una filtración del propio Registro Civil ([El Mercurio][mercurio]). Las versiones no coinciden.
- **Confirmado.** La Superintendencia de Protección de Datos Personales (SPDP) inspeccionó la entidad el 8 de mayo. Su titular dijo que la negativa era una "hipótesis sujeta a verificación" ([Primicias][pri-mayo]). En diciembre, ese caso seguía abierto, con medidas correctivas y una sanción en trámite ([El Mercurio][mercurio]).

### 26 de diciembre: el ataque

- **Confirmado.** El ataque ocurrió en la madrugada y afectó la operación de los sistemas ([El Comercio][com-alerta]).
- **Sin verificar.** Ese mismo día, la plataforma Daily Dark Web difundió una alerta: un usuario de un foro decía tener 16,7 millones de imágenes de rostros, unos 166,7 millones de registros de huellas y registros civiles de más de 23 millones de personas. También decía haber borrado información. La propia plataforma marcó la alerta como "Unverified Claim" ([El Comercio][com-alerta]).

### 27 de diciembre: primer comunicado

- **Confirmado.** El Registro Civil [reconoció el ataque][rc-27], suspendió la emisión de cédulas y pasaportes, cerró la Agencia Virtual y presentó una denuncia en Fiscalía. Mantuvo la inscripción de nacimientos y defunciones, y extendió la vigencia de las cédulas caducadas hasta el 31 de enero de 2027 ([El Comercio][com-alerta]).

### 28 de diciembre: "no hubo vulneración"

- **Confirmado que lo dijo; sin verificar que sea así.** En un [segundo comunicado][rc-28], la entidad descartó que se hayan vulnerado datos personales. Citó un análisis hecho con el Comando de Ciberdefensa de las Fuerzas Armadas ([Primicias][pri-28]).
- **Confirmado.** El comunicado no explica la metodología ni el alcance completo de ese análisis ([Metro][metro]). Al 30 de diciembre no encontré un informe técnico público.

### 28 y 29 de diciembre: efecto en otras entidades

- **Confirmado.** El Banco Central suspendió la atención presencial para firma electrónica, y una cooperativa avisó de demoras en trámites que validan identidad ([Primicias][pri-bce]).
- **Confirmado.** La Agencia Nacional de Tránsito informó que no puede renovar de forma presencial ni emitir por primera vez licencias de conducir, por problemas de conexión con el Registro Civil ([Vistazo][vistazo]).

### 29 y 30 de diciembre: estado actual

- **Sin verificar.** Vecert Analyzer, el mismo monitor privado del caso de mayo, sostiene que el ataque destruyó parte de la infraestructura y de los datos ([El Mercurio][mercurio]).
- **Confirmado.** Al 30 de diciembre no hay fecha para restablecer los servicios ([Extra][extra-tramites]).
- **Confirmado.** La SPDP dispuso una inspección en sitio para verificar lo ocurrido ([Extra][extra-riesgos]).

## A quién afecta y por qué importa

Hay dos niveles de afectación, y conviene no confundirlos.

**El primero está confirmado: los trámites.** Quien necesite cédula, pasaporte, licencia, una firma electrónica nueva o un certificado en línea tiene que esperar. También hubo problemas con matrimonios civiles agendados y con algunos servicios notariales ([Extra][extra-tramites]). Esto alcanza a todo el país y a los consulados.

**El segundo no se sabe: los datos.** Si lo que afirma el atacante fuera cierto, afectaría a casi toda persona con cédula. Y son datos que no se pueden cambiar: una contraseña filtrada se reemplaza, una huella o un rostro no.

**Opinión.** Atacaron al Registro Civil, pero el problema llegó también a quien quería sacar su licencia en la Agencia Nacional de Tránsito o su firma electrónica en el Banco Central. Si tantos trámites dependen de un mismo sistema, las instituciones necesitan una forma segura de seguir atendiendo cuando ese sistema falla.

## ¿Se puede asegurar que no hubo robo?

**Opinión.** Con lo publicado hasta hoy, no se puede asegurar que no hubo robo de datos. Tampoco se puede asegurar que lo hubo. Este es el resumen:

<figure>
  <picture>
    <source media="(min-width: 48rem)" srcset="{{ '/assets/img/registro-civil/que-se-sabe.svg' | relative_url }}">
    <img src="{{ '/assets/img/registro-civil/que-se-sabe-movil.svg' | relative_url }}" alt="Resumen. Confirmado: hubo un ataque, hay servicios suspendidos sin fecha de regreso y el Registro Civil niega una vulneración de datos. Sin verificar: las cifras del atacante, el borrado de datos y la falla usada. No se sabe: si salieron datos, por dónde entró el atacante y cuándo volverán los servicios.">
  </picture>
  <figcaption>Elaboración propia con comunicados oficiales y prensa. Las cifras son las que afirma el atacante.</figcaption>
</figure>

Carlos Cedeño, docente de la Espol, lo explicó bien en [Extra][extra-espol]: entrar a un sistema no implica haber extraído sus bases de datos, y los atacantes a veces exageran. Pero también advirtió que no hallar evidencia no significa que la investigación haya terminado.

A eso le sumo un punto técnico. Para descartar una extracción hacen falta registros de actividad completos y confiables. Si el atacante de verdad borró información, como afirma, parte de esos registros pudo perderse. Un "no encontramos evidencia" vale tanto como los registros que quedaron para revisar.

Por eso la pregunta útil no es a quién creerle. Es qué se revisó, quién lo revisó y si alguien independiente puede comprobarlo. La inspección de la SPDP es un paso en esa dirección.

## Qué hacer mientras tanto

No hace falta esperar la respuesta para actuar. Estos pasos sirven en los dos escenarios:

1. **Desconfía aunque sepan tu nombre y tu cédula.** Saber tus datos no prueba que te llamen del banco. No des códigos: cuelga y llama tú al número oficial.
2. **Cambia las claves que usen tu cédula o tu fecha de nacimiento.** Guarda las nuevas en un gestor de contraseñas, como Bitwarden o KeePassXC.
3. **Activa la verificación en dos pasos** en WhatsApp y en tu correo. Para el correo, mejor con una aplicación que por SMS.
4. **Revisa tu reporte de crédito cada mes.** Es gratuito en el [Registro de Datos Crediticios][rdc] de la Superintendencia de Bancos. El registro pide una selfie con la cédula ([Primicias][pri-rdc]). No previene una suplantación, pero permite detectarla.
5. **No escribas tu cédula en páginas que prometen decirte si te filtraron.** Pueden ser la estafa.

Un límite honesto: nada de esto protege un rostro o una huella que ya se hayan filtrado. Solo reduce lo que alguien puede hacer con ellos.

## Qué podemos aprender quienes construimos sistemas

- **La ciberseguridad tiene que ser parte de la infraestructura del país.** Conviene orientarla a tecnologías y prácticas que permitan protegerla mejor: sistemas actualizados, accesos limitados, auditorías independientes y planes de respuesta que se ensayen. Y deben aplicarse de verdad, sobre todo cuando se manejan datos tan delicados como huellas y rostros.
- **Parchar a tiempo sigue siendo lo básico.** Federico Cruz, de Fortinet, una empresa que vende servicios de ciberseguridad, dijo a [El Mercurio][mercurio] que, según información preliminar, se habría explotado una falla reportada hace cinco años. **Sin verificar**, pero el patrón es conocido.
- **Los registros deben vivir fuera del sistema que protegen.** Si un intruso puede borrarlos, no sirven para saber qué pasó.
- **Los respaldos desconectados acortan la recuperación.** Cuatro días sin servicios sugieren que restaurar no fue sencillo.
- **Comunicar también es parte de la respuesta.** Un comunicado sin metodología no genera confianza. Una organización de derechos digitales habló de una "cultura de silencio en ciberseguridad" ([El Mercurio][mercurio]).
- **Menos datos biométricos, menos riesgo.** Lo que no se almacena no se puede filtrar.
- **Los sistemas dependientes necesitan un plan B.** Si validar identidad depende de un solo proveedor, su caída es la de todos.
- **Esto es solo el inicio.** Con el avance de la inteligencia artificial, los ataques aumentan en todo el mundo. La empresa de ciberseguridad CrowdStrike calcula que los de grupos que la usan crecieron un 89 % en 2025 ([Infosecurity Magazine][infosecurity]). Ecuador no va a quedarse al margen, así que conviene prepararse desde ahora.

## Lo que falta saber

- Qué sistemas fueron comprometidos y por dónde entró el atacante.
- Qué revisó exactamente el análisis oficial y con qué registros.
- Si los datos que se ofrecen son reales, y de qué fecha y origen.
- Cuándo volverán los servicios.
- Qué concluirá la SPDP sobre este caso y sobre el de mayo.

Actualizaré este artículo cuando haya respuestas.

## Fuentes

**Comunicados oficiales**

- [Registro Civil, 27 de diciembre de 2026][rc-27]
- [Registro Civil, 28 de diciembre de 2026][rc-28]
- [Superintendencia de Bancos: Registro de Datos Crediticios][rdc]

**Prensa**

- [El Comercio: la alerta sobre la presunta filtración][com-alerta]
- [Primicias: el Registro Civil descarta la filtración][pri-28]
- [Metro: el comunicado no detalla la metodología][metro]
- [Primicias: restricciones en el Banco Central y otras entidades][pri-bce]
- [Vistazo: la ANT reporta inconvenientes][vistazo]
- [Extra: otros trámites afectados][extra-tramites]
- [Extra: explicación de un docente de la Espol][extra-espol]
- [Extra: riesgos e inspección de la SPDP][extra-riesgos]
- [El Mercurio: dudas sobre la seguridad del Registro Civil][mercurio]
- [Primicias: declaraciones del Superintendente, mayo de 2026][pri-mayo]
- [Radio Pichincha: el caso de mayo de 2026][rp-mayo]
- [Primicias: cómo obtener el reporte de crédito][pri-rdc]
- [Infosecurity Magazine: aumento de los ataques con inteligencia artificial, en inglés][infosecurity]

*Información al 30 de diciembre de 2026. No enlazo el foro, las muestras de datos ni detalles técnicos de la falla, de forma deliberada. No soy abogada y esto no es asesoría legal.*

[rc-27]: https://www.registrocivil.gob.ec/registro-civil-del-ecuador-activa-protocolos-de-emergencia-ante-ataque-cibernetico-y-adopta-medidas-para-la-atencion-ciudadana/
[rc-28]: https://www.registrocivil.gob.ec/el-registro-civil-del-ecuador-descarta-la-vulneracion-de-datos-de-los-ciudadanos/
[rdc]: https://www.gob.ec/sb/tramites/atencion-registro-datos-crediticios-rdc
[com-alerta]: https://www.elcomercio.com/actualidad/ecuador/presunta-filtracion-datos-biometricos-registro-civil-ecuador/
[pri-28]: https://www.primicias.ec/sociedad/registro-civil-ciberataque-datos-filtracion-vulneracion-ecuador-140446/
[metro]: https://www.metroecuador.com.ec/noticias/2026/12/28/registro-civil-descarta-vulneracion-de-datos-personales-tras-ataque-cibernetico/
[pri-bce]: https://www.primicias.ec/economia/banco-central-restriccion-servicios-ataque-registro-civil-cooperativa-policia-140396/
[vistazo]: https://www.vistazo.com/actualidad/2026-12-29-ant-inconvenientes-emision-licencias-ataque-cibernetico-registro-civil-FL11388397
[extra-tramites]: https://www.extra.ec/noticia/ecuador/ciberataque-registro-civil-otros-tramites-estan-afectados-172298.html
[extra-espol]: https://www.extra.ec/noticia/ecuador/registro-civil-descarta-filtracion-datos-ocurrio-172254.html
[extra-riesgos]: https://www.extra.ec/noticia/ecuador/ciberataque-registro-civil-riesgos-corren-datos-personales-ecuatorianos-172354.html
[mercurio]: https://elmercurio.com.ec/actualidad/2026/12/29/ciberataque-paraliza-al-registro-civil-y-reabre-las-dudas-sobre-su-seguridad/
[pri-mayo]: https://www.primicias.ec/sociedad/filtracion-registro-civil-ecuador-superintendente-proteccion-datos-122493/
[rp-mayo]: https://www.radiopichincha.com/millones-datos-personales-ecuatorianos-venta-negacion-oficial-biometrico/
[pri-rdc]: https://www.primicias.ec/economia/tutorial-score-buro-credito-puntaje-reporte-gratis-superintendencia-bancos-116017/
[infosecurity]: https://www.infosecurity-magazine.com/news/ai-powered-cyberattacks-up/
