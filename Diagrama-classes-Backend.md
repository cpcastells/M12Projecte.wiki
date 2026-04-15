+----------------------+
|        User          |
+----------------------+
| - id: Int            |
| - email: String      |
| - username: String   |
| - passwordHash: Str  |
| - role: String       |
+----------------------+
|                      |
+----------------------+
          1
          |
          | has many
          |
          *
+-------------------------------+
|             Game              |
+-------------------------------+
| - id: Int                     |
| - userId: Int                 |
| - status: GameStatus          |
| - currentRoomId: Int?         |
| - score: Int                  |
| - state: Json?                |
| - startedAt: DateTime?        |
| - pausedAt: DateTime?         |
| - durationSeconds: Int?       |
| - createdAt: DateTime         |
| - updatedAt: DateTime         |
+-------------------------------+
| + startGame()                 |
| + saveProgress()              |
| + getMyActiveGame()           |
| + getMyLastGame()             |
| + submitPuzzleAnswer()        |
| + requestHint()               |
+-------------------------------+
          |
          | currentRoom
          |
          0..1
+-------------------------------+
|             Room              |
+-------------------------------+
| - id: Int                     |
| - code: String                |
| - name: String                |
| - description: String         |
| - order: Int                  |
+-------------------------------+
|                              |
+-------------------------------+
       | 1                  | 1
       | has many           | has one / many
       |                    |
       *                    *
+---------------------+   +----------------------+
|  InteractiveObject  |   |       Puzzle         |
+---------------------+   +----------------------+
| - id: Int           |   | - id: Int            |
| - roomId: Int       |   | - roomId: Int        |
| - name: String      |   | - statement: String  |
| - description: Str  |   | - solution: String   |
| - type: String?     |   | - scoreReward: Int?  |
+---------------------+   +----------------------+
|                      |   |                      |
+---------------------+   +----------------------+
                                 |
                                 | has many
                                 |
                                 *
                         +----------------------+
                         |        Hint          |
                         +----------------------+
                         | - id: Int            |
                         | - puzzleId: Int      |
                         | - text: String       |
                         | - order: Int         |
                         +----------------------+
                         |                      |
                         +----------------------+

User -> Game

Un usuario puede tener muchas partidas.

Game -> Room

Una partida tiene una sala actual.

Room -> InteractiveObject

Una sala tiene muchos objetos interactivos.

Room -> Puzzle

Una sala tiene un puzzle principal o varios, según cómo lo hayáis montado.

Puzzle -> Hint

Un puzzle puede tener varias pistas.



## Variables clave del backend, resumidas
User
id: identificador
email: login
username: nombre visible
passwordHash: contraseña cifrada
role: permisos

Game
userId: dueño de la partida
status: estado de la partida
currentRoomId: sala actual
score: puntuación
state: progreso mutable
startedAt, durationSeconds: temporizador si lo implementáis

Room
code: para URL o identificador visual
name: nombre de sala
order: orden para avanzar
InteractiveObject
name
description
roomId

Puzzle
statement: enunciado
solution: solución correcta
scoreReward: puntos al acertar
Hint
text: texto de la pista
order: orden de aparición