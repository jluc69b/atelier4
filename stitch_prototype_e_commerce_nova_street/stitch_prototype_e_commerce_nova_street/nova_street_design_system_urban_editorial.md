---
name: "NOVA STREET — Urban Editorial"
description: "Système UI contemporain, minimaliste et éditorial pour la boutique e-commerce NOVA STREET (Direction Artistique A)."
---

## Overview

NOVA STREET adopte une esthétique **Urban Editorial** inspirée des magazines de mode contemporains et des boutiques de créateurs. L'interface s'efface volontairement derrière les photographies éditoriales et les vêtements grâce à un fond ivoire chaleureux (`#F5F3EE`), des aplats blancs nets (`#FFFFFF`), un noir profond (`#171717`) pour la hiérarchie et une touche de lime (`#C7F36B`) utilisée avec parcimonie pour les accents contemporains.

Le système privilégie la sobriété graphique, une hiérarchie typographique nette (Space Grotesk + Inter) et une ergonomie **mobile-first** conforme WCAG 2.2 AA, sans surcharge visuelle.

## Colors

La palette repose sur une répartition indicative de 65 % d'ivoire, 25 % de noir et gris, et 10 % d'accent lime. Le lime ne doit jamais être utilisé comme couleur de texte courant sur fond blanc ou ivoire ; en revanche, le texte noir (`#171717`) sur fond lime offre un contraste élevé (14,05:1). Les bordures décoratives utilisent le sable (`#D8D5CC`) et les bordures interactives fonctionnelles utilisent un gris minéral plus soutenu (`#8A877F`) pour garantir un contraste >= 3:1.

```yaml
colors:
  primary: "#171717"
  on-primary: "#FFFFFF"
  accent: "#C7F36B"
  on-accent: "#171717"
  secondary: "#666666"
  on-secondary: "#FFFFFF"
  background: "#F5F3EE"
  on-background: "#171717"
  surface: "#FFFFFF"
  on-surface: "#171717"
  surface-container: "#EBE8E1"
  on-surface-container: "#171717"
  muted: "#666666"
  outline: "#8A877F"
  outline-variant: "#D8D5CC"
  success: "#176B4D"
  on-success: "#FFFFFF"
  error: "#B42318"
  on-error: "#FFFFFF"
  warning: "#8A4B08"
  on-warning: "#FFFFFF"
```

## Typography

Deux familles typographiques Google Fonts structurent l'ensemble des écrans : **Space Grotesk** (Bold 700, Medium 500) pour les titres éditoriaux et noms de produits, et **Inter** (Regular 400, Medium 500, SemiBold 600) pour les descriptions, prix, sélecteurs de tailles et actions. Les chiffres de prix, quantités et totaux utilisent `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Space Grotesk"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Approche **mobile-first** sur grille fluide avec unité de base de `8px` (et demi-pas `4px`). Marges latérales de `16px` sur mobile (`320px–767px`) et conteneur centré `max-w-7xl` (`1280px` max) avec marges `32px–64px` sur desktop (`1024px+`). Grille catalogue à 2 colonnes sur mobile et 4 colonnes sur desktop. Zones tactiles minimales de `48px × 48px` pour tous les boutons, liens et sélecteurs de taille.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
```

## Elevation & Depth

Système plat et architectural sans ombres portées lourdes. La hiérarchie des plans s'appuie sur le contraste entre le fond général ivoire (`bg-background`), les cartes blanches (`bg-surface`), et les filets fins (`border-outline-variant` pour la séparation visuelle, `border-outline` pour les contrôles interactifs). Aucun effet de flou (`backdrop-blur`) n'est utilisé.

## Shapes

Les arrondis restent mesurés et structurés afin de préserver le caractère éditorial de la marque : `4px` pour les badges, `8px` pour les boutons et sélecteurs de taille, `12px` pour les cartes produits et conteneurs, et `9999px` uniquement pour les pastilles ou compteurs compacts.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  full: 9999px
```

## Motion & Micro-interaction

Transitions rapides et nettes uniquement sur les propriétés `color`, `background-color`, `border-color`, `opacity` et `transform`. Aucun mouvement décoratif ni boucle infinie.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Ton sobre, direct et contemporain en français. Les libellés d'actions utilisent des verbes clairs (« Découvrir la collection », « Voir le produit », « Ajouter au panier », « Continuer mes achats »). Chaque visuel généré pour le prototype doit être explicitement signalé comme **« Visuel d'exemple »** afin de ne pas inventer de produits réels non fournis par le client. Les états vides et erreurs sont explicites et proposent toujours une action de sortie ou de correction sans imposer de paiement ni de connexion.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
