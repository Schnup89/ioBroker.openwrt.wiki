I think not everyone is familiar how to retriev and analyse the ubus data, therefore we can provide a list of successful tested calls an the result of them.

<details>
  <summary> - ubus call network.interface.wan status</summary>
<p>

```python
print("hello world!")
```

</p>
</details>

***
```json
<details>
  <summary> - ubus call hostapd.wlanX get_clients</summary>
  {
        "freq": 2422,
        "clients": {
                "ec:fa:bc:9a:xx:xx": {
                        "auth": true,
                        "assoc": true,
                        "authorized": true,
                        "preauth": false,
                        "wds": false,
                        "wmm": true,
                        "ht": true,
                        "vht": false,
                        "wps": false,
                        "mfp": false,
                        "rrm": [
                                0,
                                0,
                                0,
                                0,
                                0
                        ],
                        "aid": 3
                },
                "84:f3:eb:3e:yy:yy": {
                        "auth": true,
                        "assoc": true,
                        "authorized": true,
                        "preauth": false,
                        "wds": false,
                        "wmm": false,
                        "ht": false,
                        "vht": false,
                        "wps": false,
                        "mfp": false,
                        "rrm": [
                                0,
                                0,
                                0,
                                0,
                                0
                        ],
                        "aid": 4
                }
        }
  }
```


## collapsible markdown?

<details><summary>CLICK ME</summary>
<p>

#### yes, even hidden code blocks!

```python
print("hello world!")
```

</p>
</details>
