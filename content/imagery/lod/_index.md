---
title: "Interopérabilité (générale)"
description: "My IIIF collection"
summary: ""
date: 2023-09-07T16:12:03+02:00
lastmod: 2023-09-07T16:12:03+02:00
draft: false
weight: 10
toc: true
layout: docs
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
  section:
    title: "Documentation"
    iconName: "book"
    startUrl: "/docs/guides/example-guide/"
---

# Nommer les images

La documentation sur les métadonnées est regroupée dans la section <a href="../../lod/metadata/images/"><b>Métadonnées des images</b></a>

## Nom des fichiers

Pour nommer l'image d'un objet, la mosaïque d'un échantillon, etc., évitez:

- les noms longs (ex: `currency_bar 531 micro`)
- les espaces intermédiaires (ex: `barre 531`)
- les caractères spéciaux (ex: `é`, `â`)
- les majuscules (ex: `Barre531`)

{{< callout context="info" title="Bonne pratique" icon="outline/check" >}}
 `barre_531`
{{< /callout >}}

## Suffixes

Par convention[^1], et pour la mise en routine des traitements (par exemple IIIF), les suffixes des images[^2] se font comme suit

| suffixe | description |
| --- | --- |
| `_unet `| avant attaque |
| `_nita `| après attaque Nital |
| `_obff `| après attaque Öberhoffer |
| `_mhrd `| micro-dureté |
| `_intr `| interprétation |

{{< callout context="info" title="Bonne pratique" icon="outline/check" >}}
 `barre_531_unet`
{{< /callout >}}


## Extensions/Formats des images

Privilégiez le format `TIFF` (`tif`/`tiff`) pour les images issues de la microscopie optique, `RAW` ou `JPG` (`jpg`/`jpeg`) pour le reste.

{{< callout context="info" title="Bonne pratique" icon="outline/check" >}}
`barre_531_unet.tif`
{{< /callout >}}

[^1]: résultat de la <a href="https://github.com/orgs/iramat/discussions/59" target="_blank">Discussion 59</a>
[^2]: par exemple mosaïques issues de la microscopie optique 