# Boutigy

Boutigy est une boutique fictive de maquillage à Nouakchott. Ce projet de programmation web à la Lebanese International University (LIU) permet de pratiquer le HTML et le CSS sans JavaScript.

## Ouvrir la boutique

Ouvrez `index.html` dans un navigateur récent. Gardez `style.css` dans le même dossier. Une connexion Internet est nécessaire pour les photos.

## Visiter la page

| Balise | Rôle dans la boutique |
| --- | --- |
| `header` et `nav` | Afficher le nom de la boutique et les liens de navigation |
| `main` et `section` | Organiser la présentation, la collection, le panier et les conseils |
| `aside` | Accéder aux catégories dans la barre latérale |
| `article` | Présenter la photo, la description et le prix d’un produit |
| `form`, `input` et `label` | Sélectionner les produits avec des cases à cocher |
| `table` | Comparer trois idées de maquillage selon le budget |
| `footer` | Indiquer la source et proposer un retour en haut de page |

Dans la feuille de style, `display: flex` place les éléments côte à côte. Avec `flex-wrap: wrap`, les éléments passent à la ligne quand l’écran est étroit.

## Essayer le panier

1. Cochez le rouge à lèvres à 450 MRU et le vernis à 250 MRU.
2. Cliquez sur « Mon panier ». Le total doit être de 700 MRU.
3. Décochez le vernis. Il reste 450 MRU.
4. Cliquez sur « Vider le panier ». Le total revient à 0 MRU.

Chaque article peut être sélectionné une seule fois. Les sélecteurs CSS `:has()` et `:checked` affichent l’un des huit totaux écrits dans le HTML. Si vous modifiez un prix, mettez aussi à jour les totaux, le tableau et les exemples concernés. Le panier ne gère ni paiement ni commande réelle.

> Les fiches sont adaptées de [DummyJSON](https://dummyjson.com/docs/products). Les textes sont intégrés au HTML et les photos sont chargées à distance. Les prix en ouguiyas mauritaniennes (MRU) sont fictifs.
