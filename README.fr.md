# BookNojo

> 🇬🇧 [Read in English](README.md)

## Pourquoi ce projet

Gestionnaire de collection de livres. Book Collector pour Mac est une
application Intel qui dépend de Rosetta 2. Apple a annoncé la fin
programmée de Rosetta 2 (support complet jusqu'à macOS 27, largement
retiré à partir de macOS 28, ~automne 2027) — Book Collector a donc
une espérance de vie limitée sur un Mac à jour. BookNojo importe la
base de données d'une collection [Book Collector](https://www.collectorz.com/book)
(Collectorz) dans sa propre base, et évolue progressivement vers une
base de données **indépendante** — amorcée à partir d'une collection
existante, puis alimentée avec ses propres outils — pour continuer à
fonctionner le jour où Book Collector ne le pourra plus.

> Projet en développement actif, disponible publiquement depuis le
> 08/11/2026.

## Ce que ça fait aujourd'hui

- **Application macOS** (icône, fenêtre, menus natifs) pour consulter,
  ajouter, modifier et supprimer des livres dans une collection — avec
  confirmation avant toute écriture et sauvegarde automatique.
- Importer une fois depuis Book Collector (File > Import Collection…)
  dans la propre base indépendante de BookNojo, puis la rouvrir à tout
  moment (Open Collection…) — le fichier d'origine n'est jamais modifié.
- Recherche en ligne (OpenLibrary, Google Books, BnF) pour pré-remplir
  les champs et la couverture d'un nouveau livre.
- Regroupement par auteur/genre/éditeur/format/langue/pays, recherche,
  statistiques, fiche détail complète (crédits, personnages, contenus,
  liens...).
- Interface bilingue français/anglais.
- Export en ligne de commande vers **CSV**, **JSON**, et une **page HTML**
  autonome reproduisant l'interface de l'application.

➡️ Guide complet d'utilisation de l'application : [`MANUAL.fr.md`](MANUAL.fr.md).
Des outils en ligne de commande existent aussi (export CSV/JSON/HTML,
scripts) — optionnels, pas nécessaires pour un usage quotidien : voir
[`CLI.fr.md`](CLI.fr.md).

## Installation

Télécharger le `.dmg` de la [dernière release](https://github.com/sergiodadi/BookNojo/releases/latest),
l'ouvrir, et glisser BookNojo.app dans Applications.

> ⚠️ **« BookNojo » est endommagé et ne peut pas être ouvert (ou ne
> s'ouvre pas du tout) ?** BookNojo n'est pas signé avec un certificat
> développeur Apple, donc Gatekeeper (macOS) le bloque — l'app n'est pas
> réellement endommagée. Corriger **une seule fois**, depuis un compte
> **administrateur** du Mac (même si BookNojo sera utilisé depuis un
> autre compte, standard — ça corrige le problème pour tous les comptes
> de ce Mac, pas seulement celui qui lance la commande) :
> ```bash
> sudo xattr -cr /Applications/BookNojo.app
> ```
> Ça demande le mot de passe de ce compte admin. Ensuite, BookNojo
> s'ouvre normalement depuis n'importe quel compte du Mac — rien d'autre
> à faire, et pas besoin de recommencer après une mise à jour (seulement
> après une réinstallation depuis un `.dmg` tout neuf).
>
> Sans aucun compte administrateur sur ce Mac, il n'y a pas de moyen
> fiable de contourner ce blocage — le bouton « Ouvrir quand même » de
> Réglages Système > Confidentialité et sécurité n'apparaît pas non plus
> pour un compte standard.

Pour compiler depuis les sources plutôt que d'utiliser le `.dmg`, voir
[`BUILD.fr.md`](BUILD.fr.md).

> Testé uniquement sous **macOS Tahoe (26)** — non vérifié sur d'autres
> versions de macOS.

## Copie d'écran

![Vue bibliothèque](screenshots/library.png)
![Ajouter un livre](screenshots/add-book.png)

## Historique des versions

Voir [`CHANGELOG.fr.md`](CHANGELOG.fr.md) — une entrée par version publiée sur
GitHub.

## Licence

[MIT](LICENSE).

---

Ces paquets ont été construits, testés et publiés avec l'aide de Claude, l'assistant IA d'Anthropic.

Book Collector et Collectorz/CLZ sont des marques de leurs détenteurs respectifs. BookNojo est un projet indépendant, non affilié à ces sociétés.
