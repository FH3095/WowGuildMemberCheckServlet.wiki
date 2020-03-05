`curl 'https://eu.api.blizzard.com/wow/guild/rexxar/**XXX**?fields=members&namespace=profile-eu&locale=en_GB&access_token=CCC'`

=>

            "character": {
                "achievementPoints": 10205,
                "battlegroup": "Reckoning / Abrechnung",
                "class": 11,
                "gender": 1,
                "guild": "**YYY**",
                "guildRealm": "Alleria",
                "lastModified": 0,
                "level": 120,
                "name": "AAA",
                "race": 4,
                "realm": "Alleria",
                "spec": {
                    "backgroundImage": "bg-druid-balance",
                    "description": "Can shapeshift into a powerful Moonkin, balancing the power of Arcane and Nature magic to destroy enemies.\r\n\r\nPreferred Weapon: Staff, Dagger, Mace",
                    "icon": "spell_nature_starfall",
                    "name": "Balance",
                    "order": 0,
                    "role": "DPS"
                },
                "thumbnail": "alleria/229/BBB-avatar.jpg"
            },

(Result is actually correct, character-fields "guild" and "guildRealm" are outdated)