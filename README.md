# 🎒 Mémo sac de sortie

Une petite appli web pour préparer le sac avant chaque sortie : la liste s'adapte à la saison, à la météo, au type de sortie (parc, plage, vacances…), au nombre de nuits et à qui vient.

**Ouvrir l'appli :** https://wullver.github.io/memo-sac/

## Installer sur le téléphone

- **iPhone** : ouvrir le lien dans Safari → bouton Partager → « Sur l'écran d'accueil ».
- **Android** : ouvrir le lien dans Chrome → menu ⋮ → « Installer l'application ».

L'appli marche ensuite sans réseau.

## Comment c'est rangé

| Fichier | Rôle |
| --- | --- |
| `index.html` | L'appli entière (interface et logique). |
| `liste.json` | La liste de base, commune à tous ceux qui ont l'appli. |
| `sw.js` | Le mode hors ligne. |
| `manifest.webmanifest`, `icon*` | Le nom et l'icône quand l'appli est installée. |

Ce que chacun coche, ajoute ou modifie dans l'appli reste sur son propre téléphone. Quand `liste.json` change ici, les nouveaux objets et les corrections arrivent sur chaque téléphone à la prochaine ouverture, sans écraser les changements faits dans l'appli.

### Format d'un objet dans `liste.json`

```json
{ "id": "pa-boxers", "group": "vetements", "label": "Boxers", "when": ["weekend", "vacances"], "who": "parents", "count": { "per": "day", "n": 1 } }
```

- `group` : `change`, `vetements`, `confort`, `manger`, `pratique`, `divers` ou `depart` (« Juste avant de partir »).
- `when` (facultatif) : l'objet n'apparaît que si l'une de ces étiquettes est choisie : `hiver`, `ete`, `pluie`, `froid`, `canicule`, `parc`, `attractions`, `plage`, `montagne`, `piscine`, `spectacle`, `resto`, `famille`, `weekend`, `vacances`. Sans `when`, l'objet est toujours là.
- `who` (facultatif) : `petit` (bébé) ou `parents`.
- `count` (facultatif) : quantité calculée avec le nombre de nuits ; `per` vaut `day` ou `night`, `n` par jour ou par nuit, `plus` en bonus.
- Ne jamais réutiliser ni changer l'`id` d'un objet existant.
