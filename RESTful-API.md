# Making API Requests

### [Apiary Documentation](http://docs.ggmate.apiary.io/)

The GGmate API permits making GET requests for the three main pillars of the site: companies, people and games. Other CRUD operations such as create, update or deleting are not allowed. The ways of accessing this data is done by either requesting a list of one of the pillars, or the details of a specific one. A useful practice for scraping data would be to first request a list, and then use the ID's from that result to obtain details of an instance of a pillar.

### Company requests

To get a list of the companies, use the following URL in a request

`http://ggmate.me/api/companies`

which will produce a json result such as the following...

    [
      {
        "id": 1,
        "name": "Bioware"
      },
      {
        "id": 2,
        "name": "Bungie"
      },
      {
        "id": 3,
        "name": "Bethesda Softworks"
      },
      { ... },
      { ... },
      ...
    ]

With a company id a request can be made for a specific company. The URL format is

`http://ggmate.me/api/companies/{company_id}`

which will produce a json result such as the following...

    {
      "id": 1,
      "name": "Bioware",
      "deck": "BioWare is a game company that is currently owned by Electronic Arts (EA). It specializes in making role playing games that usually involve deep and engaging stories.",
      "date_founded": "1995-02-01 00:00:00",
      "city": "Edmonton",
      "country": "Canada",
      "average_metacritic": 92,
      "website": "http://www.bioware.com",
      "banner": "http://ggmate.me/static/company_banners/bioware.png",
      "games_developed": [
        {
          "id": 23,
          "name": "Baldur's Gate",
          "platforms": [
            "PC",
            "MAC"
          ],
          "metacritic": {
            "PC": 91
          }
        },
        {
          "id": 24,
          "name": "Star Wars: Knights of the Old Republic",
          "platforms": [
            "Xbox",
            "PC",
            "iOS"
          ],
          "metacritic": {
            "PC": 93,
            "Xbox": 94,
            "iOS": 88
          }
        },
        { ... },
        { ... },
        ...
      ],
      "games_published": [
        {
          "id": 25,
          "name": "Dragon Age Legends",
          "platforms": [
            "PC"
          ],
          "metacritic": {
            "PC": "None"
          }
        }
      ]
    }

### People requests

To get a list of the people, use the following URL in a request

`http://ggmate.me/api/people`

which will produce a json result such as the following...
    
    [
        {
            "id": 1,
            "name": "Casey Hudson"
        },
        {
            "id": 2,
            "name": "Hideo Kojima"
        },
        {
            "id": 3,
            "name": "Shigeru Miyamoto"
        },
        {
            "id": 4,
            "name": "Johnathan Blow"
        }
    ]
### People requests

With a person id a request can be made for a specific person. The URL format is

`http://ggmate.me/api/people/{person_id}`

which will produce a json result such as the following...

    {
      "id": 1,
      "name": "Casey Hudson",
      "country": "Canada",
      "hometown": "Edmonton",
      "deck": "A former creative lead at Bioware, where he was the project director on the Mass Effect series. In August 2014 he announced his departure from the company.",
      "birth_date": null,
      "death_date": null,
      "first_credited_game": {
        "id": 1531,
        "name": "MDK 2"
      },
      "games": [
        {
          "id": 10637,
          "name": "Baldur's Gate II: Shadows of Amn"
        },
        {
          "id": 18741,
          "name": "Star Wars: Knights of the Old Republic"
        },
        {
          "id": 21590,
          "name": "Mass Effect 2"
        },
        { ... },
        { ... },
        ...
      ],
      "people": [
        {
          "id": 89829,
          "name": "Larry Hryb"
        }
      ]
    }

### Game requests

To get a list of the games, use the following URL in a request

`http://ggmate.me/api/games`

which will produce a json result such as the following...

    [
      {
        "id": 1,
        "name": "Mass Effect"
      },
      {
        "id": 2,
        "name": "Mass Effect 2"
      },
      {
        "id": 3,
        "name": "Fallout 4"
      },
      {
        "id": 4,
        "name": "Super Mario World"
      }
    ]

With a game id a request can be made for a specific game. The URL format is

`http://ggmate.me/api/people/{game_id}`

which will produce a json result such as the following...

    {
      "id": 1,
      "name": "Mass Effect",
      "deck": "When humanity is still a newcomer on the futuristic galactic stage, it's up to the charismatic Commander Shepard to investigate the actions of a rogue agent in the first chapter of the Mass Effect trilogy.",
      "image": "http://ggmate.me/static/games/me1.jpg",
      "platforms": [
        "Xbox 360",
        "PS3",
        "PC"
      ],
      "metacritic": {
        "Xbox 360": 91,
        "PS3": 85,
        "PC": 89
      },
      "developers": [
        {
          "id": 1,
          "name": "Bioware"
        }
      ],
      "publishers": [
        {
          "id": 340,
          "name": "Microsoft Studios"
        },
        {
          "id": 6256,
          "name": "EA Games"
        }
      ],
      "people": [
        {
          "id": 1,
          "name": "Casey Hudson"
        },
        {
          "id": 12808,
          "name": "Greg Zeschuk"
        },
        {
          "id": 12762,
          "name": "Ray Muzyka"
        },
        { ... },
        ...
      ]
    }