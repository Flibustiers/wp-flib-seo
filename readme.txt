=== Flib'SEO ===
Contributors: lesflibustiers
Requires at least: 6.4
Tested up to: 7.1
Requires PHP: 8.1
Stable tag: 1.1.1
License: GPLv2 or later

Référencement léger des Flibustiers, en remplacement de Yoast : balises, indexation, plan du site, données structurées, fil d'Ariane, redirections et visibilité dans les IA.

== Description ==

* Titre et description pour Google sur chaque contenu et chaque terme, avec aperçu du résultat ; modèles par défaut à variables.
* Indexation : noindex par contenu, type ou taxonomie ; archives d'auteur et de date redirigées ; pages de médias redirigées vers le fichier.
* Plan du site natif de WordPress (wp-sitemap.xml) épuré (contenus masqués exclus) et daté ; anciennes adresses Yoast redirigées.
* URL canonique, Open Graph et carte X pour le partage.
* Données structurées schema.org : site, entreprise locale (reprend les Réglages du site de flib-base), page, article, fil d'Ariane, FAQ (blocs Détails).
* Fil d'Ariane : bloc pour les thèmes à blocs et shortcode [flib_fil_ariane].
* Plan du site pour les visiteurs : bloc et shortcode [flib_plan_site].
* Redirections 301 / 302 / 410, import en masse, journal des pages introuvables.
* IA (GEO) : robots des IA dans le robots.txt, fichier /llms.txt.
* Import des données Yoast.

== Changelog ==

= 1.1.1 =
* Page Boutique WooCommerce : titre, description, indexation et URL canonique de la page.
* Description automatique : un espace entre les blocs.
* Balise robots : plus de « nofollow, follow » sur un site non public.
* llms.txt : description de l'accueil et titres sans entités HTML.

= 1.1.0 =
* Plan du site pour les visiteurs : bloc « Plan du site », shortcode [flib_plan_site] et onglet de réglages : ordre et noms des rubriques, classement par catégorie, tri, exclusion de contenus et de catégories, case « Masquer du plan du site » par contenu, colonnes.

= 1.0.0 =
* Première version.
