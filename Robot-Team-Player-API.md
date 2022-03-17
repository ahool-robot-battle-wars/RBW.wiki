# H.Robot Team Player API.

## [x] H-001 Robot Team Player list
     GET /api/v1/robotTeamPlayer/list
### Description: 
    เรียกข้อมูล  Robot Team Player
### Parameter data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| limit|limit default  10| |
| page|page default 0| |
| robotId|RobotId| |

### Returns:
```json
{
    "isSuccess": true,
    "message": "Return Robot Team Player",
    "data": {
        "count": 1,
        "limit": 10,
        "page": 1,
        "perPage": 1,
        "robotTeamPlayer": [
            {
                "_id": "623153ff03bed5e6c7102855",
                "player": {
                    "_id": "62020ddfece88cf36cce2dff",
                    "created_at": "2022-02-08T06:29:51.343Z",
                    "initStatus": 0,
                    "name": "Atsanan",
                    "userId": "62020ddfece88cf36cce2dfe"
                },
                "playerId": "62020ddfece88cf36cce2dff",
                "robotPlayerSlot": [
                    {
                        "_id": "6231473103bed5e6c71022e3",
                        "player": {
                            "_id": "62020ddfece88cf36cce2dff",
                            "created_at": "2022-02-08T06:29:51.343Z",
                            "initStatus": 0,
                            "name": "Atsanan",
                            "userId": "62020ddfece88cf36cce2dfe"
                        },
                        "playerId": "62020ddfece88cf36cce2dff",
                        "robot": {
                            "_id": "61f778539ef741bc19eb9de4",
                            "assetId": "62185fa55665b71255ca33bb",
                            "buleDiamond": 800,
                            "created_at": "2022-01-31T05:49:07.904Z",
                            "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
                            "fileimageslot1": "61f778539ef741bc19eb9de2.jpg",
                            "grade": "A",
                            "isActive": true,
                            "maxHp": 100,
                            "metaDataCurrentId": "61f7a0a9037e25f63e239ccc",
                            "modelStageVersion": 0,
                            "robotDetail": {
                                "en": "Smoker",
                                "th": ""
                            },
                            "robotKey": "smoker",
                            "robotName": {
                                "en": "Smoker",
                                "th": ""
                            },
                            "shoulderSlot_a": "M",
                            "shoulderSlot_b": "M",
                            "shoulderSlot_c": "M",
                            "shoulderSlot_d": "M",
                            "size": "M",
                            "skill": "Smoke Screen",
                            "speed": 54500,
                            "updated_at": "2022-03-03T08:52:07.362Z",
                            "vioDiamond": 1400000
                        },
                        "robotId": "61f778539ef741bc19eb9de4",
                        "weaponPlayerSlot": [
                            null,
                            {
                                "_id": "623148cc03bed5e6c71023a5",
                                "playerId": "6201f4b861e1e71fc09186ad",
                                "weapon": {
                                    "_id": "622ec8fb4458d34b1c755117",
                                    "bulletAsset": {
                                        "_id": "622ec8fb4458d34b1c75510d",
                                        "android": "622ec8fb4458d34b1c755109.jpg",
                                        "assetBundleName": "Bullet",
                                        "created_at": "2022-03-14T04:47:55.305Z",
                                        "ios": "622ece9a4458d34b1c75516f.jpg",
                                        "linux": "",
                                        "name": {
                                            "en": "Bullet",
                                            "th": "Bullet"
                                        },
                                        "type": "Bullet",
                                        "updated_at": "2022-03-14T05:12:41.68Z",
                                        "windows": "622ece9a4458d34b1c75516f.jpg"
                                    },
                                    "bulletAssetId": "622ec8fb4458d34b1c75510d",
                                    "bulletSpeed": 1,
                                    "burstAsset": {
                                        "_id": "622ec8fa4458d34b1c755107",
                                        "android": "622ec8fa4458d34b1c755103.jpg",
                                        "assetBundleName": "Burst",
                                        "created_at": "2022-03-14T04:47:54.865Z",
                                        "ios": "622ec8fa4458d34b1c755102.jpg",
                                        "linux": "622ec8fa4458d34b1c755105.jpg",
                                        "name": {
                                            "en": "Burst",
                                            "th": "Burst"
                                        },
                                        "type": "Burst",
                                        "windows": "622ec8fa4458d34b1c755104.jpg"
                                    },
                                    "burstAssetId": "622ec8fa4458d34b1c755107",
                                    "created_at": "2022-03-14T04:47:55.981Z",
                                    "damage": 1,
                                    "fireRate": 1,
                                    "impactAsset": {
                                        "_id": "622ec8fb4458d34b1c755114",
                                        "android": "622ec8fb4458d34b1c755110.jpg",
                                        "assetBundleName": "Impact",
                                        "created_at": "2022-03-14T04:47:55.812Z",
                                        "ios": "622ec8fb4458d34b1c75510f.jpg",
                                        "linux": "622ecec94458d34b1c75518b.jpg",
                                        "name": {
                                            "en": "Impact",
                                            "th": "Impact"
                                        },
                                        "type": "Impact",
                                        "updated_at": "2022-03-14T05:12:42.256Z",
                                        "windows": "622ec8fb4458d34b1c75510f.jpg"
                                    },
                                    "impactAssetId": "622ec8fb4458d34b1c755114",
                                    "maxBullet": 1,
                                    "rangeMax": 1,
                                    "reloadTime": 1,
                                    "shootPerTime": 1,
                                    "shootType": 1,
                                    "target": 2,
                                    "updated_at": "2022-03-14T05:35:14.378Z",
                                    "weaponAsset": {
                                        "_id": "622ec8fa4458d34b1c755100",
                                        "android": "622ec8fa4458d34b1c7550fc.jpg",
                                        "assetBundleName": "Asset Weapon",
                                        "created_at": "2022-03-14T04:47:54.341Z",
                                        "ios": "622ec8fa4458d34b1c7550fb.jpg",
                                        "linux": "622ec8fa4458d34b1c7550fe.jpg",
                                        "name": {
                                            "en": "Asset Weapon",
                                            "th": "Asset Weapon"
                                        },
                                        "type": "Weapon",
                                        "windows": "622ec8fa4458d34b1c7550fd.jpg"
                                    },
                                    "weaponAssetId": "622ec8fa4458d34b1c755100",
                                    "weaponDetail": {
                                        "en": "new weapon",
                                        "th": "new weapon"
                                    },
                                    "weaponName": {
                                        "en": "new weapon",
                                        "th": "new weapon"
                                    }
                                },
                                "weaponId": "622ec8fb4458d34b1c755117"
                            },
                            null,
                            null,
                            null,
                            null
                        ],
                        "weaponPlayerSlotId": [
                            null,
                            "623148cc03bed5e6c71023a5",
                            null,
                            null,
                            null,
                            null
                        ]
                    },
                    null,
                    null,
                    null,
                    null,
                    null
                ],
                "robotPlayerSlotId": [
                    "6231473103bed5e6c71022e3",
                    null,
                    null,
                    null,
                    null,
                    null
                ],
                "updated_at": "2022-03-17T05:23:21.193Z"
            }
        ]
    }
}
```

## [x] H-002 Add Slot Robot Team Player 
     POST /api/v1/robotTeamPlayer/addSlotRobotTeamPlayer
### Description: 
    เพิ่มข้อมูล Robot Player Slot
### Parameter data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| robotTeamPlayerId|| No |
| playerId|| No|
| robotlayerId||No |
| slot|slot 0-5|NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Update Robot Team Player",
    "data": {
        "robotTeamPlayer": {
            "_id": "623153ff03bed5e6c7102855",
            "playerId": "62020ddfece88cf36cce2dff",
            "robotPlayerSlot": [
                {
                    "_id": "6231473103bed5e6c71022e3",
                    "player": {
                        "_id": "62020ddfece88cf36cce2dff",
                        "created_at": "2022-02-08T06:29:51.343Z",
                        "name": "Atsanan",
                        "userId": "62020ddfece88cf36cce2dfe"
                    },
                    "playerId": "62020ddfece88cf36cce2dff",
                    "robot": {
                        "_id": "61f778539ef741bc19eb9de4",
                        "assetId": "62185fa55665b71255ca33bb",
                        "buleDiamond": 800,
                        "created_at": "2022-01-31T05:49:07.904Z",
                        "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
                        "fileimageslot1": "61f778539ef741bc19eb9de2.jpg",
                        "grade": "A",
                        "isActive": true,
                        "maxHp": 100,
                        "metaDataCurrentId": "61f7a0a9037e25f63e239ccc",
                        "modelStageVersion": 0,
                        "robotDetail": {
                            "en": "Smoker",
                            "th": ""
                        },
                        "robotKey": "smoker",
                        "robotName": {
                            "en": "Smoker",
                            "th": ""
                        },
                        "shoulderSlot_a": "M",
                        "shoulderSlot_b": "M",
                        "shoulderSlot_c": "M",
                        "shoulderSlot_d": "M",
                        "size": "M",
                        "skill": "Smoke Screen",
                        "speed": 54500,
                        "updated_at": "2022-03-03T08:52:07.362Z",
                        "vioDiamond": 1400000
                    },
                    "robotId": "61f778539ef741bc19eb9de4",
                    "weaponPlayerSlot": [
                        null,
                        {
                            "_id": "623148cc03bed5e6c71023a5",
                            "playerId": "6201f4b861e1e71fc09186ad",
                            "weapon": {
                                "_id": "622ec8fb4458d34b1c755117",
                                "bulletAsset": {
                                    "_id": "622ec8fb4458d34b1c75510d",
                                    "android": "622ec8fb4458d34b1c755109.jpg",
                                    "assetBundleName": "Bullet",
                                    "created_at": "2022-03-14T04:47:55.305Z",
                                    "ios": "622ece9a4458d34b1c75516f.jpg",
                                    "linux": "",
                                    "name": {
                                        "en": "Bullet",
                                        "th": "Bullet"
                                    },
                                    "type": "Bullet",
                                    "updated_at": "2022-03-14T05:12:41.68Z",
                                    "windows": "622ece9a4458d34b1c75516f.jpg"
                                },
                                "bulletAssetId": "622ec8fb4458d34b1c75510d",
                                "bulletSpeed": 1,
                                "burstAsset": {
                                    "_id": "622ec8fa4458d34b1c755107",
                                    "android": "622ec8fa4458d34b1c755103.jpg",
                                    "assetBundleName": "Burst",
                                    "created_at": "2022-03-14T04:47:54.865Z",
                                    "ios": "622ec8fa4458d34b1c755102.jpg",
                                    "linux": "622ec8fa4458d34b1c755105.jpg",
                                    "name": {
                                        "en": "Burst",
                                        "th": "Burst"
                                    },
                                    "type": "Burst",
                                    "windows": "622ec8fa4458d34b1c755104.jpg"
                                },
                                "burstAssetId": "622ec8fa4458d34b1c755107",
                                "created_at": "2022-03-14T04:47:55.981Z",
                                "damage": 1,
                                "fireRate": 1,
                                "impactAsset": {
                                    "_id": "622ec8fb4458d34b1c755114",
                                    "android": "622ec8fb4458d34b1c755110.jpg",
                                    "assetBundleName": "Impact",
                                    "created_at": "2022-03-14T04:47:55.812Z",
                                    "ios": "622ec8fb4458d34b1c75510f.jpg",
                                    "linux": "622ecec94458d34b1c75518b.jpg",
                                    "name": {
                                        "en": "Impact",
                                        "th": "Impact"
                                    },
                                    "type": "Impact",
                                    "updated_at": "2022-03-14T05:12:42.256Z",
                                    "windows": "622ec8fb4458d34b1c75510f.jpg"
                                },
                                "impactAssetId": "622ec8fb4458d34b1c755114",
                                "maxBullet": 1,
                                "rangeMax": 1,
                                "reloadTime": 1,
                                "shootPerTime": 1,
                                "shootType": 1,
                                "target": 2,
                                "updated_at": "2022-03-14T05:35:14.378Z",
                                "weaponAsset": {
                                    "_id": "622ec8fa4458d34b1c755100",
                                    "android": "622ec8fa4458d34b1c7550fc.jpg",
                                    "assetBundleName": "Asset Weapon",
                                    "created_at": "2022-03-14T04:47:54.341Z",
                                    "ios": "622ec8fa4458d34b1c7550fb.jpg",
                                    "linux": "622ec8fa4458d34b1c7550fe.jpg",
                                    "name": {
                                        "en": "Asset Weapon",
                                        "th": "Asset Weapon"
                                    },
                                    "type": "Weapon",
                                    "windows": "622ec8fa4458d34b1c7550fd.jpg"
                                },
                                "weaponAssetId": "622ec8fa4458d34b1c755100",
                                "weaponDetail": {
                                    "en": "new weapon",
                                    "th": "new weapon"
                                },
                                "weaponName": {
                                    "en": "new weapon",
                                    "th": "new weapon"
                                }
                            },
                            "weaponId": "622ec8fb4458d34b1c755117"
                        },
                        null,
                        null
                    ],
                    "weaponPlayerSlotId": [
                        null,
                        "623148cc03bed5e6c71023a5",
                        null,
                        null
                    ]
                },
                null,
                null,
                null,
                null,
                null
            ],
            "robotPlayerSlotId": [
                "6231473103bed5e6c71022e3",
                null,
                null,
                null,
                null,
                null
            ]
        }
    }
}
```

## [x] H-003 Swap Slot Robot Team Player 
     POST /api/v1/robotTeamPlayer/swapSlotRobotTeamPlayer
### Description: 
    เพิ่มข้อมูล Robot Player Slot
### Parameter data:
| Field | Description | Optional |
| ------ | ----------------------------------|---------|
| robotTeamPlayerId|| No |
| playerId|| No|
| slotIndexA|slot 0-5|NO|
| slotIndexA|slot 0-5|NO|

### Returns:
```json
{
    "isSuccess": true,
    "message": "Success Update Robot Team Player",
    "data": {
        "robotTeamPlayer": {
            "_id": "623153ff03bed5e6c7102855",
            "playerId": "62020ddfece88cf36cce2dff",
            "robotPlayerSlot": [
                {
                    "_id": "6231473103bed5e6c71022e3",
                    "player": {
                        "_id": "62020ddfece88cf36cce2dff",
                        "created_at": "2022-02-08T06:29:51.343Z",
                        "name": "Atsanan",
                        "userId": "62020ddfece88cf36cce2dfe"
                    },
                    "playerId": "62020ddfece88cf36cce2dff",
                    "robot": {
                        "_id": "61f778539ef741bc19eb9de4",
                        "assetId": "62185fa55665b71255ca33bb",
                        "buleDiamond": 800,
                        "created_at": "2022-01-31T05:49:07.904Z",
                        "description": "สูง 22 เมตร หนัก 5,400 ตัน\r\nหุ่นยนต์จากกลุ่มอุตสาหกรรม ปล่อยควัน PM2.5 บดบังทัศนวิสัยจากศัตรูยาวนานถึง 5 นาที ทนต่อสภาพสิ่งแวดล้อมอันเลวร้าย ขับเคลื่อนด้วยพลัง Waste Energy",
                        "fileimageslot1": "61f778539ef741bc19eb9de2.jpg",
                        "grade": "A",
                        "isActive": true,
                        "maxHp": 100,
                        "metaDataCurrentId": "61f7a0a9037e25f63e239ccc",
                        "modelStageVersion": 0,
                        "robotDetail": {
                            "en": "Smoker",
                            "th": ""
                        },
                        "robotKey": "smoker",
                        "robotName": {
                            "en": "Smoker",
                            "th": ""
                        },
                        "shoulderSlot_a": "M",
                        "shoulderSlot_b": "M",
                        "shoulderSlot_c": "M",
                        "shoulderSlot_d": "M",
                        "size": "M",
                        "skill": "Smoke Screen",
                        "speed": 54500,
                        "updated_at": "2022-03-03T08:52:07.362Z",
                        "vioDiamond": 1400000
                    },
                    "robotId": "61f778539ef741bc19eb9de4",
                    "weaponPlayerSlot": [
                        null,
                        {
                            "_id": "623148cc03bed5e6c71023a5",
                            "playerId": "6201f4b861e1e71fc09186ad",
                            "weapon": {
                                "_id": "622ec8fb4458d34b1c755117",
                                "bulletAsset": {
                                    "_id": "622ec8fb4458d34b1c75510d",
                                    "android": "622ec8fb4458d34b1c755109.jpg",
                                    "assetBundleName": "Bullet",
                                    "created_at": "2022-03-14T04:47:55.305Z",
                                    "ios": "622ece9a4458d34b1c75516f.jpg",
                                    "linux": "",
                                    "name": {
                                        "en": "Bullet",
                                        "th": "Bullet"
                                    },
                                    "type": "Bullet",
                                    "updated_at": "2022-03-14T05:12:41.68Z",
                                    "windows": "622ece9a4458d34b1c75516f.jpg"
                                },
                                "bulletAssetId": "622ec8fb4458d34b1c75510d",
                                "bulletSpeed": 1,
                                "burstAsset": {
                                    "_id": "622ec8fa4458d34b1c755107",
                                    "android": "622ec8fa4458d34b1c755103.jpg",
                                    "assetBundleName": "Burst",
                                    "created_at": "2022-03-14T04:47:54.865Z",
                                    "ios": "622ec8fa4458d34b1c755102.jpg",
                                    "linux": "622ec8fa4458d34b1c755105.jpg",
                                    "name": {
                                        "en": "Burst",
                                        "th": "Burst"
                                    },
                                    "type": "Burst",
                                    "windows": "622ec8fa4458d34b1c755104.jpg"
                                },
                                "burstAssetId": "622ec8fa4458d34b1c755107",
                                "created_at": "2022-03-14T04:47:55.981Z",
                                "damage": 1,
                                "fireRate": 1,
                                "impactAsset": {
                                    "_id": "622ec8fb4458d34b1c755114",
                                    "android": "622ec8fb4458d34b1c755110.jpg",
                                    "assetBundleName": "Impact",
                                    "created_at": "2022-03-14T04:47:55.812Z",
                                    "ios": "622ec8fb4458d34b1c75510f.jpg",
                                    "linux": "622ecec94458d34b1c75518b.jpg",
                                    "name": {
                                        "en": "Impact",
                                        "th": "Impact"
                                    },
                                    "type": "Impact",
                                    "updated_at": "2022-03-14T05:12:42.256Z",
                                    "windows": "622ec8fb4458d34b1c75510f.jpg"
                                },
                                "impactAssetId": "622ec8fb4458d34b1c755114",
                                "maxBullet": 1,
                                "rangeMax": 1,
                                "reloadTime": 1,
                                "shootPerTime": 1,
                                "shootType": 1,
                                "target": 2,
                                "updated_at": "2022-03-14T05:35:14.378Z",
                                "weaponAsset": {
                                    "_id": "622ec8fa4458d34b1c755100",
                                    "android": "622ec8fa4458d34b1c7550fc.jpg",
                                    "assetBundleName": "Asset Weapon",
                                    "created_at": "2022-03-14T04:47:54.341Z",
                                    "ios": "622ec8fa4458d34b1c7550fb.jpg",
                                    "linux": "622ec8fa4458d34b1c7550fe.jpg",
                                    "name": {
                                        "en": "Asset Weapon",
                                        "th": "Asset Weapon"
                                    },
                                    "type": "Weapon",
                                    "windows": "622ec8fa4458d34b1c7550fd.jpg"
                                },
                                "weaponAssetId": "622ec8fa4458d34b1c755100",
                                "weaponDetail": {
                                    "en": "new weapon",
                                    "th": "new weapon"
                                },
                                "weaponName": {
                                    "en": "new weapon",
                                    "th": "new weapon"
                                }
                            },
                            "weaponId": "622ec8fb4458d34b1c755117"
                        },
                        null,
                        null
                    ],
                    "weaponPlayerSlotId": [
                        null,
                        "623148cc03bed5e6c71023a5",
                        null,
                        null
                    ]
                },
                null,
                null,
                null,
                null,
                null
            ],
            "robotPlayerSlotId": [
                "6231473103bed5e6c71022e3",
                null,
                null,
                null,
                null,
                null
            ]
        }
    }
}
```
