# Vérification des traductions — suivi de la phase 1

Objectif : texte complet, français lisible, absence de passages non traduits et de résidus techniques. La vérification approfondie de la fidélité viendra ensuite. Un contrôle automatique ou une correction ponctuelle ne vaut pas validation complète d’un numéro.

## Périmètre et sources

- 1 950 fichiers : numéros 0600–0649 et 1200–3099, dans `src/content/chapitres`.
- Originaux : `\\192.0.2.10\Media\Livres\EBOOK\Perry Rhodan Sammelband` ; accès confirmé le 27 novembre 2026.
- Les EPUB individuels 3055 et 3077 ne figurent pas dans l’inventaire initial de ce dossier ; rechercher d’autres exemplaires avant de conclure à une source absente.
- Attention : dans le recueil 2600–2699, le fichier interne `Band2269.html` correspond au roman 2669. Ne pas déduire les correspondances uniquement des noms internes.

## Corrections ciblées vérifiées sur l’original

Les passages corrigés seulement, pas les numéros entiers : 2547, 2586, 2599, 2668, 2669, 2701, 2737, 2759, 2848, 2871, 2874, 2887, 2908, 2909, 2936, 2962, 2983, 3008. Dans les numéros 2737 et 2871, des phrases supplémentaires absentes ont été rétablies après examen du contexte source.

Les résidus allemands courts suivants ont été corrigés par lecture du contexte français : 1401, 1608, 1710, 1738, 1789, 1801, 1813, 1831, 1842, 1932, 1933. Ils ne constituent pas une validation des romans.

## Deuxième lot — consignes insérées dans les textes

Passages contrôlés et corrigés à partir des originaux dans les numéros 1888, 1986, 2028, 2031, 2045, 2082, 2120, 2124, 2134, 2139, 2150, 2162, 2212, 2224, 2225, 2232, 2233, 2248, 2259, 2261, 2262, 2264, 2265, 2280, 2292, 2308, 2309, 2314, 2328, 2329, 2333, 2336, 2343, 2346, 2348, 2370, 2536, 2938, 2942, 2987 et 2991. La recherche ciblée des formulations « réponse précédente était encore en allemand », « segments encore invalides » et « les marqueurs manquent ou le compte est faux » ne trouve plus d’occurrence dans les fichiers locaux après ces corrections. Elle ne détecte pas nécessairement d’autres formulations.

Ces corrections concernent seulement les passages signalés et leur contexte immédiat. Par exemple, la précision sur l’attaque du 2162 et le mécanisme évoqué dans le 2536 ont été rétablis. Aucun de ces numéros n’est pour autant considéré entièrement vérifié.

## Lot 600–604 : alignement pilote

Chaque numéro a été relié à son texte dans le recueil allemand par l’ordre de lecture de l’EPUB. Les paragraphes et blocs français ont été comparés par similarité multilingue LaBSE puis alignés dans l’ordre. Les éléments allemands non appariés étaient exclusivement des séparateurs de scène (`*`) ; leurs voisins ont été contrôlés et les séparateurs replacés dans les fichiers français.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis | Autre bloc FR non apparié |
| --- | ---: | ---: | ---: | ---: | --- |
| 600 | 916 | 896 | 895 | 21 | Titre du résumé |
| 601 | 1 331 | 1 309 | 1 309 | 22 | Aucun |
| 602 | 1 160 | 1 136 | 1 135 | 25 | Titre du résumé |
| 603 | 1 103 | 1 092 | 1 091 | 12 | Titre du résumé |
| 604 | 1 025 | 1 009 | 1 008 | 17 | Titre du résumé |

Les entrées allemandes sont les fichiers `OEBPS/Text/index_split_020.xhtml`, `042`, `064`, `086` et `090` respectivement. Le modèle local est LaBSE, instantané `836121a0533e5664b21c7aacc5d22951f2b8b25b`. Les blocs français analysés correspondent au commit `6a3b4681`, avant les corrections de ce lot. Empreintes SHA-256 des entrées allemandes brutes, dans le même ordre :

- 600 : `f46bb67aee7831a0eccdb06cc5ae1825a5402860a80b43b235b5110683c1c632`
- 601 : `c6b5df8b46b4118b978caf3178fdf903a6d1c5029023d8dcdb7cbe25bc0caa19`
- 602 : `fb0b57348e32ea652029d390aaf006d676070d98c2148fb58e607e045c049456`
- 603 : `fa97544f0d189428583cfaef213e17b4979b72fedc5c80938a5b816fc3aab84a`
- 604 : `fd82e44d7761cea08b2439e2ab59fb6bcda23a467ac60db361d56f15ad736ac8`

Un alignement, même à score élevé, ne prouve pas qu’une phrase à l’intérieur d’un paragraphe soit complète ou exacte. Ces cinq romans restent donc à vérifier, notamment pour la qualité du français et les omissions partielles. Dans le 600, quelques erreurs de français ont également été corrigées au début du texte.

Les résultats bruts provisoires se trouvent dans le dossier temporaire local `pr600-alignement.json` et `pr-align-601-604` ; les scripts du pilote sont `pr600_alignement.py` et `pr_align_601_604.py` dans ce même dossier. Ils ne sont pas des attestations de validation.

Un contrôle distinct des paragraphes composés uniquement d’un numéro suivi d’un point a comparé les 50 numéros de 600 à 649. Les listes concordent sauf pour le 644 : l’extraction allemande reconnaît les repères 1 puis 3 à 11, alors que le français ne reconnaissait que 1 avant correction. Le contrôle ciblé et ses limites sont précisés ci-dessous ; ce seul comptage ne prouve ni la présence ni l’absence de contenu narratif.

## Numéro 600 : premier contrôle du français

Un essai local de [LanguageTool](https://dev.languagetool.org/http-server), version 6.9-SNAPSHOT du 26 novembre 2026, a analysé le corps du texte en 23 blocs. L’archive utilisée porte le SHA-256 `5a183982e5b49abcabb5df301a6cfc2b9dea523b246564614ca33adc4a9f2e70` ; l’empreinte du corps avant les corrections ci-dessous est `89ab69c9261a04605aea7b04bac06887f716121d1508d803f1bc1edb7d33e405`. Le serveur était local et a été arrêté après utilisation.

L’outil a signalé 1 113 éléments, dont 906 vérifications orthographiques majoritairement liées à des noms et termes de l’univers. Après lecture ciblée, deux élisions, un accord, un résidu allemand et une formulation ont été corrigés. Les signalements restants, y compris les éventuelles erreurs que l’outil ne détecte pas, demandent encore un examen. Le résultat brut provisoire se trouve dans le dossier temporaire local `pr-languagetool-20261127/600.json` ; il ne constitue pas une validation du roman.

Le même outil a aussi analysé le 601 en 20 blocs (empreinte du corps : `9f45985bb5ffeb0da14290e2e626f7bbfd51dce3743a4d9394d08bebba8304ca`). Il a remonté 1 551 signalements, dont 1 387 orthographiques. Un tri ciblé des règles d’accord et d’élision examinées a surtout retrouvé des faux positifs sur les noms de vaisseaux ; il ne vaut pas relecture intégrale. Le résultat provisoire est `pr-languagetool-20261127/601.json` dans le dossier temporaire local.

## Lot 605–609 : alignement pilote

La même méthode locale et les mêmes limites s’appliquent. Les 90 séparateurs de scène allemands non appariés ont été replacés après contrôle des blocs voisins.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis | Autres écarts constatés |
| --- | ---: | ---: | ---: | ---: | --- |
| 605 | 1 177 | 1 155 | 1 154 | 23 | Titre français du résumé supplémentaire |
| 606 | 921 | 899 | 897 | 24 | Titre du résumé ; une réplique doublée, supprimée après comparaison |
| 607 | 1 441 | 1 423 | 1 422 | 18 | Titre allemand non apparié ; titre français réintroduit dans le corps |
| 608 | 1 297 | 1 279 | 1 278 | 19 | Titre français du résumé supplémentaire |
| 609 | 1 213 | 1 208 | 1 207 | 6 | Titre français du résumé supplémentaire |

Le titre allemand cité dans le résumé du 607 a aussi été traduit. Les résultats bruts provisoires et le script sont dans le dossier temporaire local `pr-align-605-609` et `pr_align_605_609.py`. Les fichiers français analysés correspondent au commit `a13a8644`, avant corrections. Les entrées allemandes `OEBPS/Text/index_split_092.xhtml`, `094`, `096`, `098` et `001` ont respectivement les empreintes SHA-256 suivantes :

- 605 : `555272f4cf22165b7f99c4896f0b42f642a148c071e18ad129a5fc7447bda6c6`
- 606 : `07e939ad80213404f7d6d8b59dd8e47fb8d47dc64c38c4d268c69f53fdf88d92`
- 607 : `ee300c5b5c78ac4ef5a8d4754f1729f7172771c3fe84165dc93ccb1f1d01d13e`
- 608 : `8499797aeb634f0383ad33942bb5ab1d7a6115bb3141bc72daee8a249500b02b`
- 609 : `13563eba2049deeed6dcc6bb212834062e7fe64fae07a1319f5f1c6040085167`

Ces statistiques ne prouvent pas que les paragraphes appariés soient complets ni que le français soit exempt d’erreurs ; les cinq romans restent à vérifier.

## Lot 610–614 : alignement pilote

La méthode et ses limites sont identiques aux lots précédents. Les séparateurs non appariés ont été replacés après contrôle des voisins ; les titres français des 611 et 614 ont été réintroduits au début des corps de texte.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis | Autres écarts constatés |
| --- | ---: | ---: | ---: | ---: | --- |
| 610 | 1 166 | 1 146 | 1 145 | 21 | Titre du résumé supplémentaire |
| 611 | 1 216 | 1 208 | 1 207 | 8 | Titre allemand non apparié ; titre français réintroduit |
| 612 | 1 260 | 1 235 | 1 234 | 26 | Titre du résumé supplémentaire |
| 613 | 1 009 | 987 | 986 | 23 | Titre du résumé supplémentaire |
| 614 | 1 433 | 1 413 | 1 412 | 20 | Titre allemand non apparié ; titre français réintroduit |

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-610-614` et `pr_align_610_614.py`. Les fichiers français analysés correspondent au commit `a13a8644`, avant corrections. Les entrées allemandes `OEBPS/Text/index_split_002.xhtml`, `004`, `006`, `008` et `010` ont respectivement les empreintes SHA-256 suivantes :

- 610 : `b3e31d3e6d4b5e1ce729384c00d2cee9b30963ed7fcd141d7de55430c2af7bd0`
- 611 : `ff8e5e7b5216e51eb548e48dbe6ab9d82f850f691960b42cf865fdd542b08180`
- 612 : `cebe670f9c2cddba10e6f5f2c41f25af78d5a16b1069851ffddedd8e44bcc764`
- 613 : `04416a116b2b4273c10115e65cada97be649ff5fa6bf9d2f4caa7668ce2b0871`
- 614 : `14bdb9107ffe94b0ec12ba814978eda4272a04228ecb2ac435d8490186eeda3c`

Ces statistiques ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; les cinq romans restent à vérifier.

## Lot 615–619 : alignement pilote

Même méthode et mêmes limites que ci-dessus. Les séparateurs non appariés ont été replacés après contrôle des blocs voisins.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 615 | 1443 | 1434 | 1433 | 9 |
| 616 | 1192 | 1184 | 1183 | 7 |
| 617 | 1212 | 1191 | 1190 | 22 |
| 618 | 1083 | 1072 | 1071 | 12 |
| 619 | 927 | 908 | 907 | 20 |

Le 615 contenait une fin de phrase allemande séparée mais déjà regroupée en français ; une ponctuation doublée et une formulation voisine ont été corrigées. Le 616 avait aussi une fin de phrase regroupée en français ; son titre a été ajouté au corps et le titre du résumé replacé avant le premier paragraphe du résumé. Dans les 617–619, les autres blocs français non appariés correspondent au titre du résumé.

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-615-619` et `pr_align_615_619.py`. Les textes français correspondent au commit `40c9a322`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 615 : `7b89ee18c46a52f8d113d635b369052e75128099e3d1dfae764d7574c8dea42c` (`OEBPS/Text/index_split_012.xhtml`)
- 616 : `5c97bb7970d1e537239a60dc4500b875743ad600c45797d8107287e8e72ed7cc` (`OEBPS/Text/index_split_014.xhtml`)
- 617 : `b1432ff09e3acea16763f43dce9f15e1b36c4e5a8b672fb24c6fcc16cf68e7a1` (`OEBPS/Text/index_split_016.xhtml`)
- 618 : `c36545ea74020413b961e2cdbe33de12d224914d4e9abd9e53b7ed677daeccc7` (`OEBPS/Text/index_split_018.xhtml`)
- 619 : `896f48208f1633bea1ff70904de0925b1a4874ab45697e02535c4c54e1b83210` (`OEBPS/Text/index_split_022.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 620–624 : alignement pilote

Même méthode et mêmes limites que ci-dessus. Les séparateurs non appariés ont été replacés après contrôle des blocs voisins. Pour chaque numéro, le seul bloc français non apparié était le titre du résumé.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 620 | 1051 | 1035 | 1034 | 17 |
| 621 | 1149 | 1139 | 1138 | 11 |
| 622 | 1112 | 1101 | 1100 | 12 |
| 623 | 1290 | 1282 | 1281 | 9 |
| 624 | 1076 | 1065 | 1064 | 12 |

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-620-624` et `pr_align_620_624.py`. Les textes français analysés correspondent au commit `9f12802f`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 620 : `f6bb56fd48cbd7fd3beac5aae8b3f16db63498d5cb1fe86e53f73fc51f0fa237` (`OEBPS/Text/index_split_024.xhtml`)
- 621 : `86c090345ff875157a0ba1a6e9d4dc37ccce2206ccbe8c1ef30cbbcbea91197e` (`OEBPS/Text/index_split_026.xhtml`)
- 622 : `593674c8ec87784493088be7e676978fb1476cdb33f6443d5be0b1a561dc3a5a` (`OEBPS/Text/index_split_028.xhtml`)
- 623 : `93bc42fb14c6e14ae717679fb5353c4523255e0aa5a697139c73cc525949a568` (`OEBPS/Text/index_split_030.xhtml`)
- 624 : `0894f7ae3321a515ce2a31dac1db5850050665be72ca21982ad755f45217d470` (`OEBPS/Text/index_split_032.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 625–629 : alignement pilote

Même méthode et mêmes limites que ci-dessus. Les séparateurs non appariés ont été replacés après contrôle des blocs voisins. Pour chaque numéro, le seul bloc français non apparié était le titre du résumé.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 625 | 1194 | 1179 | 1178 | 16 |
| 626 | 876 | 848 | 847 | 29 |
| 627 | 1058 | 1048 | 1047 | 11 |
| 628 | 1343 | 1333 | 1332 | 11 |
| 629 | 1054 | 1047 | 1046 | 8 |

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-625-629` et `pr_align_625_629.py`. Les textes français analysés correspondent au commit `c3d98431`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 625 : `3a4a6d442d7e1a2378434b406b507f51d6fedbfe37bd372f6df170f04933e555` (`OEBPS/Text/index_split_034.xhtml`)
- 626 : `f5b8b7e3c935692678f68f56c71f477db4a13b5c1fc7de8fae5847133afc343d` (`OEBPS/Text/index_split_036.xhtml`)
- 627 : `b7e76277dca206f647d19bcdf3aa8c1e6f90d7be274dea0655b5ea14da204d8b` (`OEBPS/Text/index_split_038.xhtml`)
- 628 : `62e63e60a13b84c056f5c31ea0a844987e1b16540a7a7d50b2f42d174214b59f` (`OEBPS/Text/index_split_040.xhtml`)
- 629 : `ad20be64606ac4b81f098334b64cd3b296b678548bc7cca5bd46fdec1dbefe4c` (`OEBPS/Text/index_split_044.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 630–634 : alignement pilote

Même méthode et mêmes limites que ci-dessus. Les séparateurs non appariés ont été replacés après contrôle des blocs voisins. Pour chaque numéro, le seul bloc français non apparié était le titre du résumé. Dans le 631, trois fragments allemands supplémentaires étaient déjà regroupés dans les blocs français voisins ; ils n’ont pas été ajoutés une deuxième fois.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 630 | 1196 | 1187 | 1186 | 10 |
| 631 | 1143 | 1138 | 1137 | 3 |
| 632 | 1325 | 1307 | 1306 | 19 |
| 633 | 937 | 907 | 906 | 31 |
| 634 | 1178 | 1170 | 1169 | 9 |

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-630-634` et `pr_align_630_634.py`. Les textes français analysés correspondent au commit `7f09d6ec`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 630 : `2ceccf50b97c4d6187f389ff646fc88753d2e45e7b60796a52e6e0aa5f92d111` (`OEBPS/Text/index_split_046.xhtml`)
- 631 : `0a1036af881170ae28c5b3234fde659a753c8df6c34fcb2579b056ee74f4d19b` (`OEBPS/Text/index_split_048.xhtml`)
- 632 : `459bb9e9c5ac7057c455fe05549a7defe44335d8652bce37de06985fbc910fc7` (`OEBPS/Text/index_split_050.xhtml`)
- 633 : `a64a146767050b97882fbdbcb0f73419d2ac719fa1c39f9920066b5367a41425` (`OEBPS/Text/index_split_052.xhtml`)
- 634 : `2caddf75a7668153b1174c9d742a9cdb092e2ce0e8ea439df57e85e406de57e7` (`OEBPS/Text/index_split_054.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 635–639 : alignement pilote

Même méthode et mêmes limites que ci-dessus. Les séparateurs non appariés ont été replacés après contrôle des blocs voisins. Pour chaque numéro, le seul bloc français non apparié était le titre du résumé.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 635 | 1427 | 1419 | 1418 | 9 |
| 636 | 1349 | 1329 | 1328 | 21 |
| 637 | 1100 | 1080 | 1079 | 21 |
| 638 | 1109 | 1092 | 1091 | 18 |
| 639 | 844 | 814 | 813 | 31 |

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-635-639` et `pr_align_635_639.py`. Les textes français analysés correspondent au commit `af849f20`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 635 : `53e5d1ac378b3fe457469cd43ffe737b8fb1acd388e7efb1878b226bc0cafbb3` (`OEBPS/Text/index_split_056.xhtml`)
- 636 : `11f573076349b9c4c47338c0daacc595b2006177a05712c32341dba3b34a7be1` (`OEBPS/Text/index_split_058.xhtml`)
- 637 : `ccaf759e9941f40385eaac9723573598900b8342ed0a954c02691287801d4d9a` (`OEBPS/Text/index_split_060.xhtml`)
- 638 : `71f47a827f00ed6ec71c0820ddea03c7c1a7c37470cf89cc146d7d60ac454998` (`OEBPS/Text/index_split_062.xhtml`)
- 639 : `9c4325a4c178068572391288c1642af0cc11320c544897a391ffaf5c95cc7522` (`OEBPS/Text/index_split_066.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 640–643 : alignement pilote

Même méthode et mêmes limites que ci-dessus. Les séparateurs non appariés ont été replacés après contrôle des blocs voisins. Le titre français du résumé constitue un bloc supplémentaire non apparié dans chaque numéro.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 640 | 1326 | 1293 | 1288 | 17 |
| 641 | 1160 | 1153 | 1152 | 8 |
| 642 | 1360 | 1342 | 1341 | 17 |
| 643 | 1059 | 1047 | 1046 | 12 |

Dans le 640, l’examen des fragments non appariés a confirmé trois phrases allemandes absentes, rétablies en français, et quatre blocs français dupliqués à un mauvais emplacement, supprimés après localisation des occurrences correctes. Les autres fragments examinés étaient regroupés dans les paragraphes français voisins. Dans les 642 et 643, les fragments allemands non appariés étaient également regroupés ; une ponctuation de dialogue du 642 a été corrigée.

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-640-649` et `pr_align_640_649.py`. Les textes français analysés correspondent au commit `fcf14cc8`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 640 : `af948e9a5d9c9f1dd338c09a33c6631a210ded7fea36e7e0946f4e9ba0389c5e` (`OEBPS/Text/index_split_068.xhtml`)
- 641 : `7d82691bc1d3d49f279ba5478c287c17c058a28b8879492a00dc5a87e4e6724c` (`OEBPS/Text/index_split_070.xhtml`)
- 642 : `00b7921c34ba01f664d9bbf9b7457ee55c3da934ad3a9005ac68b7b4bab46ea3` (`OEBPS/Text/index_split_072.xhtml`)
- 643 : `9aa09ce569e5f48a16f3d8f87e143a55146cb6466d4b64119184acfcd77efd7f` (`OEBPS/Text/index_split_074.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces quatre romans restent à vérifier.

## Lot 645–649 : alignement pilote

Même méthode et mêmes limites que pour les lots précédents. Les séparateurs ont été replacés après contrôle de leurs paragraphes voisins.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 645 | 813 | 785 | 781 | 21 |
| 646 | 1421 | 1384 | 1380 | 9 |
| 647 | 1210 | 1181 | 1169 | 11 |
| 648 | 1316 | 1300 | 1298 | 17 |
| 649 | 1131 | 1097 | 1096 | 35 |

Dans le 645, trois blocs français dupliqués à un emplacement erroné ont été retirés après identification de leur occurrence correcte. Dans le 646, trois courtes répliques ou indications absentes ont été rétablies, une réplique déplacée remise à sa place et deux blocs répétés supprimés. Dans le 647, dix doublons ou reformulations répétés ont été supprimés après comparaison des occurrences et de leur contexte ; une réplique distincte et un paragraphe français supplémentaire dans le 648 ont été conservés, car ils sont présents dans l’original.

Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-640-649` et `pr_align_640_649.py`. Les textes français analysés correspondent au commit `fcf14cc8`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 645 : `61863e60e90a1d5743493b36240a91e686a88e33c22c2f6d5655a5af6b3b2648` (`OEBPS/Text/index_split_078.xhtml`)
- 646 : `b0c2b5b670c56e032531ae417445dfe1afadc2845b2d6fb771040abbcbdbf4da` (`OEBPS/Text/index_split_080.xhtml`)
- 647 : `8cc571f0b086a4ec51dc5da223620522ab14be661a65028058aeede87467e4ba` (`OEBPS/Text/index_split_082.xhtml`)
- 648 : `0b190944dcfaa0439b0b77e730d8f53edfb89da10b94193e57f65f595ccfe2c0` (`OEBPS/Text/index_split_084.xhtml`)
- 649 : `3473d0dfa8dc847ef1e10adc1e6653d31d68a1c289a8381f7f9029890ec74cb1` (`OEBPS/Text/index_split_088.xhtml`)

Ces contrôles ne prouvent pas la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Numéro 644 : contrôle structurel ciblé

L’alignement du fichier allemand `OEBPS/Text/index_split_076.xhtml` a permis de replacer les repères de section 3 à 11 et 16 séparateurs de scène, ainsi que deux répliques qui avaient été déplacées. Les repères numériques isolés concordent désormais avec ceux extraits de cet EPUB : 1 puis 3 à 11. Aucun repère isolé 2 n’a été trouvé dans le XHTML original ; ne pas en inventer sans autre preuve.

Certains paragraphes allemands sont coupés ou regroupés différemment du français et faussent l’alignement automatique. Le contrôle structurel n’établit pas la complétude ni la qualité globale. En particulier, un court dialogue français près de la section 8 ne se retrouve pas à la même place dans l’original consulté et reste à examiner.

## Recherche linguistique ciblée, 600–649

Un passage local de `langdetect` 1.0.9, avec graine 0, sur les blocs d’au moins 65 caractères a retenu les blocs classés allemands avec une probabilité supérieure à 0,97. Les quatre blocs signalés (600, 601, 633 et 638) sont des passages français en majuscules, donc des faux positifs. Ce filtre ne garantit pas l’absence d’allemand dans les fragments courts ou mêlés au français ; les textes doivent encore être relus. Résultat et script provisoires : `pr-langdetect-600-649.json` et `pr_langdetect_600_649.py` dans le dossier temporaire local.

## Lot 1200–1204 : alignement pilote

Même méthode locale et mêmes limites que pour les lots 600–649. Les titres des résumés sont des blocs français supplémentaires. Le titre `Ordoban` du 1200 figure dans les métadonnées françaises ; les autres blocs allemands non appariés sont les séparateurs ci-dessous. Les listes de repères de sections numérotées extraites concordent pour les cinq numéros.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 1200 | 609 | 587 | 586 | 22 |
| 1201 | 857 | 846 | 845 | 12 |
| 1202 | 453 | 454 | 453 | 0 |
| 1203 | 1009 | 998 | 997 | 12 |
| 1204 | 862 | 854 | 853 | 9 |

Une erreur d’accord dans le résumé du 1200 a aussi été corrigée. Le filtre linguistique décrit ci-dessus, appliqué aux mêmes conditions à ces cinq numéros, ne signale aucun bloc ; il ne permet pas d’exclure les fragments courts ou mêlés au français. Les résultats provisoires et le script sont dans le dossier temporaire local `pr-align-1200-1204` et `pr_align_1200_1204.py`. Les textes français analysés correspondent au commit `f725af7c`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 1200 : `8fd358a6bacd46c2c1d8e3b3216a72ea0b66fc22c1b09ea2910b18c18fe00794` (`OEBPS/Text/index_split_022.xhtml`)
- 1201 : `56aa0dff564070881026c3c63e732714ba417cbefe87a199f518bab2c29e6a83` (`OEBPS/Text/index_split_044.xhtml`)
- 1202 : `5e693cdc4c866966846e26bf5286feda80fd71fcb87e71b0e87aeba1cd9d23bd` (`OEBPS/Text/index_split_066.xhtml`)
- 1203 : `aed9168b7d9a56d4ba70725325189cd3fac491eef7372e32e4e8760b91c8fb7b` (`OEBPS/Text/index_split_088.xhtml`)
- 1204 : `b837f4df81edd56a84e084b6127cf27d7a6ef2370ce71915c7072c3cebda5f55` (`OEBPS/Text/index_split_110.xhtml`)

Ces contrôles ne prouvent ni la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 1205–1209 : alignement pilote

Même méthode locale et mêmes limites que pour les lots précédents. Les listes de repères de sections numérotées extraites concordent pour les cinq numéros. Chaque titre de résumé constitue un bloc français supplémentaire.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 1205 | 910 | 888 | 880 | 2 |
| 1206 | 1072 | 1055 | 1054 | 18 |
| 1207 | 824 | 820 | 819 | 5 |
| 1208 | 731 | 711 | 710 | 21 |
| 1209 | 374 | 372 | 371 | 3 |

Dans les 1201, 1206 et 1208, 67 occurrences de formes allemandes ou hybrides de `Kosmokrat` dans le corps français ont été traduites par « Cosmocrate », « Cosmocrates » ou « cosmocratique », après contrôle du contexte et des accords ; les métadonnées originales ont été préservées.

Dans le 1205, l’examen du contexte a mis en évidence deux blocs allemands absents, rétablis en français ; plusieurs blocs présents mais déplacés ont été remis dans l’ordre, une répétition a été supprimée et des erreurs ponctuelles corrigées. Les autres éléments non appariés examinés étaient présents dans des blocs français regroupés. Un essai local de LanguageTool 6.9-SNAPSHOT sur le 1205 après les premières corrections (empreinte du corps `b85d3089e9add11df45cae9c2b154867b99a754057ffea6c627855fc69ecd790`) a signalé 1 173 éléments, dont 1 014 vérifications orthographiques souvent liées aux noms propres. Le tri ciblé a permis de corriger des accords, des formulations et trois occurrences de mots allemands isolés ; les autres signalements restent à examiner. Résultat provisoire : `pr-languagetool-20261127/1205.json` dans le dossier temporaire local. Les corrections ne constituent pas une relecture complète. Le filtre linguistique décrit ci-dessus ne signale aucun bloc long de ces cinq numéros ; il ne permet pas d’exclure les fragments courts ou mêlés au français.

Les résultats et le script provisoires sont `pr-align-1205-1209` et `pr_align_1205_1209.py` dans le dossier temporaire local. Les textes français analysés correspondent au commit `f725af7c`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 1205 : `03b4c345aa8d9ed64eee86c61b9b8c68532060352cb8e6597d5eadf1c1bd028a` (`OEBPS/Text/index_split_131.xhtml`)
- 1206 : `a805b6900d14dfeb5980591fb6473bac168a3cb09d3bcae8775933604813e17d` (`OEBPS/Text/index_split_155.xhtml`)
- 1207 : `565483df33ca5053742e040a52a787dc9efb05f0a09da69c0cdb76698d30e98a` (`OEBPS/Text/index_split_176.xhtml`)
- 1208 : `0d615f3bc458ec591edef1fed660f3930cfba21676256b42c054a9fcdf5ea42b` (`OEBPS/Text/index_split_198.xhtml`)
- 1209 : `7d96c9494bf7777f7121a52a7fc9ff9cdb7bb1fc998b1caf6abb4319c5e5ecf4` (`OEBPS/Text/index_split_002.xhtml`)

Ces contrôles ne prouvent ni la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 1210–1214 : alignement pilote

Même méthode locale et mêmes limites que pour les lots précédents. Les listes de repères de sections numérotées extraites concordent pour les cinq numéros. Le titre allemand isolé du 1213 figure dans ses métadonnées ; les titres de résumés sont des blocs français supplémentaires.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 1210 | 837 | 827 | 826 | 11 |
| 1211 | 831 | 832 | 831 | 0 |
| 1212 | 1242 | 1228 | 1227 | 15 |
| 1213 | 901 | 892 | 891 | 9 |
| 1214 | 989 | 980 | 979 | 10 |

Le titre de résumé du 1213 a été remis avant son premier paragraphe. Dans les 1211, 1213 et 1214, 71 occurrences de formes allemandes ou hybrides de `Kosmokrat` ont été traduites dans le corps français, en respectant notamment quatre désignations singulières et sept désignations féminines. Plusieurs autres passages allemands isolés, des erreurs de grammaire et des fautes de frappe ont été corrigés dans le 1214, avec retour à l’original pour les formulations ambiguës. Un essai local de LanguageTool 6.9-SNAPSHOT sur ce texte après les premières corrections (empreinte du corps `28a09cfac49199d66920b5cbd57f6195f3b5f5f3e99b7f6af616120855ef339b`) a signalé 1 710 éléments, dont 1 569 vérifications orthographiques, surtout des noms propres. Un tri ciblé a permis des corrections supplémentaires ; les autres signalements restent à examiner. Le résultat provisoire est `pr-languagetool-20261127/1214.json` dans le dossier temporaire local. Les métadonnées originales ont été préservées.

Les résultats provisoires et le script sont `pr-align-1210-1214` et `pr_align_1210_1214.py` dans le dossier temporaire local. Les textes français analysés correspondent au commit `8713fc3c`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 1210 : `5c415f94061c621093622e270b87d06cd0e7b50ded6d2899157a5b6b44c6e2d7` (`OEBPS/Text/index_split_004.xhtml`)
- 1211 : `20f79a402fad55b5f33ac53d3337c622adce62c05bf58e5b6cb3d0dca807bb90` (`OEBPS/Text/index_split_006.xhtml`)
- 1212 : `a785c77039a23a7ec5c3ed3b7cf495126fbc4a0c96b494a0bb586ebc4915e367` (`OEBPS/Text/index_split_008.xhtml`)
- 1213 : `57602df520dde975a22de8626bb38492325f73052c8fad75d900f7ccb945817e` (`OEBPS/Text/index_split_011.xhtml`)
- 1214 : `20a57ef0bfedb9edee1af6e56bdc34044cfb34b3b82ca5cfb62bd0a8f79ff0d9` (`OEBPS/Text/index_split_013.xhtml`)

Ces contrôles ne prouvent ni la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Numéro 1200 : première lecture comparative

Le corps XHTML allemand contient 671 éléments `p`, dont 609 non vides, et aucun texte non blanc hors de ces paragraphes. Les 609 paragraphes extraits (indices 0 à 608, titres, crédits et séparateurs compris) ont été lus avec les blocs français correspondants pour repérer omissions et défauts de français. 326 corrections ciblées ont été apportées ; les listes provisoires sont `pr-review-1200-0-9.json` à `pr-review-1200-600-608.json` dans le dossier temporaire local.

La première lecture couvre tous les paragraphes extraits. Un contrôle local LanguageTool 6.9-SNAPSHOT sur le texte avant les quatre corrections de ce contrôle (empreinte du corps `207def1708830eb508b90d059f63e45cb590d0f3599a77d044fd396fc0af316b`) a produit 1 239 signalements, dont 1 144 orthographiques principalement liés aux noms propres et termes fictifs. Le tri des autres signalements et de la liste orthographique a permis quatre corrections ; le résultat provisoire est `pr-languagetool-20261127/1200.json` dans le dossier temporaire local. Le paragraphe 40 allemand nomme le ministre `Sorkalah`, tandis que le contexte et 31 autres occurrences françaises donnent `Sorkalan` ; la graphie a été harmonisée en français et cette divergence de source reste signalée. La mode portée par Tiryk est située au début du 125e siècle au paragraphe 230, puis au 124e au paragraphe 278 : cette divergence existe dans la source. Au paragraphe 587, la source porte « Hufe », coquille manifeste dans le contexte pour « Hilfe » : le texte a été corrigé en « aide ». Le terme technique fictif « tarkcier » est conservé provisoirement pour la future vérification de fidélité. La construction locale a produit 2 758 pages. Dans le 1200, les 608 blocs Markdown correspondent aux 608 éléments rendus, dans le même ordre et avec le même texte après normalisation typographique ; les 22 séparateurs et les cinq repères de section sont présents. Les guillemets donnent 383 ouvertures et 383 fermetures, sans imbrication ni fermeture isolée détectée. La lecture ne garantit pas à elle seule l’absence de toute erreur et la vérification approfondie de fidélité reste à mener.

## Numéro 1202 : début de relecture détaillée

Le corps XHTML allemand contient 470 éléments `p`, dont 453 non vides, et aucun texte non blanc hors de ces paragraphes. Les 453 paragraphes extraits (indices 0 à 452, titres et crédits compris) ont été lus avec leurs blocs français correspondants pour repérer les omissions et les défauts de français. Trois cent six corrections ciblées ou normalisations de paragraphes ont été apportées : notamment traduction de `Armadaschmiede`, précisions manquantes, dialogues déformés et formulations difficiles à lire. Les listes provisoires des remplacements sont `pr-review-1202-0-44.json` puis `pr-review-1202-45-54.json` à `pr-review-1202-445-452.json` dans le dossier temporaire local.

Un contrôle local LanguageTool 6.9-SNAPSHOT après la première lecture (empreinte du corps `9b0e7c05ee55972d60bab3edb0afbc86099a0f5250dd1ed083bf2a8a82743b43`) a produit 1 046 signalements, dont 947 orthographiques principalement liés à des noms propres ; un tri ciblé a permis huit corrections supplémentaires. Le résultat provisoire est `pr-languagetool-20261127/1202.json` dans le dossier temporaire local. La première lecture couvre tous les paragraphes extraits mais ne garantit pas l’absence de toute erreur : des signalements restent à examiner. Le site a été construit localement ; les 454 blocs Markdown correspondent aux 454 éléments rendus dans le même ordre et avec le même texte après normalisation typographique. Les huit sections numérotées sont présentes. Un contrôle des guillemets après correction donne 670 ouvertures et 670 fermetures, sans imbrication détectée. La vérification approfondie de la fidélité est une étape distincte. Dans le paragraphe allemand 438, deux tenues sont décrites comme rouge et bleue, puis l’un des personnages est présenté comme portant du vert : cette incohérence existe déjà dans l’original consulté et reste à éclaircir. Les mots tels que `tolkelig`, `schnormer` et `pykelig`, présents dans l’original comme langage étrange des échanges télépathiques, ont été conservés ; leur interprétation reste à examiner lors de la vérification de fidélité.

## Lot 1215–1219 : alignement pilote

Même méthode locale et mêmes limites que pour les lots précédents. Les listes de repères de sections numérotées extraites concordent pour les cinq numéros ; les titres de résumés sont des blocs français supplémentaires. Le titre allemand isolé du 1218 figure dans les métadonnées françaises.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 1215 | 892 | 877 | 876 | 16 |
| 1216 | 888 | 873 | 872 | 16 |
| 1217 | 894 | 879 | 878 | 16 |
| 1218 | 1126 | 1119 | 1118 | 7 |
| 1219 | 1113 | 1103 | 1102 | 11 |

Les 37 occurrences de formes allemandes ou hybrides de `Kosmokrat` dans les corps français des 1215 et 1216 ont été traduites après examen du contexte ; les métadonnées originales sont inchangées. Les résultats provisoires et le script sont `pr-align-1215-1219` et `pr_align_1215_1219.py` dans le dossier temporaire local. Les textes français analysés correspondent au commit `8713fc3c`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 1215 : `fc6f487a17550849dfe35015793fb005ae102fe2103ffd55a101c141acff45ea` (`OEBPS/Text/index_split_015.xhtml`)
- 1216 : `bfaf1fbdc3e4eba051695508f2dadbbe060f43ce80e081e22fd4b0268f223b34` (`OEBPS/Text/index_split_016.xhtml`)
- 1217 : `c52a01318994c807f2c8d9eb4a5933c35a5d5d2b01694a5e9b3846904b7a9c62` (`OEBPS/Text/index_split_018.xhtml`)
- 1218 : `8572b11acc4dfbdf43032347d42fee6412b676a3f5ca4dd52532817ca062907a` (`OEBPS/Text/index_split_020.xhtml`)
- 1219 : `b4af48463d5854ca453a810c5ef6693f1ed0d7b4497075ad19627e1a09b1672d` (`OEBPS/Text/index_split_024.xhtml`)

Ces contrôles ne prouvent ni la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 1220–1224 : alignement pilote

Même méthode locale et mêmes limites que pour les lots précédents. Les listes de repères de sections numérotées extraites concordent pour les cinq numéros ; les titres de résumés sont des blocs français supplémentaires. Le titre allemand isolé du 1222 figure dans ses métadonnées.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 1220 | 863 | 849 | 848 | 15 |
| 1221 | 847 | 833 | 832 | 15 |
| 1222 | 831 | 818 | 817 | 13 |
| 1223 | 926 | 916 | 915 | 11 |
| 1224 | 918 | 919 | 918 | 0 |

Les 42 occurrences de formes allemandes ou hybrides de `Kosmokrat` dans les corps français ont été traduites après examen du contexte ; les métadonnées originales sont inchangées. Les résultats provisoires et le script sont `pr-align-1220-1224` et `pr_align_1220_1224.py` dans le dossier temporaire local. Les textes français analysés correspondent au commit `8713fc3c`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 1220 : `ebb4bf6f7dc53758605b8c77e8e8a7777c185f88a777894e1943c9d5ab4507f0` (`OEBPS/Text/index_split_026.xhtml`)
- 1221 : `0377c2a8d7ab34e39697e6fbafd19fa2d71edef12138d2e9871479e70c9b7f5d` (`OEBPS/Text/index_split_028.xhtml`)
- 1222 : `95f20a3acc14c52031546b3c216705c6a29f6a3461094ae85e44acc626da52f5` (`OEBPS/Text/index_split_030.xhtml`)
- 1223 : `e57ddcc69f873aca64691f7b10bf7957e659ad787999b9f967a2e40ae4e1c6d1` (`OEBPS/Text/index_split_032.xhtml`)
- 1224 : `9fe020232604f0fad8978b18d49585380e26cb7ded0bc62c7374f9cdd2587564` (`OEBPS/Text/index_split_034.xhtml`)

Ces contrôles ne prouvent ni la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Lot 1225–1229 : alignement pilote

Même méthode locale et mêmes limites que pour les lots précédents. Les listes de repères de sections numérotées extraites concordent pour les cinq numéros ; les titres de résumés sont des blocs français supplémentaires. Le titre allemand isolé du 1227 figure dans ses métadonnées, dont la graphie a été corrigée d’après l’original.

| Numéro | Paragraphes DE | Blocs FR avant correction | Paires | Séparateurs rétablis |
| --- | ---: | ---: | ---: | ---: |
| 1225 | 710 | 694 | 693 | 17 |
| 1226 | 881 | 860 | 859 | 22 |
| 1227 | 935 | 923 | 922 | 12 |
| 1228 | 1018 | 1008 | 1007 | 11 |
| 1229 | 838 | 821 | 820 | 18 |

Quatre occurrences de formes allemandes ou hybrides de `Kosmokrat` ont été traduites dans les corps français des 1225 et 1227 ; trois fautes de français ont également été corrigées dans le 1227. Les résultats provisoires et le script sont `pr-align-1225-1229` et `pr_align_1225_1229.py` dans le dossier temporaire local. Les textes français analysés correspondent au commit `8713fc3c`, avant corrections. Empreintes SHA-256 des entrées allemandes brutes :

- 1225 : `025950bcdc6939538c94d3585138f0ec37ffc81c84b83f09e3758437c60a4f22` (`OEBPS/Text/index_split_036.xhtml`)
- 1226 : `8d3526bd3a1541cad40f9907c73e18bcd1c6ceb8055341f38e578f163bd32fec` (`OEBPS/Text/index_split_038.xhtml`)
- 1227 : `129489a81f6ba542eee31b6fe20a1de0a83c441717019b931b1c3f13728799c0` (`OEBPS/Text/index_split_040.xhtml`)
- 1228 : `414c2f7d1b347275d754888deb9c41042bc198b856dd566b646d712e4ed34495` (`OEBPS/Text/index_split_042.xhtml`)
- 1229 : `15c0464853fc7e9c77e1c6c50f8784aed6e224d599b11cf80d6689fe17a50641` (`OEBPS/Text/index_split_046.xhtml`)

Ces contrôles ne prouvent ni la complétude des paragraphes appariés ni la qualité globale du français ; ces cinq romans restent à vérifier.

## Anomalies encore à traiter

- Une recherche de la racine allemande `Kosmokrat` a trouvé 615 fichiers de chapitres et une recherche du mot `Oxtorner` en a trouvé 250 au 27 novembre 2026, métadonnées incluses. Les occurrences en contexte doivent être distinguées des titres originaux et corrigées par lots ; le simple détecteur de langue par paragraphe ne les repère pas de manière fiable.

- La recherche initiale des termes « correction » ou « réponse précédente » signalait 51 numéros, avec des faux positifs dans les dialogues. Les formulations ciblées ci-dessus ont été traitées ; poursuivre la recherche d’autres consignes et examiner les occurrences dans leur contexte original.
- Les recherches de débuts de ligne allemands révèlent d’autres titres, phrases et fragments encore présents. Les noms propres, titres d’œuvres et termes fictifs exigent un tri contextuel.
- Établir la correspondance de chaque roman avec son EPUB, puis vérifier la structure et les portions de texte ; les rapports automatiques de taille, titres ou langue sont des indices, pas une preuve d’intégralité.
- Aucun des 1 950 numéros n’est encore attesté comme entièrement revu dans cette phase. Les corrections ci-dessus forment un premier lot ponctuel, et non une validation complète des romans concernés.

## Contrôles effectués

Les variantes explicites de marqueurs entre crochets ont été recherchées dans l’ensemble des fichiers ; de nouveaux types de marqueurs et consignes ont ensuite été trouvés. `git diff --check` a réussi après les corrections de ce lot. Les originaux et les fichiers préexistants non suivis doivent être préservés.

## Numéro 1201 : première lecture comparative

Le corps XHTML allemand `OEBPS/Text/index_split_044.xhtml` contient 911 éléments `p`, dont 857 non vides, et aucun texte non blanc hors de ces paragraphes. Les 857 paragraphes extraits (indices 0 à 856, titres, crédits et séparateurs compris) ont été lus avec les blocs français correspondants pour repérer omissions et défauts de français. 394 corrections ciblées ont été apportées ; les listes provisoires sont `pr-review-1201-0-9.json` à `pr-review-1201-850-856.json` dans le dossier temporaire local. La première lecture couvre tous les paragraphes extraits. Un contrôle local LanguageTool 6.9-SNAPSHOT sur le texte avant les trois corrections de ce contrôle (empreinte du corps `36b9ebf486adb4b80a40e382fc3634c257cb699cb32ebaf73dafce0eda98ce61`) a produit 1 109 signalements, dont 975 orthographiques principalement liés aux noms propres et termes fictifs. Le tri des autres signalements et de la liste orthographique a permis trois corrections ; le résultat provisoire est `pr-languagetool-20261127/1201.json` dans le dossier temporaire local ; au paragraphe 344, la source indique « Er ist tat », coquille pour « Er ist tot » : le contexte confirme qu’il est mort. Les paragraphes 428 et 429 indiquent respectivement près de 300 mètres et 500 mètres pour la séparation avec le Soleil ; cette divergence figure dans la source. Au paragraphe 722, « Widder » est une coquille pour « wieder » et signifie ici « de nouveau ». La construction locale a produit 2 758 pages. Dans le 1201, les 856 blocs Markdown correspondent aux 856 éléments rendus, dans le même ordre et avec le même texte après normalisation typographique ; les 12 séparateurs et les neuf repères de section sont présents. Les guillemets donnent 558 ouvertures et 558 fermetures, sans imbrication ni fermeture isolée détectée. Cette lecture ne garantit pas à elle seule l’absence de toute erreur et la vérification approfondie de fidélité reste à mener.

## Numéro 1203 : début de relecture détaillée

Le corps XHTML allemand `OEBPS/Text/index_split_088.xhtml` contient 1 054 éléments `p`, dont 1 009 non vides, et aucun texte non blanc hors de ces paragraphes. Les 1 009 paragraphes extraits (indices 0 à 1008, titres, crédits et séparateurs compris) ont été lus avec les blocs français correspondants pour repérer omissions et défauts de français. 281 corrections ciblées ont été apportées ; les listes provisoires sont `pr-review-1203-0-9.json` à `pr-review-1203-1000-1008.json` dans le dossier temporaire local. La première lecture comparative couvre tous les paragraphes extraits. Le contrôle LanguageTool local 6.9-SNAPSHOT du corps avant quatre corrections supplémentaires (SHA-256 `3744372f9ede3476d30439d6d20331e9145fa297c4df13cae7eb4fd97fd08276`) a produit 907 signalements, dont 767 orthographiques majoritairement liés aux noms propres et aux termes fictifs ; les autres signalements et la liste orthographique ont été triés, puis quatre corrections apportées. Le résultat provisoire est `pr-languagetool-20261127/1203.json` dans le dossier temporaire local. La construction locale a produit 2 758 pages. Les 1 018 éléments du corps Markdown et du rendu correspondent dans le même ordre après normalisation typographique ; les 12 séparateurs sont présents. Les sept repères numérotés du texte sont conservés. Les guillemets donnent 190 ouvertures et 190 fermetures, sans imbrication ni fermeture isolée détectée. Cette lecture et ces contrôles ne garantissent pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener. Les mots fictifs tels que « tolkelig », « schnorm » et « ulkü mülle » sont conservés ; « Grenzzeit » est rendu provisoirement par « Zone frontalière ». Au paragraphe 245, l’original appelle Nisel « androïde » alors que les passages précédents attribuent ce terme à Waylinkin : cette divergence possible reste à éclaircir. Aux paragraphes 788 et 889, l’original situe respectivement en 2404 et en 2402 la fin des traces temporelles ; ces dates sont conservées. Au paragraphe 939, il évoque le conducteur du bus alors que le conducteur inconscient ou mort conduisait le camion-citerne au paragraphe 930 : cette possible incohérence est conservée. L’interprétation des mots fictifs et la terminologie seront revues lors de la vérification de fidélité.

## Numéro 1204 : début de relecture détaillée

Le corps `OEBPS/Text/index_split_110.xhtml` contient 906 éléments `p`, dont 862 non vides, et aucun texte non blanc hors de ces paragraphes. Les 862 paragraphes allemands extraits (indices 0 à 861, titres et crédits compris) ont été lus avec les blocs français correspondants pour repérer omissions et défauts de français. 345 corrections ciblées ont été apportées ; les listes provisoires sont `pr-review-1204-0-9.json` à `pr-review-1204-860-861.json` dans le dossier temporaire local, avec une correction complémentaire au paragraphe 219. La première lecture comparative couvre tous les paragraphes extraits. Le contrôle LanguageTool local 6.9-SNAPSHOT du corps avant trois corrections supplémentaires (SHA-256 `29e9550fe014e357cbaf3156c0d4aec6f112fa99919b700212cce5e9a409a7e1`) a produit 1 379 signalements, dont 1 251 orthographiques majoritairement liés aux noms propres et termes fictifs ; les autres signalements et la liste orthographique ont été triés, puis trois corrections apportées. Le résultat provisoire est `pr-languagetool-20261127/1204.json` dans le dossier temporaire local. La construction locale a produit 2 758 pages. Les 863 éléments du corps Markdown et du rendu correspondent dans le même ordre après normalisation typographique ; les neuf séparateurs sont présents. Huit citations internes ont été distinguées des guillemets des dialogues ; les guillemets principaux donnent 737 ouvertures et 737 fermetures, sans imbrication ni fermeture isolée détectée. Cette lecture et ces contrôles ne garantissent pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener. Le terme fictif « schnorm » a été conservé là où le texte en explique le sens. L’original indique l’unité des vaisseaux-momies « 019 » au paragraphe 379 puis « 919 » aux paragraphes 401 et suivants ; les deux versions sont conservées. Au paragraphe 444, la source emploie à la fois les mots « rayon » et « diamètre » pour la mesure de trois mètres du sas ; l’interprétation comme diamètre reste à vérifier. La vérification approfondie de fidélité reste à mener.

## Numéro 1205 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_131.xhtml` (SHA-256 `03b4c345aa8d9ed64eee86c61b9b8c68532060352cb8e6597d5eadf1c1bd028a`) contient 938 éléments `p`, dont 910 non vides, sans texte non blanc hors de ces paragraphes. Les 910 paragraphes extraits (indices 0 à 909, titres et crédits compris) ont été comparés aux blocs français pour repérer omissions et défauts de français. 344 corrections ciblées ont été apportées ; les listes provisoires sont `pr-review-1205-0-9.json` à `pr-review-1205-880-909.json` dans le dossier temporaire local. Le terme allemand « Treumänner » rencontré dans ces passages est rendu par « Fidèles » ; les distributeurs de Starsen portent désormais le même nom dans tout le roman. Au paragraphe 147, la source porte « Erwartete », interprété comme la coquille « Er wartete » (il attendit). Au paragraphe 253, « Daten » a été interprété comme une coquille pour des réalisations scientifiques et techniques ; ce point reste à examiner lors de la vérification de fidélité. Un contrôle LanguageTool sur le corps (SHA-256 `321a8c0c87578822f28655e92eb57e61995378ec6ff6f2f5198fe4f2cd664c10`) a signalé 1 159 points, dont 1 016 d'orthographe surtout liés aux noms et termes fictifs. Les alertes ont été examinées et 11 corrections linguistiques ou typographiques supplémentaires apportées, dont deux fermetures de dialogue. La construction complète réussit : les 893 blocs Markdown correspondent aux 893 blocs rendus, avec deux séparateurs et 493 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1206 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_155.xhtml` (SHA-256 `a805b6900d14dfeb5980591fb6473bac168a3cb09d3bcae8775933604813e17d`) contient 1 132 éléments `p`, dont 1 072 non vides, sans texte non blanc hors des paragraphes. Les indices 0 à 1071 ont été comparés aux blocs français : 386 corrections ciblées, préparées dans les fichiers temporaires `pr-review-1206-0-14.json` à `pr-review-1206-1050-1071.json`. Les trois choix de combat et leurs reprises, restés en allemand aux indices 362, 364 et 371, ont été traduits. Un contrôle LanguageTool du corps (SHA-256 `dab7a1a39ed95523e8150d86271b8ce5b0e8e142ea80c749328ff568930de272`) a produit 1 164 signalements, dont 1 023 orthographiques, majoritairement des noms et termes fictifs. Leur examen a conduit à 73 corrections ou harmonisations supplémentaires, notamment pour les Fidèles, le Haut-Pays et les distributeurs de Starsen. La construction complète réussit : les 1 079 blocs Markdown correspondent aux 1 079 blocs rendus, avec 18 séparateurs et 491 paires de guillemets équilibrées. La source décrit le Dôme comme une demi-sphère de 380 mètres de rayon et 50 mètres de haut, une géométrie incohérente à examiner lors de la vérification de fidélité. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1207 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_176.xhtml` (SHA-256 `565483df33ca5053742e040a52a787dc9efb05f0a09da69c0cdb76698d30e98a`) contient 870 éléments `p`, dont 824 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 823 ont été comparés aux blocs français : 223 corrections ciblées, préparées dans les fichiers temporaires `pr-review-1207-0-14.json` à `pr-review-1207-810-823.json`. Un titre de chapitre et plusieurs occurrences de « Treumann » et « Treufrauen » encore en allemand ont été traduits. Le contrôle LanguageTool a signalé 942 alertes, dont 824 orthographiques principalement liées aux noms propres et aux termes inventés ; après examen, 36 corrections et harmonisations supplémentaires ont été retenues. Empreinte SHA-256 du corps avant ces corrections : `ab690f0aa2b5dfbf4ae9a25f6ebfdbb24e0dd218dddf9055614389142342a3b8`. La construction complète réussit : les 825 blocs Markdown correspondent aux 825 blocs rendus, avec 5 séparateurs et 366 paires de guillemets équilibrées. La source attribue 96 yeux à 24 Fratres (indice 477), alors que chacun est décrit avec huit yeux ; incohérence conservée pour la vérification de fidélité. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1208 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_198.xhtml` (SHA-256 `0d615f3bc458ec591edef1fed660f3930cfba21676256b42c054a9fcdf5ea42b`) contient 790 éléments `p`, dont 731 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 730 ont été comparés aux blocs français ; les éléments non appariés sont des séparateurs. Cette première lecture a reçu 282 corrections ciblées préparées dans les fichiers temporaires `pr-review-1208-*.json`, notamment une phrase coupée au milieu du mot « eau » et des dialogues dont les guillemets étaient mal fermés. Le contrôle LanguageTool du corps (SHA-256 `c648d1077e57972f7b640c7dadc99be1a4a4e5d4511c1ee9cdb1c15fa61bf852`) a signalé 1 127 points, dont 984 orthographiques, principalement des noms et termes fictifs. Après examen, cinq corrections ou harmonisations supplémentaires ont été retenues, dont la traduction de « Endlose Armada » ; la prononciation volontairement déformée de Wöleböl est conservée. La source écrit le même terme « Oulud » et « Oulod » : la première graphie a été retenue ici. La construction complète réussit : les 731 blocs Markdown correspondent aux 731 blocs rendus, avec 21 séparateurs et 484 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1209 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_002.xhtml` (SHA-256 `7d96c9494bf7777f7121a52a7fc9ff9cdb7bb1fc998b1caf6abb4319c5e5ecf4`) contient 403 éléments `p`, dont 374 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 373 ont été comparés aux blocs français ; les éléments non appariés sont des séparateurs. Cette première lecture a reçu 101 corrections ciblées préparées dans les fichiers temporaires `pr-review-1209-*.json`, notamment des phrases qui inversaient ou déformaient le sens et des dialogues mal fermés. Le contrôle LanguageTool du corps (SHA-256 `38939165d536220e93c02edd1e3e1a83e7ec6a0c9ad7f79b26dd47740184f986`) a signalé 1 060 points, dont 930 orthographiques, principalement des noms et termes fictifs. Après examen, neuf corrections ou harmonisations supplémentaires ont été retenues. La construction complète réussit : les 375 blocs Markdown correspondent aux 375 blocs rendus, avec 3 séparateurs et 448 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1210 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_004.xhtml` (SHA-256 `5c415f94061c621093622e270b87d06cd0e7b50ded6d2899157a5b6b44c6e2d7`) contient 881 éléments `p`, dont 837 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 836 ont été comparés aux blocs français ; les éléments non appariés sont des séparateurs. Cette portion a reçu 358 corrections ciblées et 15 harmonisations des noms de bases préparées dans les fichiers temporaires `pr-review-1210-*.json`, notamment un fragment de consigne en anglais, un paragraphe en italien, des actions déformées ou omises et des noms mal traduits. Un contrôle LanguageTool a produit 1 310 signalements, dont 1 222 orthographiques, principalement des noms et termes fictifs (empreinte du texte contrôlé avant corrections : `c8306477ded5be29e0987bae82d4d121e3aa1575d2bb177247b201e973ffddc1`). Leur examen et l'harmonisation des noms ont conduit à 34 remplacements supplémentaires, notamment des résidus allemands. Le mot fictionnel `tarkcié`, qui correspond à `tarkciert` dans l'original, est conservé faute de définition sûre. La construction complète réussit : les 837 blocs Markdown correspondent aux 837 blocs rendus, avec 11 séparateurs et 535 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Harmonisation des noms de bases du Décalogue

La lecture du numéro 1210 a révélé que le nom allemand `BRÜTER` était resté dans les corps des numéros 1202 et 1204 déjà publiés. Il est traduit par « COUVEUSE » dans ces deux numéros ; la même désignation sera utilisée au fil du contrôle du 1210. La construction complète réussit et le rendu local confirme les deux corrections et les séparateurs ; la republication et la vérification des pages publiques restent à effectuer.

## Numéro 1211 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_006.xhtml` (SHA-256 `20f79a402fad55b5f33ac53d3337c622adce62c05bf58e5b6cb3d0dca807bb90`) contient 866 éléments `p`, dont 831 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 830 ont été comparés aux blocs français et ont reçu 455 corrections ciblées, préparées dans les fichiers temporaires `pr-review-1211-*.json`. Une notation numérique dans le paragraphe 47 de la source est ambiguë (`1024` sans exposant) ; elle est conservée dans l’attente de vérification. La source donne `Gasvplan` puis `Gasvolan` aux indices 301–302 : la graphie `Gasvolan`, utilisée ensuite à plusieurs reprises, a été retenue. Le contrôle LanguageTool a produit 1 448 signalements, dont 1 274 orthographiques, principalement des noms et termes fictifs (empreinte du texte contrôlé avant corrections : `5b56371b208960b5467ae8e8ddb535977df72906e40f0c1cf0953376b97df702`). Son examen a conduit à 12 remplacements supplémentaires et à 17 corrections d'espacement des guillemets. La construction complète réussit : les 832 blocs Markdown correspondent aux 832 blocs rendus, sans séparateur horizontal, avec 498 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1212 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_008.xhtml` (SHA-256 `a785c77039a23a7ec5c3ed3b7cf495126fbc4a0c96b494a0bb586ebc4915e367`) contient 1 294 éléments `p`, dont 1 242 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 1241 ont été comparés aux blocs français et ont reçu 282 corrections ciblées, préparées dans les fichiers temporaires `pr-review-1212-*.json`. Les paragraphes source non appariés sont des séparateurs ; le seul bloc français supplémentaire est le titre du résumé. Le contrôle LanguageTool a produit 1 418 signalements, dont 1 314 orthographiques, principalement des noms et termes fictifs (empreinte du texte contrôlé avant corrections : `e1bba96b151fc7023ad31989994af5de5a4a2fede93face5f2f89170f599c500`). Son examen a conduit à six corrections supplémentaires et à quatre corrections d'espacement des guillemets. La construction complète réussit : les 1 244 blocs Markdown correspondent aux 1 244 blocs rendus, avec 15 séparateurs horizontaux et 959 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1213 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_011.xhtml` (SHA-256 `57602df520dde975a22de8626bb38492325f73052c8fad75d900f7ccb945817e`) contient 945 éléments `p`, dont 901 non vides. Les indices 0 à 900 ont été comparés aux blocs français ; 561 corrections ciblées ont été appliquées. Le titre source non apparié figure dans les métadonnées françaises ; les autres éléments allemands non appariés sont des séparateurs. Le jeu de mots ambigu `Eiter` au paragraphe 328 a été rendu par « parent » selon le contexte : la fidélité de cette interprétation reste à vérifier. La source date le réveil du 1er décembre 437 (indice 553), malgré la date de septembre 427 indiquée plus haut et une durée annoncée de 70 jours ; cette incohérence est conservée pour vérification. Le contrôle LanguageTool a produit 1 171 signalements, dont 1 037 orthographiques, principalement des noms et termes fictifs (empreinte du texte contrôlé avant corrections : `1cc2710b443c8bb440649c24001b221d04b8ad51748d568c711745f100bbd9b0`). Son examen a conduit à six corrections ; les gentilés et une graphie des Cosmocrates ont été harmonisés, ainsi que deux espacements de ponctuation. Une recherche ciblée a éliminé les passages allemands détectés ; `Psi-Blinker`, terme fictif récurrent, est conservé en attendant une décision terminologique. La construction complète réussit : les 899 blocs Markdown correspondent aux 899 blocs rendus, avec neuf séparateurs horizontaux et 534 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1214 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_013.xhtml` (SHA-256 `20a57ef0bfedb9edee1af6e56bdc34044cfb34b3b82ca5cfb62bd0a8f79ff0d9`) contient 1 032 éléments `p`, dont 989 non vides, sans texte non blanc hors de ces paragraphes. Les indices 0 à 988 ont été comparés aux blocs français et 428 corrections ciblées appliquées après rapprochement avec le fichier déjà corrigé. Les éléments allemands non appariés sont des séparateurs ; le seul bloc français supplémentaire est le titre du résumé. Le contrôle LanguageTool du corps (SHA-256 `f2f0fab60b5ab2b94b2bd42eb418c35da40d67f57c537283b92bd958245bf97e`) a produit 1 556 signalements, dont 1 443 orthographiques, principalement des noms et termes fictifs. Après examen, neuf corrections ont été retenues et trois occurrences de Cosmocrate harmonisées. Une recherche ciblée de résidus allemands connus ne trouve plus de correspondance. La construction complète réussit : les 987 blocs Markdown correspondent aux 987 blocs rendus, avec dix séparateurs horizontaux et 772 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

## Numéro 1215 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_015.xhtml` (SHA-256 `fc6f487a17550849dfe35015793fb005ae102fe2103ffd55a101c141acff45ea`) contient 948 éléments `p`, dont 892 non vides. Les indices 0 à 891 ont été examinés en comparaison avec le français ; 646 corrections ciblées ont été appliquées après rapprochement avec le fichier actuel. Les paragraphes allemands non appariés sont 16 séparateurs ; le seul bloc français supplémentaire est le titre du résumé. Aucun texte non blanc ne figure hors des paragraphes dans le corps original. Le contrôle LanguageTool (SHA-256 `4b7006267d43c1d957fc6839982b07017c2950444930407a8981c836d4202c1f` du corps avant ses corrections) a produit 1 553 signalements, dont 1 435 orthographiques, surtout des noms et termes fictifs. Après examen, neuf corrections linguistiques et deux harmonisations terminologiques ont été retenues. Une recherche ciblée ne détecte plus les résidus allemands contrôlés. La construction complète réussit : les 893 blocs Markdown correspondent aux 893 blocs rendus, avec 16 séparateurs horizontaux et 597 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

La source nomme le même arbitre Hulnan 2371 à l’indice 765 puis Hulnan 2317 à l’indice 771 : incohérence conservée pour examen. À l’indice 298, « weniger skrupellos » semble contradictoire avec le contexte ; « moins scrupuleux » est conservé. À l’indice 573, la source écrit « imitiert » pour la troisième question ultime ; cette formulation est conservée pour vérification ultérieure.

## Numéro 1216 : première lecture détaillée complète

Le corps original `OEBPS/Text/index_split_016.xhtml` (SHA-256 `bfaf1fbdc3e4eba051695508f2dadbbe060f43ce80e081e22fd4b0268f223b34`) contient 952 éléments `p`, dont 888 non vides. Les indices 0 à 887 ont été examinés en comparaison avec le français ; 379 corrections ciblées ont été appliquées après rapprochement avec le fichier actuel. Les éléments allemands non appariés sont 16 séparateurs ; le seul bloc français supplémentaire est le titre du résumé. Aucun texte non blanc ne figure hors des paragraphes dans le corps original. Le contrôle LanguageTool (SHA-256 `2038d07e377c3c23c602faba2d77ec20469b19ea76ecbf436fe4236d9bb4a084` du corps avant ses corrections) a produit 1 483 signalements, dont 1 395 orthographiques, surtout des noms et termes fictifs. Après examen, huit corrections linguistiques et une harmonisation terminologique ont été retenues. Une recherche ciblée ne détecte plus les résidus allemands contrôlés. La construction complète réussit : les 890 blocs Markdown correspondent aux 890 blocs rendus, avec 16 séparateurs horizontaux et 516 paires de guillemets équilibrées. Cette première lecture ne constitue pas une vérification approfondie de fidélité.

La source décrit une demi-sphère de 200 mètres de diamètre et de même hauteur à l’indice 191 ; cette géométrie incohérente est conservée. Elle écrit le nom du missionnaire « Dhazenyock » à l’indice 569, mais « Dhazenyoek » aux nombreuses autres occurrences : la seconde graphie a été retenue. Le nom source incertain « Marschiere-Viel » à l’indice 441 reste à examiner.

## Numéro 1217 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_018.xhtml` (SHA-256 `c52a01318994c807f2c8d9eb4a5933c35a5d5d2b01694a5e9b3846904b7a9c62`) contient 954 éléments `p`, dont 894 non vides. Les 894 paragraphes non vides (indices 0 à 893) ont été examinés en comparaison avec le français ; 260 corrections ciblées et 16 ajouts d’espaces autour des guillemets ont été appliqués après rapprochement avec le fichier actuel. Les 16 paragraphes allemands non appariés sont des séparateurs de scène ; le seul bloc français non apparié est le titre du résumé. Aucun texte hors paragraphe n’a été trouvé dans le corps XHTML. Un passage LanguageTool sur l’état préparé a signalé 1 448 points, dont 1 311 contrôles orthographiques dominés par les noms et termes de l’univers ; les signalements utiles et les résidus allemands identifiés ont été corrigés. Les 16 séparateurs et 498 paires de guillemets ont été contrôlés. La compilation complète a réussi ; le rendu généré correspond aux 895 blocs du Markdown, dont 16 séparateurs, avec 498 paires de guillemets équilibrées. SHA-256 du corps français : `332c3fc9b9ca6ce882710c57f66a86c1704555eb40949afa7f8ceea1695174c6`. La liste des personnages nomme la mère de Bonsin « Borte » à l’indice 8, tandis que le récit utilise « Borla » dès l’indice 201 ; incohérence source à examiner.

La source dit « Aschewolken » (nuages de cendres) à l’indice 439, mais décrit aussitôt des cavités creusées dans la roche et l’indice suivant parle de cavernes ; « cavernes de cendres » a été retenu comme correction probable de l’OCR.

## Numéro 1218 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_020.xhtml` (SHA-256 `8572b11acc4dfbdf43032347d42fee6412b676a3f5ca4dd52532817ca062907a`) contient 1 164 éléments `p`, dont 1 126 non vides. Les 1 126 paragraphes non vides (indices 0 à 1125) ont été examinés en comparaison avec le français : 315 corrections ciblées et 91 ajouts d’espaces autour des guillemets ont été appliqués. Les sept paragraphes allemands non appariés sont des séparateurs ; le titre allemand est présent dans les métadonnées et le seul bloc français non apparié est le titre du résumé. Aucun texte hors paragraphe n’a été trouvé dans le corps XHTML. LanguageTool a signalé 1 512 points sur la version préparée, dont 1 412 contrôles orthographiques principalement liés aux noms et termes de la série ; les points utiles ont été corrigés. Les sept séparateurs et les 863 paires de guillemets sont présents et équilibrés. La compilation complète a réussi ; les 1 125 blocs du rendu généré correspondent au Markdown, dont sept séparateurs. SHA-256 du corps français : `9ab4e76413a19788d7b608c9dcc3f94534b0b9cce38c4310d5aaf3f836c218c7`. La source écrit « Starken » à l’indice 329, puis « Starsen » à l’indice 331 : le second nom a été retenu. La liste des personnages désigne Torleman comme chef d’Eugen-3, tandis que l’indice 73 nomme Eugen-17 dans le passage sur Lofker ; cette distinction est conservée.

La source donne les 10 et 15 février 228 NGZ aux indices 682 et 819, après le 10 janvier 428 NGZ à l’indice 13 ; 428 a été retenu comme correction probable. À l’indice 636, la source attribue l’action à Kollopher alors que le dialogue suivant parle de la famille de Lofker ; l’attribution source est conservée en attendant une vérification.

À l’indice 1100, la source écrit « Bonsil-Twirl » au lieu de « Bonsin-Twirl », graphie utilisée dans le reste du récit ; celle-ci a été retenue. Le terme allemand récurrent « Drangwäsche » est rendu ici par « crise de frénésie » selon le contexte ; le choix terminologique reste à harmoniser à l’échelle de la série.

## Numéro 1219 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_024.xhtml` (SHA-256 `b4af48463d5854ca453a810c5ef6693f1ed0d7b4497075ad19627e1a09b1672d`) contient 1 157 éléments `p`, dont 1 113 non vides. Les 1 113 paragraphes non vides (indices 0 à 1112) ont été examinés en comparaison avec le français et 299 corrections ciblées appliquées. Les onze paragraphes allemands non appariés sont des séparateurs ; le seul bloc français non apparié est le titre du résumé. Aucun texte hors paragraphe n’a été trouvé dans le corps XHTML. LanguageTool a signalé 1 266 points sur la version préparée, dont 1 163 contrôles orthographiques principalement liés aux noms et termes de la série ; les points utiles ont été corrigés. Les onze séparateurs et les 725 paires de guillemets sont présents et équilibrés. La compilation finale a réussi ; les 1 114 blocs du rendu correspondent au Markdown, avec onze séparateurs. SHA-256 du corps Markdown : `1ba5933dcd0e8a452dfde65b8667ed6699e0946454fdfa9cd0c19fd92a83d751`.

À l’indice 957, la source indique que Bonsin ne veut pas laisser approcher les amis de Terakdschan parce qu’ils ne sont certainement pas prêts à le tuer ; cette formulation contradictoire est conservée et reste à éclaircir lors de la vérification approfondie. Le terme « Psimissing » est rendu ici par « blocage psi » ; l’harmonisation terminologique à l’échelle de la série reste à examiner.


## Numéro 1220 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_026.xhtml` (SHA-256 `ebb4bf6f7dc53758605b8c77e8e8a7777c185f88a777894e1943c9d5ab4507f0`) contient 912 éléments `p`, dont 863 non vides. Aucun texte hors paragraphe dans le corps XHTML. Les 863 paragraphes allemands non vides (indices 0 à 862) ont été examinés en comparaison avec le français ; 452 corrections ciblées ont été appliquées. Les quinze paragraphes allemands non appariés sont des séparateurs ; le seul bloc français non apparié est le titre du résumé. Les quinze séparateurs et les 401 paires de guillemets sont présents et équilibrés. LanguageTool a relevé 1 219 points sur la version préparée, dont 1 090 contrôles orthographiques surtout liés aux noms et termes de la série ; les signalements utiles ont été corrigés. Les compilations intermédiaires et finale ont réussi ; les 863 blocs du rendu correspondent au Markdown, avec quinze séparateurs. SHA-256 du corps Markdown : `16d0a88c7ebaa81dd5d7f23d237759040904e34b43d28f08eb8a86fa623e5f39`.


## Numéro 1221 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_028.xhtml` (SHA-256 `0377c2a8d7ab34e39697e6fbafd19fa2d71edef12138d2e9871479e70c9b7f5d`) contient 891 éléments `p`, dont 847 non vides. Aucun texte hors paragraphe dans le corps XHTML. Les 847 paragraphes allemands non vides (indices 0 à 846) ont été examinés en comparaison avec le français ; 398 corrections ciblées ont été appliquées. Les quinze paragraphes allemands non appariés sont des séparateurs ; le seul bloc français non apparié est le titre du résumé. Les quinze séparateurs et 541 paires de guillemets sont présents et équilibrés. LanguageTool a relevé 1 550 points sur la version préparée, dont 1 422 contrôles orthographiques surtout liés aux noms et termes de la série ; les points utiles ont été corrigés. La compilation finale a réussi ; les 845 blocs du rendu correspondent au texte source, avec 15 séparateurs et 541 paires de guillemets équilibrées. SHA-256 du corps Markdown : `d317c2646861d4c64c83cbf89ed8fb8dca99899be3b22451e39c37677d05cd30`.


## Numéro 1222 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_030.xhtml` (SHA-256 `95f20a3acc14c52031546b3c216705c6a29f6a3461094ae85e44acc626da52f5`) contient 882 éléments `p`, dont 831 non vides. Les 831 paragraphes non vides (indices 0 à 830) ont été examinés en comparaison avec le français ; 580 corrections ciblées et 52 espacements autour des guillemets ont été appliqués, notamment la restitution d’un passage omis. Le titre allemand figure dans les métadonnées françaises ; les treize autres paragraphes non appariés sont des séparateurs et le seul bloc français non apparié est le titre du résumé. Aucun texte hors paragraphe dans le corps XHTML. LanguageTool a relevé 1 271 points, dont 1 145 contrôles orthographiques portant surtout sur des noms et termes de la série ; les signalements utiles ont été corrigés. La compilation finale a réussi ; les 831 blocs du rendu correspondent au Markdown, avec treize séparateurs et 559 paires de guillemets équilibrées. SHA-256 du corps Markdown : `40aa3f860db48291b15a3269014273539f8cdc1616cfd649b267f4a021d6a150`.


## Numéro 1223 : première relecture détaillée achevée

Le corps original `OEBPS/Text/index_split_032.xhtml` (SHA-256 `e57ddcc69f873aca64691f7b10bf7957e659ad787999b9f967a2e40ae4e1c6d1`) contient 973 éléments `p`, dont 926 non vides. Les 926 paragraphes non vides (indices 0 à 925) ont été examinés en comparaison avec le français ; 454 corrections ciblées et 42 espacements autour des guillemets ont été appliqués. La graphie du nom Zibbotu, écrit aussi Zibbatu dans l’original, a été harmonisée. Les onze paragraphes allemands non appariés sont des séparateurs ; le seul bloc français non apparié est le titre du résumé. Aucun texte hors paragraphe dans le corps XHTML. LanguageTool a relevé 1 076 points, dont 926 contrôles orthographiques surtout liés aux noms et termes de la série ; les signalements utiles ont été corrigés. La compilation finale a réussi ; les 923 blocs du rendu correspondent au Markdown, avec onze séparateurs et 499 paires de guillemets équilibrées. SHA-256 du corps Markdown : `27ca8c570f95ae5bd77a2c2fc126b27f27ab0c177c418247809cb9155fab0960`.


## Numéro 1224 : relecture détaillée et contrôles

Le corps original `OEBPS/Text/index_split_034.xhtml` (SHA-256 `9fe020232604f0fad8978b18d49585380e26cb7ded0bc62c7374f9cdd2587564`) contient 944 éléments `p`, dont 918 non vides. Les indices 0 à 917 ont été examinés en comparaison avec le français ; 550 corrections ciblées ont été appliquées, puis cinq corrections de titre et de guillemets. Aux indices 586 et 606, deux coquilles allemandes vraisemblables (« Rippen » pour lèvres et « Scherz » pour douleur) ont été interprétées selon le contexte. À l’indice 77, l’original appelle Saturne la cinquième planète ; cette affirmation est conservée dans l’attente d’une vérification éditoriale. Aux indices 188 et 190, les valeurs numériques sont celles de la source. L’alignement initial ne laisse aucun paragraphe allemand non apparié ; le seul bloc français non apparié est le titre du résumé. Le corps XHTML ne contient aucun texte hors paragraphe. LanguageTool a relevé 1 349 points, dont 1 232 contrôles orthographiques dominés par les noms et termes de la série ; les signalements utiles ont été corrigés. Trois guillemets fermants manquants et vingt espacements ont été corrigés. Le rendu attendu comporte 919 blocs et 552 paires de guillemets équilibrées ; SHA-256 du corps Markdown : `c7192f1adc3bcf3154b87962a75b3df83ef629c62c69f3789f6184021e7d73e1`. La compilation finale a réussi (2 758 pages) et les 919 blocs de la page générée correspondent au Markdown vérifié.


## Numéro 1225 : relecture détaillée et contrôles

Le corps original `OEBPS/Text/index_split_036.xhtml` (SHA-256 `025950bcdc6939538c94d3585138f0ec37ffc81c84b83f09e3758437c60a4f22`) contient 762 éléments `p`, dont 710 non vides. Les indices 0 à 709 ont été examinés en comparaison avec le français ; 352 corrections ciblées et une correction issue du contrôle linguistique ont été appliquées, ainsi que 0 espacements autour des guillemets. Les dix-sept paragraphes allemands non appariés sont des séparateurs et les dix-sept séparateurs sont présents dans la traduction ; le seul bloc français non apparié est le titre du résumé. Le corps XHTML ne contient aucun texte hors paragraphe. LanguageTool a relevé 1 435 points, dont 1 327 contrôles orthographiques dominés par les noms et termes de la série ; les signalements utiles ont été examinés. La compilation finale a réussi (2 758 pages) ; les 711 blocs générés correspondent au Markdown, avec dix-sept séparateurs et 440 paires de guillemets équilibrées. SHA-256 du corps Markdown : `88db3c34e03cee479582f64b1db64023f5056b3654eb24a9f6ed55e0dc60826a`.


## Numéro 1226 : première vérification achevée

Le corps original `OEBPS/Text/index_split_038.xhtml` (SHA-256 `8d3526bd3a1541cad40f9907c73e18bcd1c6ceb8055341f38e578f163bd32fec`) contient 952 éléments `p`, dont 881 non vides. Les indices 0 à 880 ont été examinés en comparaison avec le français ; 319 corrections ciblées ont été appliquées. Les 22 séparations présentes dans l’original sont conservées et aucun texte hors paragraphe ne subsiste dans le corps source. LanguageTool a relevé 1 245 signalements, dont 1 126 orthographiques largement liés aux noms propres ; les autres ont été examinés sans application automatique. La compilation complète a réussi (2 758 pages). Le corps généré concorde bloc par bloc avec le Markdown : 881 blocs, 22 séparations et 631 paires de guillemets équilibrées. SHA-256 du corps : `c900cb717ad8f43a5eef0c9e540f01d372b8373946114ab36bc984a9a1c81958`. L’original comporte une phrase manifestement altérée à l’indice 839 ; le sens du passage interrompu reste à confirmer. La formulation originale à l’indice 684 est également ambiguë et son interprétation devra être revue lors du contrôle de fidélité.

## Numéro 1227 : première vérification achevée

Le corps original `OEBPS/Text/index_split_040.xhtml` (SHA-256 `129489a81f6ba542eee31b6fe20a1de0a83c441717019b931b1c3f13728799c0`) comporte 935 paragraphes non vides. Les indices 0 à 934 ont été examinés en comparaison avec le français ; 524 corrections ciblées ont été appliquées. Les 12 séparations de l’original sont présentes et aucun texte hors paragraphe ne subsiste dans le corps source. LanguageTool a produit 1 355 signalements, dont 1 219 orthographiques largement liés aux noms propres ; les autres ont été examinés et trois fautes corrigées. La compilation complète a réussi (2 758 pages) et le rendu concorde bloc par bloc avec le Markdown : 935 blocs, 12 séparations et 612 paires de guillemets équilibrées. SHA-256 du corps : `54761e1ee7b9e594befc12e138d2eb707a577c86b540146ad00590e566602e35`. Dans le passage généalogique autour des indices 255–256, les noms de l’original présentent une incohérence à examiner lors du contrôle de fidélité. À l’indice 424, le nom Salik dans la source est remplacé par Lethos selon le contexte immédiat, Salik étant captif ailleurs. À l’indice 775, la source évoque une influence grise qui ne progresse pas vers le dôme ; le contexte désigne l’énergie vitale et la traduction a été corrigée en ce sens.

## Numéro 1228 : première vérification achevée

Le corps original `OEBPS/Text/index_split_042.xhtml` (SHA-256 `414c2f7d1b347275d754888deb9c41042bc198b856dd566b646d712e4ed34495`) contient 1 066 éléments `p`, dont 1 018 non vides. Les indices 0 à 1017 ont été examinés en comparaison avec le français ; 350 corrections ciblées ont été appliquées. Les 11 séparations de l’original sont conservées et aucun texte hors paragraphe ne subsiste dans le corps source. Deux séparations initialement placées au milieu de phrases ont été déplacées après celles-ci. LanguageTool a produit 654 signalements, dont 546 orthographiques essentiellement liés aux noms propres ; les autres ont été examinés et un accord corrigé. La compilation complète a réussi (2 758 pages) et le rendu concorde bloc par bloc avec le Markdown : 1 017 blocs, 11 séparations et 564 paires de guillemets équilibrées. SHA-256 du corps : `2db4af1d1a2e997f8456c8bf5cc7fcb0da7b121d02abc0e051c0fff5fd70a11c`.


## Numéro 1229 : première vérification achevée

Le corps original `OEBPS/Text/index_split_046.xhtml` (SHA-256 `15c0464853fc7e9c77e1c6c50f8784aed6e224d599b11cf80d6689fe17a50641`) comporte 838 paragraphes non vides. Les indices 0 à 837 ont été examinés en comparaison avec le français ; 353 corrections ciblées ont été préparées, ainsi que l’équilibrage et l’espacement des guillemets. Les 18 séparations de l’original sont présentes. Les passages des indices 168–175 et 177–185 se répètent dans l’original et le début du second est dégradé : les deux occurrences ont été conservées ; la forme originale exacte ne peut être rétablie avec cette seule source. LanguageTool a produit 1 255 signalements, dont 1 135 orthographiques liés en grande partie aux noms propres ; les autres ont été examinés et douze corrections supplémentaires appliquées. La compilation complète a réussi (2 758 pages) et le rendu local concorde bloc par bloc avec le Markdown : 837 blocs, 18 séparations et 589 paires de guillemets équilibrées. La page publique répond et correspond également bloc par bloc au rendu local. SHA-256 du corps : `973843f60b767474b54342ec9a691173c72ed48867dd2c22193d5071acf559e5`.


## Numéro 1230 : première vérification achevée

Le corps original `OEBPS/Text/index_split_048.xhtml` (SHA-256 `d231c857f1c163080ce66ac811f43b21074392da11132a3ea15c693472e4e43d`) comporte 845 paragraphes non vides, y compris la liste des personnages dans un tableau. Les indices 0 à 844 ont été examinés en comparaison avec le français ; 382 corrections ciblées ont été préparées. Aucun paragraphe allemand ne reste sans correspondant, et l’original ne comporte pas de séparateur autonome. Les noms et désignations ont été harmonisés dans le roman ; les titres originaux sont conservés dans les métadonnées. LanguageTool a produit 1 550 signalements, dont 1 412 orthographiques liés en grande partie aux noms propres ; les autres ont été examinés et quatre corrections supplémentaires appliquées. La compilation complète a réussi (2 758 pages) et le rendu concorde bloc par bloc avec le Markdown : 845 blocs, aucune séparation autonome et 322 paires de guillemets équilibrées. SHA-256 du corps : `101e151e0b8cb7be953233277be5b5b37dbad73d026da19feac3a1276d52f202`.


## Numéro 1231 : première vérification achevée

Le corps original `OEBPS/Text/index_split_050.xhtml` (SHA-256 `9572ff0fcc43421fff7a3091b50e1427e56772a10e131c164eef0a2dc27afc04`) comporte 957 paragraphes non vides, y compris la liste des personnages dans un tableau. Les indices 0 à 956 ont été examinés en comparaison avec le français ; plus de 460 corrections ciblées ont été préparées. Aucun paragraphe allemand ne reste sans correspondant, et l’original ne comporte pas de séparateur autonome. LanguageTool a produit 1 625 signalements, dont 1 425 orthographiques liés en grande partie aux noms propres ; les autres ont été examinés et quatre corrections supplémentaires appliquées. La compilation complète a réussi (2 758 pages) et le rendu concorde bloc par bloc avec le Markdown : 958 blocs, aucune séparation autonome et 574 paires de guillemets équilibrées. SHA-256 du corps : `2bceaec3914d8fbc453193c9c7858a28dc2ac37c9af5728267abf330aec9b6a8`.


## Numéro 1232 : première vérification achevée

Le corps original `OEBPS/Text/index_split_052.xhtml` (SHA-256 `a45e7bb569e129b2219eebfff26c5d04fe65983d046fb3c8a96e2ae058504b8b`) contient 935 éléments `p`, dont 868 non vides. Les indices 0 à 867 ont été examinés en comparaison avec le français ; 330 corrections ciblées ont été appliquées, ainsi que des harmonisations de termes et de guillemets. Les 26 séparations de scènes ont été rétablies. Aucun texte ne subsiste hors paragraphe dans le corps XHTML. LanguageTool a produit 1 372 signalements, dont 1 303 orthographiques largement liés aux noms et termes de la série ; les autres ont été examinés. La compilation complète a réussi (2 758 pages) et les 868 blocs du rendu correspondent au Markdown, avec 26 séparations et 672 paires de guillemets équilibrées. SHA-256 du corps : `924987b201251d838b9145198c1f81e4130229c43ab18a03c7ca63996a261ff3`. À l’indice 611, la source écrit « verreisen » (partir en voyage) dans une menace de gel ; le texte français retient le sens vraisemblable « congeler », à confirmer sur une autre édition lors du contrôle de fidélité.


## Numéro 1233 : première vérification achevée

Le corps original `OEBPS/Text/index_split_054.xhtml` (SHA-256 `8c19d733f6b5469a188b1820631560a0c90154e354de31f140e68064937caef0`) contient 893 éléments `p`, dont 820 non vides. Les indices 0 à 948 ont été examinés en comparaison avec le français ; 262 corrections ciblées ont été appliquées, ainsi que des harmonisations de termes et de guillemets. Les 29 séparations de scènes ont été rétablies et un paragraphe coupé au milieu d’une phrase a été réuni. Aucun texte ne subsiste hors paragraphe dans le corps XHTML. LanguageTool a produit 1 383 signalements, dont 1 301 orthographiques largement liés aux noms et termes de la série ; les autres ont été examinés. La compilation complète a réussi (2 758 pages) et les 820 blocs du rendu correspondent au Markdown, avec 29 séparations et 564 paires de guillemets équilibrées. SHA-256 du corps : `5e9bc9db8bd14edc9abe347385470bc2f23ec9567e44df4c9991f88bdcdf63a3`.


## Numéro 1234 : première vérification terminée

Le corps original `OEBPS/Text/index_split_056.xhtml` (SHA-256 `7ed4084ae0d05f0fd8cb4602257ce22d3f96de65d29a0f72c877b859011db42c`) comporte 814 paragraphes non vides, tous comparés à la traduction. La relecture a apporté 249 corrections ciblées, des harmonisations et le rétablissement de 15 séparations de scènes. Le surnom « Warner » a été traduit par « l’Avertisseur » et les empreintes psychiques ont été traduites en français.

Dans la liste de personnages, la source écrit « Plaget » alors que le récit utilise « Piaget » ; cette dernière graphie a été retenue. À l’indice 277, « Waise » semble être une coquille pour « Weise » ; le sens retenu est « de cette façon ». Ces deux points restent à examiner lors de la vérification approfondie de fidélité.

Le contrôle LanguageTool a signalé 981 points, dont 827 orthographiques principalement liés aux noms propres ; les signalements pertinents ont été examinés sans appliquer de correction automatique. La compilation finale a réussi : 2 758 pages produites. Le rendu local correspond au texte Markdown bloc par bloc (815 blocs, 15 séparations), avec 415 paires de guillemets équilibrées ; SHA-256 du corps `ea7d89471ace86689af7447bc18db22d21a471e27b1a324293c22b43fc41a0e7`. La mise en ligne et son contrôle restent à effectuer.

## Numéro 1235 : première vérification terminée

Le corps original `OEBPS/Text/index_split_058.xhtml` (SHA-256 `6a4334808ef5d5bfb1e9e67181c1db8e8febe3eefde3c38bd094422f881f9f90`) comporte 1 147 paragraphes non vides, tous comparés à la traduction. Le contrôle de l'original n'a détecté aucun texte hors paragraphe ; le seul bloc français supplémentaire relevé par l'alignement est le titre « Résumé des épisodes précédents ». La relecture a apporté 252 corrections ciblées, cinq corrections linguistiques finales et le rétablissement de 25 séparations de scènes.

À l'indice 780, « Gas » a été compris comme une coquille pour « Gras », en accord avec le contexte ; ce point reste à examiner lors de la vérification de fidélité.

Le contrôle LanguageTool a signalé 1 189 points, dont 1 079 orthographiques principalement liés aux noms propres ; les signalements pertinents ont été examinés sans application automatique. La compilation finale a réussi : 2 758 pages produites. Le rendu local correspond au texte Markdown bloc par bloc (1 148 blocs, 25 séparations), avec 658 paires de guillemets équilibrées ; SHA-256 du corps `0d18a793a4e92d2a19130de437b68a2d509b94844c0c9f4ecdbabcc66cad6e76`. La mise en ligne et son contrôle restent à effectuer.

## Numéro 1236 : première vérification terminée

Le corps original `OEBPS/Text/index_split_060.xhtml` (SHA-256 `6fdf471edf6f9c816fd202081bd1ba5f7d74dfaa47ce8fcf8f300f26c7af1cdc`) comporte 949 paragraphes non vides, tous comparés à la traduction. Le contrôle de l'original n'a détecté aucun texte hors paragraphe ; le seul bloc français supplémentaire relevé par l'alignement est le titre « Résumé des épisodes précédents ». La relecture a apporté 194 corrections ciblées, huit corrections linguistiques et de ponctuation finales, et le rétablissement de 13 séparations de scènes. Un paragraphe coupé au milieu d'une phrase a été réuni.

À l'indice 774, la formule allemande « Geht euch nach! » a été interprétée à la lumière du contexte comme une invitation à suivre son reflet ; ce point reste à revoir lors de la vérification de fidélité.

Le contrôle LanguageTool a signalé 1 446 points, dont 1 317 orthographiques principalement liés aux noms propres ; les signalements pertinents ont été examinés sans application automatique. La compilation finale a réussi : 2 758 pages produites. Le rendu local correspond au texte Markdown bloc par bloc (948 blocs, 13 séparations), avec 634 paires de guillemets équilibrées ; SHA-256 du corps `87e40f4747d2e58d8f76e2bebb96e6729699b8a4b2a84fa41cc2f1000e4dc9ee`. La mise en ligne et son contrôle restent à effectuer.

## Numéro 1237 : première vérification terminée

Le corps original `OEBPS/Text/index_split_062.xhtml` (SHA-256 `fe9e3a510edc4c56e161a7be54b32ec35c2296a6a067cc6034b3d4fa69e95106`) comporte 930 paragraphes non vides. Les indices 0 à 929 ont été comparés à la traduction : 159 corrections ciblées et 12 séparations de scènes ont été préparées. À l’indice 722, « Meidet euch » a été interprété comme une coquille pour « Meldet euch », cohérente avec la réponse suivante ; ce point reste à revoir lors de la vérification de fidélité. Six corrections supplémentaires ont été apportées après examen des signalements de LanguageTool (1 600, dont 1 391 orthographiques souvent liés aux noms propres) et les espacements des guillemets ont été harmonisés. Les 641 paires de guillemets sont équilibrées. La compilation des 2 758 pages a réussi ; les 930 blocs et 12 séparations du rendu local correspondent au texte source. SHA-256 du corps français : `37dff89f6c2c4d2f9489142e430ad3991cda2673ac583ac0d70c6ccde4a461a5`. La vérification approfondie de la fidélité reste à faire dans la seconde phase.


## Numéro 1238 : première vérification terminée

Le corps original `OEBPS/Text/index_split_064.xhtml` (SHA-256 `d117a9acdc93d74ef4759abb16ea61a551e454745ca2f0c785d94aa17b829295`) comporte 795 paragraphes non vides. Les indices 0 à 794 ont été comparés : 371 corrections ciblées et 11 séparations de scènes restaurées. À l’indice 455, la phrase allemande semble incomplète : le personnage silencieux sur le dos de Gluschuw-Nasvedbin a été identifié comme son symbiote d’après le contexte, point à revoir en phase de fidélité. Après examen des signalements de LanguageTool (1 149, dont 1 052 orthographiques liés en grande partie aux noms propres), les harmonisations terminologiques (« Pays Cybernétique », « modules cybernétiques »), l’espacement des guillemets et quatre corrections de français finales ont été appliqués. Les 481 paires de guillemets sont équilibrées. La compilation des 2 758 pages a réussi ; les 796 blocs et 11 séparations du rendu local correspondent au texte source. SHA-256 du corps français : `1be1e8647f261b7b738f78f4096ef31fb463a600bf501ed1eb2041e20e3e23fd`. La vérification approfondie de la fidélité reste à faire dans la seconde phase.


## Numéro 1239 : première vérification terminée

Le corps original `OEBPS/Text/index_split_068.xhtml` (SHA-256 `7d9b00f12ad1150995e436eab4adb91b0fbe3665a45c3912b74544ae7b3b52f9`) contient 868 éléments `p`, dont 824 non vides, et aucun texte non blanc hors paragraphe. Les indices 0 à 823 ont été comparés à la traduction, avec rétablissement des 10 séparations de scènes, remplacement des guillemets droits, suppression de contresens (notamment le nom propre « Schatzen » traduit par « trésors », « Starsenmauer » par « Mur des Étoiles », « Lichtebene » par « Planète Lumineuse ») et harmonisation terminologique (« Pays Cybernétique », « plaine lumineuse », « Neutrum », « Technotors », « cybernètes », « siège oscillant », « dispensateurs de dimensions », « RZI »). Plusieurs coquilles ou variantes présentes dans l’original consulté ont été relevées pour la vérification de fidélité : « Befehl der Ruhelosigkeit » (indice 156, compris comme l’ordre d’immobilité), « Calt » pour « galt » (indice 269), « vorn » pour « vom » (indice 313), « geespert » (indice 503), « Ein einzelnen » (indice 714), « Jetzt sind wird » (indice 721), ainsi que « Lord Gayeaux » à l’indice 263 (contre « Lord Gaveaux » aux indices 651, 740 et 782), conservé en l’état. LanguageTool 6.9-SNAPSHOT a produit 1 282 signalements, dont 1 216 orthographiques principalement liés aux noms propres ; l’examen des 66 autres signalements et des mots isolés a conduit à neuf corrections finales. Les 560 paires de guillemets sont équilibrées. La compilation des 2 758 pages a réussi et le rendu local concorde bloc par bloc avec le Markdown (825 blocs, 10 séparations, 0 différence). SHA-256 du corps français : `4e03454d8e8aacca0d76ad4678fa781499f2d06d427cb6dafd424bd96333a306`. La vérification approfondie de la fidélité reste à mener dans la seconde phase.


## Numéro 1240 : première vérification terminée

Le corps original `OEBPS/Text/index_split_070.xhtml` (SHA-256 `feeeefd72aadbede556cfc6b54a74cf840c6902cbbaad79c85f0e7b80e9dcc69`) contient 969 éléments `p`, dont 927 non vides, et aucun texte non blanc hors paragraphe. Les indices 0 à 926 ont été comparés à la traduction, avec rétablissement des 8 séparations de scènes, remplacement des guillemets droits, suppression de résidus allemands et de contresens (notamment `Calt` pris pour un personnage au lieu de « galt », « fit disparaître » corrigé en « fit apparaître », « vainqueurs des Jaschemen » en « sur les Jaschemen », « modèle à deux canons » en « être aux deux bouches ») et harmonisation terminologique (« Pays Cybernétique », « plaine lumineuse », « Solitaire des Profondeurs », « Neutrum », « Technotors », « cybernètes », « Pays des Profondeurs », « Ratanes », « Orbiteurs », « Omores », « Tente Grise »). Plusieurs coquilles ou variantes présentes dans l’original consulté ont été relevées pour la vérification de fidélité : « Calt » pour « galt » (indices 26, 314, 536, 625 et 791), « Chal » pour « Bhal » (indices 615 et 617, conservé en l’état), « Myrz-3 » pour « Myrz-2 » (indice 167), « Der Ubehauptete » (indice 206), « U141 » (indice 231), « elften ersten Verband » (indice 243), « Zwei Jage » (indice 256), « Wahrheitshochrechungen » (indice 366), « eisen Plan » (indice 379), « Jen Sallk » (indice 411, corrigé en « Jen Salik »), « verwandelte sichln » (indice 450), « Grauen Heerschären » (indice 534), « Evteriin » / « Evterlin » (indices 560–576), « Lord Mhutans » (indice 614), « Gaset » et « Bund Qbiologische » (indice 641), « überfeinem » (indice 718), « übet » pour « über » (indice 734), « vorn Grau » pour « vom Grau » (indice 813), « Die jnoch » (indice 823), « die Beste » pour « die Reste » (indice 826) et « griff der Hauch die Tiefe mich an » (indice 855). LanguageTool 6.9-SNAPSHOT a produit 1 081 signalements, dont 991 orthographiques principalement liés aux noms propres ; l’examen des 90 autres signalements et des occurrences orthographiques isolées a conduit à dix-sept corrections finales. Les 413 paires de guillemets sont équilibrées (profondeur 0 à 2, dont deux citations imbriquées). La compilation des 2 758 pages a réussi et le rendu local concorde bloc par bloc avec le Markdown (928 blocs, 8 séparations, 0 différence). SHA-256 du corps français : `088697615ca6dc3898375cf1ec976ceb3d6eb9eb0c6123c5c93297aca68f368b`. La vérification approfondie de la fidélité reste à mener dans la seconde phase.


## Numéro 1241 : première vérification terminée

Le corps original `OEBPS/Text/index_split_072.xhtml` (SHA-256 `ceded522adb642cf12570ce167e1398619a94e43fb2583487a2bbc355f0f45a1`) comporte 950 paragraphes non vides. Les indices 0 à 949 ont été comparés, avec 280 corrections et une harmonisation des Chevaucheurs de tempête ciblées. Vingt-deux séparations de scènes ont été restaurées et contrôlées. L’original contient 1 021 éléments de paragraphe, dont 950 non vides, sans texte hors paragraphe ; le seul bloc supplémentaire de l’alignement est le titre « Résumé des épisodes précédents ». Le pseudonyme Avertisseur a été harmonisé dans le corps du texte. LanguageTool a produit 1 173 signalements, dont 1 060 orthographiques surtout liés aux noms propres ; après examen des autres signalements et des mots isolés, onze corrections finales et une harmonisation du prénom Celeste ont été apportées. Les 755 paires de guillemets sont équilibrées. La compilation des 2 758 pages a réussi ; le rendu local correspond bloc par bloc au Markdown (946 blocs, 22 séparations). SHA-256 du corps français : `bc19cd7096a552989e56caddcc605ddfb0daacce9818ac19016182f6278f990e`. La vérification approfondie de fidélité relève de la seconde phase. À l’indice 851, « Bedron » a été harmonisé avec le nom Bederon utilisé dans le reste du texte. À l’indice 506, « Taras Popka » a été harmonisé avec « Taras Pooka », nom du même personnage dans le contexte. À l’indice 213, un astérisque de l’original coupe une phrase en plein milieu : la phrase a été réunie sans séparation de scène.


## Numéro 1242 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_074.xhtml` (SHA-256 `b81a3ee77983103ea5e684a882b098e455c86594561995b2bcc083d31ce95cb3`) comporte 954 paragraphes non vides. Les indices 0 à 953 ont été comparés : 238 corrections ciblées, puis la désignation de l’Avertisseur a été harmonisée et 9 séparations de scènes rétablies. À l’indice 121, l’original indique l’année 438 NGZ alors que l’introduction indique 428 NGZ : la date est conservée et ce point est à revoir lors de la vérification de fidélité. Le nom « Maratinares » de l’original a été harmonisé avec Maranitares, utilisé dans les autres épisodes. Les 1 005 éléments `p` comprennent 954 paragraphes non vides et aucun texte non blanc ne se trouve hors de ces paragraphes. Les neuf séparateurs allemands correspondent aux neuf séparations rétablies ; seul le titre ajouté « Résumé des épisodes précédents » ne provient pas d’un paragraphe allemand. LanguageTool local a produit 1 039 signalements sur le corps de SHA-256 `78d83b2240f11cce680cfbdee2d484397062500b134ea5716c1e8cf0697c50c0` : 927 orthographiques, surtout des noms et termes fictifs, et 112 autres ; ils ont été triés et huit corrections supplémentaires apportées. Le résultat est conservé dans `pr-languagetool-20261127/1242.json` du dossier temporaire local. Les guillemets sont équilibrés (740 paires), sans fermeture isolée ni imbrication. La compilation locale a réussi (2 758 pages) ; les 955 blocs du rendu correspondent au Markdown, avec neuf séparateurs. SHA-256 du corps final : `fd71526a3f75f1942532e0cc143d3dc753c6fcab93bfe72461cb4a50f72c5bdd`. Cette première phase ne garantit pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener.


## Numéro 1243 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_076.xhtml` (SHA-256 `56e2d75fc3eeb2f4ba25489d18be291af16f817da6f5c0a32cb7e96175510116`) comporte 945 paragraphes non vides. Les indices 0 à 944 ont été comparés et de nombreuses corrections préparées. Neuf séparateurs de scènes ont été rétablis ; à l’indice 335, un séparateur dans l’original coupe une phrase et celle-ci a été réunifiée en français. À l’indice 136, le nom « Vührb » de l’original a été harmonisé avec Vlihn, utilisé dans les autres passages. À l’indice 171, « Cammuvvel » apparaît alors que la graphie majoritaire est Cammuwel : cette dernière est conservée. À l’indice 697, la source mentionne « Camus et Vlihn » comme deux personnes, alors que Camus Vlihn et Baila sont les deux interlocuteurs ; « Camus et Baila » est retenu comme correction probable, à revoir en fidélité. Le XHTML comporte 994 éléments `p`, dont 945 non vides et aucun texte non blanc hors paragraphe. Seul le titre ajouté « Résumé des épisodes précédents » ne provient pas d’un paragraphe original. LanguageTool local a produit 1 273 signalements sur le corps de SHA-256 `90230880802fa270b5b597092895c14e52703b3a1653a1d480e38f98144e9584` : 1 167 orthographiques, surtout des noms et termes fictifs, et 106 autres ; les listes ont été triées et douze corrections supplémentaires apportées. Le résultat est conservé dans `pr-languagetool-20261127/1243.json` du dossier temporaire local. La compilation locale a réussi (2 758 pages) ; les 945 blocs du rendu correspondent au Markdown, avec neuf séparateurs. Les 550 paires de guillemets sont équilibrées sans imbrication ni fermeture isolée. SHA-256 du corps final : `908d9ff8761d2b7e67c651ba2f36e2558ef5f3ca5f8e928d73559c72e12f82d2`. Cette première phase ne garantit pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener.


## Numéro 1244 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_078.xhtml` (SHA-256 `137556b887d993e986658141e3d66db2193621701ced1425b941b6aaf55ba8a5`) comporte 703 paragraphes non vides. Les indices 0 à 702 ont été comparés et de nombreuses corrections préparées. Vingt-trois séparateurs de scènes ont été rétablis. Plusieurs paragraphes remplacés par des répétitions sans rapport ont été retraduits depuis l’original, notamment aux indices 195, 216, 251 à 254, 267 et 269 à 270, puis 373 à 376 ; des questions, repères et détails manquants ont aussi été rétablis. L’original contient des graphies probablement erronées, dont « Fredb » pour Fredo et « Knickte » pour une indication d’acquiescement (indices 157 et 159) : les lectures contextuelles sont retenues. À l’indice 472, une proposition sur l’un des trois enfants est corrompue dans le texte allemand extrait ; elle ne peut être reconstituée avec certitude et a été signalée sans invention. Le XHTML comporte 764 éléments `p`, dont 703 non vides, sans texte non blanc hors paragraphe. Les doublons et un ajout sans correspondant ont été retirés. Les 452 paires de guillemets sont équilibrées sans imbrication ni fermeture isolée. LanguageTool local a produit 1 487 signalements sur le corps de SHA-256 `c424e187251dc088be891a4abbff624c5b97c4f045bf7787528f242cc69ac9b3` : 1 307 orthographiques, surtout des noms et termes fictifs, et 180 autres ; les listes ont été triées et les erreurs utiles corrigées. Le résultat est conservé dans `pr-languagetool-20261127/1244.json` du dossier temporaire local. La compilation locale a réussi (2 758 pages) ; les 703 blocs du rendu correspondent au Markdown, avec 23 séparateurs. SHA-256 du corps final : `8487f45c6840feeb0eb416f4f562285ffd0b5e5baf4f7a4c7995ce1bd9de949b`. Cette première phase ne garantit pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener.


## Numéro 1245 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_080.xhtml` (SHA-256 `9a85ba2f216b5b013d3ea30c6f40f7e4dd84f108a5ac14256f19c288cd2df392`) comporte 708 paragraphes non vides. Les indices 0 à 707 ont été comparés et corrigés ; les 26 séparateurs de scènes ont été rétablis. Le XHTML comporte 779 éléments `p`, dont 708 non vides et aucun texte non blanc hors paragraphe. Aucun paragraphe français supplémentaire sans correspondant n’a été relevé, hormis le titre ajouté du résumé. À l’indice 121, « Fredp » est lu comme Fredo. À l’indice 281, « Nachors » semble désigner Nannor selon le contexte : cette correction probable devra être revue lors du contrôle de fidélité. À l’indice 665, le texte original passe de Kazzenkatt à « il » pour l’appel d’Ordoban sans expliciter ce changement de sujet : passage à revoir en fidélité. LanguageTool local a produit 1 344 signalements sur le corps de SHA-256 `eb7c3c43736f80ba39b5367fb09840cfc9b7cc9468249a0fdb7acb4430a2532e` : 1 250 orthographiques, surtout des noms et termes fictifs, et 94 autres ; les listes ont été triées, les erreurs utiles corrigées et des restes allemands repérés traduits. Le résultat est conservé dans `pr-languagetool-20261127/1245.json` du dossier temporaire local. La compilation locale a réussi (2 758 pages) ; les 704 blocs du rendu correspondent au Markdown, avec 26 séparateurs. Les 414 paires de guillemets sont équilibrées sans imbrication ni fermeture isolée. SHA-256 du corps final : `f9f64a0a64381ef224c11415a95da253555a3ed72c7a4d9b6fe217454446818e`. Cette première phase ne garantit pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener.


## Numéro 1246 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_082.xhtml` (SHA-256 `0d898b4dfd9cd3d04e129bda51eda22ac5244ed1021a6c7ad21ad1a9fc5faabe`) comporte 844 paragraphes non vides. Les indices 0 à 843 ont été comparés et corrigés ; les deux séparateurs de scènes ont été rétablis. Aucun paragraphe français supplémentaire sans correspondant n’a été relevé, hormis le titre ajouté du résumé. Le XHTML comporte 871 éléments `p`, sans texte non blanc hors paragraphe. À l’indice 187, la graphie source « Kleinmann » est harmonisée avec Kleimann ; à l’indice 231, le sens de « taub » appliqué aux noix reste à examiner lors du contrôle de fidélité. À l’indice 475, la source indique « Lima » parmi les astres du système solaire : « Luna » est retenu comme correction probable, à revoir en fidélité. LanguageTool local a produit 1 310 signalements sur le corps de SHA-256 `73ad3a80f112a29ca139779a5013631abc866cb92e8f03559388117ecf905511` : 1 165 orthographiques, surtout des noms et termes fictifs, et 145 autres ; les listes ont été triées et les erreurs utiles corrigées. Le résultat est conservé dans `pr-languagetool-20261127/1246.json` du dossier temporaire local. La compilation locale a réussi (2 758 pages) ; les 845 blocs du rendu correspondent au Markdown, avec deux séparateurs. Les 441 paires de guillemets sont équilibrées sans imbrication ni fermeture isolée. SHA-256 du corps final : `f97de7ab7979cdcaf6e704f9b0c53c75d2e2bb87406ed6ae8746f679faf44a13`. Cette première phase ne garantit pas l’absence de toute erreur ; la vérification approfondie de fidélité reste à mener.


## Numéro 1247 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_084.xhtml` (SHA-256 `d3afd49824759a2b23e60dfce6ee776636f5d509c03e2bc577e8b3022d5d9460`) comporte 1 196 paragraphes non vides. Les indices 0 à 1195 ont été comparés et corrigés. Aucun paragraphe français supplémentaire sans correspondant n’a été relevé, hormis le titre ajouté du résumé. Le XHTML comporte 1 217 éléments `p`, sans texte non blanc hors paragraphe ; aucun séparateur de scène `*` n’a été relevé. À l’indice 49, « Clip » est harmonisé avec Clio, selon les autres occurrences ; à l’indice 213, « Grauenfluß » est lu comme l’Influence grise selon le contexte. À l’indice 1090, « Bonsin » est interprété comme Twirl d’après le contexte ; à l’indice 1134, « Clip » est également harmonisé avec Clio. Ces lectures probables sont à revoir en fidélité. LanguageTool local a produit 761 signalements sur le corps de SHA-256 `338bebaed225def5b02ef87e7b3507f732e07360da8b4cd537c4bdab132965c8` : 619 orthographiques, surtout des noms et termes fictifs, et 142 autres ; les listes ont été triées et les erreurs utiles corrigées. Le résultat est conservé dans `pr-languagetool-20261127/1247.json` du dossier temporaire local. La compilation a produit 2 758 pages ; les 1 187 blocs du rendu local correspondent au texte vérifié, sans séparateur de scène. Les 739 paires de guillemets sont équilibrées. SHA-256 du corps final : `b40a6d3183a9125eeafef056e1724ef4106f2287fb9ba1402a530b03bab0f6de`. La vérification approfondie de fidélité reste une étape distincte.

## Numéro 1248 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_086.xhtml` (SHA-256 `1961940828568ecb8ed1d20744f44450457b4777c616fa62748391948f4dc635`) comporte 933 paragraphes non vides et 975 éléments `p`, sans texte non blanc hors paragraphe. Les indices 0 à 932 ont été comparés et corrigés ; les sept séparateurs de scène ont été rétablis. Aux indices 149–150, le texte original attribue deux répliques successives à Calt malgré une alternance possible avec Caglamas : attribution conservée et à revoir lors de la vérification de fidélité.

Au paragraphe 510, le terme original « Terminatoren » a été harmonisé avec les Exterminateurs présents dans le contexte ; à vérifier lors de la passe de fidélité. Le terme fictif « boogen », expliqué comme intraduisible dans le récit, est conservé.

Au paragraphe 685, la formulation originale « nach dem Abschluß ihrer Gondel » semble corrompue ; le sens précis de cet événement reste à vérifier. Au paragraphe 629, « Driss » est conservé comme juron dialectal parce que le dialogue joue sur sa ressemblance avec le nom Tress.

Au paragraphe 833, « Laren » dans l’original est lu comme Larch, identifié par la description et le contexte ; à vérifier en fidélité.

LanguageTool local : 1 101 signalements sur le corps de SHA-256 `5d456a296e99a99b2e52de47885894731527a79b2ebcf38c9c6782aca5258f10` ; 958 orthographiques, surtout des noms et termes fictifs, et 143 autres. Les résultats ont été triés et les erreurs utiles corrigées. Le résultat est conservé dans `pr-languagetool-20261127/1248.json` du dossier temporaire local.

La compilation a produit 2 758 pages ; les 933 blocs du rendu local correspondent au texte corrigé, avec sept séparateurs de scène. Les 680 paires de guillemets sont équilibrées. SHA-256 du corps final : `07ec7bca9a0976b66043ec7ea1e03d2134c3cb399ac4674600e6b9f7bbb1ffcf`. La vérification approfondie de fidélité reste une étape distincte.

## Numéro 1249 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_090.xhtml` (SHA-256 `085bf729c269cb663cc2a7127eed2d235e33bb9a3b53a9222cf3c6a06886aefd`) comporte 864 paragraphes non vides et 916 éléments `p`. Les indices 0 à 863 ont été comparés et corrigés ; onze séparateurs de scène ont été rétablis.

LanguageTool local : 1 208 signalements sur le corps de SHA-256 `bfd95ddef80737f5b269bef9cf3b539c2ea4f3065f08c13e7d42cc2f26d92d8d` ; 1 072 orthographiques, surtout des noms et termes fictifs, et 136 autres. Les résultats ont été triés et les erreurs utiles corrigées. Le résultat est conservé dans `pr-languagetool-20261127/1249.json` du dossier temporaire local.

La compilation a produit 2 758 pages ; les 865 blocs du rendu local correspondent au texte corrigé, avec onze séparateurs de scène. Les 652 paires de guillemets sont équilibrées. SHA-256 du corps final : `d08eef73be4da4e77be92f7bdb27ae2f708cc505370c67c3b38a2abc06283940`. La vérification approfondie de fidélité reste une étape distincte.

## Numéro 1250 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_092.xhtml` (SHA-256 `6fda5344dfad5a7aeb301711cb49a22479c1593bb0fc856c0989ff8705ab339d`) comporte 776 paragraphes non vides et 808 éléments `p`. Les indices 0 à 938 ont été comparés et corrigés. À l’indice 111, l’unité manque dans le texte original après « 2,8 millions » ; la traduction existante indique des années-lumière, lecture à vérifier en fidélité.

LanguageTool local : 1 159 signalements sur le corps de SHA-256 `e5204971f561ed9ef60718b86240f12f506040c7e3242be46290a8b61c504544` ; 1 010 orthographiques, surtout des noms et termes fictifs, et 149 autres. Les résultats ont été triés et les erreurs utiles corrigées. Le résultat est conservé dans `pr-languagetool-20261127/1250.json` du dossier temporaire local.

La compilation a produit 2 758 pages ; les 777 blocs du rendu local correspondent au texte corrigé. Aucun séparateur de scène n’est présent dans l’original ; les 228 paires de guillemets sont équilibrées. SHA-256 du corps final : `eb97dc70adaa65d4a9c91ee463b70ce53ecb7cbc36f58c90472a329bd65741bc`. La vérification approfondie de fidélité reste une étape distincte.

## Numéro 1251 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_094.xhtml` (SHA-256 `b88bde4adcf36cfb5af043a1433a6b784337960f43c0a748acb9fe121e6d9545`) comporte 947 paragraphes non vides et 1 008 éléments `p`. Les indices 0 à 946 ont été comparés et corrigés ; le titre manquant et quinze séparateurs de scène ont été rétablis. Le XHTML ne comporte aucun texte hors paragraphe. L’alignement ne relève aucun paragraphe allemand manquant hormis les titres et séparateurs rétablis ; le seul ajout français est le titre du résumé. LanguageTool local a produit 1 350 signalements, dont 1 250 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `e336fb766be352b4b2f3c80a1aa0ee1cc76d3c3584c2df259828f50ae3290923` ; le rapport est conservé dans le dossier temporaire `pr-languagetool-20261127/1251.json`. Les signalements ont été examinés et plusieurs erreurs corrigées. Les 564 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 942 blocs du rendu local correspondent au Markdown, avec quinze séparateurs de scène. SHA-256 du corps final : `9c62048dd1e29ecde32ea4bfa324b76ce31c2cf8676e2a5d78025c2135d99360`. La vérification approfondie de fidélité reste une seconde étape. Une coquille découverte dans le 1244 après publication a également été corrigée ; son rendu local a été vérifié (703 blocs, 23 séparateurs), avec un nouveau SHA-256 du corps `be0a4fc5f5b2534ef3559494dce41f4f1b531b0a484146b9d203961401d2cce4`. La correction sera incluse dans cette mise en ligne.


## Numéro 1252 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_096.xhtml` (SHA-256 `75d045e22297f40194e1e9442baa744249ec62aed12587af56a82be561be9132`) comporte 640 paragraphes non vides. Les indices 0 à 639 ont été comparés et corrigés ; les dix-huit séparateurs de scènes ont été rétablis. Le XHTML comporte 704 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 456 signalements, dont 1 326 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `acc017b8d1206a85861482cb114f363b3139a3ae2aa75f19a4ca5fc54e9e37b8` ; le rapport est conservé dans `pr-languagetool-20261127/1252.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 573 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 641 blocs du rendu local correspondent au Markdown, avec dix-huit séparateurs de scène. SHA-256 du corps final : `fc91fcc27ab7ed7a47daa4d8f74a6d0c7565dd34a91643ba9c084a903889d72b`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1250-1254/1252.json`.


## Numéro 1253 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_098.xhtml` (SHA-256 `fb938b9d4a6262ef1b867291f51c3b042654c6661c7ba3ebe4067b46c4662b41`) comporte 493 paragraphes non vides. Les indices 0 à 492 ont été comparés et corrigés ; les vingt-quatre séparateurs de scènes ont été rétablis. Le XHTML comporte 559 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 747 signalements, dont 642 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `a46cce9e3204f7527292eec4a99ae85e01149f2c59f6aa46a660746252868917` ; le rapport est conservé dans `pr-languagetool-20261127/1253.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 423 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 495 blocs du rendu local correspondent au Markdown, avec vingt-quatre séparateurs de scène. SHA-256 du corps final : `836eda3e0da0e847287a32ca124e853d3626dddb8bea8b9cc42d489d0cc245da`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1250-1254/1253.json`.


## Numéro 1254 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_100.xhtml` (SHA-256 `bfa0fb933c1d94adb1a0d865269241ff96584c0191c68dd306be5f6738a83e12`) comporte 501 paragraphes non vides. Les indices 0 à 500 ont été comparés et corrigés. Seize séparateurs de scènes ont été rétablis ; le signe à l’indice 106 coupait une phrase au milieu et la phrase française a été réunie. Le XHTML comporte 549 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 818 signalements, dont 729 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `a9e9c5ca2dc89eef7098d281ca8595a403fd348b944e3f3fcd039385b54f0c9a` ; le rapport est conservé dans `pr-languagetool-20261127/1254.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 431 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 500 blocs du rendu local correspondent au Markdown, avec seize séparateurs de scène. SHA-256 du corps final : `319d5efc35ae3ec994c519422191e8be978ae95c3fae1264f02ec72a9770ae06`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1250-1254/1254.json`.


## Numéro 1255 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_102.xhtml` (SHA-256 `162bd70b0069a0cc611aae65e49c236e195fba0c1adbcf691823f62d7d74fed0`) comporte 539 paragraphes non vides. Les indices 0 à 538 ont été comparés et corrigés ; dix séparateurs de scènes ont été rétablis et un titre de chapitre a été séparé du texte. Le XHTML comporte 584 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 039 signalements, dont 969 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `a373e04fb32cd53657f8345afe3b50b4dd83a8a8cf022523e207c0eaf14da1b9` ; le rapport est conservé dans `pr-languagetool-20261127/1255.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 525 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 542 blocs du rendu local correspondent au Markdown, avec dix séparateurs de scène. SHA-256 du corps final : `470d0f06e10556b23b047d947912e1afb9d317783d4a8f7c760e879bed3aebe9`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1255-1259/1255.json`.


## Numéro 1256 : première phase vérifiée

Le corps original `OEBPS/Text/index_split_104.xhtml` (SHA-256 `4a03098fa0977fdbc745499d3c6e8dbe57b76a738dbb85c07ac89d12fa440761`) comporte 693 paragraphes non vides. Les indices 0 à 692 ont été comparés et corrigés ; cinq séparateurs de scènes ont été rétablis et un titre de chapitre a été séparé du texte. Le XHTML comporte 725 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 333 signalements, dont 1 231 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `092820e2d3c8c5fe3a5f2227f976f7d6ff7e6766db45d224b04b1e05fc7ec1b6` ; le rapport est conservé dans `pr-languagetool-20261127/1256.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 570 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 696 blocs du rendu local correspondent au Markdown, avec cinq séparateurs de scène. SHA-256 du corps final : `47a60832fc6e1983e31b35358c2206c2446f976c74d58bddcba0cb57047a57f2`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1255-1259/1256.json`.


## Numéro 1257 : première vérification terminée

Le corps original `OEBPS/Text/index_split_106.xhtml` (SHA-256 `40a859eba2b25deff8dbd887616bd5f0f897d095d7362ffda6cf3fefa3e31891`) comporte 1 192 paragraphes non vides. Les indices 0 à 1 191 ont été comparés et corrigés ; treize séparateurs de scènes ont été rétablis. Les signes aux indices 383, 465, 481, 510, 607 et 803 interrompent des mots ou une phrase dans la source : les phrases françaises ont été réunies. Le XHTML comporte 1 253 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. La source mentionne à un endroit 5 000 et 6 000 ans : cette incohérence originale est conservée pour la vérification ultérieure de fidélité. LanguageTool local a produit 1 401 signalements, dont 1 295 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `0281c02358967a78acbc81677af2844a4efd34c6347e864239e1bd85a7e59b5c` ; le rapport se trouve dans `pr-languagetool-20261127/1257.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 998 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 1 183 blocs du rendu local correspondent au Markdown, avec treize séparateurs de scène. SHA-256 du corps final : `bd2a7a36a08e18fe476b428d24bd6b3e02f36cd0f0b17b89b59a8e01775ada28`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1255-1259/1257.json`.


## Numéro 1258 : première vérification terminée

Le corps original `OEBPS/Text/index_split_108.xhtml` (SHA-256 `f45da7cdbb9455a024efd32971bd9776c9dc82080dcfb5849e11baa972093ed1`) comporte 1 005 paragraphes non vides. Les indices 0 à 1 004 ont été comparés et corrigés ; treize séparateurs de scènes ont été rétablis. La fréquence donnée à l’indice 350 est incohérente avec la longueur d’onde dans la source ; elle est conservée pour examen ultérieur. Le XHTML comporte 1 058 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 335 signalements, dont 1 235 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `a6b2d5d0de2eb27b3af375113e69f3eb4e7dcdba494d517513b59c3e7393de0e` ; le rapport se trouve dans `pr-languagetool-20261127/1258.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 931 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 1 005 blocs du rendu local correspondent au Markdown, avec treize séparateurs de scène. SHA-256 du corps final : `3f01f0a0f67473a6a566c926646682e3e9d422d99e3bf896d59c5b3cd7f4b7c2`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1255-1259/1258.json`.


## Numéro 1259 : première vérification terminée

Le corps original `OEBPS/Text/index_split_112.xhtml` (SHA-256 `60fb0ba203e5136cd2092c3105061c852449b7bfbcf8009608fe1e07064d55f8`) comporte 742 paragraphes non vides. Les indices 0 à 741 ont été comparés et corrigés ; seize séparateurs de scènes ont été rétablis. À l’indice 383, les rayons intérieur et extérieur annoncés dans la source sont incohérents ; les valeurs originales sont conservées et devront être examinées lors de la phase de fidélité. Le XHTML comporte 796 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 499 signalements, dont 1 396 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `02abf879baeb22e156d3994653013894c2a44ac986c74ca167fcf93adf8b0d79` ; le rapport se trouve dans `pr-languagetool-20261127/1259.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 756 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 743 blocs du rendu local correspondent au Markdown, avec seize séparateurs de scène. SHA-256 du corps final : `bcade906887bd0598db5dfb280287424f25a0c3f442cfe078995959d34f56b19`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1255-1259/1259.json`.


## Numéro 1260 : première vérification terminée

Le corps original `OEBPS/Text/index_split_114.xhtml` (SHA-256 `90d908c6a30a2ecec559b916e488b62ae19794236c0cab4ade597c3419172310`) comporte 912 paragraphes non vides. Les indices 0 à 911 ont été comparés et corrigés ; six séparateurs de scènes ont été rétablis. Le signe à l’indice 29 coupe une phrase de la source, réunie en français. Deux titres de chapitre ont été séparés du texte. Le XHTML comporte 947 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 854 signalements, dont 750 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `0a7c448e292c078552e9e4240a0fc636d224b988660cd665d9a03cc01fdc21ea` ; le rapport se trouve dans `pr-languagetool-20261127/1260.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 738 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 915 blocs du rendu local correspondent au Markdown, avec six séparateurs de scène. SHA-256 du corps final : `174e7f0e411072cd85a4433134b84c5371d34b0f15b9adb7d9e290486507cbc9`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1260-1264/1260.json`.


## Numéro 1261 : première vérification terminée

Le corps original `OEBPS/Text/index_split_116.xhtml` (SHA-256 `4a83f0905c50f47ab44cd8cec154f038f98d0169e9330acc0550568cf8014f7b`) comporte 829 paragraphes non vides. Les indices 0 à 828 ont été comparés et corrigés ; dix-huit séparateurs de scènes ont été rétablis. Le signe à l’indice 659 coupe une phrase de la source, réunie en français. Le XHTML comporte 889 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 577 signalements, dont 1 456 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `f9faf5619745e565ff43ef64bbc42443d7c47200eda90afc9ab231e7145a2f8e` ; le rapport se trouve dans `pr-languagetool-20261127/1261.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 411 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 826 blocs du rendu local correspondent au Markdown, avec dix-huit séparateurs de scène. SHA-256 du corps final : `04d04f2e30a4d8fa18bf1c4b67846f73a94e9fea00bf782af2d0cbad0d3f249f`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1260-1264/1261.json`.


## Numéro 1262 : première vérification terminée

Le corps original `OEBPS/Text/index_split_118.xhtml` (SHA-256 `566be957c61846668ab72c87aa5c82546e05763337a22c32352a8c942e2a99bc`) comporte 841 paragraphes non vides. Les indices 0 à 840 ont été comparés et corrigés ; quatorze séparateurs de scènes ont été rétablis. Le XHTML comporte 890 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 571 signalements, dont 1 458 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `c08054d66bc82c395f99f8a9a883fd859d6b6183926020eca07c39dc77c6bc97` ; le rapport se trouve dans `pr-languagetool-20261127/1262.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 462 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 832 blocs du rendu local correspondent au Markdown, avec quatorze séparateurs de scène. SHA-256 du corps final : `16a2418f8483c95091ef58578b72a999946efbdc1800396d06d543d3fec1d295`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1260-1264/1262.json`.


## Numéro 1263 : première vérification terminée

Le corps original `OEBPS/Text/index_split_120.xhtml` (SHA-256 `12b786614ee8c57653608b2554bdde25dc58a80c1e87646c1d21deea1aa8ecf7`) comporte 1 007 paragraphes non vides. Les indices 0 à 1 006 ont été comparés et corrigés ; six séparateurs de scènes ont été rétablis. Le XHTML comporte 1 042 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. À l'indice 857, la vitesse indiquée par la source augmente de 0,18 à 0,7 fois celle de la lumière alors qu'elle devrait diminuer ; la valeur originale est conservée pour examen ultérieur. À l'indice 645, la mention de Cepor est également à examiner dans son contexte lors du contrôle de fidélité.

LanguageTool local a produit 1 614 signalements, dont 1 490 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `2a6a1f9952f63fa2066c1ce741cf13d1625a56bce42cdfe9920d846e2250c73d` ; le rapport se trouve dans `pr-languagetool-20261127/1263.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 743 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 1 008 blocs du rendu local correspondent au Markdown, avec six séparateurs de scène. SHA-256 du corps final : `2263f2d8ac6241491668cb2ce1a9052919709ed4319c753e950f2af9606ef8fd`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans le dossier temporaire `pr-align-1260-1264/1263.json`.


## Numéro 1264 : première vérification terminée

Le corps original `OEBPS/Text/index_split_122.xhtml` (SHA-256 `e1892ba74472c5f41dca10fc86e21749a3d34ee53dbb14a92f49eff5cbb243ec`) comporte 742 paragraphes non vides. Les indices 0 à 741 ont été comparés et corrigés ; deux séparateurs de scène ont été rétablis. Les signes aux indices 74, 290, 559 et 612 coupent une phrase ou un mot et les passages français ont été réunis. Le numéro 4 figure à l’intérieur d’une phrase de la source à l’indice 434 ; il a été replacé avant le changement de scène à l’indice 433, emplacement probable à vérifier si une autre édition devient accessible. Le XHTML comporte 778 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé.

LanguageTool local a produit 1 084 signalements, dont 1 017 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `96aed7a8eb8666e1f2d4d6b7ad9ed4e96173a407e988eec3f307340281a05a89` ; le rapport se trouve dans `pr-languagetool-20261127/1264.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 486 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 740 blocs du rendu local correspondent au Markdown, avec deux séparateurs de scène. SHA-256 du corps final : `95d9052274a3705eb9bfc2cfae72c44c28f494a72eb87c1a82bf066bc0f672fc`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1260-1264/1264.json` du dossier temporaire.


## Numéro 1265 : première vérification terminée

Le corps original `OEBPS/Text/index_split_124.xhtml` (SHA-256 `b3a2abf21983347d2643427e5b9e93eeb2859ae676e7b72baf799c7ed9e31237`) comporte 712 paragraphes non vides. Les indices 0 à 711 ont été comparés et corrigés ; le séparateur de scène à l’indice 420 a été rétabli. Le XHTML comporte 737 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 164 signalements, dont 1 071 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `a88837b62beb631d2a9a2d4b8acec5c835055d0b4370e58d3ad4f21e225ffd55` ; le rapport se trouve dans `pr-languagetool-20261127/1265.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 680 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 714 blocs du rendu local correspondent au Markdown, avec un séparateur de scène. SHA-256 du corps final : `5270c960c9124662b77c0d00781d1d466b28aa25b2cb2bcbbcf5ee57ca209bd7`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1265.json` du dossier temporaire.


## Numéro 1266 : première vérification terminée

Le corps original `OEBPS/Text/index_split_126.xhtml` (SHA-256 `0e3b8955e7d051173241120ebc3263809bf97b31fbd857e35474465afddc9057`) comporte 628 paragraphes non vides. Les indices 0 à 627 ont été comparés et corrigés ; les trois séparateurs de scène aux indices 80, 106 et 126 ont été rétablis. Le XHTML comporte 650 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. À l’indice 285, le rapport de 32 entre les efforts contredit la loi énoncée dans la source ; il est conservé pour examen ultérieur. À l’indice 127, « Pagath » est lu comme Nagath selon le contexte, à revoir en fidélité. LanguageTool local a produit 871 signalements, dont 782 orthographiques en majorité liés aux noms propres, sur le corps de SHA-256 `096f56ace11b014602e2e2943d67e527acfdeb22b536eb070dac106826f06492` ; le rapport se trouve dans `pr-languagetool-20261127/1266.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 518 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 629 blocs du rendu local correspondent au Markdown, avec trois séparateurs de scène. SHA-256 du corps final : `c51594fe7387eb36c4986236348bcbdcb2aba11cc3368e0093a7b3d71b020301`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1266.json` du dossier temporaire.

## Numéro 1267 : première vérification terminée

Le corps original `OEBPS/Text/index_split_128.xhtml` (SHA-256 `be9630a8227af175a4ab52b258b7ec1bff6070cd6e2b3db37f0606aa9e4a94d4`) comporte 532 paragraphes non vides. Les indices 0 à 531 ont été comparés et corrigés ; les titres des chapitres 1 à 6 sont identifiés. Le XHTML comporte 554 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. Un encadré documentaire interrompant le récit figure aux indices 242 à 246. Aux indices 53 et 58, la source décrit des couleurs de passage contradictoires, conservées pour examen ultérieur ; le « Urdala » du résumé à l’indice 14 a été harmonisé en Urdalan selon le récit. LanguageTool local a produit 1 035 signalements, dont 888 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `2248b20709604a830800c8e4f993887bc334c8734c50595a5a657dd49a83f07b` ; le rapport se trouve dans `pr-languagetool-20261127/1267.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 470 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 535 blocs du rendu local correspondent au Markdown, sans séparateur de scène dans la source. SHA-256 du corps final : `7d1f47e3079d93e69514b2d4195a51e869b0de5c775a6f960f0adf4a66958ded`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1267.json` du dossier temporaire.

## Numéro 1268 : première vérification terminée

Le corps original `OEBPS/Text/index_split_130.xhtml` (SHA-256 `1b000bcaebad0f15f5f793b8f05e4b77c5046c8185669e5e56856f6224ff9c6f`) comporte 952 paragraphes non vides. Les indices 0 à 951 ont été comparés et corrigés. Les onze séparateurs de scène ont été rétablis aux indices 148, 269, 312, 384, 408, 705, 726, 800, 836, 903 et 919. Le XHTML comporte 1 004 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. Le nom « Faico » dans la liste des personnages (indice 12) est « Falco » dans le récit ; la formulation source à l’indice 295 sur les vêtements et l’intelligence paraît contradictoire. À l’indice 729, le vaisseau de Volcayr compte dix sphères, contre neuf dans le numéro précédent. Ces points sont à revoir lors de la fidélité. LanguageTool local a produit 1 583 signalements, dont 1 430 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `bab17bceae9a66eb65dea227ec61901cb37e6cd30b2ef03b10e11173aa3b320f` ; le rapport se trouve dans `pr-languagetool-20261127/1268.json` du dossier temporaire. Les signalements ont été examinés et les erreurs utiles corrigées. Les 607 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 952 blocs du rendu local correspondent au Markdown, avec onze séparateurs de scène. SHA-256 du corps final : `da4629688cc3c621d685cb2482316ec3ce97d692ca1bc2f3561819ef497b8dc3`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1268.json` du dossier temporaire.

## Numéro 1269 : première vérification terminée

Le corps original `OEBPS/Text/index_split_134.xhtml` (SHA-256 `1cdab0ee3b6a3b8d3a430bb5dea0cd34e9e12cbf65a43494a7379fc17bf9ea6a`) comporte 945 paragraphes non vides. Les indices 0 à 944 ont été comparés et corrigés ; les 616 paires de guillemets sont équilibrées sans imbrication. Les onze séparateurs de scène ont été rétablis aux indices 70, 135, 250, 301, 425, 492, 610, 704, 770, 885 et 920. Aux indices 780 et 790, la profondeur est exprimée en mètres, alors que l’indice 629 donne près de 6 000 kilomètres ; incohérence source conservée pour vérification ultérieure. Le XHTML comporte 984 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 190 signalements, dont 887 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `42a650fa78eabbd30189b756209efd3cabee4c19ab7f0446d2ffd11cd45dffaa` ; les signalements ont été examinés et les erreurs utiles corrigées. Le rapport se trouve dans `pr-languagetool-20261127/1269.json` du dossier temporaire. La compilation a réussi (2 758 pages) ; les 946 blocs du rendu local correspondent au Markdown, avec onze séparateurs de scène. SHA-256 du corps final : `a784438c0e42b9a090d1fa44d92e60f86ec20828c7da6f64a2c828f01959ea8d`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1269.json` du dossier temporaire.


## Numéro 1270 : première vérification terminée

Le corps original `OEBPS/Text/index_split_136.xhtml` (SHA-256 `9dba461e64851f7d8ce472fba3a47bf65a0ab0cdb9aa146350144ad6903a1fd2`) comporte 836 paragraphes non vides. Les indices 0 à 835 ont été comparés et corrigés ; dix séparateurs de scène ont été rétablis aux indices 64, 161, 313, 354, 455, 494, 552, 640, 729 et 758. Aux indices 288 et 289, la source emploie respectivement « Katzen » et « Katen » ; le contexte indique des cabanes, lecture à revoir lors de la fidélité. Le XHTML comporte 881 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 335 signalements, dont 1 193 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `3e721c9e1ce8f525ed90e2ff7adc159763df1d837c8905d6a9d2f3cece96c938` ; les signalements ont été examinés et les corrections utiles apportées. Le rapport se trouve dans `pr-languagetool-20261127/1270.json` du dossier temporaire. Les 394 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 836 blocs du rendu local correspondent au Markdown, avec dix séparateurs de scène. SHA-256 du corps final : `96fe5f3796e649d7ad439a20f8236776df93d12259d9182433577bb3d53afe8e`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1270.json` du dossier temporaire.


## Numéro 1271 : première vérification terminée

Le corps original `OEBPS/Text/index_split_139.xhtml` (SHA-256 `669a0bf9366fea7f30264f355c026be57d84ae90c8a8c53d0e3c7997183fe02f`) comporte 276 paragraphes non vides. Les indices 0 à 275 ont été comparés et corrigés ; les 21 séparateurs de scène ont été rétablis aux indices 32, 41, 48, 50, 70, 75, 84, 115, 122, 146, 156, 173, 178, 227, 230, 237, 241, 247, 253, 262 et 269. L’indice 17 de la source donne les puissances « 10 hoch 35 » et « 1 hoch 43 » ; cette notation inhabituelle est conservée pour vérification ultérieure. Le XHTML comporte 347 éléments `p` ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 080 signalements, dont 946 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `e578d90750610d5dd2509267487557e0c7dc0fc1940f9139389cc5eb3cd7dc3c` ; les signalements ont été examinés et les corrections utiles apportées. Le rapport se trouve dans `pr-languagetool-20261127/1271.json` du dossier temporaire. Les 391 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 277 blocs du rendu local correspondent au Markdown, avec 21 séparateurs de scène. SHA-256 du corps final : `627b1d3492b2ccb2a01a758974ba534767a058b963fe6165a1f6ebefc8540707`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1271.json` du dossier temporaire.


## Numéro 1272 : première vérification terminée

Le corps original `OEBPS/Text/index_split_140.xhtml` (SHA-256 `50ce8ec705f25faa7991f824a8e1a87ce8ea5e8216be0216df707e336f6e4e05`) comporte 797 paragraphes non vides. Les indices 0 à 796 ont été comparés et corrigés ; les 24 séparateurs de scène ont été rétablis aux indices 32, 51, 71, 106, 145, 196, 216, 269, 288, 313, 364, 428, 455, 498, 521, 580, 631, 655, 686, 695, 706, 725, 740 et 774. La source indique à l’indice 505 la mort de six enfants, tandis que les indices 469 à 472 et 500 présentent leur mise à l’abri ; contradiction conservée pour examen ultérieur. Le XHTML comporte 859 éléments `p`, sans texte non blanc hors paragraphe ; le seul ajout français non aligné est le titre du résumé. LanguageTool local a produit 1 242 signalements, dont 1 129 orthographiques principalement liés aux noms propres, sur le corps de SHA-256 `e0c204436e3849586ce23d8f0ab99d673b8d5b7aa33d82c856ba1af90d125288` ; les signalements ont été examinés et les corrections utiles apportées. Le rapport se trouve dans `pr-languagetool-20261127/1272.json` du dossier temporaire. Les 539 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi (2 758 pages) ; les 799 blocs du rendu local correspondent au Markdown, avec 24 séparateurs de scène. SHA-256 du corps final : `3517b058adad32354fc1bb6668a368a2ae78796b02eb83fec58f5e0dd5ce12e0`. La vérification approfondie de fidélité reste une seconde étape. L’alignement est conservé dans `pr-align-1265-1269/1272.json` du dossier temporaire.


## Numéro 1273 : première vérification terminée

Le corps original `OEBPS/Text/index_split_142.xhtml` (SHA-256 `0c4843e0035c967f01508b88348808aa3537c5a629b72e38c468690738e2ff44`) comporte 990 éléments `p`, dont 944 non vides, sans texte hors paragraphe. Les indices 0 à 943 ont été comparés et corrigés ; deux passages remplacés par des doublons ont été rétablis aux indices 289 et 413. Les huit séparateurs de scène ont été rétablis aux indices 201, 448, 565, 587, 763, 832, 848 et 884. Le seul bloc français non aligné est le titre du résumé. L’alignement est conservé dans `pr-align-1265-1269/1273.json` du dossier temporaire.

LanguageTool local a produit 1 217 signalements, dont 1 073 orthographiques, surtout liés aux noms et termes de la série, sur une version préparatoire de SHA-256 `7a94693da31180d03a583caca220a68ff62f752f8d99c86e8f4fa0061f6689bf` ; le rapport se trouve dans `pr-languagetool-20261127/1273.json`. Les signalements ont été examinés et les erreurs utiles corrigées. Les 622 paires de guillemets sont équilibrées sans imbrication. La compilation finale a réussi (2 758 pages) ; les 945 blocs du rendu local correspondent au Markdown, avec huit séparateurs. SHA-256 du corps final : `773cb9c4b213dbb08ea3ee26a2d7a5de78689e9466d3ee0c7da72555e7133669`.

La source présente des variations de graphie aux indices 788 (« Skorsh » pour Skorsch) et 826 (« Seefei » pour Leefel), harmonisées avec les autres occurrences ; à l’indice 922, « Danish-Raum » a été interprété comme Dashid d’après le contexte. Ces choix restent à examiner lors de la vérification approfondie de fidélité, prévue dans une seconde phase.

## Numéro 1274 : première vérification terminée

Le corps original `OEBPS/Text/index_split_144.xhtml` (SHA-256 `529eceb6951e061d1b2471be969368aa042ca3ec0bd5899ada44a85ce6552ca3`) comporte 1 046 éléments `p`, dont 1 001 non vides, sans texte hors paragraphe. Les indices 0 à 1000 ont été comparés et corrigés ; quatre passages remplacés par des doublons ont été rétablis aux indices 304, 313, 341 et 370. Les douze séparateurs de scène ont été rétablis aux indices 40, 72, 277, 284, 331, 439, 519, 635, 689, 960, 986 et 990. Le seul bloc français non aligné est le titre du résumé. L’alignement est conservé dans `pr-align-1265-1269/1274.json` du dossier temporaire.

LanguageTool local a produit 1 309 signalements, dont 1 162 orthographiques, surtout liés aux noms et termes de la série, sur une version préparatoire de SHA-256 `ad7ca16280c6e4ffc94707adb83531642f16141ff2c74e65051f4a1d3580e87e` ; le rapport se trouve dans `pr-languagetool-20261127/1274.json`. Les signalements ont été examinés et les erreurs utiles corrigées. Les 873 paires de guillemets sont équilibrées sans imbrication. La compilation finale a réussi (2 758 pages) ; les 1 000 blocs du rendu local correspondent au Markdown, avec douze séparateurs. SHA-256 du corps final : `347cea0fb3861004ddcbab674d1634fa9d2582bd5a98733470f960be28b309e1`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1275 : première vérification terminée

Le corps original `OEBPS/Text/index_split_146.xhtml` (SHA-256 `939933c99f865d6fc8d822ba69091e08fa67770b8fc6b774b07ce32abfddbf07`) comporte 1 071 paragraphes non vides. Les indices 0 à 1070 ont été comparés et corrigés ; le passage manquant à l’indice 63 et celui remplacé par un doublon à l’indice 558 ont été rétablis, et un doublon français supprimé près de l’indice 67. Le titre source non aligné est rendu par les métadonnées du chapitre. Les quatre séparateurs de scène ont été rétablis aux indices 159, 381, 563, 1047. À l’indice 632, la source mentionne onze Elfahder, mais n’en nomme que trois et les passages voisins parlent de trois ; le nombre original est conservé et cette incohérence reste à examiner. Le contrôle LanguageTool a été examiné et les corrections pertinentes appliquées ; les guillemets sont équilibrés. La compilation de confirmation a produit 2 758 pages et les 1 071 blocs, dont quatre séparateurs, correspondent au texte source Markdown. SHA-256 du corps français vérifié : `afe9ddc302c6e6ddda202f5db63ce5232319c591ff0e8c3fed514f1fe39c5f63`. L’alignement et le rapport LanguageTool sont conservés dans le dossier temporaire.

## Numéro 1276 : première vérification terminée

Le corps original `OEBPS/Text/index_split_148.xhtml` (SHA-256 `027b01e91fcdbfc2c440cb23858115ad0fe20fd84c9727e7be4deb9aeea63f58`) compte 939 paragraphes non vides. Les indices 0 à 938 ont été comparés et corrigés. Les passages remplacés par des répétitions aux indices 132, 264, 330, 370, 420, 497 et 683, ainsi que les omissions 514 et 728, ont été rétablis. Deux doublons français ont été supprimés ; les douze séparateurs de scène ont été rétablis. Le contrôle LanguageTool a produit 1 367 signalements, dont 1 266 orthographiques surtout liés aux noms propres ; les autres ont été examinés et les corrections pertinentes appliquées. La compilation de confirmation a produit 2 758 pages ; les 940 blocs générés correspondent au Markdown, avec douze séparateurs et 715 paires de guillemets équilibrées. SHA-256 du corps français : `bb1b6e046324c9e74b4718903c936c746d8e4d4aa367c76c01fab391f15670e7`. L’alignement et le rapport de contrôle sont conservés dans le dossier temporaire.

## Numéro 1277 : première vérification terminée

Le corps original `OEBPS/Text/index_split_150.xhtml` (SHA-256 `c90e07e2c580fe82725c1e2097d65cdf187567384111d1817e2064bdfae6088a`) compte 989 paragraphes non vides. Les indices 0 à 988 ont été comparés et corrigés ; plusieurs chiffres erronés et inversions de sens ont été rectifiés. À l’indice 58, la datation source « 3580 A. D. - 52 NGZ » semble contradictoire avec l’indice 26 ; à l’indice 614, la filiation attribue à Siralia Kendamonh comme père alors que les indices 512 à 518 et 611 désignent Kynovaron. Les formulations de la source sont conservées et ces incohérences signalées. À l’indice 703, le nom source « Neltraton » est harmonisé en Keltraton conformément aux passages précédents ; le nom Toschekano est également harmonisé en Toschekamo. Les quatorze séparateurs de scène ont été rétablis et deux phrases en italien traduites. Le contrôle LanguageTool a produit 1 698 signalements, dont 1 514 orthographiques majoritairement liés aux noms propres ; les autres ont été examinés et les corrections pertinentes appliquées. La compilation a produit 2 758 pages ; les 990 blocs générés correspondent au Markdown, avec quatorze séparateurs et 457 paires de guillemets équilibrées. SHA-256 du corps français : `658d2ed6c1776a942076021e6c8465b4fa84474c9e60b033d8acfab468c2a2b6`. L’alignement indicatif est conservé dans `pr-align-1265-1269/1277.json` du dossier temporaire.

## Numéro 1278 : première vérification terminée

Le corps original `OEBPS/Text/index_split_152.xhtml` (SHA-256 `175eceb4b9cd39ffe1e0466bb1436cc882d648a009d60f3ec1b394aa69b4e404`) compte 683 paragraphes non vides. Les indices 0 à 682 ont été comparés et corrigés, notamment des erreurs de nombres, des inversions de sens et un passage resté en allemand. Les vingt et un séparateurs de scène ont été rétablis ; les six numéros de chapitre sont échappés pour être rendus comme texte. Le nom source « Ansantha-Gom » est harmonisé en Absantha-Gom, conformément au reste du passage. LanguageTool a produit 1 438 signalements, dont 1 314 orthographiques principalement liés aux noms propres ; les autres ont été examinés et les corrections pertinentes appliquées. La compilation a produit 2 758 pages ; les 684 blocs générés correspondent au Markdown, avec vingt et un séparateurs et 395 paires de guillemets équilibrées. SHA-256 du corps français : `67db6ced66709c7eb7c6bf4ed3be248293e1bf2bb4f75706ceb3e4183f0f62f0`. L’alignement et le rapport de contrôle sont conservés dans le dossier temporaire.

## Numéro 1279 : première vérification terminée

Le corps original `OEBPS/Text/index_split_156.xhtml` (SHA-256 `c189ce15729576ebfec3031056adccc29021206491160cbdd0fe7bea554bec92`) compte 1 039 paragraphes non vides. Les indices 0 à 1038 ont été comparés et corrigés, notamment une phrase omise, des inversions de négation, des chiffres erronés et des passages allemands ou anglais. Les huit séparateurs de scène ont été rétablis. L’original présente les graphies Jammur-Thral et Jammur-Trahl, ainsi que Catmah et Catman ; ces variations sont signalées pour la vérification approfondie ultérieure. Les noms propres Augenlicht et Nachtschatten sont conservés.

LanguageTool a produit 1 485 signalements sur une version préparatoire, dont 1 359 orthographiques, surtout liés aux noms et termes de la série ; les autres signalements ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 782 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 040 blocs générés correspondent au Markdown, avec huit séparateurs et huit numéros de chapitre. SHA-256 du corps français : `5b63ab43d853c8d34da32ed2f6d6fe408c4f85b73c47616a281c0f7c85954970`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1280 : première vérification terminée

Le corps original `OEBPS/Text/index_split_158.xhtml` (SHA-256 `3111faaee31836bc000c3957d671072ad99d59a3a25fa1215bccdcfd41082ef9`) compte 855 paragraphes non vides. Les indices 0 à 854 ont été comparés et corrigés, notamment des erreurs de français, inversions et termes non traduits. Quinze séparateurs de scène ont été rétablis. Les indices 287 et 288, coupés au milieu du nom dans la source, sont réunis en un seul paragraphe ; le titre français du résumé est un ajout. La source varie entre Durell et Dureil, et entre Mailler et Mailer ; ces graphies sont signalées pour la vérification approfondie ultérieure. À l’indice 404, l’accusation d’incarnation visant Sheela est conservée conformément à l’original.

LanguageTool a produit 1 880 signalements sur une version préparatoire, dont 1 763 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 664 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 855 blocs générés correspondent au Markdown, avec quinze séparateurs et cinq numéros de chapitre. SHA-256 du corps français : `f8d3ead79465e48fe73b94cbf710171d2d1c8b64185b200e1511d4c93a36699c`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1281 : première vérification terminée

Le corps original `OEBPS/Text/index_split_160.xhtml` (SHA-256 `cec7537829d6d09e3b8fe00be0c3774b685cf4af2d9b0c5cc210e45f2bab1bd7`) compte 770 paragraphes non vides. Les indices 0 à 769 ont été comparés et corrigés, notamment des noms déformés, des inversions de sens et un passage sans accents. Onze séparateurs de scène ont été rétablis. La source indique pour un hologramme trois kilomètres de longueur et de largeur puis plusieurs centaines de mètres de diamètre aux indices 402 et 403 ; elle donne treize heures à l’indice 587 après avoir indiqué quatorze heures à l’indice 584. Ces indications sont conservées et signalées pour examen ultérieur. L’anomalie verbale de la positronique à l’indice 677 est conservée.

LanguageTool a produit 1 690 signalements sur une version préparatoire, dont 1 595 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 522 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 771 blocs générés correspondent au Markdown, avec onze séparateurs et six numéros de chapitre. SHA-256 du corps français : `4b9d8c45d4979692607a96e06cda56c21d34fa0756ffc7e725b43e80a8b07f2f`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1282 : première vérification terminée

Le corps original `OEBPS/Text/index_split_162.xhtml` (SHA-256 `a009904200205ad66a6d8c705483855a63c7e965004117ed2d10abaa1aa035aa`) compte 1 051 paragraphes non vides. Les indices 0 à 1050 ont été comparés et corrigés, notamment des passages anglais ou allemands, des omissions, des erreurs de noms, de nombres et des inversions de sens. Les six séparateurs de scène ont été rétablis. À l’indice 416, « Admiral Kenos » désigne l’école Upanishad : cette précision est confirmée par le numéro 1283, indice 575. À l’indice 423, la graphie du nom Jammur-Trahl-L’agyr est harmonisée avec les autres occurrences.

LanguageTool a produit 1 434 signalements sur une version préparatoire, dont 1 263 orthographiques, surtout liés aux noms et termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 418 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 052 blocs générés correspondent au Markdown, avec six séparateurs. SHA-256 du corps français : `758ebaa645b631da2fc5255ab9f998ce737770843701f409ebc86319610bdcc6`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1283 : première vérification terminée

Le corps original `OEBPS/Text/index_split_164.xhtml` (SHA-256 `942dfa6f8cb5e4fc069fa1f3fc6fc507263c4a8dd4757e9699c922232ea4aada`) compte 1 004 paragraphes non vides. Les indices 0 à 1003 ont été comparés et corrigés, notamment des noms déformés, des négations, des liens familiaux, des inversions de sujets et des erreurs de nombres. Les sept séparateurs de scène ont été rétablis. Les indices 871–872 et 885–886, où la source sépare des répliques de leurs incises, sont réunis ; le titre français du résumé est un ajout. À l’indice 69, la source nomme N’jalin dans une phrase évoquant l’absence de planète, alors que le contexte distingue N’jalin, l’astéroïde, de N’jala, son soleil ; cette anomalie est signalée pour la phase de fidélité. Le nom source « Domo Sekret » à l’indice 706 est harmonisé en Domo Sokrat.

LanguageTool a produit 1 671 signalements sur une version préparatoire, dont 1 497 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 420 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 003 blocs générés correspondent au Markdown, avec sept séparateurs. SHA-256 du corps français : `2b484b20cec391080f529213bc5fe32684993cf8f066512a6575967d9c579fa5`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1284 : première vérification terminée

Le corps original `OEBPS/Text/index_split_166.xhtml` (SHA-256 `d94d994796de20024b28cdfc5b45c749ffee3d2cf20998e969481e85623305b5`) compte 720 paragraphes non vides. Les indices 0 à 719 ont été comparés et corrigés, notamment des erreurs de nombres, des négations inversées, des liens familiaux et des termes déformés. Les trente et un séparateurs de scène ont été rétablis et les sept numéros de chapitre échappés pour être rendus comme texte. Le titre français du résumé est un ajout. À l’indice 168, la graphie source « Setho » a été harmonisée en Sotho selon les autres occurrences.

LanguageTool a produit 1 117 signalements sur une version préparatoire, dont 1 023 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 421 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 721 blocs générés correspondent au Markdown, avec trente et un séparateurs. SHA-256 du corps français : `19ad470ca86c198ded51386be994fd2e04b69d965361e2983745aac81044ae6a`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1285 : première vérification terminée

Le corps original `OEBPS/Text/index_split_168.xhtml` (SHA-256 `398ec454995382258a999bace9843cdd240af2359fca807e56d76e7930432448`) compte 763 paragraphes non vides. Les indices 0 à 762 ont été comparés et corrigés, notamment des passages allemands, des omissions et des erreurs de français, de nombres et de sens. Vingt-trois séparateurs de scène ont été rétablis ; les six numéros de chapitre ont été échappés pour être rendus comme texte. Le titre français du résumé est un ajout. À l’indice 172, un astérisque coupe la phrase « Ich bin Atjuf » dans l’original ; la phrase a été réunie et cet astérisque isolé, sans transition narrative, n’est pas reproduit comme séparation de scène. Aux indices 72 et 523, la source situe dans le système Cepor la destruction du gant de Bull, tandis que le numéro 1284, indice 156, indique Virgo-Tor : cette divergence est conservée pour examen ultérieur. À l’indice 298, les prénoms Sandro et Sandra Andretta varient dans la source.

LanguageTool a produit 996 signalements sur une version préparatoire, dont 858 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. La compilation a produit 2 758 pages ; les 762 blocs générés correspondent au Markdown, avec vingt-trois séparateurs. SHA-256 du corps français : `31e1915980eed364f6e5817c35d06975f34d1e541a2eabb6e965e02b2392d9a5`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1286 : première vérification terminée

Le corps original `OEBPS/Text/index_split_170.xhtml` (SHA-256 `254cb02f2a25d243cae5de629325aae6ae459b1486a490a92aa00746d5556310`) compte 942 paragraphes non vides. Les indices 0 à 941 ont été comparés et corrigés, notamment des erreurs de nombres, d’acteurs et de sens, une réplique omise, des passages allemands et des dialogues mal fermés. Dix séparateurs de scène ont été rétablis et les dix numéros de chapitre échappés pour être rendus comme texte. Le titre français du résumé est un ajout. Aux indices 921 et 926, la source alterne entre Sando et Sandro Andretta ; la première graphie est conservée à son occurrence et signalée. À l’indice 551, la source indique Absatha-Gom alors qu’elle emploie Absantha-Gom à l’indice 501 ; cette variation est conservée pour examen ultérieur. À l’indice 385, Juzzel est harmonisé en Huzzel.

LanguageTool a produit 1 685 signalements sur une version préparatoire, dont 1 516 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 794 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 942 blocs générés correspondent au Markdown, avec dix séparateurs. SHA-256 du corps français : `c8c30155a5e15281af033a116ceba2bbc85c21229f0c938d1f68aa2009251a1d`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1287 : première vérification terminée

Le corps original `OEBPS/Text/index_split_172.xhtml` (SHA-256 `c7f8da52ae47b6c881b9ab9378cc60ca9f5c5c70b7d3411f7845ea99dd641f82`) compte 934 paragraphes non vides. Les indices 0 à 933 ont été comparés et corrigés, notamment des passages allemands ou anglais, des répliques omises, des dialogues mal fermés et des inversions de sens. Treize séparateurs de scène ont été rétablis et huit numéros de chapitre échappés pour être rendus comme texte. Le titre français du résumé est un ajout. À l’indice 651, l’original dit que Roi et Tek arrivent seuls tandis que l’indice suivant mentionne leurs deux compagnes : cette contradiction est conservée pour examen ultérieur. À l’indice 799, une réplique ouverte est refermée avant le chapitre suivant. À l’indice 758, Pilliar a été harmonisé en Pailliar.

LanguageTool a produit 1 417 signalements sur une version préparatoire, dont 1 331 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 731 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 935 blocs générés correspondent au Markdown, avec treize séparateurs. SHA-256 du corps français : `be2103eba9bc2ad6b3d49deca09942b943e6cd405950e79ee0e93e5f57b2bcc8`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1288 : première vérification terminée

Le corps original `OEBPS/Text/index_split_174.xhtml` (SHA-256 `d4dde3e3b1726ab0c2ea4ec85158eb766405604246db87e20528da23e4e98008`) compte 425 paragraphes non vides. Les indices 0 à 424 ont été comparés et corrigés, notamment des erreurs de français, des omissions et des noms déformés. L’indice 153 contient à la fois un numéro de chapitre et le début du texte ; ils ont été séparés et les huit numéros de chapitre échappés pour être rendus comme texte. L’original ne comporte aucun séparateur de scène. À l’indice 286, la source emploie Gores puis Gares Thybor à l’indice 291 ; la première graphie est retenue. À l’indice 357, Asphahant Pruugher est harmonisé en Asphahant Pailliare suivant le contexte adjacent ; ces deux variations sont signalées pour examen ultérieur.

LanguageTool a produit 1 411 signalements sur une version préparatoire, dont 1 297 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 925 paires de guillemets sont équilibrées. La compilation a produit 2 758 pages ; les 427 blocs générés correspondent au Markdown, sans séparateur. SHA-256 du corps français : `08ebf9168f6ec0889bda988aca995890204c8a1bceff8fd628b7bec643931e38`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1289 : première vérification terminée

Le corps original `OEBPS/Text/index_split_178.xhtml` (SHA-256 `b4c1fba7338d11497e6f9824339fdad1db4c113f945ff04c879e8bc59fc8fc73`) compte 908 paragraphes non vides. Son titre et son auteur ont été vérifiés : le fichier intermédiaire du recueil est un autre texte. Les indices 0 à 907 ont été comparés et corrigés, notamment des erreurs de français et de sens, des dialogues, des noms et des accords de la narratrice. Vingt et un séparateurs de scène ont été rétablis et les quatre numéros de chapitre échappés. Aux indices 441 à 443, un astérisque coupe une phrase de l'original : la phrase a été réunie sans reproduire cette coupure comme séparation. À l'indice 241, « Dos » a été compris comme « Das » d'après le contexte ; à l'indice 643, le nom source Yaron a été harmonisé en Yarun, utilisé dans les autres passages. Ces anomalies sont signalées pour examen ultérieur.

LanguageTool a produit 1 318 signalements sur une version préparatoire, dont 1 186 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 636 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 908 blocs générés correspondent au Markdown, avec vingt et un séparateurs. SHA-256 du corps français : `2185f9ac22463076df605056897032d5272b442c16c3592458d6469494e98efd`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1290 : première vérification terminée

Le corps original `OEBPS/Text/index_split_180.xhtml` (SHA-256 `0dab0b5349b9b9d036b6a3c6a5f0fc09cbfc1202c7ee7366bad67174f75056b3`) compte 847 paragraphes non vides. Les indices 0 à 846 ont été comparés et corrigés, notamment trois paragraphes en latin, des passages non traduits, des erreurs de nombres, des négations inversées et des dialogues mal fermés. Quinze séparateurs de scène ont été rétablis ; les cinq numéros de chapitre et le second élément d'une énumération ont été échappés pour être rendus comme texte. La source alterne entre Mama et Marna Updike, et entre Humus et Rumus Sharman : les graphies Marna et Rumus sont retenues suivant les autres occurrences. À l'indice 91, elle évoque une deuxième goutte placée auprès de la deuxième ; la première est retenue conformément au contexte. À l'indice 253, l'énoncé source sur l'attraction gravitationnelle et le comportement des systèmes semble contradictoire et reste signalé pour examen ultérieur.

LanguageTool a produit 1 538 signalements sur une version préparatoire, dont 1 463 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 528 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 848 blocs générés correspondent au Markdown, avec quinze séparateurs. SHA-256 du corps français : `99c6a0baef5a63014b5899c903ac6fa53ede0b3b0d1dc9f156a914d2a1dff772`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1291 : première vérification terminée

Le corps original `OEBPS/Text/index_split_182.xhtml` (SHA-256 `c7478805a921fabe465f984af3e4a9e10ab06fbfa33c7d9db729f4edab5eb895`) compte 944 paragraphes non vides. Les indices 0 à 943 ont été comparés et corrigés, notamment le titre omis, des passages non traduits, des erreurs de nombres, de négations et de personnes. Les treize séparateurs de scène ont été rétablis. Les fragments aux indices 281–282 et 728–729 ont été réunis. Le nom du groupe Star Warriors est conservé comme nom propre ; le titre de chapitre est traduit. À l'indice 331, Bis Bhran est harmonisé en Ris Bhran ; à l'indice 707, Rogand en Rogard ; à l'indice 813, Ooghar en Oogh ar ; aux indices 848 et 941, les variantes du nom sont harmonisées en Attar Panish Panisha. Ces variations de la source restent signalées pour la phase de fidélité.

LanguageTool a produit 1 507 signalements sur une version préparatoire, dont 1 371 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 443 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 942 blocs générés correspondent au Markdown, avec treize séparateurs. SHA-256 du corps français : `b7cf564979813a68bd130d637361484cdcfd9a755e24c4f0b527e9702e90f36e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1292 : première vérification terminée

Le corps original `OEBPS/Text/index_split_184.xhtml` (SHA-256 `ccfe72aaf94d8f725ea6a163cf11b5cfad7a39a3d04340c097f4914906349b3f`) compte 1 019 paragraphes non vides. Les indices 0 à 1018 ont été comparés et corrigés, notamment deux répliques en allemand et un mot anglais, des passages manquants, des négations inversées, des erreurs de personnes et de nombreuses formulations françaises. Quinze séparateurs de scène ont été rétablis et huit numéros de chapitre échappés pour être rendus comme texte. Le nom Tosja Fertigen, employé dans la présentation source, est harmonisé en Tosja Ferugen suivant le récit ; cette variation reste signalée pour la phase de fidélité.

LanguageTool a produit 1 500 signalements sur une version préparatoire, dont 1 319 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 517 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 019 blocs générés correspondent au Markdown, avec quinze séparateurs. SHA-256 du corps français : `07b29c9763934503e8081e39833afc9a0d89a613b7d971b413e1d4e8fda71751`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1293 : première vérification terminée

Le corps original `OEBPS/Text/index_split_186.xhtml` (SHA-256 `c10ccb442845b8843f1fea3cb1ce58175e6f811b8579bfa1d77d9a61e8461e97`) compte 1 079 paragraphes non vides. Les indices 0 à 1078 ont été comparés et corrigés, notamment trois phrases restées en anglais, des passages manquants, des inversions de sens et des noms ou accords déformés. Douze séparateurs de scène ont été rétablis et huit numéros de chapitre échappés. Aux indices 1062 à 1064, un astérisque coupe la phrase source : la phrase a été réunie sans reproduire cette coupure comme séparation. L'indice 334 nomme Ron et Tek dans un contexte où Roi et Tek sont concernés ; l'indice 539 emploie Silono pour Vilono, les indices 139 et 145 Dokreod pour Dokroed et l'indice 103 Nastojor pour Nastjor. Ces corrections sont signalées pour la phase de fidélité. Les dimensions du réservoir à l'indice 820 sont celles de la source, malgré leur formulation difficile à concilier.

LanguageTool a produit 1 334 signalements sur une version préparatoire, dont 1 212 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 892 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 078 blocs générés correspondent au Markdown, avec douze séparateurs. SHA-256 du corps français : `0075b3e40a89c4ddda94501493ffd85cf9f2daa64042c77f122e9ab63dfb14f6`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1294 : première vérification terminée

Le corps original `OEBPS/Text/index_split_188.xhtml` (SHA-256 `4bade93c404aa48113f947e3151cf713b9f49d14bfa4cfa89898e0826f483eda`) compte 680 paragraphes non vides. Les indices 0 à 679 ont été comparés et corrigés, notamment des passages allemands, des omissions, des inversions de sens et des noms ou accords déformés. Huit séparateurs de scène ont été rétablis et cinq numéros de chapitre échappés. Les fragments aux indices 570 et 571 ont été réunis. La source alterne entre Grahden et Granden : Grahden est retenu suivant les autres occurrences ; les variations de noms et de capitalisation restent à examiner lors de la phase de fidélité.

LanguageTool a produit 1 362 signalements sur une version préparatoire, dont 1 248 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 324 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 679 blocs générés correspondent au Markdown, avec huit séparateurs. SHA-256 du corps français : `96a636b2dfbbadd1d007944fd73e1e3014c324691ea9b010e435323fe5bcf624`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1295 : première vérification terminée

Le corps original `OEBPS/Text/index_split_190.xhtml` (SHA-256 `4e35d9449c478a90e7d47ed1a52a02650a17a713bf6672d160e00d2e5369139e`) compte 714 paragraphes non vides. Les indices 0 à 713 ont été comparés et corrigés, notamment des passages restés en allemand ou en anglais, des omissions, des inversions de sens, des dialogues et des accords selon les narrateurs. Dix-sept séparateurs de scène ont été rétablis. L'indice 234 situe la destruction du permit près du soleil Cloreon alors que le numéro 1294, indice 415, la situe à la porte Virgo ; l'indice 165 donne à Ijarkor une taille différente de celle indiquée au numéro 1293, indice 1050. Ces contradictions entre sources restent à examiner lors de la phase de fidélité.

LanguageTool a produit 1 180 signalements sur une version préparatoire, dont 1 074 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 485 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 715 blocs générés correspondent au Markdown, avec dix-sept séparateurs. SHA-256 du corps français : `7767c47ff946cf20ece756e775c4920191d16ea4ef7595122f8a025e77012195`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1296 : première vérification terminée

Le corps original `OEBPS/Text/index_split_192.xhtml` (SHA-256 `fb3ec1bc15fe829935ba3bfca8e3507a387b6023d9a1ff9620a3bfb498599abe`) compte 1 015 paragraphes non vides. Les indices 0 à 1014 ont été comparés et corrigés, notamment des passages restés en allemand, des omissions, des inversions de sens, des dialogues et des noms déformés. Vingt-deux séparateurs de scène ont été rétablis et neuf numéros de chapitre échappés ; la source passe directement du chapitre 1 au chapitre 3. À l'indice 228, Julia Tifflor est harmonisé en Julian ; à l'indice 789, Sandra Andretta est harmonisé en Sandro. À l'indice 517, la phrase source « Sie feiert deinen hinterhältigen Verrat » reste ambiguë ; à l'indice 617, les totaux de vote ne correspondent pas aux 383 conseillers mentionnés à l'indice 495. Ces éléments restent signalés pour examen ultérieur.

LanguageTool a produit 1 611 signalements sur une version préparatoire, dont 1 502 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 538 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 015 blocs générés correspondent au Markdown, avec vingt-deux séparateurs. SHA-256 du corps français : `258e049a541b7b0b1ae197ffe490b50e2e4032141b9f92d3e79ec5fd976a3199`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1297 : première vérification terminée

Le corps original `OEBPS/Text/index_split_194.xhtml` (SHA-256 `032fdb644f6ad02e672277f893a273624dfc45ee04485a1c60ae42493998138e`) compte 919 paragraphes non vides. Les indices 0 à 918 ont été comparés et corrigés, notamment les dialogues et les passages défectueux. Neuf séparateurs de scène ont été rétablis. À l'indice 267, Monk a été harmonisé en Monz. À l'indice 148, le diamètre indiqué, 32 781 km, ne correspond pas au rapport de 2,67 avec celui de la Terre ; les chiffres de la source ont été conservés. À l'indice 482, « nun freiwillig » semble contraire au contexte : la traduction retient une action involontaire ; ce point reste à examiner.

LanguageTool a produit 1 526 signalements sur une version préparatoire, dont 1 360 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 467 paires de guillemets sont équilibrées sans imbrication. La compilation a réussi ; les 916 blocs générés correspondent au Markdown, avec neuf séparateurs. SHA-256 du corps français : `27b324bd8457bc22777d3a84b8245f8085b4a4f9716ac9689907fed2d93c7414`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1298 : première vérification terminée

Le corps original `OEBPS/Text/index_split_196.xhtml` (SHA-256 `e9065bd971de1fce0e7ce64ff2a744a075f2321102b18f817b3ca11c1865d068`) compte 814 paragraphes non vides. Les indices 0 à 813 ont été comparés et corrigés : passages allemands et anglais, erreurs de sens, distances, dialogues et noms. Vingt-quatre séparateurs de scène ont été rétablis. À l'indice 576, « Gepäck » paraît être une erreur pour « Gebäck », confirmé par l'indice 583 ; la traduction retient des pâtisseries. À l'indice 614, la réponse du syntron est attribuée à Fazzy dans la source : les deux répliques ont été séparées selon le contexte. Ces anomalies restent consignées pour la phase de fidélité.

LanguageTool a produit 1 222 signalements sur une version préparatoire, dont 1 137 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 590 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 816 blocs générés correspondent au Markdown, avec vingt-quatre séparateurs. SHA-256 du corps français : `4dbdaf9ecf0e2c1b44982b2286228a4d9badd6c2679807a5014d511e0387538c`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1299 : première vérification terminée

Le corps original `OEBPS/Text/index_split_001.xhtml` du recueil 1200–1299 (SHA-256 `e6cae99e33d90fd8dbf61406134a6dcfb50c5ccb11b73a9250829fd7cfc9734e`) compte 356 paragraphes non vides. Les indices 0 à 355 ont été comparés et corrigés : contresens, négations inversées, nombres, noms, dialogues et termes étrangers. Le séparateur de scène a été rétabli ; le chapitre 3, initialement rendu comme une liste avec son premier paragraphe, a été rétabli. À l'indice 166, la source attribue successivement la question et la réponse à Ron : le contexte indique Roi pour la question. Le nom de la plante varie entre Aldruizantaro, Adruitanzaro et Aldruitanzaro ; la dernière forme, majoritaire dans le récit, a été retenue. La source écrit LASBAT à l'indice 353, harmonisé en LASHAT d'après le début du texte. Ces points restent consignés pour la phase de fidélité.

LanguageTool a produit 1 559 signalements sur une version préparatoire, dont 1 413 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 616 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 358 blocs générés correspondent au Markdown, avec un séparateur. SHA-256 du corps français : `7b03ff94a105580bff3fac8fa8c3fd3707bf079b9504b5b5df61031ddfdc099f`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1300 : première vérification terminée

Le corps original `OEBPS/Text/index_split_020.xhtml` du recueil 1300–1349 (SHA-256 `4fb79d41b5dc819dbd8fbd19f33044839569b92594140fd1dadd3dcc99693996`) compte 448 paragraphes non vides. Les indices 0 à 447 ont été comparés et corrigés : passages étrangers, omissions, dialogues, accords et contresens. Un séparateur de scène a été rétabli. La source répète le numéro de chapitre 3 à l’indice 274 ; cette numérotation a été conservée. À l’indice 436, deux phrases répétées dans la source ont été réunies dans la traduction. Ces anomalies restent consignées pour la phase de fidélité.

LanguageTool a produit 1 577 signalements sur une version préparatoire, dont 1 463 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 616 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 449 blocs générés correspondent au Markdown, avec un séparateur. SHA-256 du corps français : `f91ba1553814a71585af55651412bdbb279af16b6ac0548f440f377d55748b6d`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1301 : première vérification terminée

Le corps original `OEBPS/Text/index_split_042.xhtml` du recueil 1300–1349 (SHA-256 `4316fc31e89ea2249d98193998b2f405e9cb7686243fe154d3826d7ed763ebb5`) compte 941 paragraphes non vides. Les indices 0 à 940 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations et formulations défectueuses. Huit séparateurs de scène ont été rétablis. À l’indice 666, une ponctuation parasite dans la source a été résolue selon le contexte ; ce point reste consigné pour la phase de fidélité.

LanguageTool a produit 1 209 signalements sur une version préparatoire, dont 1 113 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 557 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 941 blocs générés correspondent au Markdown, avec huit séparateurs. SHA-256 du corps français : `896e7f973d55ed10b8495f83cf6cbdf81c4449458b0f0a449670fb45c5d6807c`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1302 : première vérification terminée

Le corps original `OEBPS/Text/index_split_064.xhtml` du recueil 1300–1349 (SHA-256 `949e1047bc67b28570548019ac38021859c32d3635f67a308a9385fb5e75685f`) compte 822 paragraphes non vides. Les indices 0 à 821 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations et formulations défectueuses. Quatre séparateurs de scène ont été rétablis. À l’indice 39, la source nomme Gesil parmi les disparus alors que le contexte indique Eirene ; à l’indice 155, une phrase source tronquée a été complétée selon le contexte ; à l’indice 208, CRIGGON a été harmonisé en VRIGGON. Les indices 267 et 273 divergent sur le nombre de combattants dans le planeur central ; la contradiction a été conservée. Ces points restent consignés pour la phase de fidélité.

LanguageTool a produit 1 207 signalements sur une version préparatoire, dont 1 074 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 301 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 822 blocs générés correspondent au Markdown, avec quatre séparateurs. SHA-256 du corps français : `be2764b0c9a1051dc14b2457d2e4c893323bf41a22cee654669cc0dcbf6f277b`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1303 : première vérification terminée

Le corps original `OEBPS/Text/index_split_086.xhtml` du recueil 1300–1349 (SHA-256 `dc7efbed65db4bfbdc19840778481f7dd1d4e15eff520bb2994bec3c05f42f7f`) compte 972 paragraphes non vides. Les indices 0 à 971 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues et formulations défectueuses. Quatorze séparateurs de scène ont été rétablis ; à l’indice 503, un astérisque placé au milieu d’une phrase a été traité comme une anomalie de la source. La numérotation des chapitres ne comporte pas de 3 dans la source et a été conservée. Le nom Partapar à l’indice 517 a été harmonisé en Parpatar et Vaiburn en Vaibrun à l’indice 10. Les déclarations du narrateur sur les Marcheurs aux indices 154 et 248 restent à examiner lors du contrôle de fidélité.

LanguageTool a produit 1 396 signalements sur une version préparatoire, dont 1 278 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 417 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 970 blocs générés correspondent au Markdown, avec quatorze séparateurs. SHA-256 du corps français : `c09d226e44750f811daa15498aab76c8917f76978b5025b01695f92a2ebdb60a`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1304 : première vérification terminée

Le corps original `OEBPS/Text/index_split_090.xhtml` du recueil 1300–1349 (SHA-256 `28f25386de2622a9084a9a0b7abce7f5ee21554ac98e117d50d0584f729d7412`) compte 846 paragraphes non vides. Les indices 0 à 845 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations et formulations défectueuses. Douze séparateurs de scène ont été rétablis. À l’indice 362, l’expression source « fünf Zeitjahre » a été comprise comme cinq années de trajet ; l’interprétation reste à vérifier. À l’indice 573, les dates de la fin de l’Âge d’or, de la catastrophe et du retour d’Ayanneh semblent contradictoires. À l’indice 606, une négation coupée entre deux paragraphes a été réunie avec sa phrase. Le nom Azimubin à l’indice 556 a été harmonisé en Azimu et les noms de vaisseaux à l’indice 434 avec leurs autres occurrences. Ces points restent consignés pour la phase de fidélité.

LanguageTool a produit 1 449 signalements sur une version préparatoire, dont 1 356 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 581 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 847 blocs générés correspondent au Markdown, avec douze séparateurs. SHA-256 du corps français : `2060dba93d35c0043890fc3a30bd44bf256051667f1459334fd00bf2a22aabec`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1305 : première vérification terminée

Le corps original `OEBPS/Text/index_split_092.xhtml` du recueil 1300–1349 (SHA-256 `82d92dfa27616ea36c3474c6d160c2aceea5bffd3f7c3f1f2cc54b0731101b1b`) compte 851 paragraphes non vides. Les indices 0 à 850 ont été comparés et corrigés : quatre paragraphes italiens, deux titres de chapitres allemands, omissions, accords, dialogues, négations et formulations défectueuses. Onze séparateurs de scène ont été rétablis. À l’indice 169, la source attribue au narrateur le renoncement à une combinaison alors que les indices 168 et 184 indiquent que c’est Fazzy qui n’en porte pas ; le pronom a été corrigé selon le contexte. À l’indice 218, un verbe manque dans la source ; la sortie du réseau a été restituée selon le contexte. À l’indice 793, le mot source « manusgroß » semble corrompu : le passage a été rendu comme une ouverture assez grande pour laisser passer Rhodan. Les variantes Rauderfehn et Rahderfehn ont été harmonisées en Rauhderfehn, graphie majoritaire ; Gawron a été harmonisé en Gavvron. Ces points restent consignés pour la phase de fidélité.

LanguageTool a produit 1 166 signalements sur une version préparatoire, dont 1 100 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 537 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 851 blocs générés correspondent au Markdown, avec onze séparateurs. SHA-256 du corps français : `f70cbe211993fb0c07b6ab279608d4e3ebd4127df7225d4c927b67a1da6ffec5`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1306 : première vérification terminée

Le corps original `OEBPS/Text/index_split_094.xhtml` du recueil 1300–1349 (SHA-256 `86cb8f47ec91aacc9db0de1ea13565de5538e28f57b0e3e5e9c6476fb0b7e32d`) compte 1 008 paragraphes non vides. Les indices 0 à 1007 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, noms et formulations défectueuses. Vingt-cinq séparateurs de scène ont été rétablis. L’astérisque à l’indice 544 coupe une phrase et a été traité comme une anomalie ; la phrase a été réunie. Dans le résumé, l’indice 4 omet la négation indiquant que le Sotho n’a pas brisé la résistance ; elle a été rétablie selon les résumés des numéros précédents. À l’indice 694, un début de réplique source corrompu a été rendu selon le contexte. À l’indice 665, la formulation sur l’absence de signal radio reste ambiguë au regard du piège préparé ; elle est consignée pour la phase de fidélité. Le nom Mei-Lao-T’uos a été harmonisé avec sa graphie majoritaire dans la source.

LanguageTool a produit 926 signalements sur une version préparatoire, dont 800 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 489 paires de guillemets sont équilibrées sans imbrication. La compilation a produit 2 758 pages ; les 1 007 blocs générés correspondent au Markdown, avec vingt-cinq séparateurs. SHA-256 du corps français : `96129015298493bc00034c9fd7f8a25378ade8bc72c7732abd34dc06e0347939`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1307 : première vérification terminée

Le corps original `OEBPS/Text/index_split_096.xhtml` du recueil 1300–1349 (SHA-256 `af597d7296158a6072bb3c3b554bc44b01f9d2c4488873487bb3564e57dbebce`) compte 821 paragraphes non vides. Les indices 0 à 820 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, noms et formulations défectueuses. Quatorze séparateurs de scène ont été rétablis. Dans le résumé, la négation indiquant que le Sotho n'a pas brisé la résistance a été rétablie selon les résumés précédents. La graphie HIWRON aux indices 530, 531 et 540 a été harmonisée en HIVVRON selon les autres occurrences ; Gavvrbn a été corrigé en Gavvron à l'indice 541. Ces interventions restent à examiner lors du contrôle de fidélité.

LanguageTool a produit 1 392 signalements sur une version préparatoire, dont 1 247 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 610 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 822 blocs correspondant au Markdown, avec quatorze séparateurs. SHA-256 du corps français : `053d42323baea53153a35d354053c8f2221684feabcce02ebd4c849e763aea2e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1308 : première vérification terminée

Le corps original `OEBPS/Text/index_split_098.xhtml` du recueil 1300–1349 (SHA-256 `308c09b1ec9ff21b3066d2b52141ee4af1c0046b9e206873a40caab6e4254e60`) compte 898 paragraphes non vides. Les indices 0 à 897 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, nombres et formulations défectueuses. Vingt-cinq séparateurs de scène ont été rétablis. À l'indice 59, la date allemande est corrompue (« vierzwounddreißig ») : l'an 432 a été retenu d'après l'indice 93, qui situe la rupture des communications cette année-là ; cette restitution demeure à vérifier. Le résumé situe les événements en décembre 445 alors que le récit indique janvier 446 : la contradiction est conservée. À l'indice 160, un guillemet isolé dans la source a été traité comme une anomalie. Ces points restent consignés pour la phase de fidélité.

LanguageTool a produit 1 319 signalements sur une version préparatoire, dont 1 209 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 531 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 899 blocs correspondant au Markdown, avec vingt-cinq séparateurs. SHA-256 du corps français : `cd3253d0dbb7633846c4e03fe9a7869d082f4b5d24a6108e4664665d5d804a91`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1309 : première vérification terminée

Le corps original `OEBPS/Text/index_split_001.xhtml` du recueil 1300–1349 (SHA-256 `811c0ba3b37cfd574b7d8fae4c36e4d652c2bfaa366ac9898505fae133b7d071`) compte 795 paragraphes non vides. Les indices 0 à 794 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, nombres et formulations défectueuses. Vingt-deux séparateurs de scène ont été rétablis. À l'indice 78, le pronom source « mich » a été compris comme un réfléchi ; à l'indice 83, Sotho a été remplacé par Tifflor selon le contexte et, à l'indice 84, « Rune » a été interprété comme « Ruhe », le repos. À l'indice 160, KINGWORLD a été harmonisé en RINGWORLD. Ces interventions restent à examiner lors du contrôle de fidélité.

LanguageTool a produit 1 738 signalements sur une version préparatoire, dont 1 646 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 532 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 796 blocs correspondant au Markdown, avec vingt-deux séparateurs. SHA-256 du corps français : `451ba8de1ef16b3edb71b63807470e030b58756995a83f1d8317cde22eee463a`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1310 : première vérification terminée

Le corps original `OEBPS/Text/index_split_002.xhtml` du recueil 1300–1349 (SHA-256 `9d4e682c97aa0952e103001ddd5aae79b9010cfbe920f2e74044095127d65506`) compte 906 paragraphes non vides. Les indices 0 à 905 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, nombres et formulations défectueuses. Huit séparateurs de scène ont été rétablis. Aux indices 384–385, le nom Homer G. Adams coupé entre deux paragraphes a été réuni ; à l'indice 224, une négation corrompue a été interprétée selon le contexte. Aux indices 170 et 206, les graphies « Tintä Reagh » et « Murilla » ont été harmonisées en Tinta Raegh et Muchilla. À l'indice 870, l'original prévoit le retour du robot numéro trois hors du territoire puis indique que le groupe le rejoindra après la mission ; cette incohérence est conservée pour la vérification de fidélité.

LanguageTool a produit 1 322 signalements sur une version préparatoire, dont 1 167 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 477 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 906 blocs correspondant au Markdown, avec huit séparateurs. SHA-256 du corps français : `d2dddedf3f8e1f0d94d5449b04c437ec87f87c4bdacf7212fbe46e6dafc5f960`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1311 : première vérification terminée

Le corps original `OEBPS/Text/index_split_004.xhtml` du recueil 1300–1349 (SHA-256 `33544fee4f6fccdec429c188bdec4af160936f62e35845b046632f7cae63cd4f`) compte 510 paragraphes non vides. Les indices 0 à 509 ont été comparés et corrigés : titre manquant, passages étrangers, omissions, accords, dialogues, négations, attributions et formulations défectueuses. L'original ne contient aucun séparateur de scène isolé. À l'indice 5, « Elsanda » a été harmonisé en Elsande d'après le reste du récit ; à l'indice 159, « nous deux » a été rendu par « nous tous » selon les quatre personnages concernés. Ces interventions restent à examiner lors du contrôle de fidélité.

LanguageTool a produit 1 186 signalements sur une version préparatoire, dont 1 047 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 441 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 510 blocs correspondant au Markdown. SHA-256 du corps français : `38d555f71ba91bd49ee255bb1c731c1b46e82eb2e0b6097cd4d14662a075849c`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1312 : première vérification terminée

Le corps original `OEBPS/Text/index_split_006.xhtml` du recueil 1300–1349 (SHA-256 `e6f7db162920cf318e960ec792acfa38e74130df0c364da2175bef790f28b2cd`) compte 782 paragraphes non vides. Les indices 0 à 781 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, nombres et formulations défectueuses. Huit séparateurs de scène ont été rétablis. L'introduction à l'indice 3 situe le récit début mars 446 NGZ alors que les indices 107 et 203 indiquent janvier puis février ; ces dates contradictoires sont conservées. À l'indice 90, l'affirmation que les Kartanin n'utilisent jamais le paratau comme arme paraît contredire le rappel historique de l'indice 115. À l'indice 66, « Fehden », graphie source vraisemblablement corrompue, a été compris comme « félins ». Ces points restent à examiner lors du contrôle de fidélité.

LanguageTool a produit 1 691 signalements sur une version préparatoire, dont 1 581 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 432 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 783 blocs correspondant au Markdown, avec huit séparateurs. SHA-256 du corps français : `8566924d59ab3ef754c18b93a674963d94364a34cf332f15b098e42226e94239`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1313 : première vérification terminée

Le corps original `OEBPS/Text/index_split_008.xhtml` du recueil 1300–1349 (SHA-256 `020db885a355530a58dfafaa97d132fa870c91e90eabf44741ce276cbe04bb12`) compte 969 paragraphes non vides. Les indices 0 à 968 ont été comparés et corrigés : phrase anglaise, terme allemand, omissions, accords, dialogues, négations, attributions et formulations défectueuses. Dix séparateurs de scène ont été rétablis. Aux indices 141 et 143, l'original affirme d'abord que l'insensibilité au paratau ne peut être guérie, puis indique que certains essais ont réussi ; cette contradiction apparente est conservée pour le contrôle de fidélité.

LanguageTool a produit 1 618 signalements sur une version préparatoire, dont 1 423 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 448 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 970 blocs correspondant au Markdown, avec dix séparateurs. SHA-256 du corps français : `112f48c33c3a8f27f664b89ee2685def4fe0b64056dddc46fad1fe184d2d64ae`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1314 : première vérification terminée

Le corps original `OEBPS/Text/index_split_010.xhtml` du recueil 1300–1349 (SHA-256 `981aeda40059717cbcb798ab02bbae0b1c3892b8d0609fd0cfbd50f8f0de3dcd`) compte 1 058 paragraphes non vides. Les indices 0 à 1 057 ont été comparés et corrigés : passages anglais et allemands, omissions, accords, dialogues, négations, attributions et formulations défectueuses. Neuf séparateurs de scène ont été rétablis. À l'indice 25, l'original situe le groupe de galaxies à 40 années-lumière alors que l'indice 852 indique 40 millions ; les deux valeurs sont conservées et cette incohérence reste à examiner. Les graphies source « Phinwheel » à l'indice 10, « ALAMBRISA » à l'indice 802 et « WAGEID » à l'indice 845 ont été harmonisées en Pinwheel, ALAMBRISTA et WAGEIO d'après le contexte.

LanguageTool a produit 1 623 signalements sur une version préparatoire, dont 1 479 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 841 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 1 058 blocs correspondant au Markdown, avec neuf séparateurs. SHA-256 du corps français : `39e5e0530f44a2881df1101fbd1f32a6b4d87b1818d7f0938fcaf9fb84de3fdd`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1315 : première vérification terminée

Le corps original `OEBPS/Text/index_split_012.xhtml` du recueil 1300–1349 (SHA-256 `47c8a87cb61cde04274749659054f620f583cf09a4b95a7ae7a56e8cadf387ba`) compte 991 paragraphes non vides. Les indices 0 à 990 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, unités et formulations défectueuses. Six séparateurs de scène ont été rétablis. Les mots latins, la phrase en interkosmo et l'inscription « Made on Terra » sont conservés lorsqu'ils constituent des éléments explicites de l'intrigue ; l'inscription est accompagnée de sa traduction. À l'indice 127, les descriptions scientifiques des constantes d'Avogadro et de Rydberg proviennent de l'original et sont à revoir lors de la fidélité. L'indice 362 évoque sept sondes dans la deuxième vague alors que l'indice 397 en indique douze ; ces chiffres contradictoires sont conservés.

LanguageTool a produit 1 293 signalements sur une version préparatoire, dont 1 120 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 260 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 991 blocs correspondant au Markdown, avec six séparateurs. SHA-256 du corps français : `150f014f298df7a6344c0de8639ba53eaaa2f9960df90dc3ef65fa6a6882b371`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1316 : première vérification terminée

Le corps original `OEBPS/Text/index_split_014.xhtml` du recueil 1300–1349 (SHA-256 `7e93928b7e35c9f0816b61ecf8911e556d39e2b5858c8f3488077cd0c5a15488`) compte 778 paragraphes non vides. Les indices 0 à 777 ont été comparés et corrigés : titre omis, passages allemands et anglais, omissions, accords, dialogues, négations et formulations défectueuses. Seize séparateurs de scène ont été rétablis. À l'indice 129, la graphie source « Afekarr » a été harmonisée en Akkarr d'après le contexte ; à l'indice 570, la valeur d'altitude ambiguë est conservée pour la vérification de fidélité.

LanguageTool a produit 1 600 signalements sur une version préparatoire, dont 1 473 orthographiques essentiellement liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 383 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 779 blocs correspondant au Markdown, avec seize séparateurs. SHA-256 du corps français : `70c2f1e40d30f9425480d30224cce643252369ee09c0033c5368b7b5a31f6067`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1317 : première vérification terminée

Le corps original `OEBPS/Text/index_split_016.xhtml` du recueil 1300–1349 (SHA-256 `0459ae92764c48b74b96dc64516b27a0bb84847b42915b7e173f5717b1058466`) compte 970 paragraphes non vides. Les indices 0 à 969 ont été comparés et corrigés : titre omis, allemand résiduel, omissions, accords, dialogues, négations, attributions et formulations défectueuses. Dix séparateurs de scène ont été rétablis. La graphie source « Alska » à l'indice 91 et « Bessern » à l'indice 422 ont été harmonisées en Alaska et Bossem d'après le contexte.

LanguageTool a produit 1 390 signalements sur une version préparatoire, dont 1 267 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 677 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 971 blocs correspondant au Markdown, avec dix séparateurs. SHA-256 du corps français : `ed3c518bc22fa6894153cbd3d4208eb0b8c65bd2652affb168b4270f10022a26`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1318 : première vérification terminée

Le corps original `OEBPS/Text/index_split_018.xhtml` du recueil 1300–1349 (SHA-256 `8f44cb1c73e6061f71e3c0de3f2509186f9b9ec9c392f1a2cb40f48e0d1f6c17`) compte 763 paragraphes non vides. Les indices 0 à 762 ont été comparés et corrigés : titre omis, passages anglais et allemands, omissions, accords, dialogues, négations, attributions et formulations défectueuses. Quinze séparateurs de scène ont été rétablis. Deux passages coupés au milieu d'une phrase dans l'original ont été réunis ; les graphies source « PaiHiar », « Ijaricor » et « DORI-FERS » ont été harmonisées d'après le contexte en Pailliar, Ijarkor et DORIFER.

LanguageTool a produit 1 182 signalements sur une version préparatoire, dont 1 049 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 401 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 762 blocs correspondant au Markdown, avec quinze séparateurs. SHA-256 du corps français : `f86f732802959e1a622193830c2e45a6c141eb5a8e974e864ff07f27cdbfd4e7`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1319 : première vérification terminée

Le corps original `OEBPS/Text/index_split_022.xhtml` du recueil 1300–1349 (SHA-256 `6d0165241080f5b1e5acf313c558aeb995f7d55f9520f5f8f26f5f9605bd4d67`) compte 983 paragraphes non vides. Les indices 0 à 982 ont été comparés et corrigés, ainsi que les listes de conclusions : passages étrangers, omissions, accords, dialogues, négations et formulations défectueuses. Vingt-neuf séparateurs de scène ont été rétablis. La graphie source « Krovor » a été harmonisée en Korvor selon le contexte.

LanguageTool a produit 1 507 signalements sur une version préparatoire, dont 1 418 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 588 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 977 blocs correspondant au Markdown, avec vingt-neuf séparateurs. SHA-256 du corps français : `4a74b6e2473189d848713e9c6684aa932a62ccebd5c02d86fb25e6f839438ea3`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1320 : première vérification terminée

Le corps original `OEBPS/Text/index_split_024.xhtml` du recueil 1300–1349 (SHA-256 `5359804d30f15146e137c80c8361c3baee8c8fffebbd240a3a40621884d5b780`) compte 658 paragraphes non vides. Les indices 0 à 657 ont été comparés et corrigés : omissions, passages étrangers, accords, dialogues, négations, attributions, distances et formulations défectueuses. Les titres numérotés ont été séparés du texte quand nécessaire et protégés pour leur affichage.

LanguageTool a produit 1 127 signalements sur une version préparatoire, dont 1 010 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 692 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 660 blocs correspondant au Markdown. SHA-256 du corps français : `cb4bebf43319217ee019973b54cd77bc6c989ae3979c69cfe30e8ffbe3d1999b`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1321 : première vérification terminée

Le corps original `OEBPS/Text/index_split_026.xhtml` du recueil 1300–1349 (SHA-256 `c444f5e9e50c30d0d3ea18d5ae6726532f9e14ca3edf65fec879798ec1e2f159`) compte 724 paragraphes non vides. Les indices 0 à 723 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, noms et formulations défectueuses. Les titres numérotés mêlés à des paragraphes dans la source ont été séparés et protégés pour leur affichage.

LanguageTool a produit 1 714 signalements sur une version préparatoire, dont 1 630 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 876 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 734 blocs correspondant au Markdown. SHA-256 du corps français : `7330cb222699ab3e3ed8a5e52d9fb522f7e8c922ad8bdf30ff8fb61c8bae4566`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1322 : première vérification terminée

Le corps original `OEBPS/Text/index_split_028.xhtml` du recueil 1300–1349 (SHA-256 `4ab3bad5f26b693961f33d8125084f65501f92f0b4fa1ee785814f778b152bdc`) compte 878 paragraphes non vides. Les indices 0 à 877 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, unités et formulations défectueuses. Sept séparateurs de scène ont été rétablis. L'abréviation source « GO » à l'indice 629 a été harmonisée en GOI selon le contexte. Le résumé situe les événements en mai 446 NGZ alors que le résumé du numéro suivant indique avril ; les dates de la source ont été conservées pour examen ultérieur.

LanguageTool a produit 1 655 signalements sur une version préparatoire, dont 1 520 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 448 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 877 blocs correspondant au Markdown, avec sept séparateurs. SHA-256 du corps français : `946428d4e3e901cb7dae74816e98623d0cf1b72ee0de0b68e55820c020befa4e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1323 : première vérification terminée

Le corps original `OEBPS/Text/index_split_030.xhtml` du recueil 1300–1349 (SHA-256 `dc23ede7c6e9d3b33061f7529ff8a0d343eabf007e57672ca7566f171715a8ee`) compte 880 paragraphes non vides. Les indices 0 à 879 ont été comparés et corrigés : titre omis, passages étrangers, omissions, accords, dialogues, négations, attributions, noms et formulations défectueuses. Les douze titres numérotés et dix séparateurs de scène ont été préservés pour leur affichage. Les variantes source Elisande, Kumisch et Lemy ont été harmonisées en Elsande, Kunisch et Lenny selon le contexte. Aux indices 545 et 557, les indications temporelles de la source ne concordent pas exactement : les dates ont été conservées pour examen ultérieur.

LanguageTool a produit 1 800 signalements sur une version préparatoire, dont 1 691 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 591 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 878 blocs correspondant au Markdown, avec dix séparateurs. SHA-256 du corps français : `c7e9bb7e132e66f35dc9435e5ee9f4a8c5fcb9ba5c1d6a54178b8f514f40b41f`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1324 : première vérification terminée

Le corps original `OEBPS/Text/index_split_032.xhtml` du recueil 1300–1349 (SHA-256 `477fad9e2fb8ca6b3cf89e1bf70e6a4159eca5659d7632fd71fb9f455bfdadf9`) compte 909 paragraphes non vides. Les indices 0 à 908 ont été comparés et corrigés : titre omis, passages étrangers, omissions, accords, dialogues, négations, attributions, mesures et formulations défectueuses. Les six titres numérotés et vingt-six séparateurs de scène ont été préservés pour leur affichage. Les variantes source du nom de la commandante ont été harmonisées en Öglü Havvard. Aux indices 362 et 414, la source situe le message à 16 h 07 puis indique qu'il date de plus de six heures peu avant 20 h 30 : cette incohérence est conservée pour examen ultérieur. Les deux expressions de la langue fictive du peuple de Sid aux indices 654 et 660 sont conservées comme telles.

LanguageTool a produit 1 596 signalements sur une version préparatoire, dont 1 467 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 644 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 910 blocs correspondant au Markdown, avec vingt-six séparateurs. SHA-256 du corps français : `61b7d6cd59bde8d88e514b1746db3f881b109dee335020b0cf27b577446119f8`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1325 : première vérification terminée

Le corps original `OEBPS/Text/index_split_034.xhtml` du recueil 1300–1349 (SHA-256 `4621bfc3d86102230c3c754c0632bf6f559a2cb414167583fddb1a672442b66e`) compte 551 paragraphes non vides. Les indices 0 à 550 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les cinq titres numérotés ont été protégés pour leur affichage. La source indique six années-lumière pour le premier essai à l'indice 41, mais présente vingt années-lumière comme quatre fois la longueur de cet essai à l'indice 312 ; ces indications sont conservées pour examen ultérieur.

LanguageTool a produit 1 628 signalements sur une version préparatoire, dont 1 493 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 419 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 552 blocs correspondant au Markdown. SHA-256 du corps français : `7893b9d81213b3d7c20680aee248e42f863534d69d847d48469d1e14b0bf63d2`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1326 : première vérification terminée

Le corps original `OEBPS/Text/index_split_036.xhtml` du recueil 1300–1349 (SHA-256 `8e452677d93d7e0e3462c8b8ddfc74d64e8bf7c19f5f05fd943ba8cd229c000b`) compte 851 paragraphes non vides. Les indices 0 à 850 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres numérotés et dix-sept séparateurs de scène ont été préservés pour leur affichage. La date de juin 446 NGZ est associée à 4033 dans le résumé de ce numéro mais à 4039 dans celui du 1327 ; la source est conservée et l'incohérence reste à examiner. À l'indice 808, « hoffen » paraît être une erreur pour « offen » : la phrase a été comprise comme un passage à des opérations ouvertes, conformément au contexte ; cette interprétation reste à confirmer.

LanguageTool a produit 1 380 signalements sur une version préparatoire, dont 1 282 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 509 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 853 blocs correspondant au Markdown, avec dix-sept séparateurs. SHA-256 du corps français : `719dde785643abeb4424f72c895ff40c0ec9939a41e990a7e56c5192ecf0244e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1327 : première vérification terminée

Le corps original `OEBPS/Text/index_split_038.xhtml` du recueil 1300–1349 (SHA-256 `b968f853a7fc10d1f84ad380e088007a2848d6dd756760a69587c330d720b776`) compte 1 103 paragraphes non vides. Les indices 0 à 1102 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix titres numérotés et quatorze séparateurs de scène ont été préservés pour leur affichage. À l'indice 1000, « gehen » paraît être une erreur de reconnaissance pour « sehen » : le passage a été compris comme « elle pouvait les voir » d'après le contexte ; cette interprétation reste à confirmer. Le résumé associe juin 446 NGZ à 4039, tandis que les numéros voisins indiquent 4033 : les dates sources sont conservées pour examen ultérieur.

LanguageTool a produit 1 487 signalements sur une version préparatoire, dont 1 299 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 532 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 1 103 blocs correspondant au Markdown, avec quatorze séparateurs. SHA-256 du corps français : `4d88be1fbca711882c5d9386dc652030da2168a7e012053fd71eeca39046e3db`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1328 : première vérification terminée

Le corps original `OEBPS/Text/index_split_040.xhtml` du recueil 1300–1349 (SHA-256 `7bb8a121839e295cfa8c7c522f5b35755af744913e26ffc10b1712687def5e19`) compte 817 paragraphes non vides. Les indices 0 à 816 ont été comparés et corrigés : titre d'épilogue omis, passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept titres de chapitre et vingt-deux séparateurs de scène ont été préservés pour leur affichage. Les coquilles source « Salaam Sun », « Siirt », « Sim » et « San » ont été harmonisées en Salaam Siin ; la variante « Nambicu am wada » à l'indice 508 a été harmonisée en Nambicu ara wada selon les autres occurrences.

LanguageTool a produit 2 090 signalements sur une version préparatoire, dont 1 941 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l'alignement indicatif sont conservés dans le dossier temporaire. Les 425 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 819 blocs correspondant au Markdown, avec vingt-deux séparateurs. SHA-256 du corps français : `42937d633885df6a4eced38ee4487ba3496136510a5f3b9c7633dbc33de84482`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1329 : première vérification terminée

Le corps original `OEBPS/Text/index_split_044.xhtml` du recueil 1300–1349 (SHA-256 `e65244c3d0e931bf492d4fe50cd9d090243c2c84486a9fbf113606078069f36a`) compte 882 paragraphes non vides. Les indices 0 à 881 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six titres de chapitre et quatorze séparateurs de scène ont été préservés pour leur affichage. À l’indice 418, la phrase source « Aber denke und fühle wie Demeter » est comprise à la première personne d’après le contexte ; à l’indice 482, « Kaieng » est harmonisé en Kaleng. Ces interprétations restent à vérifier lors de l’examen approfondi.

LanguageTool a produit 1 642 signalements sur une version préparatoire, dont 1 495 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 432 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 883 blocs correspondant au Markdown, avec quatorze séparateurs. SHA-256 du corps français : `c4e13dfd3afba01da1e497f5ae58c3a54eb9e9f92feb369fd3a7bbccf91a4657`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1330 : première vérification terminée

Le corps original `OEBPS/Text/index_split_046.xhtml` du recueil 1300–1349 (SHA-256 `48cabf7b871f70a5ce99cb49090249c5e19c9ded1f57117c835852d4dc2c9fa1`) compte 982 paragraphes non vides. Les indices 0 à 981 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les neuf titres de chapitre et quatre séparateurs de scène ont été préservés pour leur affichage. La liste de personnages donne « Jaffas Rozoll » à l’indice 10 alors que le récit utilise Taffas ; cette dernière forme a été retenue. L’indice 378 indique « Sahl » comme nom commun alors que les personnages sont appelés Dahl-Dohl et Dahl-Neek : la contradiction est conservée. À l’indice 607, l’unité « Megasekunde » est conservée malgré son caractère suspect dans le contexte technique ; elle reste à vérifier.

LanguageTool a produit 1 184 signalements sur une version préparatoire, dont 1 048 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 609 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 982 blocs correspondant au Markdown, avec quatre séparateurs. SHA-256 du corps français : `178895e18d606d16b5b67e1813b59fe90e3488eb09eb289fa169ee22eadbf353`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1331 : première vérification terminée

Le corps original `OEBPS/Text/index_split_048.xhtml` du recueil 1300–1349 (SHA-256 `d06f2ff3ac16096f981c82e3e466ade1b749697caa0df7708391181956217676`) compte 1 064 paragraphes non vides. Les indices 0 à 1063 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres de chapitre et treize séparateurs de scène ont été préservés pour leur affichage ; un astérisque source inséré au milieu d’une phrase entre les indices 138 et 140 a été écarté et la phrase réunie. Les variantes source Dekroed, Tooman et Hendrosh ont été harmonisées en Dokroed, Toomoan et Hendroshk. La source situe son résumé en août 448 NGZ et en 4033 de l’ancien calendrier : ces dates appellent une vérification ultérieure par rapport aux numéros voisins. Aux indices 717–721, quatre Nakken sont capturés alors que le décompte mentionne les numéros 24 et 25 ; la contradiction a été conservée.

LanguageTool a produit 1 449 signalements sur une version préparatoire, dont 1 353 orthographiques surtout liés aux noms propres et aux termes de la série ; les autres ont été examinés et les corrections pertinentes appliquées. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 767 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 1 064 blocs correspondant au Markdown, avec treize séparateurs. SHA-256 du corps français : `6243ecc25485b1177a4ec01dd1597baf612843e28ddaa56529bf95cf016ff7a0`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1332 : première vérification terminée

Le corps original `OEBPS/Text/index_split_050.xhtml` du recueil 1300–1349 (SHA-256 `d0f7755c95d5187fc089f9e8dd0675e490c46ab9fe40fa9fb9d5c95df8a94c9b`) compte 683 paragraphes non vides. Les indices 0 à 682 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept titres de chapitre ont été conservés pour leur affichage ; l’original extrait ne comporte pas de séparateur de scène. À l’indice 149, la mention technique « double page avec image » a été retirée du récit ; la présence et le contenu de cette illustration dans une autre édition restent à vérifier. Les variantes source Gawron et Lalnish ont été harmonisées en Gavvron et Lainish. Le nom Aldruizantaro à l’indice 322 diffère de la forme Aldruitanzaro retenue au numéro 1299 et reste à confirmer ; les descriptions du nombre de bras appellent également un contrôle entre épisodes.

LanguageTool a produit 1 407 signalements sur une version préparatoire, dont 1 255 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 417 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 689 blocs correspondant au Markdown. SHA-256 du corps français : `c24577f134215ba5072fded1568f79a757d7151e2fa7564ecea0443a07e354f6`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1333 : première vérification terminée

Le corps original `OEBPS/Text/index_split_052.xhtml` du recueil 1300–1349 (SHA-256 `d7b41ff44904a097fad9fc2cbbca5ce6be8ddbd0a84d1c77e903fd2b5dedb6a1`) compte 836 paragraphes non vides. Les indices 0 à 835 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six titres de chapitre et vingt-quatre séparateurs de scène ont été préservés pour leur affichage. Les coquilles source Sarfex, Cranjcar et Granicar ont été harmonisées en Sarrex et Granjcar ; les variantes Arrhamaan et Arrhaaman ont été harmonisées en Arrhaaman et restent à confirmer. Les références à 446 NGZ et au 18 septembre ont été rétablies dans la traduction.

LanguageTool a produit 1 242 signalements sur une version préparatoire, dont 1 132 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 604 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 837 blocs correspondant au Markdown, avec vingt-quatre séparateurs. SHA-256 du corps français : `6955ad30229cdb5c294325458f1f6f005887a626db6ba73ec11e1251053277c1`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1334 : première vérification terminée

Le corps original `OEBPS/Text/index_split_054.xhtml` du recueil 1300–1349 (SHA-256 `2537f58c8d174cba7151c474f6e10c426ca84939eebe3f146a32fd24d3e8c436`) compte 1 019 paragraphes non vides. Les indices 0 à 1018 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept titres de chapitre et vingt séparateurs de scène ont été préservés pour leur affichage. À l’indice 95, la source indique un repérage au sud alors que les indices adjacents situent l’émetteur au nord ; cette incohérence est conservée pour vérification ultérieure. La liste de personnages donne « OSFARI » et le récit « OSFAR I » ou « OSFAR » : la forme OSFAR I a été retenue dans la liste et les formes du récit conservées.

LanguageTool a produit 1 173 signalements sur une version préparatoire, dont 1 022 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 482 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 1 020 blocs correspondant au Markdown, avec vingt séparateurs. SHA-256 du corps français : `612cdfc4bf6dcd144b67a5a15c53be80ffd3e739675c1d84bf6160956d1f52e8`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1335 : première vérification terminée

Le corps original `OEBPS/Text/index_split_056.xhtml` du recueil 1300–1349 (SHA-256 `0824376e6e9da73ac3382998faec89c66691948b7cfc3c55352f5f9aa60c0484`) compte 777 paragraphes non vides. Les indices 0 à 776 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six titres de chapitre et quinze séparateurs de scène ont été préservés pour leur affichage. Le résumé situe les événements en octobre 446 NGZ alors que le récit commence le 25 septembre 446 et couvre les quatre mois suivants : cette chronologie reste à vérifier. Les variantes source Arfrar et Afrar ont été harmonisées en Afrar. À l’indice 321, une phrase allemande incohérente a été interprétée comme une invitation à tenir compte des nerfs des interlocuteurs ; ce passage reste à confirmer.

LanguageTool a produit 1 151 signalements sur une version préparatoire, dont 1 028 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 455 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 778 blocs correspondant au Markdown, avec quinze séparateurs. SHA-256 du corps français : `a372e0eef31fbaa62c68894e6e2cbb69db74b56cbfa13b9a677990fa7aeabd2a`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1336 : première vérification terminée

Le corps original `OEBPS/Text/index_split_058.xhtml` du recueil 1300–1349 (SHA-256 `6ab4c41f72ec1bc656acafd12fdd1758536ba2336f1229ef3e2af0e9a1925cd5`) compte 806 paragraphes non vides. Les indices 0 à 805 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les neuf titres de chapitre et neuf séparateurs de scène ont été préservés pour leur affichage. À l’indice 32, le terme source « Prischen » est corrompu ; la formulation retenue suppose une pincée et reste à confirmer. À l’indice 724, « planète Verth » a été corrigé en Gatas d’après le contexte ; Verth est le nom du système. À l’indice 765, l’original indique que la perspective de la violence rend Tifflor heureux, malgré la phrase suivante : ce passage contradictoire est conservé pour vérification de fidélité.

LanguageTool a produit 1 532 signalements sur une version préparatoire, dont 1 382 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 571 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 807 blocs correspondant au Markdown, avec neuf séparateurs. SHA-256 du corps français : `3ec34133cfb5f169709a9fd18c0adfd05377a799c08244c04146a9716faec50c`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1337 : première vérification terminée

Le corps original `OEBPS/Text/index_split_060.xhtml` du recueil 1300–1349 (SHA-256 `510e95f8c3063ea52e36e283b92a9b35a5df38164eba8efe6fc5cdae65fb8cfd`) compte 712 paragraphes non vides. Les indices 0 à 711 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les neuf titres de chapitre et l’épilogue ont été préservés pour leur affichage ; l’original extrait ne comporte pas de séparateur de scène. À l’indice 194, la mention technique « image 1 » a été retirée du récit ; la présence et le contenu de l’illustration restent à vérifier. La coquille source Pao-Lin à l’indice 419 a été corrigée en Dao-Lin. À l’indice 410, le mot fictif « raknor », expliqué aux indices 617–620 comme sacré ou interdit, a guidé l’interprétation du passage sur l’intimité ; celle-ci reste à confirmer. Les changements de narrateur présents dans l’original ont été conservés.

LanguageTool a produit 1 662 signalements sur une version préparatoire, dont 1 542 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 625 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 716 blocs correspondant au Markdown. SHA-256 du corps français : `566c2e1d58f7699073e351ad6952cb65e8676dd2f9011508f7082c8c4a5a6d01`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1338 : première vérification terminée

Le corps original `OEBPS/Text/index_split_062.xhtml` du recueil 1300–1349 (SHA-256 `06829ff77a8b60e2b425130aa3d78b80e4f56c93a21569f3be6a7efb3f8071fb`) compte 677 paragraphes non vides. Les indices 0 à 676 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept titres de chapitre ont été préservés ; l’extraction ne comporte pas de séparateur de scène. À l’indice 3, l’année manque dans la source ; 446 NGZ a été retenu d’après les épisodes voisins et reste à confirmer. À l’indice 565, la chronologie des jours est contradictoire dans l’original et conservée pour vérification. Les mentions techniques « Image 1 » et « Image 2 » aux indices 434 et 597 ont été retirées ; la présence et le contenu des illustrations restent à vérifier.

LanguageTool a produit 965 signalements sur une version préparatoire, dont 783 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 495 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 678 blocs correspondant au Markdown. SHA-256 du corps français : `3729b5d205d27294531f6844cddbd0ceaebbbbbfee38a5464356216a56b7c688`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1339 : première vérification terminée

Le corps original `OEBPS/Text/index_split_066.xhtml` du recueil 1300–1349 (SHA-256 `bf048b34d75b940ef887e44e0157c72251cdb08595a73ba043c4e3bb5bca56f6`) compte 712 paragraphes non vides. Les indices 0 à 711 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les cinq titres de chapitre et vingt-cinq séparateurs de scène ont été préservés pour leur affichage. La chronologie du souvenir d’Ijarkor, situé à plus de 40 000 années standard de Som à l’indice 167, mérite une vérification complémentaire avec les durées rapportées ailleurs dans le récit.

LanguageTool a produit 1 414 signalements sur une version préparatoire, dont 1 303 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 459 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 713 blocs correspondant au Markdown, avec vingt-cinq séparateurs. SHA-256 du corps français : `867e45765e21140a93fcc3e6a20cf7f6cea2c130320ffa075b801338edaa3250`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1340 : première vérification terminée

Le corps original `OEBPS/Text/index_split_068.xhtml` du recueil 1300–1349 (SHA-256 `b2b474818b49ec2b89c02f8a1e0d73a225566aa10f9da60daf87e068b7113213`) compte 610 paragraphes non vides. Les indices 0 à 609 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les cinq titres de chapitre ont été préservés ; l’extraction ne comporte pas de séparateur de scène. À l’indice 112, la mention technique « Bild 1 » n’a pas été conservée dans le récit : la présence et le contenu de l’illustration restent à vérifier. À l’indice 144, la source corrompue « vier gauf » a été rendue par l’image d’un poids retiré, à confirmer. Les indices 551 et 589 donnent respectivement trois à cinq et cinq à six sources de perturbation supposées ; cette différence demeure à vérifier.

LanguageTool a produit 1 372 signalements sur une version préparatoire, dont 1 307 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 424 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 611 blocs correspondant au Markdown. SHA-256 du corps français : `79138cdfa2e8ea8d09b1e89062a153d71459c10c5db311b44ca93df24fc2094e`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1341 : première vérification terminée

Le corps original `OEBPS/Text/index_split_070.xhtml` du recueil 1300–1349 (SHA-256 `73b827fdd96e191f6501e8aafbf6c4ec762d80ffed0d276e9de992c5fbe3b7f5`) compte 702 paragraphes non vides. Les indices 0 à 701 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres de chapitre et l’épilogue ont été préservés ; l’extraction ne comporte pas de séparateur de scène. Les mentions techniques d’illustrations aux indices 56 et 384 ont été retirées ; la présence et le contenu de ces illustrations restent à vérifier. Aux indices 148–149, le total annoncé de sept coupoles ne correspond pas au détail qui en énumère huit ; aux indices 212 et 252, la cargaison est successivement donnée pour soixante-dix et sept millions de gouttes. Ces contradictions sont conservées pour vérification ultérieure. La gravité de Kumai à l’indice 98 est corrompue dans l’extraction et reste à confirmer.

LanguageTool a produit 1 624 signalements sur une version préparatoire, dont 1 495 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 619 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 703 blocs correspondant au Markdown. SHA-256 du corps français : `ab6c48c4d260c2c92c970f255c2e76b54da7993f4077b06ff7366840c7eddf5a`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1342 : première vérification terminée

Le corps original `OEBPS/Text/index_split_072.xhtml` du recueil 1300–1349 (SHA-256 `65d936339efce96886844377f248105941497c445dceeb7ab78f7057f2aea240`) compte 699 paragraphes non vides. Les indices 0 à 698 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres de chapitre ont été préservés ; l’extraction ne comporte pas de séparateur de scène. Les mentions techniques d’illustrations aux indices 173 et 504 ont été retirées ; la présence et le contenu de ces illustrations restent à vérifier.

LanguageTool a produit 1 396 signalements sur une version préparatoire, dont 1 237 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 818 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 707 blocs correspondant au Markdown. SHA-256 du corps français : `38f707eb8f062b0e3790595f9732586851f7e5d7383c6548956c3c8b704541e3`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1343 : première vérification terminée

Le corps original `OEBPS/Text/index_split_074.xhtml` du recueil 1300–1349 (SHA-256 `1a8e70e299564fb1b5130e488839683f981cfc02d2a2129179f96b819b54c3a8`) compte 758 paragraphes non vides. Les indices 0 à 757 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Le prologue et les neuf titres de chapitre ont été préservés ; l’extraction ne comporte pas de séparateur de scène. Les mentions techniques d’illustrations aux indices 100, 189 et 237 ont été retirées ; la présence et le contenu de ces illustrations restent à vérifier. Le nom du médecin figure sous la forme « Virsenen » à l’indice 10 et « Visenen » dans le récit ; cette dernière a été conservée, à confirmer.

LanguageTool a produit 1 637 signalements sur une version préparatoire, dont 1 524 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 634 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 759 blocs correspondant au Markdown. SHA-256 du corps français : `c8659571fb96c69711cc4e07eadd926b6c8266682196c6875503587320ac2a73`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1344 : première vérification terminée

Le corps original `OEBPS/Text/index_split_076.xhtml` du recueil 1300–1349 (SHA-256 `6db3037df46678d832e077f31f43e3150ea3d2f094759a1351507cb66cfde9d2`) compte 940 paragraphes non vides. Les indices 0 à 939 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres de chapitre et seize séparateurs de scène ont été préservés pour leur affichage. À l’indice 143, le mot allemand corrompu « verpufft » a été interprété d’après le contexte comme une référence au déroulement de la régénération. La source appelle l’épouse de Fjeddo « Carance » à l’indice 483 et « Clarence » à partir de l’indice 829 ; ces variantes restent à vérifier. Le nom de la Zatara apparaît sous les formes « Aldruizantaro » et « Aldruizataro » aux indices 214 et 692 ; la différence est conservée pour vérification. À l’indice 689, l’attribution d’une réplique à l’hybride paraît ambiguë au regard du contexte et reste à examiner.

LanguageTool a produit 1 655 signalements sur une version préparatoire, dont 1 515 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 527 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 940 blocs correspondant au Markdown, avec seize séparateurs. SHA-256 du corps français : `a935e6ba986a124b2ee8a7445b0bef0d88e6809c4dfd1c894518d5f5e708f893`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1345 : première vérification terminée

Le corps original `OEBPS/Text/index_split_078.xhtml` du recueil 1300–1349 (SHA-256 `60398b33ecc356d21716204e80c0cbdffe238e7a3af54617694ebf7bfcad1809`) compte 1 125 paragraphes non vides. Les indices 0 à 1 124 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les neuf titres de chapitre et huit séparateurs de scène ont été préservés pour leur affichage.

LanguageTool a produit 1 774 signalements sur une version préparatoire, dont 1 607 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 860 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 1 125 blocs correspondant au Markdown, avec huit séparateurs. SHA-256 du corps français : `344889bd17b5b2808450e390da87401a76c1e793049ae2e6860bed1ec8310ceb`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1346 : première vérification terminée

Le corps original `OEBPS/Text/index_split_080.xhtml` du recueil 1300–1349 (SHA-256 `d5407388e617a63492e4d7f630469dd38548e29c917f3c1dbda081550d91fa25`) compte 523 paragraphes non vides. Les indices 0 à 522 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six titres de chapitre ont été préservés pour leur affichage ; l’extraction ne comporte pas de séparateur de scène. Le titre de la source est « Entscheidung im Raumfort » ; le résumé et les métadonnées mentionnent aussi le numéro du fort 3201. À l’indice 14, une phrase allemande corrompue a été reconstruite suivant le contexte : King se maîtrise comme les autres élèves. À l’indice 500, la mention technique « Bild 1 » a été retirée de la phrase ; la présence et le contenu de l’illustration restent à vérifier.

LanguageTool a produit 1 496 signalements sur une version préparatoire, dont 1 381 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 547 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 528 blocs correspondant au Markdown. SHA-256 du corps français : `f2fd9f0bd90a63ab2e199754d4466c6d59981c1020800432e291ee8685bb5cd1`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1347 : première vérification terminée

Le corps original `OEBPS/Text/index_split_082.xhtml` du recueil 1300–1349 (SHA-256 `6f5245dd515380fcb2a97c5143e722e6294c91a996b534c332294101562bf59e`) compte 544 paragraphes non vides. Les indices 0 à 543 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six titres de chapitre ont été préservés pour leur affichage ; l’extraction ne comporte pas de séparateur de scène. À l’indice 67, la mention technique « Bild 1 » est absente du texte français ; la présence et le contenu de l’illustration restent à vérifier. À l’indice 454, l’original décrit une orbite comme non circulaire puis ronde : cette contradiction est conservée à examiner. La désignation du chasseur est altérée à l’indice 260 et apparaît comme IG-331 ailleurs ; cette dernière forme a été retenue. Le nom du scientifique apparaît sous deux formes aux indices 95 et 168, à confirmer.

LanguageTool a produit 1 762 signalements sur une version préparatoire, dont 1 633 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 565 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 551 blocs correspondant au Markdown. SHA-256 du corps français : `a6357fc1c94847dc239fbfc946705b26bdf443d0b7a015a77a6373f9944d3a32`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1348 : première vérification terminée

Le corps original `OEBPS/Text/index_split_084.xhtml` du recueil 1300–1349 (SHA-256 `51cec20be7e5f84b7a25c2b920ac1e5c9127c24bdbe529ac92f0a37ac98b0b80`) compte 612 paragraphes non vides. Les indices 0 à 611 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les douze titres de chapitre ont été préservés pour leur affichage ; l’extraction ne comporte pas de séparateur de scène. À l’indice 204, la source dit que la capsule est impossible à localiser alors que le paragraphe suivant décrit son sauvetage : la contradiction est conservée à examiner. Les phrases corrompues aux indices 248 et 261 ont été reconstruites selon le contexte : les douze galaxies simultanément et les publics visés. À l’indice 39, « Kaum » a été interprété comme « Raum » ; à l’indice 540, « ESTARTU-Fischer » comme défenseur d’ESTARTU. À l’indice 413, la mention technique « Bild 1 » a été retirée ; la présence et le contenu de l’illustration restent à vérifier.

LanguageTool a produit 1 757 signalements sur une version préparatoire, dont 1 557 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 398 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 612 blocs correspondant au Markdown. SHA-256 du corps français : `ff642626ddebcff6cbf12636d2fbccd9f87c43b90c8496b1665267e826d46bf4`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1349 : première vérification terminée

Le corps original `OEBPS/Text/index_split_088.xhtml` du recueil 1300–1349 (SHA-256 `84d127be4a62c3e595a8da1bbc66af0fd3dc474516addd11392682a942edd9de`) compte 535 paragraphes non vides. Les indices 0 à 534 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les titres des deux livres, les neuf numéros de chapitre présents et l’épilogue ont été préservés ; l’extraction ne comporte ni chapitre 4 distinct ni séparateur de scène. À l’indice 3, la phrase allemande tronquée a été complétée suivant le contexte ; à l’indice 28, une formulation allemande est grammaticalement incertaine et reste à examiner. À l’indice 503, l’avertissement corrompu a été interprété d’après le contexte comme une mise en garde contre une catastrophe provoquée par les gouttes de Paratau. À l’indice 105, la mention technique « Bild 1 » a été retirée ; la présence et le contenu de l’illustration restent à vérifier. Le nombre 128 à l’indice 532, qui paraît être un numéro de page, a été écarté du récit.

LanguageTool a produit 1 827 signalements sur une version préparatoire, dont 1 665 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 397 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 537 blocs correspondant au Markdown. SHA-256 du corps français : `4f83352ed9151780a7ebd880f631c02c8d6cbfc72ba5e2f6b40b75f8d3c6a924`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1350 : première vérification terminée

Le corps original `OEBPS/Text/index_split_020.xhtml` du recueil 1350–1399 (SHA-256 `eba2de8757b048b7f3b79f26d756ccaa085b37e48998b488d542924ae16d38b8`) compte 516 paragraphes non vides. Les indices 0 à 515 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six titres de chapitre ont été préservés pour leur affichage ; l’extraction ne comporte pas de séparateur de scène. À l’indice 31, la description des cinq étoiles est corrompue : deux rouges, une bleue et deux vertes ont été retenues d’après les indices 149–150. Aux indices 40–41, la source mentionne 21 heures puis près de quatre jours d’inconscience ; cette incohérence reste à examiner. La phrase de l’indice 193 est tronquée ou corrompue ; son sens exact reste à vérifier. Les mentions techniques d’illustrations aux indices 124 et 300 sont absentes du texte français ; la présence et le contenu de ces illustrations restent à vérifier.

LanguageTool a produit 1 245 signalements sur une version préparatoire, dont 1 131 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 495 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 516 blocs correspondant au Markdown. SHA-256 du corps français : `0bc3e0bcd4b1a726f1f659ceac4d8b1aaa4069b5641410837af006a6a5c51654`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1351 : première vérification terminée

Le corps original `OEBPS/Text/index_split_042.xhtml` du recueil 1350–1399 (SHA-256 `dc2a72845f433525de4292750d16219a2cfcf231632579f66e128d7995f3c85d`) compte 680 paragraphes non vides. Les indices 0 à 679 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres de chapitre et le séparateur de scène ont été préservés pour leur affichage. À l’indice 72, la mention technique « Bild 1 » a été retirée ; la présence et le contenu de l’illustration restent à vérifier. À l’indice 190, « überlebt » a été interprété comme « erlebt » suivant le contexte. À l’indice 663, la généalogie situe un ancêtre deux siècles avant une naissance tout en le désignant comme arrière-grand-père : cette apparente contradiction reste à examiner.

LanguageTool a produit 1 575 signalements sur une version préparatoire, dont 1 417 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 588 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 681 blocs correspondant au Markdown. SHA-256 du corps français : `e9083e8f8ae7e6e1ce0b4df1eea045fae4ebaa220eab09d7a39b3cf0c83451e7`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1352 : première vérification terminée

Le corps original `OEBPS/Text/index_split_064.xhtml` du recueil 1350–1399 (SHA-256 `eee54177e1cda44d90bbf4b2e1e2a74f19e021768d3aaa91f1a521b0720438de`) compte 629 paragraphes non vides. Les indices 0 à 628 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit titres de chapitre et l’épilogue ont été préservés ; l’extraction ne comporte pas de séparateur de scène. À l’indice 148, la source indique que l’accès est accordé aux Kekkerek pour des raisons disciplinaires : cette formulation inhabituelle reste à examiner. À l’indice 566, un guillemet initial manifestement parasite a été écarté ; à l’indice 569, le mot corrompu « Gefährde » a été interprété comme « Gefährte », le compagnon.

LanguageTool a produit 1 543 signalements sur une version préparatoire, dont 1 292 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 648 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 630 blocs correspondant au Markdown. SHA-256 du corps français : `4084c48cf226b21efff6f8d7d967233c070dc7e2578ce1848719037c83decb0d`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1353 : première vérification terminée

Le corps original `OEBPS/Text/index_split_086.xhtml` du recueil 1350–1399 (SHA-256 `cb416f7847128cb486e4bdad3d2c30b16a825940d1bb285613080a83f08a2122`) compte 766 paragraphes non vides. Les indices 0 à 765 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix numéros de chapitre ont été préservés pour leur affichage ; l’extraction ne comporte pas de séparateur de scène. Les indices 344, 359–365 donnent des indications de durée qui paraissent incompatibles entre le 28 février et le 3 mars ; cette chronologie reste à examiner. À l’indice 444, la source attribue une réplique à Tifflor alors que la suivante le montre répondre : l’attribution reste incertaine. Le mot allemand « Kohldampf », discuté dans le dialogue, est conservé avec son sens français dans le texte.

LanguageTool a produit 1 417 signalements sur une version préparatoire, dont 1 255 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 636 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 767 blocs correspondant au Markdown. SHA-256 du corps français : `52a0a44b32dc56d2bd551558282046d5522fcd5b23ab9809efa8920781d36768`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1354 : première vérification terminée

Le corps original `OEBPS/Text/index_split_090.xhtml` du recueil 1350–1399 (SHA-256 `99494ee3a3c0369905de1293af8e0ddc292af3157638593a178595149b108dd4`) compte 703 paragraphes non vides. Les indices 0 à 702 ont été comparés et corrigés : passages étrangers, omissions, accords de la narratrice, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit numéros de chapitre et le séparateur de scène ont été préservés pour leur affichage. À l’indice 245, la source désigne une navigatrice alors que le contexte aux indices 244 et 247 identifie l’astrogateur Muron ; cette dernière attribution a été retenue. À l’indice 254, le pronom allemand « il » a été interprété comme une erreur pour la narratrice, qui décrit elle-même la conversation. Le jeu de mots autour du petit-déjeuner Käramix a été adapté en français ; le terme désigne une préparation au fromage et au fromage blanc.

LanguageTool a produit 1 480 signalements sur une version préparatoire, dont 1 352 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 555 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 704 blocs correspondant au Markdown. SHA-256 du corps français : `3ad14bb43a3d1addf283906acddee19011347d74920953a1d5a13e0ff7d4521f`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1355 : première vérification terminée

Le corps original `OEBPS/Text/index_split_092.xhtml` du recueil 1350–1399 (SHA-256 `dae1bdd889831923719f663827574e56c87ffe7fbc35a4e90d3a14c3e592cb87`) compte 552 paragraphes non vides. Les indices 0 à 551 ont été comparés et corrigés : passages en italien et en allemand, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix titres de sections ont été préservés ; l’extraction ne comporte pas de séparateur de scène. À l’indice 10, le nom altéré « Oerek Fumey » a été harmonisé en Derek Furney suivant le récit. Aux indices 179 et 182, la position du corps de Freiling semble contradictoire ; à l’indice 184, le diamètre de dix mètres et demi attribué aux câbles paraît inhabituel. Les indices 517 et 523 situent la captivité à dix-sept ans puis seize ans et demi : ces points restent à vérifier.

LanguageTool a produit 1 141 signalements sur une version préparatoire, dont 1 032 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 398 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 553 blocs correspondant au Markdown. SHA-256 du corps français : `82c76f1c702154aa77440df305a16335c8575f5c0e4a4db9a7e6b94bc4effd37`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1356 : première vérification terminée

Le corps original `OEBPS/Text/index_split_094.xhtml` du recueil 1350–1399 (SHA-256 `42a411a87180ffce9f0e100c8fbf85be3a9e5d098fb586a3da8a048f85fe301b`) compte 546 paragraphes non vides. Les indices 0 à 545 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les cinq numéros de chapitre ont été préservés pour leur affichage ; l’extraction ne comporte pas de séparateur de scène. À l’indice 18, le point d’interrogation manifestement parasite a été corrigé ; à l’indice 34, « Baumboot » a été interprété comme une corruption de « Raumboot », la navette. L’indice 176 évoque une hausse de la constante psi alors que les indices 27 et 480 décrivent une baisse ; cette divergence de la source reste à examiner.

LanguageTool a produit 1 377 signalements sur une version préparatoire, dont 1 263 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 551 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 547 blocs correspondant au Markdown. SHA-256 du corps français : `f5e427c4e89ac3973764f45deb963e20806df21d9bb706f93cbb5c396eabf1ed`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1357 : première vérification terminée

Le corps original `OEBPS/Text/index_split_096.xhtml` du recueil 1350–1399 (SHA-256 `df828e59ed4ea9707f72f24b754fc0be0f029b0ec6a26a1ad2392d517d73040c`) compte 678 paragraphes non vides. Les indices 0 à 677 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix numéros de chapitre ont été préservés pour leur affichage ; à l’indice 418, le numéro 6 a été séparé du paragraphe narratif auquel la source l’accolait. L’extraction ne comporte pas de séparateur de scène. À l’indice 7, le nom altéré « Sue-EI-K'yons » a été harmonisé en Sue-El-K'yon d’après le reste du roman.

LanguageTool a produit 1 303 signalements sur une version préparatoire, dont 1 145 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 491 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 680 blocs correspondant au Markdown. SHA-256 du corps français : `5c5ba8a528d02f8a01699ba19a27cc3885a8dd6c505529403717db12e8b0bf19`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1358 : première vérification terminée

Le corps original `OEBPS/Text/index_split_098.xhtml` du recueil 1350–1399 (SHA-256 `0c5cc16929e6d86a25aaf96d8c037362720ccaba2354c0255a1aa97e76c6156b`) compte 760 paragraphes non vides. Les indices 0 à 759 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept numéros de chapitre et les trois séparateurs de scène ont été préservés pour leur affichage ; aux indices 107 et 540, le numéro a été séparé du paragraphe narratif auquel la source l’accolait. À l’indice 186, une négation allemande contredit le contexte immédiat : le passage a été interprété comme une possibilité de prendre des précautions. Aux indices 167 et 438, les noms altérés des vaisseaux ont été harmonisés en NARGA PUUR et NARGA SANT selon le contexte. Ces interprétations restent à examiner lors du contrôle approfondi.

LanguageTool a produit 1 452 signalements sur une version préparatoire, dont 1 263 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 529 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 762 blocs correspondant au Markdown. SHA-256 du corps français : `d6e93696009f67c285a39dd2f3356ad4d058c579548298f12797c57e32ed41d4`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1359 : première vérification terminée

Le corps original `OEBPS/Text/index_split_001.xhtml` du recueil 1350–1399 (SHA-256 `0b35ced6f311ba9b69c0d96d9f88d45a47265355fc5e4036e7cd16a75be556bc`) compte 652 paragraphes non vides. Les indices 0 à 651 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, noms et formulations défectueuses. Les trois numéros de chapitre, le prologue et l’épilogue ont été préservés pour leur affichage ; à l’indice 35, le numéro a été séparé du paragraphe narratif auquel la source l’accolait. L’extraction ne comporte pas de séparateur de scène. Aux indices 105, 335 et 344, le nom altéré « Uarkor » a été harmonisé en Ijarkor selon le contexte. À l’indice 383, la source nomme « Psianqs » comme planète natale ; Sanguin a été retenu d’après le récit. Ces interprétations restent à examiner lors du contrôle approfondi.

LanguageTool a produit 1 780 signalements sur une version préparatoire, dont 1 650 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 526 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 654 blocs correspondant au Markdown. SHA-256 du corps français : `073b014268e9b329ccf534dbb8604f3ef09ee93f466a43fc2a44ba48a7a367df`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1360 : première vérification terminée

Le corps original `OEBPS/Text/index_split_002.xhtml` du recueil 1350–1399 (SHA-256 `5a37f615a19321ceff1b8432c9917e65b1924995f1d64ffd0b9eb90cc0c87938`) compte 707 paragraphes non vides. Les indices 0 à 706 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Le paragraphe 257, absent du français, a été retraduit intégralement. Les six numéros de chapitre et quatorze séparateurs de scène ont été préservés pour leur affichage ; à l’indice 81, le numéro et le titre ont été séparés du paragraphe narratif auquel la source les accolait. À l’indice 136, la formulation allemande relative aux statues et à l’ancienne organisation demeure ambiguë. À l’indice 319, l’explication de la relativité paraît scientifiquement discutable ; elle est conservée selon la source. Ces points restent à examiner lors du contrôle approfondi.

LanguageTool a produit 1 738 signalements sur une version préparatoire, dont 1 566 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 483 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 712 blocs correspondant au Markdown. SHA-256 du corps français : `a01ebf9dd28052f3d424474e216158a147679a9433a9f9b290b28407628baba0`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1361 : première vérification terminée

Le corps original `OEBPS/Text/index_split_004.xhtml` du recueil 1350–1399 (SHA-256 `1d4cb876ef61e52ab3a4efab0670187684140abdceb71a8f1cb060a59b8703b9`) compte 545 paragraphes non vides. Les indices 0 à 544 ont été comparés et corrigés : titre manquant, omissions, passages étrangers, dialogues, négations, attributions et formulations défectueuses. Les cinq numéros de chapitre et vingt séparateurs de scène ont été préservés pour leur affichage. À l’indice 265, la source situe la fin du Silurien à 350 millions d’années ; cette indication scientifiquement discutable reste à examiner.

LanguageTool a produit 1 213 signalements sur une version préparatoire, dont 1 116 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 540 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 546 blocs correspondant au Markdown. SHA-256 du corps français : `30aedea80fdbe8b7181594a0f60331b23b0058d59804eaa6f81d8646b9837716`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1362 : première vérification terminée

Le corps original `OEBPS/Text/index_split_006.xhtml` du recueil 1350–1399 (SHA-256 `28a91fe895e0ea7d311a881b0f1205b7c8fb817b2bafd70b13088b4fe8c6b29b`) compte 610 paragraphes non vides. Les indices 0 à 609 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les cinq numéros de chapitre et douze séparateurs de scène ont été préservés pour leur affichage.

LanguageTool a produit 1 474 signalements sur une version préparatoire, dont 1 342 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 642 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 611 blocs correspondant au Markdown. SHA-256 du corps français : `4194aecb0cb35ceeb20c22716f685d98314559b4371fcba97db3d59f8975c9e7`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1363 : première vérification terminée

Le corps original `OEBPS/Text/index_split_008.xhtml` du recueil 1350–1399 (SHA-256 `93f72358d14d0743b8ccaaab23c7978cd6d64cc75a7e5d6e181cd9e100ea220d`) compte 579 paragraphes non vides. Les indices 0 à 578 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions et formulations défectueuses. Les six numéros de chapitre et trois séparateurs de scène ont été préservés pour leur affichage. L’introduction situe l’action en été 447 NGZ alors que l’indice 575 indique le 1er mars 447 ; cette divergence de la source reste à examiner.

LanguageTool a produit 1 019 signalements sur une version préparatoire, dont 923 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 419 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 580 blocs correspondant au Markdown. SHA-256 du corps français : `0bc3be5d846cf92135c4dfa9a507754c1bb984704285346ad716fcec034d9339`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1364 : première vérification terminée

Le corps original `OEBPS/Text/index_split_010.xhtml` du recueil 1350–1399 (SHA-256 `9ee0e85bcefad40583800ad533e0ce1c89fe073c12c6e8d1dfb201b3eb206241`) compte 770 paragraphes non vides. Les indices 0 à 769 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions et formulations défectueuses. Les sept numéros de chapitre et trois séparateurs de scène ont été préservés pour leur affichage. À l’indice 652, le numéro du chapitre 7 a été séparé du paragraphe narratif auquel la source l’accolait. Aux indices 408–409, une ponctuation isolée a été réunie avec la phrase précédant le séparateur. Les graphies Zimbou et Zimbo de la source ont été harmonisées en Zimbon selon les épisodes précédents ; ce choix reste à examiner.

LanguageTool a produit 1 117 signalements sur une version préparatoire, dont 949 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 598 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 771 blocs correspondant au Markdown. SHA-256 du corps français : `7bbfeedd2a83762a1d39b4023cd002e7be87f96ee44bd64becafc09baef119de`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1365 : première vérification terminée

Le corps original `OEBPS/Text/index_split_012.xhtml` du recueil 1350–1399 (SHA-256 `36f0a4fa15ca2658c2b03bbef6f58e501e7847435aa42d7f4ab604ff7cc5ec1e`) compte 656 paragraphes non vides. Les indices 0 à 655 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, noms et formulations défectueuses. Les sept numéros de chapitre présents et les deux séparateurs de scène ont été préservés pour leur affichage ; la source ne comporte pas de chapitre 4. À l’indice 579, le numéro du chapitre 8 a été séparé du paragraphe narratif auquel la source l’accolait. Les noms descriptifs allemands des Benguel ont été rendus en français. À l’indice 307, le narrateur affirme qu’Eserfim n’a plus peur de Beodu tout en conservant une forte appréhension à son égard ; cette nuance apparente de la source reste à examiner.

LanguageTool a produit 1 631 signalements sur une version préparatoire, dont 1 389 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 524 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 652 blocs correspondant au Markdown. SHA-256 du corps français : `418a0fe5b7f5f9d3bc4e3ec6483769d24e15a0993455660d3d85dab006a0ab0e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1366 : première vérification terminée

Le corps original `OEBPS/Text/index_split_014.xhtml` du recueil 1350–1399 (SHA-256 `aa279d1c093703b39c37b324c45df1f4e5b94e04845d61666534062b72090587`) compte 798 paragraphes non vides. Les indices 0 à 797 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, noms et formulations défectueuses. Les huit numéros de chapitre et le séparateur de scène ont été préservés pour leur affichage ; à l’indice 556, le numéro du chapitre 6 a été séparé du paragraphe narratif auquel la source l’accolait. Le sous-titre chronologique de l’indice 48 a également été distingué du récit.

LanguageTool a produit 1 188 signalements sur une version préparatoire, dont 984 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 589 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 795 blocs correspondant au Markdown. SHA-256 du corps français : `9a16803fd605ca04ac960e775c9507feb3a660cd3456c25899ebbd1cfc035642`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1367 : première vérification terminée

Le corps original `OEBPS/Text/index_split_016.xhtml` du recueil 1350–1399 (SHA-256 `9edfc6c88cf78a13bf436b15182cfd8e8dfc25edc607b2c15c502d24dadbcebf`) compte 715 paragraphes non vides. Les indices 0 à 714 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept numéros de chapitre ont été préservés pour leur affichage ; à l’indice 309, le numéro du chapitre 3 a été séparé du paragraphe narratif auquel la source l’accolait. À l’indice 378, la graphie « fünf zehn » est interprétée comme quinze ; à l’indice 509, « Neben » est interprété comme « Nebel » (nébuleuse). À l’indice 210, le nom Lethos Terak-Terakdschan a été harmonisé en Lethos Terakdschan ; ces interprétations restent à examiner.

LanguageTool a produit 1 828 signalements sur une version préparatoire, dont 1 645 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 397 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 717 blocs correspondant au Markdown. SHA-256 du corps français : `897479beb765a015b00d017b86b817c45ddee0685ec6a232fc2943a0a95f820e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1368 : première vérification terminée

Le corps original `OEBPS/Text/index_split_018.xhtml` du recueil 1350–1399 (SHA-256 `2101de95b34bc2be82b36ccb174cc2269ccfbb4851fa559d482ce8cd0ab6af63`) compte 680 paragraphes non vides. Les indices 0 à 679 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les neuf numéros de chapitre présents ont été préservés pour leur affichage ; la source ne comporte pas de chapitre 8. À l’indice 162, le chapitre 3 a été séparé du paragraphe narratif auquel la source l’accolait ; la date de l’indice 661 a été distinguée du récit. Les repères d’image aux indices 369 et 658 ont été retirés du texte ; les illustrations correspondantes n’ont pas été vérifiées. À l’indice 535, « scherzhaft » est interprété comme une probable erreur pour « schmerzhaft » ; à l’indice 662, la dernière phrase concernant Pinwheel est obscure et reste à examiner.

LanguageTool a produit 1 984 signalements sur une version préparatoire, dont 1 841 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 565 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 682 blocs correspondant au Markdown. SHA-256 du corps français : `8fa4e967a4a10651fa833a9636102c117cd8e7db2d530e3928bf53c0a1265597`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1369 : première vérification terminée

Le corps original `OEBPS/Text/index_split_022.xhtml` du recueil 1350–1399 (SHA-256 `fe758d68794c105174ca2935e7b21ce7b3d8b9589ccfd8a40dba687f4ba2cc09`) compte 737 paragraphes non vides. Les indices 0 à 736 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix numéros de chapitre ont été préservés pour leur affichage ; ceux des chapitres 2 et 3 ont été séparés des paragraphes narratifs auxquels la source les accolait. Les fragments séparés par des astérisques aux indices 278–280 et 394–396 ont été réunis en phrases. L’indice 227 contient un message interrompu et du texte parasite ; l’interruption a été signalée par des points de suspension. À l’indice 310, « cirei » est interprété comme trois minutes. L’indice 368 attribue à la positronique une intervention ensuite annoncée par la syntronique ; l’indice 734 présente une affirmation sur l’origine des Arkonides qui mérite vérification.

LanguageTool a produit 1 455 signalements sur une version préparatoire, dont 1 323 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 559 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 739 blocs correspondant au Markdown. SHA-256 du corps français : `7b4e77a840d991d76443a18217fee65555d4c70ad83560ed5cb5bbe7b32f252d`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1370 : première vérification terminée

Le corps original `OEBPS/Text/index_split_024.xhtml` du recueil 1350–1399 (SHA-256 `b73053529a0041888f647afe39cbfe31323f494178ff28ec757b3ade3b5505cc`) compte 732 paragraphes non vides. Les indices 0 à 731 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit numéros de chapitre et huit séparateurs de scène ont été préservés pour leur affichage. À l’indice 578, une phrase grammaticalement incomplète dans la source a été rétablie selon son contexte : le robot n’a pas de champ de tir dégagé.

LanguageTool a produit 2 085 signalements sur une version préparatoire, dont 1 888 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 537 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 733 blocs correspondant au Markdown. SHA-256 du corps français : `90a8f6aa859197b615d51ddea18092fdae6a36b9f0374e0a6ef7e4f7833f32d3`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1371 : première vérification terminée

Le corps original `OEBPS/Text/index_split_026.xhtml` du recueil 1350–1399 (SHA-256 `adff0d9deee64aa3fd856dceeb85a0e88098758f2432cdf681a1072fcc750728`) compte 526 paragraphes non vides. Les indices 0 à 525 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six numéros de chapitre ont été préservés pour leur affichage ; ceux des indices 138 et 194 ont été séparés du récit auquel la source les accolait. Le repère d’image à l’indice 441 a été retiré ; l’illustration correspondante n’a pas été vérifiée. À l’indice 32, la phrase allemande « alle Vironauten sind » est incomplète. À l’indice 62, la source désigne les Nakken comme prophètes alors que d’autres passages attribuent ce rôle aux Hauri ; ce point reste à examiner.

LanguageTool a produit 1 459 signalements sur une version préparatoire, dont 1 378 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 486 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 529 blocs correspondant au Markdown. SHA-256 du corps français : `014d9141636a708e61bdeb7bafab02bc5522ea97ba3500d33de24972a7ffcfd5`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1372 : première vérification terminée

Le corps original `OEBPS/Text/index_split_028.xhtml` du recueil 1350–1399 (SHA-256 `365301e889d16c2e9a844479a5fd8a3d3a510a425b8ccc1468752638330044ce`) compte 549 paragraphes non vides. Les indices 0 à 548 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept numéros de chapitre et dix séparateurs de scène ont été préservés pour leur affichage ; à l’indice 286, le chapitre 5 a été séparé du récit auquel la source l’accolait. La phrase interrompue de la source à l’indice 474 a été complétée à partir du contexte.

LanguageTool a produit 1 658 signalements sur une version préparatoire, dont 1 540 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 575 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 551 blocs correspondant au Markdown. SHA-256 du corps français : `09116747923da4c3fac175e6341182c13bab1f53c5233ec6a5afe91dc01a8fb5`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1373 : première vérification terminée

Le corps original `OEBPS/Text/index_split_030.xhtml` du recueil 1350–1399 (SHA-256 `02fdc6d4f81862a5baaac5cba1b91d7f37f81c20e787e8164a964b76ed52a612`) compte 590 paragraphes non vides. Les indices 0 à 589 ont été comparés et corrigés : titre manquant, passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix numéros de chapitre et neuf séparateurs de scène ont été préservés pour leur affichage. Le nom descriptif « Sternenfreund » est rendu par « Ami des Étoiles ». La source mentionne quatre amas globulaires aux indices 62, 340 et 535, mais deux aux indices 347, 464 et 524 : cette incohérence reste à examiner.

LanguageTool a produit 1 803 signalements sur une version préparatoire, dont 1 672 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 649 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 591 blocs correspondant au Markdown. SHA-256 du corps français : `9068b076aff143b2caf13e087767561fe1012945f2bdb2e9f1d827bed621bda7`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1374 : première vérification terminée

Le corps original `OEBPS/Text/index_split_032.xhtml` du recueil 1350–1399 (SHA-256 `7dc7bf134a02d6920856a05a63607f4e148023abb6b039ceedac79f681be8ec4`) compte 663 paragraphes non vides. Les indices 0 à 662 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les sept numéros de chapitre et cinq séparateurs de scène ont été préservés pour leur affichage. Le repère d’image à l’indice 449 a été retiré ; l’illustration correspondante n’a pas été vérifiée.

LanguageTool a produit 2 292 signalements sur une version préparatoire, dont 2 156 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 749 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 664 blocs correspondant au Markdown. SHA-256 du corps français : `7f6530910cdb9190d7f5dda1ba6b2815821b285818b7392b5a53509c2db1a76e`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1375 : première vérification terminée

Le corps original `OEBPS/Text/index_split_034.xhtml` du recueil 1350–1399 (SHA-256 `c661935ccf10b819ad231446473cbda4bc7c3629b948490acae5c01e46abe110`) compte 695 paragraphes non vides. Les indices 0 à 694 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les dix numéros de chapitre présents et huit séparateurs de scène ont été préservés pour leur affichage ; la source passe directement du chapitre 9 au chapitre 11. Le nom descriptif « Namenlos » est rendu par « Sans-Nom ». Le repère d’image à l’indice 587 a été retiré ; l’illustration correspondante n’a pas été vérifiée.

LanguageTool a produit 1 969 signalements sur une version préparatoire, dont 1 830 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 628 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 696 blocs correspondant au Markdown. SHA-256 du corps français : `8bf041ba013f5f65337aa19385d4e377851c5114531daf841515d60f63f44772`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1376 : première vérification terminée

Le corps original `OEBPS/Text/index_split_036.xhtml` du recueil 1350–1399 (SHA-256 `daab2f8c02cb90ef0a50738bd754cc4c63a7d8e9c5a3ae6e3330db450582e7ec`) compte 745 paragraphes non vides. Les indices 0 à 744 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les six numéros et intitulés de chapitre ainsi que sept séparateurs de scène ont été préservés pour leur affichage. L’acronyme anglais PEDAS est conservé avec sa traduction française. La source donne à l’indice 234 une masse de 172 masses solaires pour une étoile de type K8 : cette donnée scientifiquement surprenante est conservée et reste à examiner.

LanguageTool a produit 1 767 signalements sur une version préparatoire, dont 1 613 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 668 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 752 blocs correspondant au Markdown. SHA-256 du corps français : `97f0c33b2cb85f8bfb5924c12d6c66b0e923d7dd8fdf8699466bbcca975fe0ae`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1377 : première vérification terminée

Le corps original `OEBPS/Text/index_split_038.xhtml` du recueil 1350–1399 (SHA-256 `fd06d158b1cf2665abb083ccc0c49e237bc1b3eaaf1e3cc5b5603b81e8570164`) compte 652 paragraphes non vides. Les indices 0 à 651 ont été comparés et corrigés : passages étrangers, omissions, répétitions remplaçant des passages de l’original, accords, dialogues, négations, attributions et formulations défectueuses. Les sept numéros de chapitre, le prologue et les six séparateurs de scène ont été préservés pour leur affichage.

LanguageTool a produit 1 926 signalements sur une version préparatoire, dont 1 812 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans constituer une preuve d’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 515 paires de guillemets sont équilibrées sans imbrication. La compilation finale a produit 660 blocs correspondant au Markdown. SHA-256 du corps français : `c6d9a88ae4de66ccd278e1693249917be7000b428b74dfbf7e8da9ff3dd3535d`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1378 : première vérification terminée

Le corps original `OEBPS/Text/index_split_040.xhtml` du recueil 1350–1399 (SHA-256 `8a9ca028cd4a64f1eefe03901afa494fa0ff2bb870c04175ea06fd242217dc51`) compte 756 paragraphes non vides. Les indices 0 à 755 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit numéros de chapitre et huit séparateurs de scène sont conservés. Aux indices 602–604, la source fait demander le secteur C puis nomme le secteur D à l’arrivée : cette incohérence reste à examiner.

LanguageTool a produit 1 982 signalements sur une version préparatoire, dont 1 853 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 698 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 757 blocs et huit séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `f919417d55b2077f101bf27244922a434ac95d94179c9bcc68ee41e0d1c7029f`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1379 : première vérification terminée

Le corps original `OEBPS/Text/index_split_044.xhtml` du recueil 1350–1399 (SHA-256 `ef0c1eb13586c51d4511ba9bf56a41e305830e20972cfef4058ac075b1411783`) compte 564 paragraphes non vides. Les indices 0 à 563 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les cinq numéros de chapitre et trois séparateurs de scène sont conservés. La source mentionne le 30 novembre à l’indice 324 et le 3 novembre à l’indice 477 ; elle indique treize vaisseaux à l’indice 153 mais onze à l’indice 223 : ces divergences restent à examiner.

LanguageTool a produit 1 510 signalements sur une version préparatoire, dont 1 386 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 464 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 560 blocs et trois séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `d981c548460330fb6be2cea19e2d03d6582300045d3b461341c9d9509bc32437`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1380 : première vérification terminée

Le corps original `OEBPS/Text/index_split_046.xhtml` du recueil 1350–1399 (SHA-256 `699137691ddfae5b496b87455829965285ed46e3eaf3e8e2296afc771f71809c`) compte 722 paragraphes non vides. Les indices 0 à 721 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit numéros de chapitre et six séparateurs de scène sont conservés ; à l’indice 102, le début du chapitre 2 a été séparé du numéro auquel il était accolé. À l’indice 332, la source corrompue « unreinen einfachen Impids » a été comprise comme une simple impulsion.

LanguageTool a produit 1 694 signalements sur une version préparatoire, dont 1 471 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 659 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 717 blocs et six séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `dfadc5a1989881b6dfd760aa3b81ce5df0499b5f7f3952c6282e6e4528aa1496`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1381 : première vérification terminée

Le corps original `OEBPS/Text/index_split_048.xhtml` du recueil 1350–1399 (SHA-256 `e0c83d7b764059d04562c6ef6aac65907daae71c6875c0218bf8624226c5982b`) compte 711 paragraphes non vides. Les indices 0 à 710 ont été comparés et corrigés : omissions, passages étrangers, accords, dialogues, négations, attributions, noms et formulations défectueuses. Les neuf numéros de chapitre et quatre séparateurs de scène sont conservés. À l’indice 447, « Sann komm » dans la source a été compris comme « Dann komm » ; à l’indice 557, « Salami Siin » a été corrigé en Salaam Siin.

LanguageTool a produit 2 336 signalements sur une version préparatoire, dont 2 131 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 510 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 712 blocs et quatre séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `fb74ee8089c8153be551e2332c5cc6c16497cb88304743bc194d71e04620f186`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1382 : première vérification terminée

Le corps original `OEBPS/Text/index_split_050.xhtml` du recueil 1350–1399 (SHA-256 `acc653dfaf1d9a02e8af4e0373762c7bba23bdba9f5e15365084f278b80e683f`) compte 755 paragraphes non vides. Les indices 0 à 754 ont été comparés et corrigés : passages étrangers, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les huit numéros de chapitre sont conservés ; les titres 2 et 4 ont été séparés des paragraphes où ils figuraient dans la source. À l’indice 263, un séparateur placé au milieu d’une phrase a été supprimé et la phrase réunie. Les variantes manifestement corrompues Paghai, Sllverman et All Ben Mahur ont été harmonisées en Paghal, Silverman et Ali Ben Mahur. À l’indice 746, le récit attribue à Arnd-Kel une tromperie préparée d’avance, ce qui contredit les événements décrits dans le numéro 1381 ; cette divergence de l’original est conservée et reste à examiner.

LanguageTool a produit 1 622 signalements sur une version préparatoire, dont 1 454 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 561 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 758 blocs et aucun séparateur de scène ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `b09bb03dc6bba7873a5b787a9c79bf0552fb7c9aa7343af93e76ac9cc1446f33`. La vérification approfondie de fidélité reste une seconde étape.

## Numéro 1383 : première vérification terminée

Le corps original `OEBPS/Text/index_split_052.xhtml` du recueil 1350–1399 (SHA-256 `600ac67021785e8cfd3a4f578706bc403aaa955039f18ff0a6b3f4c1c9e5e29a`) compte 732 paragraphes non vides. Les indices 0 à 731 ont été comparés et corrigés : passages allemands et anglais, omissions, accords, dialogues, négations, attributions, nombres et formulations défectueuses. Les onze numéros de chapitre présents sont conservés : la source passe directement du 7 au 9. Les numéros 5 à 7 ont été séparés des paragraphes où ils figuraient et un séparateur de scène a été ajouté à l’indice 414 pour rendre visible le changement de point de vue. Les variantes manifestement corrompues Paghai, Timor et Halber ont été harmonisées en Paghal, Tifflor et Ratber. À l’indice 433, la source parle du troisième tiers de Hangay alors que les autres passages parlent du troisième quart ; la formulation source est conservée. À l’indice 444, le passage corrompu « Sommerwindmodus » a été compris comme un flux semblable au vent solaire ; cette interprétation reste à vérifier. L’indice 580 attribue la prise des plans à Arnd-Kel, formulation à rapprocher du récit du numéro 1381.

LanguageTool a produit 1 784 signalements sur une version préparatoire, dont 1 613 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Le rapport et l’alignement indicatif sont conservés dans le dossier temporaire. Les 555 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 741 blocs et un séparateur de scène ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `e04a56ba16b3bf7ecc5ce87ceef8f3e9b5c36698d35264c587b5a016a10233bc`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1384 : première vérification terminée

Le corps original `OEBPS/Text/index_split_054.xhtml` du recueil 1350–1399 (SHA-256 `ca54f481cb77cf2a2a2f672aee486ac1765312e63a86acabd6a1736d15fe657c`) contient 789 paragraphes non vides. Les indices 0 à 788 ont été comparés et corrigés : langue, passages étrangers, omissions, nombres, négations, attributions et contresens. Les sept numéros de chapitre et les sept séparateurs de scène sont présents. À l’indice 27, Barkon répond à Ellert sans intervention préalable correspondante dans cette source ; à l’indice 136, une phrase allemande est inachevée. À l’indice 255, une formulation lacunaire a été complétée d’après le contexte ; cette interprétation reste à vérifier. À l’indice 541, le texte évoque les Sept Puissants mais ne cite que six noms : cette incohérence de la source est conservée.

LanguageTool a produit 1 140 signalements sur une version préparatoire, dont 1 003 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Les 562 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 790 blocs et sept séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `01bc3afd7741d1ab32baba4264e9e1f4643aaa0399350285783078395c55e433`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1385 : première vérification terminée

Le corps original `OEBPS/Text/index_split_056.xhtml` du recueil 1350–1399 (SHA-256 `03781b4213ed91045b240791d3e9ea0178075a853c00d9701ee26bc4940293b3`) compte 576 paragraphes non vides. Les indices 0 à 575 ont été comparés et corrigés : omissions, passages étrangers, nombres, accords, négations, attributions et contresens. Les huit numéros de chapitre et les huit séparateurs de scène sont présents. L’expression sur la commutation par paquets, masquée par un balisage assimilé à du HTML, a été rétablie. À l’indice 325, la formulation allemande relative à la hiérarchie des Miroirs du Feu est corrompue et reste à vérifier ; elle n’autorise pas une reconstruction certaine.

LanguageTool a produit 1 328 signalements sur une version préparatoire, dont 1 196 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Les 533 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 577 blocs et huit séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `4ed459ee54d0d0b8d14ebff2b119f9857b3bb21a856a6d9b208b4b59f0918fa6`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1386 : première vérification terminée

Le corps original `OEBPS/Text/index_split_058.xhtml` du recueil 1350–1399 (SHA-256 `9f884466ea91f393c3eacd7649ed71c1404e1f559fa69ef12b66ee392aaffeb5`) compte 743 paragraphes non vides. Les indices 0 à 742 ont été comparés et corrigés : langue, allemand résiduel, omissions, nombres, négations, attributions et contresens. Les huit numéros de chapitre et les trois séparateurs de scène sont présents. Le passage final concernant Dana, précédemment masqué par un balisage assimilé à du HTML, a été rétabli.

Plusieurs incohérences de la source sont conservées et restent à éclaircir : à l’indice 26 la date du 12 octobre contredit le contexte de décembre ; à l’indice 29 l’étendue de 35 heures-lumière est suivie d’un trajet de 35 années-lumière, tandis que l’indice 116 parle de 36 heures-lumière ; à l’indice 69 le troisième tiers de Hangay contraste avec le troisième quart mentionné ailleurs.

LanguageTool a produit 1 689 signalements sur une version préparatoire, dont 1 575 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Les 730 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 745 blocs et trois séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `ebb711459bbb20c8884cb11c8a61527f5fb4336190416fac6b76ae197d48f2e4`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1387 : première vérification terminée

Le corps original `OEBPS/Text/index_split_060.xhtml` du recueil 1350–1399 (SHA-256 `9ca5049ae1a3f6bc47aa38723896edef2d22306aeceb1fc9b8a35fcb5d1dfcb7`) compte 350 paragraphes non vides. Les indices 0 à 349 ont été comparés et corrigés : langue, passages étrangers, omissions, nombres, négations, attributions et contresens. Le prologue, l’épilogue et les onze séparateurs de scène sont présents. Aux indices 14–15, le « troisième tiers » a été compris comme le troisième quart d’après le contexte ; à l’indice 282, « Fehden » a été compris comme une désignation de félidé.

Les indices 195 et 287 présentent des phrases allemandes tronquées : la question sur les grelots et l’observation sur le comportement d’Oogh ont été reconstituées d’après le contexte, sans certitude. Ces passages restent à vérifier sur un original plus complet.

LanguageTool a produit 1 325 signalements sur une version préparatoire, dont 1 179 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Les 812 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 352 blocs et onze séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `38ce53260e81474b97cbb2cf7ca2cd88f2623c7c93cf5a14b456f0cc6b320240`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1388 : première vérification terminée

Le corps original `OEBPS/Text/index_split_062.xhtml` du recueil 1350–1399 (SHA-256 `b87e39770781561baea08c5a9f8129160a65a0d995ae311f9e40c1eacb167728`) compte 544 paragraphes non vides. Les indices 0 à 543 ont été comparés et corrigés : allemand résiduel, omissions, dates, distances, négations, attributions, dialogues et formulations défectueuses. Les huit numéros de chapitre et les neuf séparateurs de scène sont présents. Les variantes de la source Aarun val Zhian et Aarun val Zhlan ont été harmonisées selon la liste des personnages, sous la forme Zhlan ; cette graphie reste à confirmer.

LanguageTool a produit 1 315 signalements sur une version préparatoire, dont 1 197 orthographiques principalement liés aux noms propres et aux termes de la série ; ses alertes ont guidé des corrections supplémentaires, sans prouver l’absence d’erreur. Les 536 paires de guillemets sont équilibrées sans imbrication. Le rendu Markdown contient 543 blocs et neuf séparateurs ; la compilation du site a réussi et le rendu généré correspond au Markdown. SHA-256 du corps français : `8bb758b735d670dac96ee76eec5dcac0b0d3e442b19c7fb31b28321813011d92`. La vérification approfondie de fidélité reste une seconde étape.


## Numéro 1389 — première vérification

Les 695 paragraphes (indices 0 à 694) du texte allemand ont été comparés. Source du recueil 1350–1399, `OEBPS/Text/index_split_066.xhtml`, SHA-256 `66cd21d9c5f1780ae63b77ab74157a4787d2e8c53fb3462aa852f572a8f7db08`. Corrections de négations, d’attributions, d’omissions et de formulations défectueuses. À l’indice 349, le repère « Bild 2 » renvoie à une illustration qui reste à vérifier.

Le rendu Markdown compte 695 blocs, huit numéros de chapitre et cinq séparateurs de scène. Les 846 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `d12c77a93f5901a120fbdbcb62a0c59cd86a1abe49c97596b255e8eb74d1fc83`. Compilation réussie. Les 695 blocs de la page générée correspondent au Markdown.


## Numéro 1390 — première vérification

Les 712 paragraphes (indices 0 à 711) de l’original ont été comparés. Source du recueil 1350–1399, `OEBPS/Text/index_split_068.xhtml`, SHA-256 `8d8123ffc1ec5fdb30910fad4bb824a99caf2786ee90566ff36de6d6d4e4cbfa`. Corrections de passages étrangers, d’omissions, de contresens, d’attributions et de quantités. Les lectures « DOEIFER » (indice 283) et « ESTAETU » (518) ont été corrigées en DORIFER et ESTARTU. À l’indice 603, « lagen » a été compris comme « Tagen » d’après le contexte, lecture à confirmer sur une autre édition.

Le rendu Markdown compte 713 blocs, dont sept numéros de section et cinq séparateurs de scène. Les 614 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `502eb7abc78a6af36fda92730b5a359e242a581dbe54f46f33b1a6b9a1369dc4`.

LanguageTool a relevé 1 655 signalements sur la version préparatoire, dont 1 532 orthographiques. Les signalements ont servi à corriger des erreurs de langue repérées avant publication.

## Numéro 1391 — première vérification

Les 712 paragraphes de l’original (indices 0 à 711) ont été comparés. Source du recueil 1350–1399, `OEBPS/Text/index_split_070.xhtml`, SHA-256 `6125db95b224c46807e76eb7fd72926fdbe37c8b39587d3da7e73122fc3521f4`. Corrections de passages étrangers, de négations, d’attributions et de termes récurrents. Le rappel de Cheobad a été recoupé avec le texte français du numéro 1378.

Le XHTML passe de la section 6 à la section 8. La numérotation a été conservée et l’absence du repère 7 reste à vérifier sur une autre édition. Le changement de scène abrupt de l’indice 537 a été marqué par un saut de paragraphe, sans ajout de texte. La phrase allemande à l’indice 699 paraît lacunaire et a été rendue d’après le contexte. Dans le message de l’indice 412, `KÜBERWACHT` a été lu comme `K ÜBERWACHT`, ce que confirme l’indice 457. La graphie « Knur » à l’indice 553 a été interprétée comme renvoyant à K. Les fragments brouillés antérieurs sont reproduits tels quels.

Le rendu Markdown compte 714 blocs, dont sept numéros de section et onze séparateurs de scène. Les 657 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `1405633529904c365b3ae2e4b2a32c79d487b1ac232ca5163857cc2ad8719fb2`.

## Numéro 1392 — première vérification

Les 752 paragraphes non vides de l’original (indices 0 à 751) ont été comparés. Source du recueil 1350–1399, `OEBPS/Text/index_split_072.xhtml`, SHA-256 `35a244c5d482c39483570fafeb2e6273e9f6fc98b920ad2463d3f4d188ad85c1`. Corrections d’omissions, d’attributions, de contresens, de chiffres (notamment 46,55 % de la vitesse de la lumière et 0,002 seconde), de noms et de ruptures de dialogue. Les deux dates coupées ont été réunies et les trois séparateurs de scène rétablis.

L’original désigne la vedette par « TC-J 1 » à l’indice 378 et par « TS-J 1 » à ses quatre mentions ultérieures. Le français harmonise en « TS-J 1 ». La mention « Bild 2 » à l’indice 604 a été écartée du récit : le XHTML consulté ne contient aucune balise d’image, et l’illustration reste à vérifier sur une autre édition. Les termes « système de couplage para » et « décrochage » (manœuvre ATG) restent à recouper lors de la passe de fidélité.

Le rendu Markdown compte 752 blocs, dont neuf numéros de section et trois séparateurs de scène. Les 398 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `29267a5f6eab8d6fc9f66584fe5ce4826db202d0a7bc54d10acaaf6259ceac79`.

## Numéro 1393 — première vérification

Les 547 paragraphes non vides de l’original (indices 0 à 546) ont été comparés. Source du recueil 1350–1399, `OEBPS/Text/index_split_074.xhtml`, SHA-256 `8fd1ace7252105e156a3dc3c0474553afdfb027b86670ade6db834b7bf1db05d`. Les douze séparateurs de l’original ont été rétablis. Corrections d’omissions internes, de contresens, d’attributions, de dialogues et de chiffres. La date du 30 novembre 447, scindée dans le XHTML, a été réunie.

La mention « Bild 2 » de l’indice 159 n’a pas été intégrée au récit. Le XHTML ne comporte aucune image et l’illustration reste à vérifier sur une autre édition. À l’indice 232, l’auteur du premier cri reste indéterminé dans la traduction, car le passage alterne les références à Gucky et à Bully. À l’indice 442, le détail des trois formations est ambigu. Le total de 10 000 vaisseaux supplémentaires est cohérent avec le total approximatif de l’indice précédent et avec l’addition des nombres donnés dans l’original. Les traductions des noms du Pisteur du foyer et du Lecteur des étoiles de métal restent à recouper.

Le rendu Markdown compte 547 blocs, dont six numéros de section et douze séparateurs de scène. Les 411 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `db190fbc35bdd2bcd5b6d6af6af11a39119552cc81c271d6cefeec06f189b747`.

## Numéro 1394 — première vérification

Les 820 blocs non vides de l’original ont été comparés (indices 0 à 819). Source du recueil 1350–1399, `OEBPS/Text/index_split_076.xhtml`, SHA-256 `ef01272ba6e019029c7aa98c028919b8e4fba63ced33bc9aba21d95aab2c716c`. Les sept coupures de scène ont été rétablies (indices 43, 130, 220, 248, 459, 609 et 713). Le titre français du résumé, déjà présent sur le site, a été conservé. Le texte a été corrigé jusqu’à la mention finale. Les corrections comprennent des omissions internes, des attributions de répliques, des noms, des coquilles et des restes d’allemand.

Les mentions « Bild 2 », « Bild 3 » et « Bild 4 » sont insérées dans les phrases du XHTML, qui ne comporte aucune image. Elles ont été écartées du récit et les illustrations restent à vérifier dans une autre édition. À l’indice 283, la source passe de Tostan à un pronom féminin. L’action suivante a été attribuée à Iruna d’après le contexte. Les choix terminologiques pour « Sana » et « Chevalier de l’Abîme » restent à recouper.

Le rendu Markdown compte 821 blocs, dont dix numéros de section et sept séparateurs de scène. Les 432 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `203423e16a5288f79fa6e189d0b436ecc09ba78bd0ecab26005ec715674902ce`.

## Numéro 1395 — première vérification

Les 711 blocs non vides de l’original ont été comparés (indices 0 à 710). Source du recueil 1350–1399, `OEBPS/Text/index_split_078.xhtml`, SHA-256 `cbef2dc7ff03ecb5ca1fe8998f90b7408a7a06d891a62dc318c41e12ad8a40b2`. Les quatorze coupures de scène ont été rétablies (indices 45, 75, 109, 153, 197, 220, 267, 324, 459, 500, 550, 586, 595 et 638). Le seul ajout français de l’alignement est le titre du résumé, déjà présent sur le site. Les corrections couvrent notamment les résidus allemands, les sigles, les négations inversées, les attributions et les passages techniques.

À l’indice 101, le remerciement adressé à Alex a été attribué à Deighton à partir du contexte. La formulation de l’indice 355 a été interprétée d’après la phrase suivante sur les reflets énergétiques. À l’indice 395, la présence de la CHETUMAL dans la liste des vaisseaux pris pour cible est conservée malgré son départ en reconnaissance. À l’indice 522, la mention de la BELEM est conservée malgré le contexte de la panne de la BOGOTA. La graphie « Surprise 111 » de l’indice 675 a été corrigée en « Surprise III ». Les noms Nansar et Anansar et les valeurs numériques du texte source sont conservés. Le nom français du Six Maléfique reste à recouper.

Le rendu Markdown compte 714 blocs, sept numéros de section, quatorze séparateurs de scène et une liste de huit points pour le rapport du LPV. Les 390 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `fa79b6dce7bea6b9cf7c081f187d5902858774b7c766163e40bca5b37821a422`.

## Numéro 1396 — première vérification

Les 760 blocs non vides de l’original ont été comparés (indices 0 à 759). Source du recueil 1350–1399, `OEBPS/Text/index_split_080.xhtml`, SHA-256 `09f3ad3695a669e0a456824d85beef8fceaafbc235a2b971241d1075f4c14644`. Les dix séparateurs de scène ont été rétablis (indices 39, 53, 124, 151, 191, 476, 531, 564, 610 et 653). Les corrections couvrent les résidus allemands, la ponctuation, les attributions, les phrases déformées et les contresens.

À l’indice 113, l’original fait s’étendre un continent des deux côtés de lui-même. Le détail géographique incohérent reste à vérifier dans une autre édition. Aux indices 238 et 260, la menace et le changement de locuteur ont été interprétés d’après le contexte. Aux indices 313, 485 et 629, la syntaxe ou la graphie défectueuse a été interprétée d’après les phrases voisines. Les variantes Jiska et Jisca ont été harmonisées en Jiska. La graphie Tipukh du récit remplace la coquille Tlpukh de la liste des personnages.

Le rendu Markdown compte 793 blocs, dont neuf numéros de section et dix séparateurs de scène. Les 622 paires de guillemets sont équilibrées sans imbrication. L’original ne contient aucune illustration incorporée. SHA-256 du corps français `748604e483bae20b0da583cff06b4dd9184183f056edac00909c61e7751e6282`.

## Numéro 1397 — première vérification

Les 696 blocs non vides de l’original ont été comparés (indices 0 à 695). Source du recueil 1350–1399, `OEBPS/Text/index_split_082.xhtml`, SHA-256 `e7960a11f52d5279d54802513409ace005583fee75d0f60d54a67b9735d11d94`. Les douze séparateurs de scène ont été rétablis (indices 18, 47, 96, 168, 238, 354, 385, 414, 514, 529, 577, 680). Le titre français du résumé était déjà présent. Les corrections couvrent notamment les résidus allemands, les contresens, les attributions et les erreurs numériques.

La variante « Rel » (indice 59) a été harmonisée en « Kel ». Les coquilles « Metem » (48) et « Schiff eh » (139) ont été interprétées d’après le contexte. L’effectif de 238 Hauri (481) est conservé malgré les trois équipages de 78 indiqués plus tôt. Le renvoi « Bild 2 » (438) a été retiré du corps du récit. Aucune illustration associée n’est intégrée au fichier source et l’image reste à identifier. Le nom Plandeuter est conservé. Le titre français des Princes de la Déchéance et le terme « fusion duelle » restent à recouper.

Le rendu Markdown compte 746 blocs, dont douze numéros de section et douze séparateurs de scène. Les 495 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `e648431f8d3f5a1fdb4e3a8811b28564e9e03448b2bbfe0e97e794538645f735`.

## Numéro 1398 — première vérification

Les 726 blocs non vides de l’original ont été comparés (indices 0 à 725). Source du recueil 1350–1399, `OEBPS/Text/index_split_084.xhtml`, SHA-256 `a8374ea96b08fcdf1fed21947b00115980a24d8cc6a68a32f48c6de1d57847d0`. Le XHTML contient 754 paragraphes, dont 28 vides liés aux espacements de mise en page. Aucun séparateur de scène ni aucune illustration incorporée n’a été relevé. Le titre français du résumé était déjà présent. Les numéros 4 et 7, accolés à des paragraphes dans la source, sont affichés séparément.

Les distances et dimensions données aux indices 111, 302, 311 et 407 sont conservées malgré les divergences apparentes. Les graphies Li et Ly ont été harmonisées en Vee Yii Li. Des changements de locuteur implicites ont été interprétés d’après le contexte, notamment aux indices 282, 308, 353, 388 et 720.

Le rendu Markdown compte 833 blocs, dont sept numéros de section. Les 716 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `1e27de1e50e76701ad36d5acf372c9df4d2670bb408c7696164c4aedd77f87c1`.

## Numéro 1399 — première vérification

Les 532 blocs non vides de l’original ont été comparés (indices 0 à 531). Source du recueil 1350–1399, `OEBPS/Text/index_split_088.xhtml`, SHA-256 `f52ff27374bfee953bb1ac8727fa2a3ad78d98daff305e205a1db1fdb14621d4`. Le XHTML contient 549 paragraphes, dont 17 vides. Aucun séparateur de scène ni aucune illustration incorporée n’a été relevé. Le titre source ESTARTU figure dans les métadonnées et le titre français du résumé était déjà présent. Les titres « Le plan », « L’exécution » et « La prophétie » ont été séparés du récit. La numérotation commence au numéro 2 dans cet original.

Le décompte des vaisseaux varie aux indices 8, 70, 95 et 423. Les nombres de l’original sont conservés. « Anschluß » (130) a été interprété comme une probable coquille pour « Abschluß ». Les graphies « Kalo » et « Mystiken » ont été harmonisées avec « halo » et « Mystikon » (200, 345, 346, 363 et 372). Le XHTML a perdu ou aplati des exposants dans le calcul de Rhodan (378). Les formes 2 puissance 33, 2 puissance 32 et 5 puissance 32 millisecondes sont restituées d’après le contexte. Les approximations du calcul et la relation exponentielle annoncée à l’indice 267 restent à recouper dans une autre édition.

Le rendu Markdown compte 591 blocs. Les 304 paires de guillemets sont équilibrées sans imbrication. SHA-256 du corps français `3ec84b026374933146ca8b1ca9f96da2f30fdfcc0761300d6f150e83910beba1`.
