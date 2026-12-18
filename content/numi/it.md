---
title: "Système d'information"
description: "My IIIF collection"
summary: "Lorem Ipsum"
layout: docs
date: 2023-09-07T16:12:03+02:00
lastmod: 2023-09-07T16:12:03+02:00
draft: false
weight: 999
toc: false
params:
  fullwidth: true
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

L'IRAMAT s'appuie sur la [pile logicielle Numishare](#numishare) et l'[ontologie Nomisma](#nomisma)

## Numishare

Système _open source_ de gestion de collections numismatiques (<a href="https://github.com/ewg118/numishare/" target="_blank">code source</a>, <a href="https://github.com/ewg118/numishare/wiki" target="_blank">wiki</a>). Numishare adopte nativement le format standard de description des monnaies NUDS[^1], le thésaurus et l'ontologie [Nomisma](#nomisma). 

Numishare est aujourd'hui largement adopté par la communauté de la recherche en numismatique antique et médiévale (voir la <a href="https://numismatics.org/resources/" target="_blank">liste des projets utilisant _Numishare_</a>).

### Historique

Développé et maintenu par l'_American Numismatic Society_ (ANS) et plus particulièrement <a href="https://github.com/ewg118" target="_blank">Ethan Gruber</a>. 

### Technologies natives

Conçu pour le Web sémantique, _Numishare_ repose principalement sur les technologies suivantes :

- Utilisation du XML[^3], tant pour pour le stockage des notices numismatiques que pour la configuration de l'application ;
- Fichiers XSLT[^2] pour un flux d'échange : XML (notices numismatiques + configuration) ↔ HTML (expérience utilisateur)
- Technologies d'interrogation et d'échange de données XML, notamment XQuery et les API REST ;
- Publication native de données au moyen de points d'accès SPARQL et d'API REST

### Technologies implémentées

C'est _add-ons_ Numishare ont été développés à l'IRAMAT:

1. Les données physico-chimiques d'une monnaie, enregistrées dans la <a href="https://iramat.github.io/chips/docs/" target="_blank">BDD CHIPS</a>, peuvent être intégrées dans la fiche de la monnaie, par exemple pour la monnaie ALM_1067 : <br> 

<div>
  <center>
  <span class="border-span"><a href="https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067#chem" target="_blank">https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067#chem</a></span> ⇔ <span class="border-span"><a href="https://iramat-apps.cnrs.fr/api/numism_alm_1067" target="_blank">https://iramat-apps.cnrs.fr/api/numism_alm_1067</a></span><br>
  </center>
  <br>
  voir également : <a href="https://iramat.github.io/iramat-apps/docs/" target="_blank">infrastructuration générale à l'IRAMAT</a>

</div>
<br>

1. Un suffixe ajouté à l'URL[^5] de la monnaie permet d'addresser directement la section pertinente (_landing_):
<table>
  <colgroup>
    <col style="width: 20%;">
    <col style="width: 80%;">
  </colgroup>
  <thead>
    <tr>
      <th>Section</th>
      <th>Exemple</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Données physico-chimiques</td>
      <td><a href="https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067#chem" target="_blank">https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067#chem</a></td>
    </tr>
    <tr>
      <td>IIIF (visualiseur)</td>
      <td><a href="https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067#iiif-viewer-panel" target="_blank">https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067#iiif-viewer-panel</a></td>
    </tr>
    <tr>
      <td>RTI (visualiseur)</td>
      <td><a href="https://iramat-apps.cnrs.fr/numishare/demo/id/demo.0005#rti-obverse-panel" target="_blank">https://iramat-apps.cnrs.fr/numishare/demo/id/demo.0005#rti-obverse-panel</a></td>
    </tr>
  </tbody>
</table>

### À l'IRAMAT

Numishare est utilisée dans le(s) base(s) de données :

* <img src="https://raw.githubusercontent.com/iramat/almacir/master/img/logo.png" style="height: 30px;vertical-align: middle;"><a href="https://iramat-apps.cnrs.fr/numishare/almacir/" target="_blank"> ALMACIR</a>
* <img src="https://raw.githubusercontent.com/iramat/iramat-dev/main/img/logo-iramat-numishare.png" style="height: 35px;vertical-align: middle;"><a href="https://iramat-apps.cnrs.fr/numishare/demo/" target="_blank"> Demo</a>

Et dans le(s) projet(s) :

* <img src="https://raw.githubusercontent.com/iramat/almacir/master/img/logo.png" style="height: 30px;vertical-align: middle;"><a href="https://iramat.github.io/almacir/ " target="_blank"> ANR ALMACIR</a>

## Nomisma

<a href="https://nomisma.org/" target="_blank">Nomisma</a> est la principale ontologie fournissant des concepts pour la numismatique. Son utilisation fait partie des recommandations de la Bibliothèque Nationale de France (BnF) pour le cataloguage des monnaies[^4]. Cette ontologie est native dans [Numishare](#numishare)

[^1]: _NUmismatic Description Standard_ ou _Numismatic Database Standard_: officiellement reconnu comme le système d'organisation des connaissances préféré pour la numismatique, grâce au patronage du <a href="https://inc-cin.org/" target="_blank">Conseil numismatique international (INC-CIN)</a> en fournissant un système d'organisation des connaissances (_Knowledge Organization System_, KOS) fondé sur le Linked Open Data : c'est l'ensemble de noms de champs suggérés pour l'enregistrement d'informations numismatiques dans une BDD.
[^2]: _Extensible Styles Language Transform_, pour transformer des fichiers XML en HTML, HTML table, PDF, etc.
[^3]: _Extensible Markup Language_, la principale extension du HTML
[^4]: <https://www.bnf.fr/fr/comment-cataloguer-numeriser-et-demenager-une-collection-de-monnaies-quelques-conseils-simples>
[^5]: _HTML anchors_ pour : (i) les données physico-chimiques (`#chem`), (ii) le IIIF (`#iiif-viewer-panel`), (iii) le RTI (`#rti-obverse-panel` ~~et `#rti-reverse-panel`~~)