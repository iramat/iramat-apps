---
title: "Documentation générale"
description: "Browse guides and reference documentation that explain how to use this site’s features, configure Doks, and publish clear, user-focused content."
summary: ""
date: 2023-09-07T16:12:03+02:00
lastmod: 2023-09-07T16:12:03+02:00
draft: false
weight: 999
toc: true
layout: docs
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
  section:
    title: "Documentation générale"
    iconName: "book"
    startUrl: "/docs/stack/"
---

L'infrastructuration des données produites au laboratoire permet d'améliorer leur gestion, automatisation et réutilisabilté. Structuration, métadonnées, fonctionnalités, etc. font l'objet de discussions sur le [GitHub de l'IRAMAT](https://github.com/orgs/iramat/discussions). Ci-dessous un diagramme dynamique (liens embarqués) montrant les différentes composantes du système d'information de l'IRAMAT[^1].


<div class="wide-frame" style="text-align:center;">
  <iframe
    src="https://iramat-apps.cnrs.fr/portal/html/lod/iramat_workflow_interactive.html"
    width="60%"
    height="600"
    style="border:none;">
  </iframe>
</div>

<center>

<a href="https://iramat-apps.cnrs.fr/portal/html/lod/iramat_workflow_interactive.html" target="_blank">https://iramat-apps.cnrs.fr/portal/html/lod/iramat_workflow_interactive.html</a>

</center>

[^1]: Créé avec le document [erd_workflow_general.graphml](https://github.com/iramat/iramat-dev/blob/main/img/erd_workflow_general.graphml) et le script [yed_svg_to_html.py](https://github.com/iramat/iramat-functions/blob/main/yed_svg_to_html.py)