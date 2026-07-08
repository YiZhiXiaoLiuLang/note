微信 安卓端 抓包获得的一个上报定位接口。通过上报经纬度及相关设备/环境参数，获取精准的结构化地址、商圈信息以及周边的 POI（兴趣点）列表。

使用时修改location参数即可。其他不用改



```bash

armbian:~:# curl -X POST "https://api.map.baidu.com/geocoder/v2/" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Host: api.map.baidu.com" \
  -H "Connection: Keep-Alive" \
  -d "ak=0BG525zmVY81tR4ndPIBZySQ" \
  -d "location=34.2318,108.9416" \
  -d "output=json" \
  -d "pois=1" \
  -d "coordtype=wgs84ll" \
  -d "latest_admin=1" \
  -d "prod=android" \
  -d "oem=vivo" \
  -d "channel=nl.nl1006" \
  -d "build=n557" \
  -d "os=Android25" \
  -d "imei=864738000000000" \
  --data-urlencode "mb=vivo X900L" \
  -d "from=BaiduNLP" \
  -d "language=zh-CN" \
  -d "language_auto=1" \
  -d "sn=01ca3c95da17db626b14b2c647b211a2"
{"status":0,"result":{"location":{"lng":108.9526989000623,"lat":34.23645664565331},"formatted_address":"陕西省西安市碑林区长安路街道长安北路18号","edz":{"name":""},"business":"长安路,省体育场,小雁塔","business_info":[{"name":"长安路","location":{"lng":108.95336723186591,"lat":34.249499380561207},"adcode":610103,"distance":0,"direction":"内"},{"name":"省体育场","location":{"lng":108.94999804722018,"lat":34.238270475691049},"adcode":610103,"distance":0,"direction":"内"},{"name":"小雁塔","location":{"lng":108.94766146475819,"lat":34.24773620990542},"adcode":610103,"distance":729,"direction":"南"}],"addressComponent":{"country":"中国","country_code":0,"region_code_iso":"CHN","country_code_iso":"CHN","country_code_iso2":"CN","province":"陕西省","city":"西安市","city_level":2,"district":"碑林区","town":"长安路街道","town_code":"610103007","distance":"96","direction":"南","adcode":"610103","street":"长安北路","street_number":"18号"},"pois":[{"addr":"西安市碑林区长安北路18号","cp":" ","direction":"东南","distance":"201","name":"陕西省图书馆","poiType":"教育培训","point":{"x":108.95182816503567,"y":34.23777253212506},"tag":"教育培训;图书馆","tel":"(029)85252094,(029)85397162,(029)85397855","uid":"b533ea4a723c0d404f6d46ee","zip":"","popularity_level":"9","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"陕西省西安市雁塔区长安中路108号","cp":" ","direction":"北","distance":"230","name":"西安音乐学院","poiType":"教育培训","point":{"x":108.95206172446825,"y":34.23481793618895},"tag":"教育培训;高等院校","tel":"(029)88667100","uid":"e8f6dbd91a8da638b05c6a0a","zip":"","popularity_level":"9","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"陕西省西安市碑林区长安北路1号","cp":" ","direction":"西南","distance":"241","name":"国际会展大厦","poiType":"房地产","point":{"x":108.95415477630651,"y":34.237787454061159},"tag":"房地产;写字楼","tel":"","uid":"46605629b80aa364b72655b1","zip":"","popularity_level":"9","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"长安中路108号 (长安立交西南角)","cp":" ","direction":"东北","distance":"172","name":"西安爵乐府大酒店(历史博物馆省体育场地铁站店)","poiType":"酒店","point":{"x":108.95188206336626,"y":34.235362604418288},"tag":"酒店","tel":"(029)88666666","uid":"afb1d0c9a806fb5a79dbd231","zip":"","popularity_level":"9","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"西安市雁塔区长安路立交陕西爵乐府大酒店","cp":" ","direction":"东北","distance":"110","name":"广东省农行","poiType":"金融","point":{"x":108.95225036862535,"y":34.235720740494219},"tag":"金融","tel":"","uid":"ab4b40416ac92799bea24092","zip":"","popularity_level":"8","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"陕西省西安市雁塔区小寨路街道长安中路239号","cp":" ","direction":"西北","distance":"197","name":"长安时间通瑞大厦","poiType":"房地产","point":{"x":108.95398409825961,"y":34.235444677404817},"tag":"房地产;商业综合体","tel":"","uid":"46f6971d3b5fe273c9c3dbcc","zip":"","popularity_level":"8","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"西安市雁塔区长安中路陕西爵乐府大酒店","cp":" ","direction":"北","distance":"111","name":"古韵广场-雁雕","poiType":"旅游景点","point":{"x":108.95275341971093,"y":34.2356237454588},"tag":"旅游景点","tel":"","uid":"ee1cab7089657dcb1df74d4a","zip":"","popularity_level":"8","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}},{"addr":"陕西省西安市碑林区长安北路18号陕西省图书馆1层","cp":" ","direction":"南","distance":"190","name":"中大人力资源服务大厅","poiType":"公司企业","point":{"x":108.95245697889264,"y":34.23786206370162},"tag":"公司企业;公司","tel":"(029)85561266","uid":"294bc1c3ef6fa237aeee7afb","zip":"","popularity_level":"7","aoi_name":"","alias_name":"","parent_poi":{"name":"陕西省图书馆","tag":"教育培训;图书馆","addr":"西安市碑林区长安北路18号","point":{"x":108.95182816503567,"y":34.23777253212506},"direction":"东南","distance":"201","uid":"b533ea4a723c0d404f6d46ee","popularity_level":"9"}},{"addr":"陕西省西安市碑林区长安北路1号会展国际1606室(近省图书馆)","cp":" ","direction":"南","distance":"155","name":"西安雅居大学生公寓","poiType":"酒店","point":{"x":108.95300494525373,"y":34.23758600769856},"tag":"酒店;公寓式酒店","tel":"","uid":"34059f977b341d4d71455bca","zip":"","popularity_level":"4","aoi_name":"","alias_name":"","parent_poi":{"name":"国际会展大厦","tag":"房地产;写字楼","addr":"陕西省西安市碑林区长安北路1号","point":{"x":108.95415477630651,"y":34.237787454061159},"direction":"西南","distance":"241","uid":"46605629b80aa364b72655b1","popularity_level":"9"}},{"addr":"陕西省西安市雁塔区长安中路237号长安大学本部南院住宅区","cp":" ","direction":"西北","distance":"295","name":"雁塔区翠华路小学(长大校区)","poiType":"教育培训","point":{"x":108.9542715560228,"y":34.23468363388724},"tag":"教育培训;小学","tel":"(029)82334904","uid":"17d7d266c3d3c410cc06a467","zip":"","popularity_level":"9","aoi_name":"","alias_name":"","parent_poi":{"name":"","tag":"","addr":"","point":{"x":0.0,"y":0.0},"direction":"","distance":"","uid":"","popularity_level":""}}],"roads":[],"poiRegions":[],"sematic_description":"陕西省图书馆东南201米","formatted_address_poi":"陕西省西安市碑林区长安路街道陕西省图书馆东南201米","cityCode":233}}#                                                                                                                                                                                                         armbian:~:#
```
```json
{
    "status": 0,
    "result": {
        "location": {
            "lng": 108.9526989000623,
            "lat": 34.23645664565331
        },
        "formatted_address": "陕西省西安市碑林区长安路街道长安北路18号",
        "edz": {
            "name": ""
        },
        "business": "长安路,省体育场,小雁塔",
        "business_info": [
            {
                "name": "长安路",
                "location": {
                    "lng": 108.95336723186591,
                    "lat": 34.249499380561204
                },
                "adcode": 610103,
                "distance": 0,
                "direction": "内"
            },
            {
                "name": "省体育场",
                "location": {
                    "lng": 108.94999804722018,
                    "lat": 34.238270475691046
                },
                "adcode": 610103,
                "distance": 0,
                "direction": "内"
            },
            {
                "name": "小雁塔",
                "location": {
                    "lng": 108.94766146475818,
                    "lat": 34.24773620990542
                },
                "adcode": 610103,
                "distance": 729,
                "direction": "南"
            }
        ],
        "addressComponent": {
            "country": "中国",
            "country_code": 0,
            "region_code_iso": "CHN",
            "country_code_iso": "CHN",
            "country_code_iso2": "CN",
            "province": "陕西省",
            "city": "西安市",
            "city_level": 2,
            "district": "碑林区",
            "town": "长安路街道",
            "town_code": "610103007",
            "distance": "96",
            "direction": "南",
            "adcode": "610103",
            "street": "长安北路",
            "street_number": "18号"
        },
        "pois": [
            {
                "addr": "西安市碑林区长安北路18号",
                "cp": " ",
                "direction": "东南",
                "distance": "201",
                "name": "陕西省图书馆",
                "poiType": "教育培训",
                "point": {
                    "x": 108.95182816503566,
                    "y": 34.23777253212506
                },
                "tag": "教育培训;图书馆",
                "tel": "(029)85252094,(029)85397162,(029)85397855",
                "uid": "b533ea4a723c0d404f6d46ee",
                "zip": "",
                "popularity_level": "9",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "陕西省西安市雁塔区长安中路108号",
                "cp": " ",
                "direction": "北",
                "distance": "230",
                "name": "西安音乐学院",
                "poiType": "教育培训",
                "point": {
                    "x": 108.95206172446825,
                    "y": 34.23481793618895
                },
                "tag": "教育培训;高等院校",
                "tel": "(029)88667100",
                "uid": "e8f6dbd91a8da638b05c6a0a",
                "zip": "",
                "popularity_level": "9",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "陕西省西安市碑林区长安北路1号",
                "cp": " ",
                "direction": "西南",
                "distance": "241",
                "name": "国际会展大厦",
                "poiType": "房地产",
                "point": {
                    "x": 108.95415477630651,
                    "y": 34.237787454061156
                },
                "tag": "房地产;写字楼",
                "tel": "",
                "uid": "46605629b80aa364b72655b1",
                "zip": "",
                "popularity_level": "9",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "长安中路108号 (长安立交西南角)",
                "cp": " ",
                "direction": "东北",
                "distance": "172",
                "name": "西安爵乐府大酒店(历史博物馆省体育场地铁站店)",
                "poiType": "酒店",
                "point": {
                    "x": 108.95188206336626,
                    "y": 34.235362604418285
                },
                "tag": "酒店",
                "tel": "(029)88666666",
                "uid": "afb1d0c9a806fb5a79dbd231",
                "zip": "",
                "popularity_level": "9",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "西安市雁塔区长安路立交陕西爵乐府大酒店",
                "cp": " ",
                "direction": "东北",
                "distance": "110",
                "name": "广东省农行",
                "poiType": "金融",
                "point": {
                    "x": 108.95225036862534,
                    "y": 34.235720740494216
                },
                "tag": "金融",
                "tel": "",
                "uid": "ab4b40416ac92799bea24092",
                "zip": "",
                "popularity_level": "8",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "陕西省西安市雁塔区小寨路街道长安中路239号",
                "cp": " ",
                "direction": "西北",
                "distance": "197",
                "name": "长安时间通瑞大厦",
                "poiType": "房地产",
                "point": {
                    "x": 108.95398409825961,
                    "y": 34.235444677404814
                },
                "tag": "房地产;商业综合体",
                "tel": "",
                "uid": "46f6971d3b5fe273c9c3dbcc",
                "zip": "",
                "popularity_level": "8",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "西安市雁塔区长安中路陕西爵乐府大酒店",
                "cp": " ",
                "direction": "北",
                "distance": "111",
                "name": "古韵广场-雁雕",
                "poiType": "旅游景点",
                "point": {
                    "x": 108.95275341971093,
                    "y": 34.2356237454588
                },
                "tag": "旅游景点",
                "tel": "",
                "uid": "ee1cab7089657dcb1df74d4a",
                "zip": "",
                "popularity_level": "8",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            },
            {
                "addr": "陕西省西安市碑林区长安北路18号陕西省图书馆1层",
                "cp": " ",
                "direction": "南",
                "distance": "190",
                "name": "中大人力资源服务大厅",
                "poiType": "公司企业",
                "point": {
                    "x": 108.95245697889264,
                    "y": 34.23786206370162
                },
                "tag": "公司企业;公司",
                "tel": "(029)85561266",
                "uid": "294bc1c3ef6fa237aeee7afb",
                "zip": "",
                "popularity_level": "7",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "陕西省图书馆",
                    "tag": "教育培训;图书馆",
                    "addr": "西安市碑林区长安北路18号",
                    "point": {
                        "x": 108.95182816503566,
                        "y": 34.23777253212506
                    },
                    "direction": "东南",
                    "distance": "201",
                    "uid": "b533ea4a723c0d404f6d46ee",
                    "popularity_level": "9"
                }
            },
            {
                "addr": "陕西省西安市碑林区长安北路1号会展国际1606室(近省图书馆)",
                "cp": " ",
                "direction": "南",
                "distance": "155",
                "name": "西安雅居大学生公寓",
                "poiType": "酒店",
                "point": {
                    "x": 108.95300494525372,
                    "y": 34.23758600769856
                },
                "tag": "酒店;公寓式酒店",
                "tel": "",
                "uid": "34059f977b341d4d71455bca",
                "zip": "",
                "popularity_level": "4",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "国际会展大厦",
                    "tag": "房地产;写字楼",
                    "addr": "陕西省西安市碑林区长安北路1号",
                    "point": {
                        "x": 108.95415477630651,
                        "y": 34.237787454061156
                    },
                    "direction": "西南",
                    "distance": "241",
                    "uid": "46605629b80aa364b72655b1",
                    "popularity_level": "9"
                }
            },
            {
                "addr": "陕西省西安市雁塔区长安中路237号长安大学本部南院住宅区",
                "cp": " ",
                "direction": "西北",
                "distance": "295",
                "name": "雁塔区翠华路小学(长大校区)",
                "poiType": "教育培训",
                "point": {
                    "x": 108.9542715560228,
                    "y": 34.23468363388724
                },
                "tag": "教育培训;小学",
                "tel": "(029)82334904",
                "uid": "17d7d266c3d3c410cc06a467",
                "zip": "",
                "popularity_level": "9",
                "aoi_name": "",
                "alias_name": "",
                "parent_poi": {
                    "name": "",
                    "tag": "",
                    "addr": "",
                    "point": {
                        "x": 0,
                        "y": 0
                    },
                    "direction": "",
                    "distance": "",
                    "uid": "",
                    "popularity_level": ""
                }
            }
        ],
        "roads": [],
        "poiRegions": [],
        "sematic_description": "陕西省图书馆东南201米",
        "formatted_address_poi": "陕西省西安市碑林区长安路街道陕西省图书馆东南201米",
        "cityCode": 233
    }
}
```



这是一份针对该逆向出的百度地图地理编码接口（Reverse Geocoding / 逆向地理编码）的 API 调用指南。

---

# 百度地图逆向地理编码 API 调用指南

本接口通过上报经纬度及相关设备/环境参数，获取精准的结构化地址、商圈信息以及周边的 POI（兴趣点）列表。

## ## 基础信息

* **接口地址：** `https://api.map.baidu.com/geocoder/v2/`
* **请求方式：** `POST`
* **Content-Type：** `application/x-www-form-urlencoded`

---

## ## 请求参数 (Request Body)

参数需以 `form-urlencoded` 格式通过 POST 请求体发送。

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| **ak** | String | 是 | `0BG525zmVY81tR4ndPIBZySQ` | 百度地图开发者凭证 (Access Key) |
| **location** | String | 是 | `34.2318,108.9416` | 待解析的经纬度，格式为 `纬度,经度` |
| **coordtype** | String | 是 | `wgs84ll` | 输入的坐标类型（如 `wgs84ll` 表示 WGS84 经纬度） |
| **output** | String | 是 | `json` | 返回格式，固定为 `json` |
| **pois** | String | 否 | `1` | 是否返回周边 POI 列表，`1` 表示返回 |
| **latest_admin** | String | 否 | `1` | 是否返回最新的行政区划数据，`1` 表示是 |
| **sn** | String | 是 | `01ca3c9...47b211a2` | 签名算法生成的校验串（逆向校验关键） |
| **language** | String | 否 | `zh-CN` | 语言类型 |
| **language_auto** | String | 否 | `1` | 是否自动判断语言 |

### ### 客户端伪装参数（逆向特定）

以下参数多见于移动端 SDK 内部上报，若直接调用可能需要根据实际抓包的数据进行 mock：

* `prod`, `oem`, `mb`: 客户端机型信息（如 `android`, `vivo`, `vivo X9L`）
* `channel`, `build`, `os`: 客户端打包渠道与系统版本（如 `nl.nl1006`, `n557`, `Android25`）
* `imei`: 设备标识码（如 `864738000000000`）
* `from`: 请求来源（如 `BaiduNLP`）

---

## ## 返回参数 (Response Body)

接口返回标准 JSON 格式。以下为核心字段解析：

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| **status** | Integer | 状态码，`0` 代表成功，其余代表失败 |
| **result** | Object | 包含定位及逆向地理编码的详细结果 |
| └ **location** | Object | 转换后的百度坐标系（BD09）经纬度 (`lng`, `lat`) |
| └ **formatted_address** | String | 结构化地址描述 |
| └ **business** | String | 所属商圈（逗号隔开） |
| └ **addressComponent** | Object | 行政区划切片（省、市、区、街道、门牌号、adcode 等） |
| └ **pois** | Array | 周边兴趣点（POI）列表，包含名称、距离、坐标、标签和电话 |
| └ **sematic_description** | String | 当前位置的语义化描述（如：*陕西省图书馆东南201米*） |

---

## ## 示例代码

### ### Curl 示例

```bash
curl -X POST "https://api.map.baidu.com/geocoder/v2/" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "ak=0BG525zmVY81tR4ndPIBZySQ" \
  -d "location=34.2318,108.9416" \
  -d "output=json" \
  -d "pois=1" \
  -d "coordtype=wgs84ll" \
  -d "sn=01ca3c95da17db626b14b2c647b211a2"

```

### ### Python 示例

```python
import requests

url = "https://api.map.baidu.com/geocoder/v2/"
headers = {
    "Content-Type": "application/x-www-form-urlencoded",
    "Connection": "Keep-Alive"
}

data = {
    "ak": "0BG525zmVY81tR4ndPIBZySQ",
    "location": "34.2318,108.9416",
    "output": "json",
    "pois": "1",
    "coordtype": "wgs84ll",
    "sn": "01ca3c95da17db626b14b2c647b211a2" # 注意：sn 通常由 ak、请求参数及 SK 动态计算，此处为固定示例
}

response = requests.post(url, headers=headers, data=data)
print(response.json())

```

> **⚠️ 注意事项：**
> 1. **`sn` 签名机制：** 该接口启用了签名校验。如果修改了 `location`（经纬度）或其他参数，必须配合相应的逆向算法重新计算 `sn` 值，否则服务端会返回签名错误。
> 2. **配额限制：** 逆向出的私有 `ak` 随时可能失效或受到百度服务端的频率控制，生产环境建议替换为自主申请的官方 API Key。
> 
>
