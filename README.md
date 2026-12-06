# stack-diagram-stark

**Architecture diagrams with real logos that never leave your machine.**

An agent skill (Claude Code, Codex and any agent that reads `SKILL.md`) that turns a description of your stack into a clean architecture diagram: official logos, grouped containers, orthogonal arrows. It is an independent variant of [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram), built for people who care about privacy.

[English](#english) · [Español](#español)

![Example diagram](docs/hero-dark.png)

## English

### Why this variant

The original skill offers to publish your diagrams to a public gallery. Architecture diagrams often reveal internal systems, clients and data flows, so this variant removes every way of sending them anywhere:

- **No uploads.** The gallery client (`share.py`), the gallery website and every instruction to share were removed. `SKILL.md` tells the agent never to upload or share diagrams.
- **Local logo cache and `--offline` mode.** Logos are downloaded once (only the technology name, e.g. `redis`, leaves your machine) and reused from `~/.cache/stack-diagram/icons`. With `--offline` nothing touches the network.
- **PNG export without network.** `render_png.py` blocks every request that is not `file://` or `data:`.
- **Dark mode by default**, with a toggle that remembers your choice. Node tiles adapt to the theme.
- **Responsive.** The diagram scales to your screen (up to 1.65×, sharp on 2K) and recalculates on resize.
- **Animated arrows** show the direction of the flow, and stay still when the system asks for reduced motion.

### Install

```bash
npx skills add DanfleEG/stack-diagram-stark -g
```

Or clone it and link the skill folder:

```bash
git clone https://github.com/DanfleEG/stack-diagram-stark.git
ln -s "$(pwd)/stack-diagram-stark/skills/stack-diagram-stark" ~/.agents/skills/stack-diagram-stark
```

Requires Python 3.9+. PNG export also needs Playwright with Chromium (`pip install playwright && python3 -m playwright install chromium`).

### Use

Ask your agent for an architecture diagram ("draw the architecture of my app: Next.js on Vercel, Postgres on Neon, Redis..."). The skill builds a self-contained HTML file; PNG and React/TSX are derived from it. See [`SKILL.md`](skills/stack-diagram-stark/SKILL.md) for the full workflow.

### Credits and license

Based on [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram) by caru-ini, MIT. This variant is not affiliated with or endorsed by the original author. Changes by [**Danilo Estrella Guerra**](https://www.linkedin.com/in/danilo-estrella-guerra-9b26a92a5/). Released under the [MIT License](LICENSE). Bundled fonts are SIL OFL 1.1; logos belong to their owners (see the Spanish section below for sources).

## Español

### Por qué esta variante

La skill original ofrece publicar tus diagramas en una galería pública. Un diagrama de arquitectura suele mostrar sistemas internos, clientes y flujos de datos, así que esta variante quita toda forma de enviarlos a otro lado:

- **Sin subidas.** Se eliminaron el cliente de la galería (`share.py`), su sitio web y toda instrucción de compartir. El `SKILL.md` le indica al agente que nunca suba ni comparta diagramas.
- **Caché local de logos y modo `--offline`.** Cada logo se descarga una vez (solo sale el nombre de la tecnología, por ejemplo `redis`) y se reutiliza desde `~/.cache/stack-diagram/icons`. Con `--offline` no se usa la red.
- **PNG sin red.** `render_png.py` bloquea toda petición que no sea `file://` o `data:`.
- **Modo oscuro por defecto**, con un botón que recuerda tu elección. Las fichas de los nodos se adaptan al tema.
- **Responsive.** El diagrama se escala a tu pantalla (hasta 1,65×, nítido en 2K) y se recalcula al cambiar el tamaño de la ventana.
- **Flechas animadas** que muestran la dirección del flujo, y que quedan quietas si el sistema pide reducir animaciones.

### Instalar

```bash
npx skills add DanfleEG/stack-diagram-stark -g
```

O clónala y enlaza la carpeta de la skill:

```bash
git clone https://github.com/DanfleEG/stack-diagram-stark.git
ln -s "$(pwd)/stack-diagram-stark/skills/stack-diagram-stark" ~/.agents/skills/stack-diagram-stark
```

Requiere Python 3.9 o posterior. Para exportar PNG, instala Playwright con Chromium.

### Créditos y licencia

Basada en [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram) de caru-ini (MIT). Esta variante no está afiliada ni respaldada por el autor original. Cambios de [**Danilo Estrella Guerra**](https://www.linkedin.com/in/danilo-estrella-guerra-9b26a92a5/). Licencia [MIT](LICENSE).

### Traer mejoras del original

```bash
git remote add upstream https://github.com/caru-ini/stack-diagram.git
git fetch upstream
git log --oneline HEAD..upstream/main
```

Aplica solo los cambios que mantengan la política de privacidad de esta variante.

## Usar logos sin conexión

La caché predeterminada es `~/.cache/stack-diagram/icons`. Puedes cambiarla con `STACK_DIAGRAM_CACHE`. Para cargar un logo manualmente, copia un archivo como `hono.svg` a la caché y solicita el nombre simple `hono`. También admite PNG, WebP y JPEG, junto con una variante opcional como `hono_dark.svg`.

```bash
python3 skills/stack-diagram-stark/scripts/fetch_icons.py --offline ./icons hono
```

Si falta un logo, el comando identifica la entrada y sale con un código distinto de cero. Las descargas hechas sin `--offline` se guardan en la caché y se reutilizan al repetir la misma especificación. Usa el modo conectado únicamente para descargar logos públicos y utiliza identificadores y URLs públicos en esas consultas.

## Generar un diagrama

Sigue el flujo descrito en la [skill](skills/stack-diagram-stark/SKILL.md). Adapta la plantilla HTML y ejecuta `build.py` con el directorio de logos y las fuentes incluidas. El resultado es un HTML autónomo del que también puedes obtener PNG en tema claro y oscuro o un componente React/TSX.

![Ejemplo de diagrama en tema claro](docs/hero.png)

## Licencias y marcas

El código original de caru-ini y esta adaptación se distribuyen bajo la [licencia MIT](LICENSE). Las fuentes incluidas tienen licencia SIL Open Font License 1.1. Consulta las [licencias de las fuentes](skills/stack-diagram-stark/assets/fonts/README.md).

Los logos pertenecen a sus respectivos titulares. El script conserva las fuentes del original, entre ellas svgl, devicon (MIT), gilbarbara/logos (CC0), los catálogos de AWS, Google Cloud y Azure, Kubernetes Community Icons (Apache-2.0 / CC-BY-4.0), CNCF Artwork, el catálogo comunitario de Databricks (MIT) y Lucide (ISC). El catálogo de Databricks es independiente y los gráficos siguen perteneciendo a Databricks. Atribuye en el diagrama las fuentes que indique el manifiesto de logos. Los ejemplos de `docs/` muestran marcas de terceros.
