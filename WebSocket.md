# websocket

## room
5種類のルーム。
* red
* yellow
* pink
* green
* purple

## room に入る
以下はwebのサンプル。アプリ用に治す必要あり。
```
socket.on('connect', () => {
    console.log('connected!!!');
    const data = {};
    socket.emit('join_room', data);
});
```
namespace を`join_room`にする。dataのJSONは
```
{
    "user": {
        "id": "thisisuniqueid",
        "color": "red"
    }
}
```
で統一する。

## 音楽スタート
### Server から App
```
{
    "action": {
        "type": "start"
    }
}
```


## socket.io通信データの形式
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