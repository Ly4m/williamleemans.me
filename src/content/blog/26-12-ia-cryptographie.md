---
slug: "ia-cryptographie-post-quantique"
title: "Quand l'IA s'attaque aux maths de la crypto"
description: "Ce que les découvertes mathématiques des IA de fin 2026 changent pour RSA, les courbes elliptiques et les réseaux euclidiens, et comment la cryptographie post-quantique s'en protège."
pubDate: "2026-12-22"
readingTime: 11
toc: true
related:
  - "developpement-assiste-par-ia"
  - "signer-ses-commits"
---

Fin novembre, on a vu passer des titres du genre « l'IA va casser le chiffrement ». Le 2 décembre, la Maison-Blanche (ONCD), la NSA et la CISA appelaient à accélérer la migration vers la cryptographie post-quantique, en s'appuyant sur des découvertes que des entreprises d'IA leur avaient signalées en privé.

J'ai voulu comprendre ce qui avait réellement été trouvé, ce qui relève de la rumeur, et pourquoi la réponse des cryptographes n'est pas la panique mais une liste de précautions assez sobre. Je ne suis pas cryptographe : je suis développeur, j'utilise de la crypto tous les jours sans la concevoir, et c'est exactement depuis ce point de vue que j'écris.

La réponse courte : rien de ce qui est public ne casse la cryptographie que vous utilisez aujourd'hui. Ce qui change, c'est la vitesse à laquelle on cherche.

## Pourquoi des maths protègent vos données

Toute la cryptographie à clé publique repose sur une idée : trouver un problème mathématique **facile dans un sens, très difficile dans l'autre**.

Multiplier deux nombres premiers de 300 chiffres, un ordinateur le fait instantanément. Retrouver ces deux nombres à partir de leur produit, en revanche, personne ne sait le faire en un temps raisonnable. C'est le pari de **RSA** : votre clé publique est le produit, votre clé privée se calcule à partir des facteurs.

<figure>
<svg class="svg-c1" role="img" aria-label="Schéma : multiplier 61 par 53 pour obtenir 3 233 est instantané ; retrouver 61 et 53 à partir de 3 233 est facile pour un petit nombre, mais prendrait plus longtemps que l'âge de l'univers pour un nombre de 617 chiffres comme ceux de RSA." viewBox="0 0 700 170" xmlns="http://www.w3.org/2000/svg" width="100%" style="max-width:700px;display:block;">
  <style>
    .svg-c1 { --stroke: #252525; --text: #252525; --sub: #6b6b6b; --accent: var(--color-brass-ink); }
    .dark .svg-c1 { --stroke: #fafafa; --text: #fafafa; --sub: #9b9b9b; --accent: var(--color-brass); }
    .svg-c1 .node { fill: none; stroke: var(--stroke); stroke-width: 1.5; }
    .svg-c1 .edge { stroke: var(--stroke); stroke-width: 1.5; fill: none; }
    .svg-c1 .faint { stroke: var(--sub); stroke-width: 1; fill: none; }
    .svg-c1 .dash { stroke-dasharray: 5 4; }
    .svg-c1 .dot { fill: var(--stroke); }
    .svg-c1 .accent { stroke: var(--accent); fill: none; stroke-width: 1.5; }
    .svg-c1 .accent-fill { fill: var(--accent); }
    .svg-c1 .heading { font-family: var(--font-voice); font-weight: 700; font-size: 15px; fill: var(--text); }
    .svg-c1 .big { font-family: var(--font-notation); font-size: 18px; fill: var(--text); }
    .svg-c1 .label { font-family: var(--font-notation); font-size: 12px; fill: var(--text); }
    .svg-c1 .sub { font-family: var(--font-notation); font-size: 12px; fill: var(--sub); }
    .svg-c1 .label, .svg-c1 .sub { paint-order: stroke; stroke: var(--color-page); stroke-width: 5px; stroke-linejoin: round; }
    .svg-c1 .arr { fill: var(--text); }
    .svg-c1 .arr-sub { fill: var(--sub); }
  </style>
  <defs>
    <marker id="a-c1" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto"><polygon points="0 0, 8 3, 0 6" class="arr"/></marker>
    <marker id="b-c1" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto"><polygon points="0 0, 8 3, 0 6" class="arr-sub"/></marker>
  </defs>
  <rect class="node" x="40" y="58" width="170" height="64" rx="3"/>
  <text class="big" x="125" y="96" text-anchor="middle">61 × 53</text>
  <rect class="node" x="490" y="58" width="170" height="64" rx="3"/>
  <text class="big" x="575" y="96" text-anchor="middle">3 233</text>
  <line class="edge" x1="222" y1="72" x2="478" y2="72" marker-end="url(#a-c1)"/>
  <text class="label" x="350" y="60" text-anchor="middle">multiplier : instantané</text>
  <line class="faint dash" x1="478" y1="108" x2="222" y2="108" marker-end="url(#b-c1)"/>
  <text class="sub" x="350" y="134" text-anchor="middle">retrouver 61 et 53 : facile ici…</text>
  <text class="sub" x="350" y="152" text-anchor="middle">…plus long que l'âge de l'univers à 617 chiffres</text>
  <text class="sub" x="125" y="40" text-anchor="middle">clé privée</text>
  <text class="sub" x="575" y="40" text-anchor="middle">clé publique</text>
</svg>
  <figcaption><span class="fig-num">Fig. 1</span> — Un problème à sens unique. La flèche du haut, tout le monde sait la suivre ; celle du bas, personne ne sait la remonter quand les nombres sont grands. C'est tout le pari de RSA.</figcaption>
</figure>

Les **courbes elliptiques** (ECDSA, Ed25519, l'échange de clés X25519 de TLS, les signatures de Bitcoin) reposent sur un autre problème à sens unique, le logarithme discret : avancer de _n_ pas sur une courbe est facile, retrouver _n_ en ne voyant que le point d'arrivée ne l'est pas.

Aucune de ces difficultés n'est prouvée. On sait seulement que des milliers de mathématiciens ont cherché pendant des décennies sans trouver de raccourci. La sécurité de vos connexions HTTPS est un **pari sur l'absence de découverte**.

> Un système cryptographique n'est pas « incassable ». Il est « pas encore cassé, malgré beaucoup d'efforts ».

## La menace qu'on connaissait déjà : le quantique

Face à un ordinateur quantique, ce pari est perdu d'avance pour RSA et les courbes elliptiques, et on le sait depuis 1994. Cette année-là, Peter Shor a publié un algorithme qui, sur un ordinateur quantique suffisamment grand, résout la factorisation et le logarithme discret rapidement.

Cette machine n'existe pas encore. Mais un attaquant peut enregistrer aujourd'hui des échanges chiffrés et les déchiffrer dans dix ans : c'est le scénario _store now, decrypt later_. D'où la migration en cours vers la **cryptographie post-quantique**, des algorithmes classiques (ils tournent sur nos machines actuelles) fondés sur des problèmes pour lesquels on ne connaît pas d'attaque quantique efficace.

En 2024, le NIST a standardisé les trois premiers :

- **ML-KEM** (ex-Kyber, FIPS 203) pour l'échange de clés ;
- **ML-DSA** (ex-Dilithium, FIPS 204) pour les signatures ;
- **SLH-DSA** (ex-SPHINCS+, FIPS 205), des signatures fondées uniquement sur des fonctions de hachage.

Les deux premiers reposent sur les **réseaux euclidiens** (_lattices_). Et c'est précisément là que l'IA est venue mettre son grain de sel.

## Les réseaux euclidiens, en une image

Imaginez une grille de points, comme les intersections d'une feuille quadrillée, mais penchée : les lignes ne sont plus à angle droit. On pose un point au hasard, en dehors de la grille, et on demande quel est le point de la grille le plus proche.

<figure>
<svg class="svg-c2" role="img" aria-label="Schéma : une grille de points inclinée, un point donné hors de la grille marqué d'une croix, et le point de la grille le plus proche entouré. En deux dimensions l'œil trouve la réponse ; en 768 dimensions, aucun algorithme connu ne la trouve en un temps raisonnable." viewBox="0 0 700 270" xmlns="http://www.w3.org/2000/svg" width="100%" style="max-width:700px;display:block;">
  <style>
    .svg-c2 { --stroke: #252525; --text: #252525; --sub: #6b6b6b; --accent: var(--color-brass-ink); }
    .dark .svg-c2 { --stroke: #fafafa; --text: #fafafa; --sub: #9b9b9b; --accent: var(--color-brass); }
    .svg-c2 .node { fill: none; stroke: var(--stroke); stroke-width: 1.5; }
    .svg-c2 .edge { stroke: var(--stroke); stroke-width: 1.5; fill: none; }
    .svg-c2 .faint { stroke: var(--sub); stroke-width: 1; fill: none; }
    .svg-c2 .dash { stroke-dasharray: 5 4; }
    .svg-c2 .dot { fill: var(--stroke); }
    .svg-c2 .accent { stroke: var(--accent); fill: none; stroke-width: 1.5; }
    .svg-c2 .accent-fill { fill: var(--accent); }
    .svg-c2 .heading { font-family: var(--font-voice); font-weight: 700; font-size: 15px; fill: var(--text); }
    .svg-c2 .big { font-family: var(--font-notation); font-size: 18px; fill: var(--text); }
    .svg-c2 .label { font-family: var(--font-notation); font-size: 12px; fill: var(--text); }
    .svg-c2 .sub { font-family: var(--font-notation); font-size: 12px; fill: var(--sub); }
    .svg-c2 .label, .svg-c2 .sub { paint-order: stroke; stroke: var(--color-page); stroke-width: 5px; stroke-linejoin: round; }
    .svg-c2 .arr { fill: var(--text); }
    .svg-c2 .arr-sub { fill: var(--sub); }
  </style>
  <circle class="dot" cx="34" cy="222" r="2.6"/>
  <circle class="dot" cx="48" cy="144" r="2.6"/>
  <circle class="dot" cx="70" cy="190" r="2.6"/>
  <circle class="dot" cx="40" cy="20" r="2.6"/>
  <circle class="dot" cx="62" cy="66" r="2.6"/>
  <circle class="dot" cx="84" cy="112" r="2.6"/>
  <circle class="dot" cx="106" cy="158" r="2.6"/>
  <circle class="dot" cx="128" cy="204" r="2.6"/>
  <circle class="dot" cx="98" cy="34" r="2.6"/>
  <circle class="dot" cx="120" cy="80" r="2.6"/>
  <circle class="dot" cx="142" cy="126" r="2.6"/>
  <circle class="dot" cx="164" cy="172" r="2.6"/>
  <circle class="dot" cx="186" cy="218" r="2.6"/>
  <circle class="dot" cx="156" cy="48" r="2.6"/>
  <circle class="dot" cx="178" cy="94" r="2.6"/>
  <circle class="dot" cx="200" cy="140" r="2.6"/>
  <circle class="dot" cx="222" cy="186" r="2.6"/>
  <circle class="dot" cx="214" cy="62" r="2.6"/>
  <circle class="dot" cx="236" cy="108" r="2.6"/>
  <circle class="dot" cx="258" cy="154" r="2.6"/>
  <circle class="dot" cx="280" cy="200" r="2.6"/>
  <circle class="dot" cx="250" cy="30" r="2.6"/>
  <circle class="dot" cx="272" cy="76" r="2.6"/>
  <circle class="dot" cx="294" cy="122" r="2.6"/>
  <circle class="dot" cx="316" cy="168" r="2.6"/>
  <circle class="dot" cx="338" cy="214" r="2.6"/>
  <circle class="dot" cx="308" cy="44" r="2.6"/>
  <circle class="dot" cx="330" cy="90" r="2.6"/>
  <circle class="dot" cx="352" cy="136" r="2.6"/>
  <circle class="dot" cx="374" cy="182" r="2.6"/>
  <circle class="dot" cx="396" cy="228" r="2.6"/>
  <circle class="dot" cx="366" cy="58" r="2.6"/>
  <circle class="dot" cx="388" cy="104" r="2.6"/>
  <circle class="dot" cx="410" cy="150" r="2.6"/>
  <circle class="dot" cx="432" cy="196" r="2.6"/>
  <circle class="dot" cx="402" cy="26" r="2.6"/>
  <circle class="dot" cx="424" cy="72" r="2.6"/>
  <circle class="dot" cx="446" cy="118" r="2.6"/>
  <circle class="dot" cx="468" cy="164" r="2.6"/>
  <circle class="dot" cx="490" cy="210" r="2.6"/>
  <circle class="dot" cx="460" cy="40" r="2.6"/>
  <circle class="dot" cx="482" cy="86" r="2.6"/>
  <circle class="dot" cx="504" cy="132" r="2.6"/>
  <circle class="dot" cx="526" cy="178" r="2.6"/>
  <circle class="dot" cx="548" cy="224" r="2.6"/>
  <circle class="dot" cx="518" cy="54" r="2.6"/>
  <circle class="dot" cx="540" cy="100" r="2.6"/>
  <circle class="dot" cx="562" cy="146" r="2.6"/>
  <circle class="dot" cx="584" cy="192" r="2.6"/>
  <circle class="dot" cx="554" cy="22" r="2.6"/>
  <circle class="dot" cx="576" cy="68" r="2.6"/>
  <circle class="dot" cx="598" cy="114" r="2.6"/>
  <circle class="dot" cx="620" cy="160" r="2.6"/>
  <circle class="dot" cx="642" cy="206" r="2.6"/>
  <circle class="dot" cx="612" cy="36" r="2.6"/>
  <circle class="dot" cx="634" cy="82" r="2.6"/>
  <circle class="dot" cx="656" cy="128" r="2.6"/>
  <circle class="dot" cx="670" cy="50" r="2.6"/>
  <line class="accent dash" x1="370" y1="150" x2="352" y2="136"/>
  <circle class="accent" cx="352" cy="136" r="8"/>
  <path class="accent" d="M365 145 L375 155 M365 155 L375 145"/>
  <text class="label" x="380" y="172">le point donné</text>
  <text class="label" x="338" y="122" text-anchor="end">le plus proche ?</text>
  <text class="sub" x="350" y="256" text-anchor="middle">en 2 dimensions, l'œil répond ; en 768, personne</text>
</svg>
  <figcaption><span class="fig-num">Fig. 2</span> — Un réseau euclidien en deux dimensions. Trouver le point de la grille le plus proche d'un point donné est un jeu d'enfant sur le papier, et un problème que personne ne sait résoudre quand la grille a des centaines de dimensions.</figcaption>
</figure>

Sur une feuille, en deux dimensions, l'œil répond tout de suite. Mais les réseaux de la cryptographie ont des centaines de dimensions (768 pour ML-KEM-768). Là, plus d'œil, plus d'intuition, et aucun algorithme connu ne trouve la réponse en un temps raisonnable, même sur un ordinateur quantique.

En pratique, on utilise une variante qui se manipule plus facilement : **LWE**, pour _Learning With Errors_ (« apprendre malgré les erreurs »). On vous donne des équations comme celles-ci, où l'on ne garde que le reste de la division par 17 (c'est le « mod 17 »), et où chaque résultat a été volontairement faussé d'un ou deux :

```
3a + 5b + 2c ≈  7  (mod 17)
7a + 1b + 4c ≈ 10  (mod 17)
2a + 6b + 1c ≈  2  (mod 17)
```

Sans ces petites erreurs, c'est un système d'équations comme au lycée : on combine les lignes jusqu'à isoler chaque inconnue. Avec, chaque combinaison additionne les erreurs, et au bout de quelques étapes le résultat ne veut plus rien dire. Le modulo compte autant que les erreurs : sur des nombres ordinaires, une petite erreur donne un résultat presque juste, et une méthode statistique classique, les moindres carrés, retrouverait le secret. Avec un reste de division, « presque juste » ne se voit plus.

C'est le problème de la grille sous une autre forme : les résultats exacts correspondent à un point de la grille, les erreurs nous en écartent un peu, et retrouver le secret revient à retrouver le point le plus proche.

À trois inconnues, on s'en sort en essayant toutes les valeurs. À plusieurs centaines, personne ne sait faire. Le secret, ce sont les inconnues ; les équations faussées, c'est la clé publique.

Seul problème : des centaines d'équations à des centaines d'inconnues, ça fait beaucoup de nombres. Les coefficients, eux, ne voyagent pas : chacun les régénère à partir d'une petite graine aléatoire. Mais il faut les calculer, et publier les résultats. FrodoKEM, qui utilise LWE tel quel, a des clés publiques d'une quinzaine de kilo-octets, lourd à envoyer à chaque connexion HTTPS. ML-KEM, lui, utilise une astuce : il ne tire pas chaque équation au hasard. Il en tire une, et fabrique les suivantes en décalant ses coefficients d'un cran (à un changement de signe près).

<figure>
<svg class="svg-c3" role="img" aria-label="Schéma comparatif : à gauche, une grille de six lignes de nombres tous indépendants ; à droite, une grille dont seule la première ligne est choisie, chaque ligne suivante étant la précédente décalée d'un cran vers la droite." viewBox="0 0 700 288" xmlns="http://www.w3.org/2000/svg" width="100%" style="max-width:700px;display:block;">
  <style>
    .svg-c3 { --stroke: #252525; --text: #252525; --sub: #6b6b6b; --accent: var(--color-brass-ink); }
    .dark .svg-c3 { --stroke: #fafafa; --text: #fafafa; --sub: #9b9b9b; --accent: var(--color-brass); }
    .svg-c3 .node { fill: none; stroke: var(--stroke); stroke-width: 1.5; }
    .svg-c3 .edge { stroke: var(--stroke); stroke-width: 1.5; fill: none; }
    .svg-c3 .faint { stroke: var(--sub); stroke-width: 1; fill: none; }
    .svg-c3 .dash { stroke-dasharray: 5 4; }
    .svg-c3 .dot { fill: var(--stroke); }
    .svg-c3 .accent { stroke: var(--accent); fill: none; stroke-width: 1.5; }
    .svg-c3 .accent-fill { fill: var(--accent); }
    .svg-c3 .heading { font-family: var(--font-voice); font-weight: 700; font-size: 15px; fill: var(--text); }
    .svg-c3 .big { font-family: var(--font-notation); font-size: 18px; fill: var(--text); }
    .svg-c3 .label { font-family: var(--font-notation); font-size: 12px; fill: var(--text); }
    .svg-c3 .sub { font-family: var(--font-notation); font-size: 12px; fill: var(--sub); }
    .svg-c3 .label, .svg-c3 .sub { paint-order: stroke; stroke: var(--color-page); stroke-width: 5px; stroke-linejoin: round; }
    .svg-c3 .arr { fill: var(--text); }
    .svg-c3 .arr-sub { fill: var(--sub); }
  </style>
  <text class="heading" x="175.0" y="24" text-anchor="middle">LWE « brut »</text>
  <text class="heading" x="525.0" y="24" text-anchor="middle">LWE avec un motif</text>
  <rect class="faint" x="25" y="50" width="50" height="30"/>
  <text class="label" x="50.0" y="70" text-anchor="middle">6</text>
  <rect class="faint" x="75" y="50" width="50" height="30"/>
  <text class="label" x="100.0" y="70" text-anchor="middle">3</text>
  <rect class="faint" x="125" y="50" width="50" height="30"/>
  <text class="label" x="150.0" y="70" text-anchor="middle">7</text>
  <rect class="faint" x="175" y="50" width="50" height="30"/>
  <text class="label" x="200.0" y="70" text-anchor="middle">1</text>
  <rect class="faint" x="225" y="50" width="50" height="30"/>
  <text class="label" x="250.0" y="70" text-anchor="middle">2</text>
  <rect class="faint" x="275" y="50" width="50" height="30"/>
  <text class="label" x="300.0" y="70" text-anchor="middle">9</text>
  <rect class="faint" x="25" y="80" width="50" height="30"/>
  <text class="label" x="50.0" y="100" text-anchor="middle">2</text>
  <rect class="faint" x="75" y="80" width="50" height="30"/>
  <text class="label" x="100.0" y="100" text-anchor="middle">6</text>
  <rect class="faint" x="125" y="80" width="50" height="30"/>
  <text class="label" x="150.0" y="100" text-anchor="middle">1</text>
  <rect class="faint" x="175" y="80" width="50" height="30"/>
  <text class="label" x="200.0" y="100" text-anchor="middle">9</text>
  <rect class="faint" x="225" y="80" width="50" height="30"/>
  <text class="label" x="250.0" y="100" text-anchor="middle">4</text>
  <rect class="faint" x="275" y="80" width="50" height="30"/>
  <text class="label" x="300.0" y="100" text-anchor="middle">1</text>
  <rect class="faint" x="25" y="110" width="50" height="30"/>
  <text class="label" x="50.0" y="130" text-anchor="middle">2</text>
  <rect class="faint" x="75" y="110" width="50" height="30"/>
  <text class="label" x="100.0" y="130" text-anchor="middle">7</text>
  <rect class="faint" x="125" y="110" width="50" height="30"/>
  <text class="label" x="150.0" y="130" text-anchor="middle">7</text>
  <rect class="faint" x="175" y="110" width="50" height="30"/>
  <text class="label" x="200.0" y="130" text-anchor="middle">2</text>
  <rect class="faint" x="225" y="110" width="50" height="30"/>
  <text class="label" x="250.0" y="130" text-anchor="middle">4</text>
  <rect class="faint" x="275" y="110" width="50" height="30"/>
  <text class="label" x="300.0" y="130" text-anchor="middle">2</text>
  <rect class="faint" x="25" y="140" width="50" height="30"/>
  <text class="label" x="50.0" y="160" text-anchor="middle">9</text>
  <rect class="faint" x="75" y="140" width="50" height="30"/>
  <text class="label" x="100.0" y="160" text-anchor="middle">7</text>
  <rect class="faint" x="125" y="140" width="50" height="30"/>
  <text class="label" x="150.0" y="160" text-anchor="middle">1</text>
  <rect class="faint" x="175" y="140" width="50" height="30"/>
  <text class="label" x="200.0" y="160" text-anchor="middle">2</text>
  <rect class="faint" x="225" y="140" width="50" height="30"/>
  <text class="label" x="250.0" y="160" text-anchor="middle">4</text>
  <rect class="faint" x="275" y="140" width="50" height="30"/>
  <text class="label" x="300.0" y="160" text-anchor="middle">1</text>
  <rect class="faint" x="25" y="170" width="50" height="30"/>
  <text class="label" x="50.0" y="190" text-anchor="middle">7</text>
  <rect class="faint" x="75" y="170" width="50" height="30"/>
  <text class="label" x="100.0" y="190" text-anchor="middle">1</text>
  <rect class="faint" x="125" y="170" width="50" height="30"/>
  <text class="label" x="150.0" y="190" text-anchor="middle">4</text>
  <rect class="faint" x="175" y="170" width="50" height="30"/>
  <text class="label" x="200.0" y="190" text-anchor="middle">1</text>
  <rect class="faint" x="225" y="170" width="50" height="30"/>
  <text class="label" x="250.0" y="190" text-anchor="middle">9</text>
  <rect class="faint" x="275" y="170" width="50" height="30"/>
  <text class="label" x="300.0" y="190" text-anchor="middle">3</text>
  <rect class="faint" x="25" y="200" width="50" height="30"/>
  <text class="label" x="50.0" y="220" text-anchor="middle">5</text>
  <rect class="faint" x="75" y="200" width="50" height="30"/>
  <text class="label" x="100.0" y="220" text-anchor="middle">7</text>
  <rect class="faint" x="125" y="200" width="50" height="30"/>
  <text class="label" x="150.0" y="220" text-anchor="middle">3</text>
  <rect class="faint" x="175" y="200" width="50" height="30"/>
  <text class="label" x="200.0" y="220" text-anchor="middle">9</text>
  <rect class="faint" x="225" y="200" width="50" height="30"/>
  <text class="label" x="250.0" y="220" text-anchor="middle">2</text>
  <rect class="faint" x="275" y="200" width="50" height="30"/>
  <text class="label" x="300.0" y="220" text-anchor="middle">5</text>
  <rect class="faint" x="375" y="50" width="50" height="30"/>
  <text class="label" x="400.0" y="70" text-anchor="middle">3</text>
  <rect class="faint" x="425" y="50" width="50" height="30"/>
  <text class="label" x="450.0" y="70" text-anchor="middle">8</text>
  <rect class="faint" x="475" y="50" width="50" height="30"/>
  <text class="label" x="500.0" y="70" text-anchor="middle">1</text>
  <rect class="faint" x="525" y="50" width="50" height="30"/>
  <text class="label" x="550.0" y="70" text-anchor="middle">6</text>
  <rect class="faint" x="575" y="50" width="50" height="30"/>
  <text class="label" x="600.0" y="70" text-anchor="middle">2</text>
  <rect class="faint" x="625" y="50" width="50" height="30"/>
  <text class="label" x="650.0" y="70" text-anchor="middle">7</text>
  <rect class="faint" x="375" y="80" width="50" height="30"/>
  <text class="label" x="400.0" y="100" text-anchor="middle">7</text>
  <rect class="faint" x="425" y="80" width="50" height="30"/>
  <text class="label" x="450.0" y="100" text-anchor="middle">3</text>
  <rect class="faint" x="475" y="80" width="50" height="30"/>
  <text class="label" x="500.0" y="100" text-anchor="middle">8</text>
  <rect class="faint" x="525" y="80" width="50" height="30"/>
  <text class="label" x="550.0" y="100" text-anchor="middle">1</text>
  <rect class="faint" x="575" y="80" width="50" height="30"/>
  <text class="label" x="600.0" y="100" text-anchor="middle">6</text>
  <rect class="faint" x="625" y="80" width="50" height="30"/>
  <text class="label" x="650.0" y="100" text-anchor="middle">2</text>
  <rect class="faint" x="375" y="110" width="50" height="30"/>
  <text class="label" x="400.0" y="130" text-anchor="middle">2</text>
  <rect class="faint" x="425" y="110" width="50" height="30"/>
  <text class="label" x="450.0" y="130" text-anchor="middle">7</text>
  <rect class="faint" x="475" y="110" width="50" height="30"/>
  <text class="label" x="500.0" y="130" text-anchor="middle">3</text>
  <rect class="faint" x="525" y="110" width="50" height="30"/>
  <text class="label" x="550.0" y="130" text-anchor="middle">8</text>
  <rect class="faint" x="575" y="110" width="50" height="30"/>
  <text class="label" x="600.0" y="130" text-anchor="middle">1</text>
  <rect class="faint" x="625" y="110" width="50" height="30"/>
  <text class="label" x="650.0" y="130" text-anchor="middle">6</text>
  <rect class="faint" x="375" y="140" width="50" height="30"/>
  <text class="label" x="400.0" y="160" text-anchor="middle">6</text>
  <rect class="faint" x="425" y="140" width="50" height="30"/>
  <text class="label" x="450.0" y="160" text-anchor="middle">2</text>
  <rect class="faint" x="475" y="140" width="50" height="30"/>
  <text class="label" x="500.0" y="160" text-anchor="middle">7</text>
  <rect class="faint" x="525" y="140" width="50" height="30"/>
  <text class="label" x="550.0" y="160" text-anchor="middle">3</text>
  <rect class="faint" x="575" y="140" width="50" height="30"/>
  <text class="label" x="600.0" y="160" text-anchor="middle">8</text>
  <rect class="faint" x="625" y="140" width="50" height="30"/>
  <text class="label" x="650.0" y="160" text-anchor="middle">1</text>
  <rect class="faint" x="375" y="170" width="50" height="30"/>
  <text class="label" x="400.0" y="190" text-anchor="middle">1</text>
  <rect class="faint" x="425" y="170" width="50" height="30"/>
  <text class="label" x="450.0" y="190" text-anchor="middle">6</text>
  <rect class="faint" x="475" y="170" width="50" height="30"/>
  <text class="label" x="500.0" y="190" text-anchor="middle">2</text>
  <rect class="faint" x="525" y="170" width="50" height="30"/>
  <text class="label" x="550.0" y="190" text-anchor="middle">7</text>
  <rect class="faint" x="575" y="170" width="50" height="30"/>
  <text class="label" x="600.0" y="190" text-anchor="middle">3</text>
  <rect class="faint" x="625" y="170" width="50" height="30"/>
  <text class="label" x="650.0" y="190" text-anchor="middle">8</text>
  <rect class="faint" x="375" y="200" width="50" height="30"/>
  <text class="label" x="400.0" y="220" text-anchor="middle">8</text>
  <rect class="faint" x="425" y="200" width="50" height="30"/>
  <text class="label" x="450.0" y="220" text-anchor="middle">1</text>
  <rect class="faint" x="475" y="200" width="50" height="30"/>
  <text class="label" x="500.0" y="220" text-anchor="middle">6</text>
  <rect class="faint" x="525" y="200" width="50" height="30"/>
  <text class="label" x="550.0" y="220" text-anchor="middle">2</text>
  <rect class="faint" x="575" y="200" width="50" height="30"/>
  <text class="label" x="600.0" y="220" text-anchor="middle">7</text>
  <rect class="faint" x="625" y="200" width="50" height="30"/>
  <text class="label" x="650.0" y="220" text-anchor="middle">3</text>
  <rect class="accent" x="375" y="50" width="300" height="30"/>
  <text class="sub" x="175.0" y="256" text-anchor="middle">36 nombres indépendants :</text>
  <text class="sub" x="175.0" y="274" text-anchor="middle">aucun raccourci de calcul</text>
  <text class="sub" x="525.0" y="256" text-anchor="middle">une ligne suffit : chaque ligne</text>
  <text class="sub" x="525.0" y="274" text-anchor="middle">est la précédente décalée d'un cran</text>
</svg>
  <figcaption><span class="fig-num">Fig. 3</span> — Ce que veut dire « structuré ». À gauche, chaque ligne est tirée au hasard, sans lien avec les autres. À droite, une seule ligne décrit tout le reste : des calculs plus rapides, des clés plus petites, et un motif dont un attaquant peut espérer tirer parti.</figcaption>
</figure>

Les mathématiciens parlent de _Ring-LWE_ et de _Module-LWE_ ; retenez simplement que c'est du LWE « avec un motif ». Les calculs vont bien plus vite, et un seul jeu de résultats suffit là où FrodoKEM doit en publier huit : la clé publique de ML-KEM-768 tient en 1 184 octets.

**Le motif rend les clés petites, mais il donne aussi une prise de plus à un attaquant.** On va y revenir.

## Ce que l'IA a réellement trouvé

Le 30 novembre 2026, Anthropic a publié [quatre articles de mathématiques sur les réseaux euclidiens](https://github.com/anthropics/formal-math/blob/main/lattices/README.md), accompagnés d'une formalisation en Lean 4, un langage dans lequel une machine vérifie chaque étape d'une démonstration. D'après le dépôt, les résultats ont été « découverts par un modèle Claude de recherche interne » et la formalisation a été écrite par des modèles d'IA.

Le résultat principal est un **algorithme quantique** qui attaque certaines versions de LWE « avec un motif », la famille de ML-KEM et ML-DSA.

Pour juger un problème, les cryptographes regardent comment le coût d'une attaque grandit quand on agrandit le problème. L'idéal est qu'il grandisse de façon exponentielle : chaque cran de taille en plus multiplie l'effort. Le résultat d'Anthropic dit que, face à un ordinateur quantique, il grandit beaucoup plus lentement qu'on ne le croyait (les spécialistes disent « en temps quasi polynomial »), du moins quand on allonge les lignes à motif sans en augmenter le nombre. Sur le papier, c'est un changement de catégorie.

Mais avant de paniquer, il faut regarder les détails.

**C'est une attaque quantique, pas classique.** Le [Cryptography Incident Review Group](https://cirg.org/statements/1/), un groupe de 21 cryptographes dont plusieurs avaient reçu les résultats deux semaines plus tôt, rapporte qu'Anthropic dit n'avoir trouvé aucune amélioration classique contre les systèmes de réseaux utilisés en pratique. Pour cette attaque-là, il faut toujours l'ordinateur quantique qu'on n'a pas. (Il existe des travaux classiques distincts, j'y viens.)

**L'attaque est « galactique ».** C'est le mot du CIRG comme de Cloudflare pour un algorithme qui gagne sur le papier, quand la taille tend vers l'infini, mais dont le coût de départ est si monstrueux qu'il ne gagne jamais aux tailles réelles. Un raccourci qui ne devient plus court qu'au-delà de la galaxie. L'équipe crypto de Cloudflare [a fait le calcul contre ML-DSA](https://blog.cloudflare.com/pq-is-still-safe/) :

<figure>
<svg class="svg-c4" role="img" aria-label="Échelle du nombre d'opérations, en puissances de deux : la sécurité visée par ML-DSA est de 2 puissance 128 opérations ; l'attaque en demanderait plus de 2 puissance 1000." viewBox="0 0 700 186" xmlns="http://www.w3.org/2000/svg" width="100%" style="max-width:700px;display:block;">
  <style>
    .svg-c4 { --stroke: #252525; --text: #252525; --sub: #6b6b6b; --accent: var(--color-brass-ink); }
    .dark .svg-c4 { --stroke: #fafafa; --text: #fafafa; --sub: #9b9b9b; --accent: var(--color-brass); }
    .svg-c4 .node { fill: none; stroke: var(--stroke); stroke-width: 1.5; }
    .svg-c4 .edge { stroke: var(--stroke); stroke-width: 1.5; fill: none; }
    .svg-c4 .faint { stroke: var(--sub); stroke-width: 1; fill: none; }
    .svg-c4 .dash { stroke-dasharray: 5 4; }
    .svg-c4 .dot { fill: var(--stroke); }
    .svg-c4 .accent { stroke: var(--accent); fill: none; stroke-width: 1.5; }
    .svg-c4 .accent-fill { fill: var(--accent); }
    .svg-c4 .heading { font-family: var(--font-voice); font-weight: 700; font-size: 15px; fill: var(--text); }
    .svg-c4 .big { font-family: var(--font-notation); font-size: 18px; fill: var(--text); }
    .svg-c4 .label { font-family: var(--font-notation); font-size: 12px; fill: var(--text); }
    .svg-c4 .sub { font-family: var(--font-notation); font-size: 12px; fill: var(--sub); }
    .svg-c4 .label, .svg-c4 .sub { paint-order: stroke; stroke: var(--color-page); stroke-width: 5px; stroke-linejoin: round; }
    .svg-c4 .arr { fill: var(--text); }
    .svg-c4 .arr-sub { fill: var(--sub); }
  </style>
  <defs>
    <marker id="a-c4" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto"><polygon points="0 0, 8 3, 0 6" class="arr"/></marker>
  </defs>
  <line class="faint" x1="40" y1="118" x2="660" y2="118"/>
  <line class="faint" x1="40" y1="118" x2="40" y2="124"/>
  <text class="sub" x="40" y="140" text-anchor="middle">2<tspan dy="-6" font-size="9">0</tspan></text>
  <line class="faint" x1="153" y1="118" x2="153" y2="124"/>
  <text class="sub" x="153" y="140" text-anchor="middle">2<tspan dy="-6" font-size="9">200</tspan></text>
  <line class="faint" x1="265" y1="118" x2="265" y2="124"/>
  <text class="sub" x="265" y="140" text-anchor="middle">2<tspan dy="-6" font-size="9">400</tspan></text>
  <line class="faint" x1="378" y1="118" x2="378" y2="124"/>
  <text class="sub" x="378" y="140" text-anchor="middle">2<tspan dy="-6" font-size="9">600</tspan></text>
  <line class="faint" x1="491" y1="118" x2="491" y2="124"/>
  <text class="sub" x="491" y="140" text-anchor="middle">2<tspan dy="-6" font-size="9">800</tspan></text>
  <line class="faint" x1="604" y1="118" x2="604" y2="124"/>
  <text class="sub" x="604" y="140" text-anchor="middle">2<tspan dy="-6" font-size="9">1000</tspan></text>
  <line class="edge" x1="112" y1="60" x2="112" y2="118"/>
  <circle class="dot" cx="112" cy="118" r="3.5"/>
  <text class="label" x="112" y="40" text-anchor="middle">2<tspan dy="-6" font-size="9">128</tspan></text>
  <text class="sub" x="112" y="54" text-anchor="middle">sécurité visée</text>
  <line class="accent" x1="604" y1="60" x2="604" y2="118"/>
  <line class="accent" x1="604" y1="89" x2="654" y2="89" marker-end="url(#a-c4)"/>
  <circle class="accent-fill" cx="604" cy="118" r="3.5"/>
  <text class="label" x="604" y="40" text-anchor="middle">plus de 2<tspan dy="-6" font-size="9">1000</tspan></text>
  <text class="sub" x="604" y="54" text-anchor="middle">l'attaque</text>
  <text class="sub" x="350" y="172" text-anchor="middle">+1 à l'exposant = deux fois plus d'opérations</text>
</svg>
  <figcaption><span class="fig-num">Fig. 4</span> — Le coût de l'attaque contre ML-DSA, selon Cloudflare. L'échelle compte les doublements : 2<sup>1000</sup> n'est pas huit fois 2<sup>128</sup>, c'est 2<sup>128</sup> multiplié par un nombre de plus de 260 chiffres.</figcaption>
</figure>

Il faudrait en plus des milliards de qubits « logiques », les qubits fiables, très loin de toutes les machines existantes (un seul qubit logique se fabrique déjà avec des centaines ou des milliers de qubits physiques). Le dépôt d'Anthropic le dit lui-même : ces algorithmes ne sont pas praticables pour les paramètres de ML-KEM et ML-DSA.

**Ça vise le motif, pas les réseaux en général.** L'algorithme s'appuie précisément sur le décalage d'un cran de la figure 3 ; le CIRG ne rapporte aucune attaque nouvelle sur le LWE « brut » de FrodoKEM. La faiblesse est logée exactement dans le compromis de la section précédente.

Le CIRG ajoute pourtant une phrase qui, pour moi, compte plus que tout le reste :

> « Il est raisonnable de s'attendre à ce que l'attaque soit améliorée dans un avenir proche. »

Comme le veut un vieil adage attribué à la NSA, les attaques ne font que s'améliorer. Une attaque galactique aujourd'hui est un point de départ pour d'autres chercheurs, et désormais pour d'autres IA.

## Et RSA, et Bitcoin ?

### La rumeur

Fin novembre, un message sur X affirmait qu'un labo d'IA avait peut-être cassé RSA-2048, et Elon Musk a répondu l'avoir « entendu de plusieurs personnes ». [Fortune](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/) a fait le point : les articles publiés dans la foulée par Anthropic ne portent pas sur RSA, et aucune preuve n'est venue appuyer la rumeur.

### Ce qui est public

Pour les courbes elliptiques, en revanche, il y a un vrai résultat. Fin octobre, OpenAI a publié [une démonstration](https://github.com/openai/math) produite par un de ses modèles, qui réfute l'_Exponential Time Hypothesis_, une conjecture centrale sur la difficulté de certains problèmes de logique. La relecture externe est en cours. Des cryptographes de Bochum et du Max Planck Institute en ont tiré, le 2 décembre, [un algorithme contre le logarithme discret](https://github.com/bochum-crypto/subexponential-ecdl) sur les courbes elliptiques. Il est classique, donc sans ordinateur quantique, et plus rapide que les meilleures attaques générales connues quand les clés deviennent gigantesques. Mais le gain est mince, et les auteurs estiment qu'il ne devient avantageux que bien au-delà des tailles de P-256, P-521 ou Ed25519. Encore un algorithme galactique, en somme.

La même démonstration a servi contre les réseaux structurés : [une note de Nigel Smart](https://nigelsmart.github.io/Sub-Exp-LWE/main.pdf), rédigée avec ChatGPT, décrit une attaque classique sur certaines variantes de LWE « avec un motif ». Elle dépend de la validité du résultat d'OpenAI et précise ne revendiquer aucune attaque pratique.

### Ce qu'on ne sait pas

Le 2 décembre, l'ONCD, la NSA et la CISA ont publié [une déclaration commune](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) : des entreprises d'IA leur ont signalé des découvertes qui affectent la sécurité d'une partie de la cryptographie en usage, sans menace « immédiate et généralisée », mais en appelant à moderniser rapidement les infrastructures. Elle ne nomme ni les algorithmes, ni les entreprises. Matthew Prince, le patron de Cloudflare, [a confirmé avoir été informé](https://www.coindesk.com/tech/2026/12/03/u-s-says-ai-discoveries-affect-cryptography-in-use-is-bitcoin-s-math-at-risk) de « quelque chose » d'important, distinct des travaux d'Anthropic sur les réseaux.

Bref, les résultats publics touchent les courbes elliptiques comme les réseaux, et restent tous théoriques aux tailles utilisées. Les découvertes signalées aux agences, elles, ne sont pas publiques, et je ne m'avancerai pas plus loin que les sources. Cloudflare rappelle au passage que les ordinateurs quantiques ont de toute façon plus de chances de casser RSA et les courbes elliptiques avant les réseaux.

## Ce qui change vraiment : la vitesse

Plusieurs résultats, venus de plusieurs labos, en quelques semaines, sur des problèmes que des humains étudient depuis des décennies : c'est ça qui m'a frappé.

La sécurité d'un algorithme se mesure à l'effort qu'on a déjà dépensé pour le casser sans y parvenir. Cet effort peut désormais être fourni aussi par des modèles qui tournent en parallèle, nuit et jour. On ne sait pas si RSA est plus faible qu'hier. Mais à mon sens, ce qui prenait dix ans de cryptanalyse pourrait en prendre beaucoup moins, et **la durée de vie qu'on peut raisonnablement prêter à un algorithme vient de raccourcir**.

C'est pour ça que les recommandations ne disent pas « ML-KEM est cassé ». Elles disent, en substance : préparez-vous à ce qu'un algorithme tombe, n'importe lequel.

## Comment le post-quantique s'en protège

La déclaration du CIRG contient plusieurs recommandations, que je regroupe ici en six points. Pas de nouvel algorithme miracle, juste des règles d'ingénierie.

### Continuer la migration

Le premier conseil est de ne pas s'arrêter. Le risque quantique sur RSA et les courbes elliptiques n'a pas diminué, et le _store now, decrypt later_ non plus. Bonne nouvelle, c'est déjà largement en route : Cloudflare indique que [73 % du trafic humain](https://blog.cloudflare.com/pq-is-still-safe/) vers son réseau bénéficie déjà d'un chiffrement post-quantique, et l'entreprise a avancé son objectif de migration complète de 2029 à 2027.

### Viser le niveau de sécurité le plus élevé

ML-KEM existe en trois tailles (512, 768, 1024), ML-DSA aussi. Pour monter en sécurité, ils n'allongent pas leurs lignes à motif, ils en empilent davantage : 2, 3 ou 4 blocs pour ML-KEM, ce que les spécialistes appellent le « rang ». Or l'attaque d'Anthropic profite de lignes de plus en plus longues, pas de leur nombre, rappelle le CIRG : quand on monte en niveau, Cloudflare note qu'elle [redevient exponentielle](https://blog.cloudflare.com/pq-is-still-safe/). Prendre le niveau le plus haut que votre application supporte, c'est donc élargir la marge, pour quelques centaines d'octets de plus par échange avec ML-KEM et environ 2 Ko de plus par signature avec ML-DSA. Une assurance bon marché.

Précision utile : pour TLS, la plupart d'entre nous héritent du niveau choisi par leur bibliothèque ou leur navigateur (`X25519MLKEM768` aujourd'hui). Le conseil vise surtout ce que vous configurez vous-même : signatures, données stockées, protocoles internes.

### Hybrider avec des maths différentes

Un échange de clés **hybride** combine deux algorithmes : il faut casser les deux pour lire le message. C'est déjà le cas dans TLS avec `X25519MLKEM768`, qui mêle courbe elliptique classique et ML-KEM.

Le CIRG va plus loin : hybrider avec des schémas fondés sur **des mathématiques différentes**. Si une découverte fait tomber les réseaux structurés, elle n'a aucune raison de faire tomber les codes correcteurs d'erreurs (HQC, retenu par le NIST en 2025 comme alternative à ML-KEM, structuré lui aussi mais sur un tout autre problème) ni les fonctions de hachage. SLH-DSA, par exemple, ne repose sur aucun problème de réseau : sa sécurité découle uniquement de celle de SHA-2 ou SHA-3. Ses signatures sont plus lourdes, mais il n'y a quasiment plus de « structure » à exploiter.

### Concevoir pour remplacer

En tant que développeur, c'est celle-ci qui me concerne le plus directement : la **crypto-agilité**. Concevoir les systèmes pour qu'un algorithme puisse être remplacé rapidement, sans réécrire l'application.

En pratique, ça veut dire ne pas coder en dur un algorithme dans un format de fichier, un protocole ou un schéma de base de données. Versionner les formats. Savoir où se trouve chaque usage de crypto dans votre parc. Entre les premières attaques sur SHA-1 en 2005 et le rejet de ses certificats par les navigateurs en 2017, la migration a pris plus d'une décennie ; si la prochaine doit se faire en un an, ce sont les systèmes conçus pour changer qui s'en sortiront.

### Diversifier les standards

Le CIRG demande aussi de standardiser davantage de familles d'algorithmes, pour que le jour où une famille tombe, l'industrie ait déjà une alternative prête. C'est le travail des organismes de normalisation, pas le nôtre. Mais c'est le même principe que l'hybridation, appliqué à l'échelle de tout l'écosystème.

### Mettre l'IA du côté de la défense

Enfin, le CIRG presse les labos d'IA de travailler avec les cryptographes pour évaluer les systèmes dont on dépend aujourd'hui. Les modèles qui cherchent des failles peuvent aussi servir à éprouver un algorithme avant qu'on lui confie nos données.

## En résumé

- Des IA ont produit des résultats publics qui touchent les réseaux structurés et, indirectement, les courbes elliptiques. Aucun ne casse quoi que ce soit aux tailles utilisées, mais ils entament la confiance à long terme.
- Les découvertes qui ont alerté les agences américaines ne sont pas publiques.
- La réponse n'est pas de jeter le post-quantique mais de l'adopter mieux, avec des systèmes conçus pour changer d'algorithme.

Plutôt qu'une recette, voilà les questions que je me pose sur mes propres projets, et que je vous invite à vous poser :

- Est-ce que je sais où se trouve chaque usage de cryptographie dans mon système ? Une bibliothèque, un JWT, un format de fichier signé, une colonne chiffrée ?
- Si on m'annonçait demain qu'un algorithme est cassé, combien de temps me faudrait-il pour le remplacer ? Un changement de configuration, ou six mois de refonte ?
- Quelles données que je chiffre aujourd'hui devront encore être secrètes dans dix ans ?
