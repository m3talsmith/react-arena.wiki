Welcome to the react-arena wiki! Here are the rough specs below.

***

# Data Model

## User

### Properties

- uid (string (timestamp as uniseconds))
- displayName (string)
- photoURL (string)
- characters ({char1, char2,...})

## Character

### Properties

- uid (string (timestamp as uniseconds))
- name (string)
- abilities ({defense (int), attack (int)})

## Battle

### Properties

- uid (string (timestamp as uniseconds))
- battleCharacters ([battleCharacter1,...])
- winner (battleCharacter)
- startedAt (timestamp as uniseconds)
- endedAt (timestamp as uniseconds)
- logs ([(string),...]) // Every action that happens during the battle as a string

## Battle Character

### Properties

- characterId (string) // References the character uid
- userId (string) // References the user uid
- life (int) // Equal and full at the beginning of each battle

## Example State

```json
{
    "users": {
        "sdafsw13fe3qr3fs": {
            "displayName": "Mighty Joe",
            "photoURL": "https://dfsfwfqrfew/coolguy.jpg",
            "characters": {
                "fwefg2t3qfs": {
                    "name": "bludgener",
                    "abilities": {
                        "defense": 3,
                        "attack": 30
                    }
                },
                "fwefg2tdsad": {
                    "name": "the wall",
                    "abilities": {
                        "defense": 35,
                        "attack": 4
                    }
                }
            }
        }
    },
    "battles": {
        "2315363475": {
            "characters": [
                {
                    "userId": "sdafsw13fe3qr3fs",
                    "characterId": "fwefg2t3qfs"
                },
                {
                    "userId": "sdafsw13fe3qr3fs",
                    "characterId": "fwefg2tdsad"
                }
            ],
            "winner": {
                "userId": "sdafsw13fe3qr3fs",
                "characterId": "fwefg2tdsad"
            },
            "startedAt": 2143555587,
            "endedAt": 3251265252,
            "logs": [
                "bludgener glances a blow off of the wall",
                "the wall strikes bludgener",
                "bludgener is cleft in twain"
            ]
        }
    }
}
```