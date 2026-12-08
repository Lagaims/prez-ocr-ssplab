# Caractéristiques des images pour l'OCR

Présentation (Quarto, thème INSEE Clair) : de l'image numérique aux modèles vision-langage (VLM), et quatre cas d'usage.

## Voir la présentation

Ouvrir `caracteristiques-images-ocr.html` dans un navigateur, ou la version publiée sur GitHub Pages.

## Modifier et regénérer

```bash
quarto preview                 # aperçu avec rechargement automatique
quarto render                  # regénère caracteristiques-images-ocr.html
```

- `caracteristiques-images-ocr.qmd` : la présentation
- `_animations/` : schémas animés (VLM, ViT)
- `css/`, `img/`, `js/`, `modulesCompl/`, `_extensions/` : thème INSEE Clair et images

Le HTML est regénéré automatiquement à la publication.

## Publication (GitHub Pages)

À chaque push sur `main`, le workflow `.github/workflows/publish.yml` rend la présentation et la publie sur GitHub Pages, sans branche `gh-pages`.

Une seule fois : Settings → Pages → « Build and deployment » → Source : **GitHub Actions**.
