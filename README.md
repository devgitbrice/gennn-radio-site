# radio.gennn.live

Page de présentation statique (HTML/CSS) de l'app iOS **Gennn Radio** — « L'actu IA en 1 minute ».

## Contenu
- `index.html`, `style.css` : la page (aucune dépendance, aucun build).
- `assets/` : icône et captures d'écran de l'app (redimensionnées).
- Le badge « Télécharger dans l'App Store » est le badge officiel servi par Apple (toolbox.marketingtools.apple.com).

## À faire quand l'app est publiée
Remplacer `idXXXXXXXXXX` dans `index.html` (2 liens) par l'identifiant App Store, et décommenter la balise `apple-itunes-app` dans le `<head>` (bannière Safari iOS).

## Aperçu local
```bash
python3 -m http.server 8787
```

## Déploiement
Projet statique Vercel (aucun framework, répertoire racine), domaine `radio.gennn.live`.
