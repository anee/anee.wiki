# Rest API
The public part of REST API provide programmatic access to read Anee data. Only users whose profile is marked as public.

## Links
+ [Project page on Github](https://github.com/anee/app)
+ [Wiki page on Github](https://github.com/ldrahnik/anee/wiki)
+ [Project page on Apiary](http://docs.anee.apiary.io/)


# Authorization
------------
As identifier for public part is used route parameter `<username>`.

# Tracks [/tracks{/id}{?limit}]
Contains a track or array of tracks.

+ Parameters
    + limit (number)

## Retrieve [GET]

+ Response 200 (application/json)

        [
            {
                "id": 6,
                "distance": 0,
                "time_inseconds": 575,
                "max_speed": 755,
                "date": "2015-02-11T14:23:39+01:00",
                "pinned": true,
                "transport": {
                    "id": "2",
                    "name": "cycling"
                },
                "place": {
                    "id": "2",
                    "name": "Sevilla"
                },
                "place_to": {
                    "id": ,
                    "name": "Granada"
                }
            }
        ]

+ Parameters
    + id (number)

+ Response 200 (application/json)

        {
            "id": 6,
            "distance": 0,
            "time_inseconds": 575,
            "max_speed": 755,
            "date": "2015-02-11T14:23:39+01:00",
            "pinned": true,
            "transport": {
                "id": "2",
                "name": "cycling"
            },
            "place": {
                "id": "2",
                "name": "Sevilla"
            },
            "place_to": {
                "id": 3,
                "name": "Granada"
            }
        }
        
# Places [/places{/id}{?limit}]
Contains a place or array of places. 

+ Parameters
    + limit (number)

## Retrieve [GET]

+ Response 200 (application/json)

        [
            {
                id: 2,
                name: "Cadiz",
                tracks: 0,
                photos: 0
            },
            {
                id: 3,
                name: "Seville",
                tracks: 0,
                photos: 0
            }
        ]

+ Parameters
    + id (number)

+ Response 200 (application/json)

        {
            id: 3
            name: "Seville"
            tracks: 0
            photos: 0
        }
        
# Photos [/photos{/id}{?limit}]
Contains a photo or array of photos. 

+ Parameters
    + limit (number)

## Retrieve [GET]

+ Response 200 (application/json)

        [
            {
                "id": 3,
                "file_name": "example.png",
                "date": "2015-02-11T14:41:09+01:00",
                "place": {
                    "id": "2",
                    "name": "Sevilla"
                },
                "track": {
                    "id": "6",
                    "name": "Near Sevilla"
                }
            }
        ]

+ Parameters
    + id (number)

+ Response 200 (application/json)


        {
            "id": 3,
            "file_name": "example.png",
            "date": "2015-02-11T14:41:09+01:00",    
            "place": {
                "id": "2",
                "name": "Sevilla"
            },
            "track": {
                "id": "6",
                "name": "Near Sevilla"
            }
        }

           
        