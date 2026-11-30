<!-- #!/usr/bin/env markdown
-*- coding: utf-8 -*-
region header
Copyright Torben Sickert (info["~at~"]tsickert.com) 16.12.2012

License
-------

This library written by Torben Sickert stands under a creative commons naming
4.0 international license.
See https://creativecommons.org/licenses/by/4.0/deed.de
endregion -->

<!--|deDE:Einsatzmöglichkeiten-->
<!--|frFR:Cas d'utilisation-->
Use case
--------

The source of my personal website [tsickert.com](https://tsickert.com) and
an overview of the state of all my open source projects (see below). The
page is built with [weboptimizer](https://tsickert.com/weboptimizer) and
assembled from my own web components:
[website-utilities](https://tsickert.com/website-utilities) for loading,
sections and navigation and
[web-internationalization](https://tsickert.com/web-internationalization)
for English and German.
<!--deDE:
    Der Quellcode meiner persönlichen Webseite
    [tsickert.com](https://tsickert.com) und eine Übersicht über den Zustand
    all meiner Open-Source-Projekte (siehe unten). Die Seite wird mit
    [weboptimizer](https://tsickert.com/weboptimizer) gebaut und aus meinen
    eigenen Web Components zusammengesetzt:
    [website-utilities](https://tsickert.com/website-utilities) für Laden,
    Sektionen und Navigation und
    [web-internationalization](https://tsickert.com/web-internationalization)
    für Englisch und Deutsch.
-->
<!--frFR:
    Le code source de mon site personnel [tsickert.com](https://tsickert.com)
    et un aperçu de l'état de tous mes projets open source (voir ci-dessous).
    La page est construite avec
    [weboptimizer](https://tsickert.com/weboptimizer) et assemblée à partir
    de mes propres web components:
    [website-utilities](https://tsickert.com/website-utilities) pour le
    chargement, les sections et la navigation et
    [web-internationalization](https://tsickert.com/web-internationalization)
    pour l'anglais et l'allemand.
-->

<!--|deDE:Aufbau-->
<!--|frFR:Structure-->
Structure
---------

- "src/index.html.ejs": The page content with all sections and their
  translations.<!--deDE:"src/index.html.ejs": Der Seiteninhalt mit allen Sektionen und ihren Übersetzungen.--><!--frFR:"src/index.html.ejs": Le contenu de la page avec toutes les sections et leurs traductions.-->
- "src/index.ts": The "home-page" web component adding the carousel
  (Swiper), the hiding header (Headroom), audio players (WaveSurfer) and the
  language switch.<!--deDE:"src/index.ts": Die Web Component "home-page", die das Karussell (Swiper), den sich ausblendenden Header (Headroom), Audio-Player (WaveSurfer) und den Sprachwechsel ergänzt.--><!--frFR:"src/index.ts": Le web component "home-page" qui ajoute le carrousel (Swiper), l'en-tête qui se masque (Headroom), les lecteurs audio (WaveSurfer) et le changement de langue.-->
- "src/index.css": Styles based on website-utilities.<!--deDE:"src/index.css": Styles auf Basis von website-utilities.--><!--frFR:"src/index.css": Styles basés sur website-utilities.-->
- "src/data" and "src/image": Downloads like CV and vCard, audio, images.<!--deDE:"src/data" und "src/image": Downloads wie Lebenslauf und vCard, Audio, Bilder.--><!--frFR:"src/data" et "src/image": Téléchargements comme CV et vCard, audio, images.-->

<!--|deDE:Entwicklung-->
<!--|frFR:Développement-->
Development
-----------

```bash
yarn install
yarn start
yarn test
```

"yarn start" serves the page with live reload.
<!--deDE:"yarn start" stellt die Seite mit Live-Reload bereit.-->
<!--frFR:"yarn start" sert la page avec rechargement automatique.-->

<!--|deDE:Veröffentlichen-->
<!--|frFR:Publication-->
Deployment
----------

The workflow "Deploy website" builds the page with the GitHub action of
website-utilities and pushes it to the GitHub Pages repository
"thaibault.github.io", which serves tsickert.com. Locally the same is done
by "yarn update:website", see
[website-utilities](https://tsickert.com/website-utilities).
<!--deDE:
    Der Workflow "Deploy website" baut die Seite mit der GitHub Action von
    website-utilities und pusht sie in das GitHub-Pages-Repository
    "thaibault.github.io", das tsickert.com ausliefert. Lokal erledigt das
    "yarn update:website", siehe
    [website-utilities](https://tsickert.com/website-utilities).
-->
<!--frFR:
    Le workflow "Deploy website" construit la page avec l'action GitHub de
    website-utilities et la pousse dans le dépôt GitHub Pages
    "thaibault.github.io", qui sert tsickert.com. En local,
    "yarn update:website" fait de même, voir
    [website-utilities](https://tsickert.com/website-utilities).
-->

<!--|deDE:Projektstatus-->
<!--|frFR:Statut du projet-->
Project status
--------------

The state of this website and of all my published projects:
<!--deDE:
    Der Zustand dieser Webseite und all meiner veröffentlichten Projekte:
-->
<!--frFR:L'état de ce site et de tous mes projets publiés:-->

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/website/build.yaml?style=for-the-badge)](https://github.com/thaibault/website/actions/workflows/build.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/website/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/website/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/website/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/website/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/website/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/website/actions/workflows/test-coverage-report.yaml)

[![deploy website](https://img.shields.io/github/actions/workflow/status/thaibault/website/deploy-website.yaml?label=deploy%20website&style=for-the-badge)](https://github.com/thaibault/website/actions/workflows/deploy-website.yaml)
[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/website?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/website)

[![website](https://img.shields.io/website-up-down-green-red/https/tsickert.com.svg?label=website&style=for-the-badge)](https://tsickert.com)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/website)

### agile-form

[![npm](https://img.shields.io/npm/v/agile-form?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/agile-form)
[![npm downloads](https://img.shields.io/npm/dy/agile-form.svg?style=for-the-badge)](https://www.npmjs.com/package/agile-form)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/agile-form/build.yaml?style=for-the-badge)](https://github.com/thaibault/agile-form/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/agile-form/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/agile-form/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/agile-form/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/agile-form/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/agile-form/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/agile-form/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/agile-form/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/agile-form/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/agile-form?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/agile-form)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/agile-form/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/agile-form/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/agile-form.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/agile-form)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/agile-form)

### application-server-web-node-plugin

[![npm](https://img.shields.io/npm/v/application-server-web-node-plugin?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/application-server-web-node-plugin)
[![npm downloads](https://img.shields.io/npm/dy/application-server-web-node-plugin.svg?style=for-the-badge)](https://www.npmjs.com/package/application-server-web-node-plugin)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/application-server-web-node-plugin/build.yaml?style=for-the-badge)](https://github.com/thaibault/application-server-web-node-plugin/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/application-server-web-node-plugin/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/application-server-web-node-plugin/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/application-server-web-node-plugin/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/application-server-web-node-plugin/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/application-server-web-node-plugin/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/application-server-web-node-plugin/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/application-server-web-node-plugin/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/application-server-web-node-plugin/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/application-server-web-node-plugin?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/application-server-web-node-plugin)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/application-server-web-node-plugin/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/application-server-web-node-plugin/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/application-server-web-node-plugin.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/application-server-web-node-plugin)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/application-server-web-node-plugin)

### archinstall

[![npm](https://img.shields.io/npm/v/archinstall?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/archinstall)
[![npm downloads](https://img.shields.io/npm/dy/archinstall.svg?style=for-the-badge)](https://www.npmjs.com/package/archinstall)

[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/archinstall/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/archinstall/actions/workflows/build-package-and-push.yaml)

[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/archinstall/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/archinstall/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/archinstall/test.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/archinstall/actions/workflows/test.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/archinstall/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/archinstall/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/archinstall.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/archinstall)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/archinstall)

### backup-rotation

[![npm](https://img.shields.io/npm/v/backup-rotation?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/backup-rotation)
[![npm downloads](https://img.shields.io/npm/dy/backup-rotation.svg?style=for-the-badge)](https://www.npmjs.com/package/backup-rotation)

[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/backup-rotation/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/backup-rotation/actions/workflows/build-package-and-push.yaml)

[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/backup-rotation/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/backup-rotation/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/backup-rotation/test.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/backup-rotation/actions/workflows/test.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/backup-rotation/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/backup-rotation/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/backup-rotation.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/backup-rotation)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/backup-rotation)

### bashlink

[![npm](https://img.shields.io/npm/v/bashlink?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/bashlink)
[![npm downloads](https://img.shields.io/npm/dy/bashlink.svg?style=for-the-badge)](https://www.npmjs.com/package/bashlink)

[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/bashlink/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/bashlink/actions/workflows/build-package-and-push.yaml)

[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/bashlink/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/bashlink/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/bashlink/test.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/bashlink/actions/workflows/test.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/bashlink/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/bashlink/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/bashlink.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/bashlink)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/bashlink)

### certbot-proxy

[![build push image](https://img.shields.io/github/actions/workflow/status/thaibault/certbot-proxy/build-image-and-push-periodically-2.yaml?label=build%20push%20image&style=for-the-badge)](https://github.com/thaibault/certbot-proxy/actions/workflows/build-image-and-push-periodically-2.yaml)

[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/certbot-proxy/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/certbot-proxy/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/certbot-proxy/test.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/certbot-proxy/actions/workflows/test.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/certbot-proxy/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/certbot-proxy/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/certbot-proxy.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/certbot-proxy)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/certbot-proxy)

### clientnode

[![npm](https://img.shields.io/npm/v/clientnode?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/clientnode)
[![npm downloads](https://img.shields.io/npm/dy/clientnode.svg?style=for-the-badge)](https://www.npmjs.com/package/clientnode)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/clientnode/build.yaml?style=for-the-badge)](https://github.com/thaibault/clientnode/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/clientnode/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/clientnode/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/clientnode/check-types.yaml?label=Check%20types&style=for-the-badge)](https://github.com/thaibault/clientnode/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/clientnode/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/clientnode/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/clientnode/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/clientnode/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/clientnode?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/clientnode)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/clientnode/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/clientnode/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/clientnode.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/clientnode)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/clientnode)

### containerbase

[![npm](https://img.shields.io/npm/v/containerbase?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/containerbase)
[![npm downloads](https://img.shields.io/npm/dy/containerbase.svg?style=for-the-badge)](https://www.npmjs.com/package/containerbase)

[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/containerbase/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/containerbase/actions/workflows/build-package-and-push.yaml)
[![build push image](https://img.shields.io/github/actions/workflow/status/thaibault/containerbase/build-image-and-push-periodically-1.yaml?label=build%20push%20image&style=for-the-badge)](https://github.com/thaibault/containerbase/actions/workflows/build-image-and-push-periodically-1.yaml)

[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/containerbase/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/containerbase/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/containerbase/test.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/containerbase/actions/workflows/test.yaml)
[![test image](https://img.shields.io/github/actions/workflow/status/thaibault/containerbase/test-image.yaml?label=test%20image&style=for-the-badge)](https://github.com/thaibault/containerbase/actions/workflows/test-image.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/containerbase/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/containerbase/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/containerbase.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/containerbase)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/containerbase)

### couchdb-web-node-plugin

[![npm](https://img.shields.io/npm/v/couchdb-web-node-plugin?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/couchdb-web-node-plugin)
[![npm downloads](https://img.shields.io/npm/dy/couchdb-web-node-plugin.svg?style=for-the-badge)](https://www.npmjs.com/package/couchdb-web-node-plugin)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/couchdb-web-node-plugin/build.yaml?style=for-the-badge)](https://github.com/thaibault/couchdb-web-node-plugin/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/couchdb-web-node-plugin/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/couchdb-web-node-plugin/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/couchdb-web-node-plugin/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/couchdb-web-node-plugin/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/couchdb-web-node-plugin/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/couchdb-web-node-plugin/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/couchdb-web-node-plugin/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/couchdb-web-node-plugin/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/couchdb-web-node-plugin?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/couchdb-web-node-plugin)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/couchdb-web-node-plugin/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/couchdb-web-node-plugin/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/couchdb-web-node-plugin.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/couchdb-web-node-plugin)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/couchdb-web-node-plugin)

### ejs-web-node-plugin

[![npm](https://img.shields.io/npm/v/ejs-web-node-plugin?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/ejs-web-node-plugin)
[![npm downloads](https://img.shields.io/npm/dy/ejs-web-node-plugin.svg?style=for-the-badge)](https://www.npmjs.com/package/ejs-web-node-plugin)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/ejs-web-node-plugin/build.yaml?style=for-the-badge)](https://github.com/thaibault/ejs-web-node-plugin/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/ejs-web-node-plugin/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/ejs-web-node-plugin/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/ejs-web-node-plugin/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/ejs-web-node-plugin/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/ejs-web-node-plugin/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/ejs-web-node-plugin/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/ejs-web-node-plugin/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/ejs-web-node-plugin/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/ejs-web-node-plugin?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/ejs-web-node-plugin)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/ejs-web-node-plugin/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/ejs-web-node-plugin/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/ejs-web-node-plugin.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/ejs-web-node-plugin)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/ejs-web-node-plugin)

### errorreporter

[![npm](https://img.shields.io/npm/v/errorreporter?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/errorreporter)
[![npm downloads](https://img.shields.io/npm/dy/errorreporter.svg?style=for-the-badge)](https://www.npmjs.com/package/errorreporter)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/errorreporter/build.yaml?style=for-the-badge)](https://github.com/thaibault/errorreporter/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/errorreporter/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/errorreporter/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/errorreporter/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/errorreporter/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/errorreporter/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/errorreporter/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/errorreporter/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/errorreporter/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/errorreporter?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/errorreporter)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/errorreporter/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/errorreporter/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/errorreporter.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/errorreporter)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/errorreporter)

### gocryptfs-standalone

[![npm](https://img.shields.io/npm/v/gocryptfs-standalone?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/gocryptfs-standalone)
[![npm downloads](https://img.shields.io/npm/dy/gocryptfs-standalone.svg?style=for-the-badge)](https://www.npmjs.com/package/gocryptfs-standalone)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/build.yaml?style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/test-coverage-report.yaml)
[![gocryptfs compatibility](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/gocryptfs-compatibility.yaml?label=gocryptfs%20compatibility&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/gocryptfs-compatibility.yaml)
[![standalone executables](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/standalone-executables.yaml?label=standalone%20executables&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/standalone-executables.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/gocryptfs-standalone?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/gocryptfs-standalone)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/gocryptfs-standalone/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/gocryptfs-standalone/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/gocryptfs-standalone.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/gocryptfs-standalone)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/gocryptfs-standalone)

### legal-notes

[![npm](https://img.shields.io/npm/v/legal-notes?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/legal-notes)
[![npm downloads](https://img.shields.io/npm/dy/legal-notes.svg?style=for-the-badge)](https://www.npmjs.com/package/legal-notes)

[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/legal-notes/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/legal-notes/actions/workflows/build-package-and-push.yaml)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/legal-notes)

### maintenancewebsite

[![website](https://img.shields.io/website-up-down-green-red/https/tsickert.com/maintenancewebsite.svg?label=website&style=for-the-badge)](https://tsickert.com/maintenancewebsite)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/maintenancewebsite)

### nginx-web-node-plugin

[![npm](https://img.shields.io/npm/v/nginxwebnodeplugin?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/nginx-web-node-plugin)
[![npm downloads](https://img.shields.io/npm/dy/nginxwebnodeplugin.svg?style=for-the-badge)](https://www.npmjs.com/package/nginx-web-node-plugin)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/nginx-web-node-plugin/build.yaml?style=for-the-badge)](https://github.com/thaibault/nginx-web-node-plugin/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/nginx-web-node-plugin/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/nginx-web-node-plugin/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/nginx-web-node-plugin/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/nginx-web-node-plugin/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/nginx-web-node-plugin/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/nginx-web-node-plugin/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/nginx-web-node-plugin/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/nginx-web-node-plugin/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/nginx-web-node-plugin?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/nginx-web-node-plugin)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/nginx-web-node-plugin/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/nginx-web-node-plugin/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/nginx-web-node-plugin.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/nginx-web-node-plugin)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/nginx-web-node-plugin)

### polyfill-bundler

[![npm](https://img.shields.io/npm/v/polyfill-bundler?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/polyfill-bundler)
[![npm downloads](https://img.shields.io/npm/dy/polyfill-bundler.svg?style=for-the-badge)](https://www.npmjs.com/package/polyfill-bundler)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/polyfill-bundler/build.yaml?style=for-the-badge)](https://github.com/thaibault/polyfill-bundler/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/polyfill-bundler/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/polyfill-bundler/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/polyfill-bundler/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/polyfill-bundler/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/polyfill-bundler/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/polyfill-bundler/actions/workflows/lint.yaml)

[![build push image](https://img.shields.io/github/actions/workflow/status/thaibault/polyfill-bundler/build-image-and-push-periodically-2.yaml?label=build%20push%20image&style=for-the-badge)](https://github.com/thaibault/polyfill-bundler/actions/workflows/build-image-and-push-periodically-2.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/polyfill-bundler/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/polyfill-bundler/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/polyfill-bundler.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/polyfill-bundler)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/polyfill-bundler)

### pre-render-web-node-plugin

[![npm](https://img.shields.io/npm/v/prerenderwebnodeplugin?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/prerenderwebnodeplugin)
[![npm downloads](https://img.shields.io/npm/dy/prerenderwebnodeplugin.svg?style=for-the-badge)](https://www.npmjs.com/package/prerenderwebnodeplugin)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/pre-render-web-node-plugin/build.yaml?style=for-the-badge)](https://github.com/thaibault/pre-render-web-node-plugin/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/pre-render-web-node-plugin/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/pre-render-web-node-plugin/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/pre-render-web-node-plugin/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/pre-render-web-node-plugin/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/pre-render-web-node-plugin/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/pre-render-web-node-plugin/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/pre-render-web-node-plugin/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/pre-render-web-node-plugin/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/pre-render-web-node-plugin?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/pre-render-web-node-plugin)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/pre-render-web-node-plugin/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/pre-render-web-node-plugin/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/pre-render-web-node-plugin.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/pre-render-web-node-plugin)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/pre-render-web-node-plugin)

### reachable-watcher

[![npm](https://img.shields.io/npm/v/reachable-watcher?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/reachable-watcher)
[![npm downloads](https://img.shields.io/npm/dy/reachable-watcher.svg?style=for-the-badge)](https://www.npmjs.com/package/reachable-watcher)

[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/reachable-watcher/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/reachable-watcher/actions/workflows/build-package-and-push.yaml)

[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/reachable-watcher/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/reachable-watcher/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/reachable-watcher/test.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/reachable-watcher/actions/workflows/test.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/reachable-watcher/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/reachable-watcher/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/reachable-watcher.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/reachable-watcher)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/reachable-watcher)

### react-generic-animate

[![npm](https://img.shields.io/npm/v/react-generic-animate?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/react-generic-animate)
[![npm downloads](https://img.shields.io/npm/dy/react-generic-animate.svg?style=for-the-badge)](https://www.npmjs.com/package/react-generic-animate)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-animate/build.yaml?style=for-the-badge)](https://github.com/thaibault/react-generic-animate/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-animate/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/react-generic-animate/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-animate/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/react-generic-animate/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-animate/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/react-generic-animate/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-animate/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/react-generic-animate/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/react-generic-animate?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/react-generic-animate)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-animate/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/react-generic-animate/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/react-generic-animate.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/react-generic-animate)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/react-generic-animate)

### react-generic-dummy

[![npm](https://img.shields.io/npm/v/react-generic-dummy?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/react-generic-dummy)
[![npm downloads](https://img.shields.io/npm/dy/react-generic-dummy.svg?style=for-the-badge)](https://www.npmjs.com/package/react-generic-dummy)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-dummy/build.yaml?style=for-the-badge)](https://github.com/thaibault/react-generic-dummy/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-dummy/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/react-generic-dummy/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-dummy/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/react-generic-dummy/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-dummy/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/react-generic-dummy/actions/workflows/lint.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-dummy/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/react-generic-dummy/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/react-generic-dummy.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/react-generic-dummy)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/react-generic-dummy)

### react-generic-tools

[![npm](https://img.shields.io/npm/v/react-generic-tools?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/react-generic-tools)
[![npm downloads](https://img.shields.io/npm/dy/react-generic-tools.svg?style=for-the-badge)](https://www.npmjs.com/package/react-generic-tools)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-tools/build.yaml?style=for-the-badge)](https://github.com/thaibault/react-generic-tools/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-tools/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/react-generic-tools/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-tools/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/react-generic-tools/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-tools/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/react-generic-tools/actions/workflows/lint.yaml)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-tools/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/react-generic-tools/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/react-generic-tools.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/react-generic-tools)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/react-generic-tools)

### react-generic-user

[![npm](https://img.shields.io/npm/v/react-generic-user?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/react-generic-user)
[![npm downloads](https://img.shields.io/npm/dy/react-generic-user.svg?style=for-the-badge)](https://www.npmjs.com/package/react-generic-user)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-user/build.yaml?style=for-the-badge)](https://github.com/thaibault/react-generic-user/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-user/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/react-generic-user/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-user/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/react-generic-user/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-user/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/react-generic-user/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-user/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/react-generic-user/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/react-generic-user?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/react-generic-user)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/react-generic-user/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/react-generic-user/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/react-generic-user.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/react-generic-user)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/react-generic-user)

### react-input-material

[![npm](https://img.shields.io/npm/v/react-input-material?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/react-input-material)
[![npm downloads](https://img.shields.io/npm/dy/react-input-material.svg?style=for-the-badge)](https://www.npmjs.com/package/react-input-material)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/react-input-material/build.yaml?style=for-the-badge)](https://github.com/thaibault/react-input-material/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/react-input-material/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/react-input-material/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/react-input-material/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/react-input-material/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/react-input-material/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/react-input-material/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/react-input-material/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/react-input-material/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/react-input-material?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/react-input-material)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/react-input-material/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/react-input-material/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/react-input-material.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/react-input-material)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/react-input-material)

### reverse-proxy-middleware

[![npm](https://img.shields.io/npm/v/reverse-proxy-middleware?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/reverse-proxy-middleware)
[![npm downloads](https://img.shields.io/npm/dy/reverse-proxy-middleware.svg?style=for-the-badge)](https://www.npmjs.com/package/reverse-proxy-middleware)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/build.yaml?style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/test-coverage-report.yaml)

[![build push image](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/build-image-and-push-periodically-2.yaml?label=build%20push%20image&style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/build-image-and-push-periodically-2.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/reverse-proxy-middleware?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/reverse-proxy-middleware)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/reverse-proxy-middleware/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/reverse-proxy-middleware/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/reverse-proxy-middleware.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/reverse-proxy-middleware)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/reverse-proxy-middleware)

### web-documentation

[![npm](https://img.shields.io/npm/v/web-documentation?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/web-documentation)
[![npm downloads](https://img.shields.io/npm/dy/web-documentation.svg?style=for-the-badge)](https://www.npmjs.com/package/web-documentation)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/web-documentation/build.yaml?style=for-the-badge)](https://github.com/thaibault/web-documentation/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/web-documentation/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/web-documentation/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/web-documentation/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/web-documentation/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/web-documentation/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/web-documentation/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/web-documentation/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/web-documentation/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/web-documentation?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/web-documentation)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/web-documentation)

### web-internationalization

[![npm](https://img.shields.io/npm/v/web-internationalization?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/web-internationalization)
[![npm downloads](https://img.shields.io/npm/dy/web-internationalization.svg?style=for-the-badge)](https://www.npmjs.com/package/web-internationalization)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/web-internationalization/build.yaml?style=for-the-badge)](https://github.com/thaibault/web-internationalization/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/web-internationalization/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/web-internationalization/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/web-internationalization/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/web-internationalization/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/web-internationalization/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/web-internationalization/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/web-internationalization/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/web-internationalization/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/web-internationalization?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/web-internationalization)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/web-internationalization/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/web-internationalization/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/web-internationalization.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/web-internationalization)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/web-internationalization)

### web-component-wrapper

[![npm](https://img.shields.io/npm/v/web-component-wrapper?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/web-component-wrapper)
[![npm downloads](https://img.shields.io/npm/dy/web-component-wrapper.svg?style=for-the-badge)](https://www.npmjs.com/package/web-component-wrapper)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/web-component-wrapper/build.yaml?style=for-the-badge)](https://github.com/thaibault/web-component-wrapper/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/web-component-wrapper/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/web-component-wrapper/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/web-component-wrapper/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/web-component-wrapper/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/web-component-wrapper/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/web-component-wrapper/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/web-component-wrapper/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/web-component-wrapper/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/web-component-wrapper?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/web-component-wrapper)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/web-component-wrapper/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/web-component-wrapper/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/web-component-wrapper.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/web-component-wrapper)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/web-component-wrapper)

### web-input-material

[![npm](https://img.shields.io/npm/v/web-input-material?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/web-input-material)
[![npm downloads](https://img.shields.io/npm/dy/web-input-material.svg?style=for-the-badge)](https://www.npmjs.com/package/web-input-material)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/web-input-material/build.yaml?style=for-the-badge)](https://github.com/thaibault/web-input-material/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/web-input-material/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/web-input-material/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/web-input-material/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/web-input-material/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/web-input-material/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/web-input-material/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/web-input-material/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/web-input-material/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/web-input-material?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/web-input-material)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/web-input-material/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/web-input-material/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/web-input-material.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/web-input-material)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/web-input-material)

### web-node

[![npm](https://img.shields.io/npm/v/web-node?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/web-node)
[![npm downloads](https://img.shields.io/npm/dy/web-node.svg?style=for-the-badge)](https://www.npmjs.com/package/web-node)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/web-node/build.yaml?style=for-the-badge)](https://github.com/thaibault/web-node/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/web-node/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/web-node/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/web-node/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/web-node/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/web-node/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/web-node/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/web-node/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/web-node/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/web-node?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/web-node)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/web-node/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/web-node/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/web-node.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/web-node)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/web-node)

### weboptimizer

[![npm](https://img.shields.io/npm/v/weboptimizer?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/weboptimizer)
[![npm downloads](https://img.shields.io/npm/dy/weboptimizer.svg?style=for-the-badge)](https://www.npmjs.com/package/weboptimizer)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/weboptimizer/build.yaml?style=for-the-badge)](https://github.com/thaibault/weboptimizer/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/weboptimizer/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/weboptimizer/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/weboptimizer/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/weboptimizer/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/weboptimizer/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/weboptimizer/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/weboptimizer/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/weboptimizer/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/weboptimizer?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/weboptimizer)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/weboptimizer/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/weboptimizer/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/weboptimizer.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/weboptimizer)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/weboptimizer)

### website-utilities

[![npm](https://img.shields.io/npm/v/website-utilities?color=%23d55e5d&label=npm%20package%20version&logoColor=%23d55e5d&style=for-the-badge)](https://www.npmjs.com/package/website-utilities)
[![npm downloads](https://img.shields.io/npm/dy/website-utilities.svg?style=for-the-badge)](https://www.npmjs.com/package/website-utilities)

[![build](https://img.shields.io/github/actions/workflow/status/thaibault/website-utilities/build.yaml?style=for-the-badge)](https://github.com/thaibault/website-utilities/actions/workflows/build.yaml)
[![build push package](https://img.shields.io/github/actions/workflow/status/thaibault/website-utilities/build-package-and-push.yaml?label=build%20push%20package&style=for-the-badge)](https://github.com/thaibault/website-utilities/actions/workflows/build-package-and-push.yaml)

[![check types](https://img.shields.io/github/actions/workflow/status/thaibault/website-utilities/check-types.yaml?label=check%20types&style=for-the-badge)](https://github.com/thaibault/website-utilities/actions/workflows/check-types.yaml)
[![lint](https://img.shields.io/github/actions/workflow/status/thaibault/website-utilities/lint.yaml?label=lint&style=for-the-badge)](https://github.com/thaibault/website-utilities/actions/workflows/lint.yaml)
[![test](https://img.shields.io/github/actions/workflow/status/thaibault/website-utilities/test-coverage-report.yaml?label=test&style=for-the-badge)](https://github.com/thaibault/website-utilities/actions/workflows/test-coverage-report.yaml)

[![code coverage](https://img.shields.io/coverallsCoverage/github/thaibault/website-utilities?label=code%20coverage&style=for-the-badge)](https://coveralls.io/github/thaibault/website-utilities)

[![deploy web documentation](https://img.shields.io/github/actions/workflow/status/thaibault/website-utilities/deploy-web-documentation.yaml?label=deploy%20web%20documentation&style=for-the-badge)](https://github.com/thaibault/website-utilities/actions/workflows/deploy-web-documentation.yaml)
[![web documentation](https://img.shields.io/website-up-down-green-red/https/tsickert.com/website-utilities.svg?label=web-documentation&style=for-the-badge)](https://tsickert.com/website-utilities)

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in-GitHub_Codespaces-24292f?style=for-the-badge&logo=github)](https://codespaces.new/thaibault/website-utilities)
