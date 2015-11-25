msg sent out by server whenever a new game begins (initial game or because a player joined)

JSON format:

    {
        "type": "SetupBoard",
        "NrPlayers": 3,
        "player": [
            {
                "playerid": "p1",
                "GoalLeft": {
                    "x": 1,
                    "y": 1
                },
                "GoalRight": {
                    "x": 2,
                    "y": 2
                },
                "PaddleLength": 10,
                "PaddleHeight": 2
            },
            {
                "playerid": "p2",
                "GoalLeft": {
                    "x": 3,
                    "y": 3
                },
                "GoalRight": {
                    "x": 4,
                    "y": 4
                },
                "PaddleLength": 10,
                "PaddleHeight": 2
            },
            {
                "playerid": "p3",
                "GoalLeft": {
                    "x": 5,
                    "y": 5
                },
                "GoalRight": {
                    "x": 6,
                    "y": 6
                },
                "PaddleLength": 10,
                "PaddleHeight": 2
            }
        ],
        "NrWalls": 2,
        "wall": [
            {
                "from": {
                    "x": 7,
                    "y": 7
                },
                "to": {
                    "x": 8,
                    "y": 8
                },
                "PaddleLength": 10,
                "PaddleHeight": 2
            },
            {
                "from": {
                    "x": 9,
                    "y": 9
                },
                "to": {
                    "x": 0,
                    "y": 0
                },
                "paddlewidth": 10,
                "paddleheight": 2
            }
        ]
    }