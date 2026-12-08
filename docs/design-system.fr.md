# Intégration de Marmotte.DesignSystem

[English](design-system.md) | Français

## Source et distribution

L’hôte Web et le studio de composants utilisent le kit CSS de [Marmotte.DesignSystem](https://github.com/rflechner/Marmotte.DesignSystem/tree/036fce8db4c788cabcceaa9d972b059fc33629a5), figé au commit `036fce8db4c788cabcceaa9d972b059fc33629a5`. Il s’agit d’un kit HTML/CSS statique, pas d’un package .NET. Son répertoire `kit/` complet est copié sans modification dans [Components/wwwroot/design-system](../src/Marmotte.ChatUi.Components/wwwroot/design-system/), avec la [licence BSD 3-Clause](../src/Marmotte.ChatUi.Components/wwwroot/design-system/LICENSE) d’origine. Aucun dépôt voisin, CDN, téléchargement à l’exécution, nouveau package ou enregistrement de service n’est nécessaire.

Le kit comprend sa mascotte originale, les icônes SVG, les courbes de niveau, les tokens et les styles. L’application et l’exemple continuent d’afficher leur mascotte ChatUi existante et préservée ; consulter la [provenance des images](images/README.fr.md). L’accueil reprend les courbes de niveau du kit, la présentation sur fond forêt, la section de fonctionnalités crème, les actions turquoise et le suffixe produit or. L’espace de travail et le studio partagent cette identité visuelle.

## Deux surfaces d’intégration

**Les composants de chat embarqués** ne nécessitent toujours que `marmotte-chatui.css`, comme décrit dans [l’intégration](integration.fr.md). Ses sélecteurs restent dans `.mcui-theme` ; elle n’importe pas le kit, ne définit pas de tokens sur `:root` et ne modifie pas les contrôles de l’hôte. L’adaptation lit les tokens Marmotte hérités, avec les valeurs de la version figée lorsque l’hôte n’en fournit pas. Les surcharges publiques `--mcui-*` priment et continuent de s’hériter entre frontières de thème imbriquées.

**Les sites Marmotte complets** peuvent choisir le kit original. Web et l’exemple chargent ces fichiers dans cet ordre, puis leur propre feuille de mise en page :

```html
<link rel="stylesheet" href="_content/Marmotte.ChatUi.Components/design-system/marmotte.css" />
<link rel="stylesheet" href="_content/Marmotte.ChatUi.Components/marmotte-chatui.css" />
```

L’hôte utilise `@Assets[...]` de Blazor pour les URL avec empreinte. Le kit résout son import de tokens et ses images relativement à sa propre feuille. Appliquer `mm-site` à la surface de marque voulue ; son fichier `tokens.css` définit des propriétés globales `--mm-*`. Ces styles de site sont volontairement séparés du contrat des widgets embarqués.

## Correspondance des thèmes

| Usage dans le chat | Clair | Sombre |
| --- | --- | --- |
| Surface principale / texte | `--mm-cream` / `--mm-ink` | `--mm-forest` / `--mm-snow` |
| Action principale / texte | `--mm-pine` / `--mm-snow` | `--mm-teal` / `--mm-deep` |
| Focus clavier | `--mm-pine` | `--mm-gold` |
| Surface assistant | Pin mélangé au crème | `--mm-surface` |
| Surface utilisateur | Pin mélangé au crème | Turquoise mélangé au forêt |
| Texte secondaire | Encre mélangée au crème | `--mm-mist` |
| Bordures de contrôles | Encre mélangée au crème | Brume mélangée à `--mm-line` |
| Typographie / angles | `--mm-font` / `--mm-radius` (7px) | Identiques |

`System` suit le système d’exploitation sans JavaScript. Le cadre du site complet conserve l’identité forêt d’origine ; la surface de chat suit le thème sélectionné. Le kit ne possède pas d’échelle propre au chat pour les erreurs, succès, espacements ou états des contrôles : ChatUi conserve ses tokens sémantiques publics pour ces responsabilités. Le succès utilise pin/turquoise ; les couleurs d’erreur existantes sont conservées. Les mélanges de bordure rendent les contrôles visibles dans les deux palettes, sans modifier les bordures décoratives d’origine du site. L’adaptation utilise CSS `color-mix()` ; la vérification navigateur cible actuellement Chromium, sans certification entre navigateurs.

Surcharger `--mm-*` sur un conteneur hôte pour partager une palette Marmotte, ou `--mcui-*` pour personnaliser uniquement le chat. Les surcharges par instance priment sur les valeurs héritées. Surcharger ensemble les couleurs de premier plan et de fond liées, puis revérifier le contraste. Cette intégration ne modifie ni la persistance des préférences, ni les événements des composants, ni le comportement applicatif.

## Mise à jour du kit figé

Remplacer ensemble le kit copié et sa licence depuis une révision amont revue ; consigner son commit ici dans les deux langues. Garder les fichiers amont intacts pour faciliter la traçabilité et les comparaisons futures. Si les tokens amont changent, mettre à jour les valeurs par défaut et les correspondances de l’adaptation limitée à `.mcui-theme` dans `marmotte-chatui.css`. Conserver les ajustements applicatifs dans `app.css` et ceux de l’exemple dans `sample.css`.

Exécuter les [vérifications de développement](development.fr.md), notamment les contrôles navigateur des thèmes clair/sombre/système, des formats 360px et bureau, du clavier/focus, du contraste, des surcharges héritées/par instance et de l’intégration sans le kit de site. Inspecter les captures. Les tests de l’hôte vérifient aussi les styles du kit servis, l’import de tokens et les courbes de niveau. L’intégration du kit ne publie pas de package NuGet et ne valide pas de déploiement en production.
