
| Route | Objectif | Exemple |
|---|---|---|
| GET | Récuperer toutes les | GET /api/pizzas |
| GET | Récupèrer une pizza selon son ID | GET /api/pizzas/2 |
| POST | Ajouter une pizza | POST /api/pizzas |
| PATCH | Modifier partiellement un pizza existante (un seul attribut par exemple) | PATCH /api/pizzas/2/ {corps JSON} |
| PUT| Modifier complétement un pizza existante | PATCH /api/pizzas/2/ {corps JSON} |
| DELETE | Supprimer une pizza | DELETE /api/pizzas/2 |