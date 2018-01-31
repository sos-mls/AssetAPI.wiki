Keeps an Asset in the AssetAPI. An asset is deleted automatically if it is not used.

## Sample Call Javascript ##

```javascript
$.ajax({
  url: '192.168.201.71/use/asset/L2q4vybpl30txR1zP4SxZGM5d5Y7wEdi_fIl3o9BSHOeEUoPe_q6985MRuDRz83mj',
  type: 'GET',
  dataType: 'json',
  success: function(data) {
    var success = data.success;
  }
});
```

## Sample Call Curl ##

```shell
$ curl 192.168.201.71/use/asset/L2q4vybpl30txR1zP4SxZGM5d5Y7wEdi_fIl3o9BSHOeEUoPe_q6985MRuDRz83mj
```

## Sample Response ##

*Success Response*

```json
{
  "success": "Asset is now used."
}
```

*Error Responses*

```json
{
  "errors": {
    "general": [
      "Asset not found."
    ]
  }
}
```

```json
{
  "errors": {
    "general": [
      "Please send the asset file_name"
    ]
  }
}
```