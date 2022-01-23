*Données nécessaires pour un jeu :*

- Nom
- Fond / plateau
- Liste d'items (Pions, pièces, etc) avec nombre en jeu
- Decks de cartes
> - De 1 à 512 cartes
> - Nom de chaque carte
> - Possibilité de recto/verso

*Exemple de données JSON*

```json
{
    "name": "my_game",
    "board": "my_game/board.jpg",
    "items": [
        {
            "name": "pion1",
            "picture": "my_game/items/pion1.jpg",
            "number": 1
        },
        {
            "name": "piece5",
            "picture": "my_game/items/piece5.jpg",
            "number": 20
        }
    ],
    "decks": [
        {
            "name": "deck1",
            "cards": [
                {
                    "name": "asPique",
                    "recto": "my_game/decks/deck1/asPique.jpg",
                    "verso": "my_game/decks/deck1/verso.jpg"
                }
            ]
        },
        {
            "name": "bonus",
            "cards": [
                {
                    "name": "bonus1",
                    "recto": "my_game/decks/bonus/bonus1_r.jpg",
                    "verso": "my_game/decks/bonus/bonus1_v.jpg"
                }
            ]
        }
    ]
}
```