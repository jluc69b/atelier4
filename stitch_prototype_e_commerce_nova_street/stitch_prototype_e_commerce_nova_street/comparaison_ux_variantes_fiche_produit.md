# Comparaison UX — Deux variantes de la Fiche Produit NOVA STREET

## Contexte du parcours utilisateur
Le cadrage NOVA STREET définit deux profils principaux :
1. **Profil 1 — Le visiteur mobile pressé** : cherche une compréhension immédiate, des visuels forts, un prix lisible et un accès direct à la taille et à l'ajout au panier.
2. **Profil 2 — Le visiteur qui compare avant d'acheter** : attend des caractéristiques techniques précises, une description claire et une visibilité nette sur les tailles et variantes.

---

## Variante A — Éditoriale & Progressive (`03A`)
**Principe :** Mise en scène éditoriale avec grande photographie 4:5 en priorité, bloc d'achat direct (titre, prix, description courte, sélecteur de taille, CTA « Ajouter au panier ») puis accordéons repliables pour les caractéristiques et l'entretien.

- **Avantages UX :**
  - Charge cognitive minimale à l'ouverture : le visiteur voit immédiatement le vêtement, le prix et l'action principale.
  - Flux linéaire naturel sur mobile sans onglets supplémentaires.
  - Parfaite cohérence avec la direction artistique **A — Urban Editorial** (laisser respirer les visuels).
- **Limites :**
  - Les spécifications techniques détaillées demandent un léger scroll ou l'ouverture d'un accordéon.

---

## Variante B — Structurée & Orientée Comparaison (`03B`)
**Principe :** Galerie compactée + bloc d'onglets structurés (`Caractéristiques`, `Description`, `Guide des tailles`), sélecteur de coloris, badge de disponibilité, panneau d'achat sticky sur desktop et barre d'action fixe sur mobile.

- **Avantages UX :**
  - Répond directement au **Profil 2** grâce aux données techniques tabulaires (matière, grammage, coupe, guide des tailles) accessibles sans quitter le haut de page.
  - Sur mobile, la barre d'action fixe garde le prix et le bouton « Ajouter » toujours accessibles au pouce.
- **Limites :**
  - Plus dense visuellement sur petit écran ; les onglets ajoutent une interaction avant de voir toutes les informations.

---

## Recommandation UX
**La Variante A (Éditoriale & Progressive) répond le mieux au parcours principal de NOVA STREET**, en particulier pour l'exigence **mobile-first** du brief :
1. Elle respecte exactement l'ordre de priorité validé dans les wireframes (`Photo → Nom & Prix → Description → Caractéristiques → Taille → Ajouter au panier`).
2. Elle réduit la friction pour le visiteur mobile pressé tout en gardant les caractéristiques principales dépliées par défaut dans un accordéon léger pour le visiteur qui compare.
3. Elle préserve la sobriété graphique de la direction **Urban Editorial** sans multiplier les contrôles d'interface.
