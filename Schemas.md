## Menu principal

![MenuPrincipal](https://user-images.githubusercontent.com/114054413/219416850-327d3765-0948-4656-8786-7e5cfbd8166f.png)

## Éditeur de niveau

![Editeur](https://user-images.githubusercontent.com/114054413/219416897-c638f14f-d165-4065-914f-a92c39f93c04.png)

## Sélecteur de niveau

![Selecteur](https://user-images.githubusercontent.com/114054413/219416979-863764a7-0a88-4c66-ba80-b6b1a4eba9cf.png)

## Calibrage

![Calibrage](https://user-images.githubusercontent.com/114054413/219417044-913a23ae-d190-40a3-b02f-f9f29cd1cd7b.png)

## Jeu

![Jeu](https://user-images.githubusercontent.com/114054413/219417089-279bbd87-7f62-4751-a201-f0ff3eb107b7.png)

## Schéma de séquence du jeu

```mermaid
sequenceDiagram

participant Tableau
participant Caméra
participant Système

loop jusqu'à ce que le stickman arrive à la fin
    Tableau->>Caméra: Placement d'un aimant
    activate Tableau
    activate Caméra
    Caméra-->>Système: Détection de l'aimant
    activate Système
    deactivate Caméra
    Système-->>Système: Interprétation de l'aimant et ajout du bloc modificateur
    Système-->>Tableau: Projection du bloc correspondant
    deactivate Tableau
    deactivate Système

    alt le stickman touche un bloc modificateur ?
         Système-->>Système: Application de l'effet au stickman
    end
end
```
[Retour Home](Home)