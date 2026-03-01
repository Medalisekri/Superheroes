# Superheroes 

Une application Android affichant une liste de super-héros, 
développée avec **Jetpack Compose** et **Material 3**.

## Fonctionnalités

-  Liste scrollable de super-héros
-  Interface Material 3 avec barre de titre centrée
-  Support de l'affichage bord à bord (Edge-to-Edge)



## Technologies utilisées

- **Langage :** Kotlin
- **Framework UI :** Jetpack Compose & Material 3
- **SDK minimum :** 21+

## Structure du projet
```
com.example.superheroes/
├── MainActivity.kt              # Point d'entrée + composables principaux
├── model/
│   └── HeroesRepository.kt      # Source de données des héros
└── ui/theme/
    └── SuperheroesTheme.kt      # Thème de l'application
```

## Composables principaux

| Composable | Description |
|---|---|
| `SuperheroesApp` | Écran principal avec `Scaffold` et liste des héros |
| `TopAppBar` | Barre supérieure avec le titre centré |
| `HeroesList` | Liste scrollable des cartes de héros |

## Captures d'écran
<img width="1920" height="1080" alt="Screenshot (170)" src="https://github.com/user-attachments/assets/ff49c2d7-0331-4bef-a1a0-fe7e44f24cdf" />



<img width="1920" height="1080" alt="Screenshot (171)" src="https://github.com/user-attachments/assets/ab0212e5-2270-40b6-a813-a2b2e4e9ad13" />


<img width="1920" height="1080" alt="Screenshot (172)" src="https://github.com/user-attachments/assets/a726649e-6991-43e9-bc44-4cc64b7ee48e" />

<img width="1920" height="1080" alt="Screenshot (173)" src="https://github.com/user-attachments/assets/3e4a0182-4f14-468e-90c9-772152923305" />

