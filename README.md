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

Après modification, regénérer le HTML avant de pousser : c'est lui qui est publié.

## Publication (GitHub Pages)

Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
Le fichier `.nojekyll` est nécessaire pour que le dossier `_extensions/` soit servi.
