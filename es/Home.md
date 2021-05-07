# CustomBlocks
CustomBlocks es un proyecto **open-source**, que te permite agregar tus propios bloques a tu servidor de Minecraft.
Está inspirado en el sistema de bloques de **Origin Realms**.

## Compatibilidad
Tiene soporte con **Spigot y PaperMC**, de momento solo **1.16.5 en adelante**. Requiere de **NBTAPI** y tiene soporte experimental con **WorldEdit**.

Este plugin requiere de un resourcepack con las texturas para funcionar. También puedes descargar el fichero de demostración [aquí](https://github.com/MMonkeyKiller/CustomBlocks/blob/dev/1.16.2-1.16.5-resourcepack-example.zip?raw=true) (Contiene una explicación de cada componente del resourcepack).
> **Importante!** Este plugin inutilizará los noteblocks del servidor, si no los necesitas puedes continuar, ASEGURATE DE QUE EN EL MUNDO NO HAYA NIGÚN NOTEBLOCK O EL PLUGIN LO CONVERTIRÁ AUTOMATICAMENTE A SU BLOQUE CUSTOM CORRESPONDIENTE

## Instalación
> El proyeto actualmente está en **desarrollo** y **puede contener bugs**. Cualquier contribución al código debe seguir la especificación de [all-contributors](https://allcontributors.org/).

1. Descarga el plugin desde la pestaña [releases](https://github.com/MMonkeyKiller/CustomBlocks/releases) y selecciona la última versión (Proximamente en Spigot)
2. Descarga [NBT-API](https://www.spigotmc.org/resources/nbt-api.7939/) y agrégalo en la carpeta `/plugins` de tu servidor (junto con CustomBlocks)
3. Ejecuta tu servidor (no olvides utilizar el resourcepack correspondiente)

### Como compilar (para desarrolladores)
1. Clona este repositorio y navega hasta esa carpeta
2. Descarga [BuildTools](https://www.spigotmc.org/wiki/buildtools/) y compila la versión 1.16.5 con `java -jar <buildtools jar file>.jar --rev 1.16.5` (esto añade a tu repositorio maven local las dependencias NMS necesarias)
3. En tu IDE de preferencia, asegurate que reconoce la dependencia `Spigot`
4. Compila el proyecto en un .jar

Listo! Ya instalaste en plugin y está corriendo en tu servidor! Asegúrate de haber visto el apartado [empezando](https://github.com/MMonkeyKiller/CustomBlocks/wiki/es/GettingStarted) para empezar a utilizar el plugin.