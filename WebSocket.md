# websocket

## room
5種類のルーム。
* red
* yellow
* pink
* green
* purple

## 音楽スタート
### Server から App
```
{
    "action": {
        "type": "start"
    }
}
```

## socket.io通信データの形式 [http://133.130.124.246:2017/]

### App から Server
```
{
    "user": {
        "id": "thisisuniqueid",
        "name": "mugicha",
        "color": "red"
    },
    "score": {
        "all": 1345,
        "duration": 13
    },
    "action": {
        "type": "vertical",
        "strength": 3
    }
}
```

### Server から App
```
{
    "user": {
        "color": "red",
        "order": 3
    },
    "action": {
        "type": "order",
        "data": [
            "pink",
            "yellow",
            "red",
            "purple",
            "green"
        ]
    }
}
```