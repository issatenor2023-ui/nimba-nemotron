# Nimba Nemotron

Application de chat **HTML autonome** (un seul fichier, `index.html`) pour parler aux modèles ouverts **NVIDIA Nemotron** avec une clé gratuite.

- En ligne : https://issatenor2023-ui.github.io/nimba-nemotron/
- Dépôt : https://github.com/issatenor2023-ui/nimba-nemotron

## Fonctionnalités

- Streaming des réponses (texte affiché au fur et à mesure), bouton Arrêter.
- Affichage de la « réflexion » des modèles de raisonnement.
- Rendu Markdown (titres, listes, code, citations, liens), bouton Copier.
- Discussions enregistrées dans le navigateur (aucun serveur).
- Mode démo sans clé : réponses simulées pour découvrir l'interface.
- Envoi d'images (compressées) pour les modèles qui voient : Nemotron 3.5 Super VL, 3 Nano Omni.
- Réglages : fournisseur, clé API, modèle, température, instructions personnalisées, test de connexion.

## Modèles (identifiants vérifiés sur l'API OpenRouter le 27 décembre 2026)

| Modèle | Identifiant OpenRouter | Contexte | Entrées |
|---|---|---|---|
| Nemotron 3 Ultra (free) | `nvidia/nemotron-3-ultra-550b-a55b:free` | 1M | texte |
| Nemotron 3.5 Super VL (free) | `nvidia/nemotron-3.5-super-vl:free` | 1M | texte, image, vidéo |
| Nemotron 3.5 Lightning (free) | `nvidia/nemotron-3.5-lightning:free` | 1M | texte |
| Nemotron 3 Nano Omni (free) | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | 256K | texte, image, audio, vidéo |

## Utilisation

1. Ouvrir https://issatenor2023-ui.github.io/nimba-nemotron/ dans Chrome (ou ouvrir `index.html` en double-cliquant).
2. **⚙ Réglages** → fournisseur **OpenRouter** (gratuit) → coller la clé obtenue sur https://openrouter.ai/settings/keys → **Enregistrer**.
3. Choisir un modèle, écrire un message.
4. Pour installer comme application : menu ⋮ de Chrome → **Ajouter à l'écran d'accueil** / **Installer l'application**.

Autre voie : compte gratuit sur https://build.nvidia.com, clé sur https://build.nvidia.com/settings/api-keys (environ 1 000 crédits offerts).

La clé reste dans le `localStorage` de ce navigateur et n'est envoyée qu'au fournisseur choisi.
