<div align="center">
  <div style="display: flex; align-items: center; justify-content: center; gap: 8px;">
    <img src="https://raw.githubusercontent.com/quarkiverse/.github/main/assets/images/quarkus.svg" alt="Quarkus logo" style="height: 70px; width: auto;">
    <img src="https://raw.githubusercontent.com/quarkiverse/.github/main/assets/images/plus-sign.svg" alt="Plus sign" style="height: 70px; width: auto;">
    <img src="https://raw.githubusercontent.com/mapstruct/mapstruct.org/main/static/images/mapstruct.png" alt="MapStruct logo" style="height: 70px; width: auto;">
  </div>

  <h1>Quarkus MapStruct</h1>
</div>
<br>

[![Version](https://img.shields.io/maven-central/v/io.quarkiverse.mapstruct/quarkus-mapstruct?logo=apache-maven&style=flat-square)](https://central.sonatype.com/artifact/io.quarkiverse.mapstruct/quarkus-mapstruct)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square)](https://opensource.org/licenses/Apache-2.0)
[![Build](https://github.com/quarkiverse/quarkus-mapstruct/actions/workflows/build.yml/badge.svg)](https://github.com/quarkiverse/quarkus-mapstruct/actions/workflows/build.yml)
[![Stackoverflow](https://img.shields.io/badge/StackOverflow-mapstruct-chocolate.svg)](https://stackoverflow.com/questions/tagged/mapstruct)

## Overview

A Quarkus extension that lets you use [MapStruct](https://mapstruct.org/), the code generator for type-safe Java bean
mappings, in your Quarkus applications, including GraalVM native images.

* **Native image support**: `@Mapper` classes, the classes referenced in `uses` (including those from `@MapperConfig`),
  `@DecoratedWith` decorators and their superclasses are registered for reflection automatically, so
  `Mappers.getMapper(...)` works in native mode with no extra configuration.
* **Service provider support**: mapper implementations declared through `META-INF/services` are registered for native image.
* **Dev mode recompilation**: when a class referenced by a mapper changes (for example a new field on a DTO), the
  affected mappers are recompiled automatically so the generated implementations stay in sync.

## Getting started

Read the full [Quarkus MapStruct documentation](https://docs.quarkiverse.io/quarkus-mapstruct/dev/index.html).

* Create or use an existing Quarkus application
* Add the MapStruct extension with the [Quarkus CLI](https://quarkus.io/guides/cli-tooling):

```bash
quarkus ext add io.quarkiverse.mapstruct:quarkus-mapstruct
```

Or manually add to pom.xml:

```xml
<dependency>
    <groupId>io.quarkiverse.mapstruct</groupId>
    <artifactId>quarkus-mapstruct</artifactId>
    <version>${quarkus-mapstruct.version}</version>
</dependency>
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>${mapstruct.version}</version>
</dependency>
```

Then register the MapStruct annotation processor with the Maven compiler plugin:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>${mapstruct.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

## Compatibility

| Quarkus MapStruct version | Quarkus version |
| ------------------------- | --------------- |
| 1.1.x                     | 3.31.0+         |
| 4.x                       | 4.0.1+          |

4.x targets Quarkus 4 and requires JDK 21. If you are still on Quarkus 3, stay on 1.1.x, which is maintained from the `1.x` branch.

## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):
<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://martinpanzer.de"><img src="https://avatars.githubusercontent.com/u/1223135?v=4&size=100" width="100px" height="100px" alt="Martin Panzer"/><br /><sub><b>Martin Panzer</b></sub></a><br /><a href="https://github.com/quarkiverse/quarkus-mapstruct/commits?author=Postremus" title="Code">💻</a> <a href="#maintenance-Postremus" title="Maintenance">🚧</a> <a href="https://github.com/quarkiverse/quarkus-mapstruct/commits?author=Postremus" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://gastaldi.wordpress.com"><img src="https://avatars.githubusercontent.com/u/54133?v=4&size=100" width="100px" height="100px" alt="George Gastaldi"/><br /><sub><b>George Gastaldi</b></sub></a><br /><a href="#infra-gastaldi" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://hollycummins.com"><img src="https://avatars.githubusercontent.com/u/11509290?v=4&size=100" width="100px" height="100px" alt="Holly Cummins"/><br /><sub><b>Holly Cummins</b></sub></a><br /><a href="https://github.com/quarkiverse/quarkus-mapstruct/commits?author=holly-cummins" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.frankriccobono.com"><img src="https://avatars.githubusercontent.com/u/3356896?v=4&size=100" width="100px" height="100px" alt="Frank Riccobono"/><br /><sub><b>Frank Riccobono</b></sub></a><br /><a href="https://github.com/quarkiverse/quarkus-mapstruct/commits?author=aelfric" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://melloware.com"><img src="https://avatars.githubusercontent.com/u/4399574?v=4&size=100" width="100px" height="100px" alt="Melloware"/><br /><sub><b>Melloware</b></sub></a><br /><a href="#maintenance-melloware" title="Maintenance">🚧</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
