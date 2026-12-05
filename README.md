# stack-diagram privado

Adaptación de [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram) para crear diagramas de arquitectura con datos privados. Esta copia elimina la publicación externa y su sitio, consulta primero una caché local de logos y ofrece un modo sin conexión. El HTML incorpora los logos y las fuentes, y la exportación PNG bloquea las peticiones externas. Los diagramas, borradores y datos del usuario se quedan en el equipo.

## Instalar la skill globalmente

Desde la raíz de esta copia, crea un enlace simbólico hacia la skill:

```bash
mkdir -p ~/.agents/skills
ln -s "$(pwd)/skills/stack-diagram" ~/.agents/skills/stack-diagram
```

La skill requiere Python 3.9 o posterior. Para exportar PNG, instala previamente Playwright y Chromium. Una vez instalados, la exportación funciona sin conexión.

## Traer mejoras del repositorio original

El remoto `upstream` apunta al repositorio de caru-ini. Si falta en otra copia, configúralo una vez con `git remote add upstream https://github.com/caru-ini/stack-diagram.git`. Después descarga las referencias y revisa los cambios:

```bash
git fetch upstream
git log --oneline HEAD..upstream/main
git diff HEAD...upstream/main -- skills/stack-diagram
```

Aplica selectivamente las mejoras que necesites y revisa que preserven la política de privacidad de esta copia.

## Usar logos sin conexión

La caché predeterminada es `~/.cache/stack-diagram/icons`. Puedes cambiarla con `STACK_DIAGRAM_CACHE`. Para cargar un logo manualmente, copia un archivo como `hono.svg` a la caché y solicita el nombre simple `hono`. También admite PNG, WebP y JPEG, junto con una variante opcional como `hono_dark.svg`.

```bash
python3 skills/stack-diagram/scripts/fetch_icons.py --offline ./icons hono
```

Si falta un logo, el comando identifica la entrada y sale con un código distinto de cero. Las descargas hechas sin `--offline` se guardan en la caché y se reutilizan al repetir la misma especificación. Usa el modo conectado únicamente para descargar logos públicos y utiliza identificadores y URLs públicos en esas consultas.

## Generar un diagrama

Sigue el flujo descrito en la [skill](skills/stack-diagram/SKILL.md). Adapta la plantilla HTML y ejecuta `build.py` con el directorio de logos y las fuentes incluidas. El resultado es un HTML autónomo del que también puedes obtener PNG en tema claro y oscuro o un componente React/TSX.

![Ejemplo de diagrama en tema claro](docs/hero.png)

## Licencias y marcas

El código original de caru-ini y esta adaptación se distribuyen bajo la [licencia MIT](LICENSE). Las fuentes incluidas tienen licencia SIL Open Font License 1.1. Consulta las [licencias de las fuentes](skills/stack-diagram/assets/fonts/README.md).

Los logos pertenecen a sus respectivos titulares. El script conserva las fuentes del original, entre ellas svgl, devicon (MIT), gilbarbara/logos (CC0), los catálogos de AWS, Google Cloud y Azure, Kubernetes Community Icons (Apache-2.0 / CC-BY-4.0), CNCF Artwork, el catálogo comunitario de Databricks (MIT) y Lucide (ISC). El catálogo de Databricks es independiente y los gráficos siguen perteneciendo a Databricks. Atribuye en el diagrama las fuentes que indique el manifiesto de logos. Los ejemplos de `docs/` muestran marcas de terceros.
