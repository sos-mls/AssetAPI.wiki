Gives a JSON response leading to the files associated with the asset along with asset information.

## Sample Call Javascript ##

#### Asset ####

```javascript
$.ajax({
  url: '192.168.201.71/read/asset/L2q4vybpl30txR1zP4SxZGM5d5Y7wEdi_fIl3o9BSHOeEUoPe_q6985MRuDRz83mj',
  type: 'GET',
  dataType: 'json',
  success: function(data) {
    var public_url    = data.public_url;
    var type          = data.type;
    var file_name     = data.file_name;
    var uploaded_name = data.uploaded_name;
    var is_used       = data.is_used;
    var created_at    = data.created_at;
    var images        = data.images;
  }
});
```

#### Image ####

```javascript
var image = new Image();
image.src = "192.168.201.71/read/image/PuL5_T_Kdfzb61DnAE__OU4xOzv06LlI_NYb4f8nQrf_581S3_JKIP88BOxTcmhB8";
```

#### Document ####

```javascript
var document = new Document();
document.src = "192.168.201.71/read/document/uOjn_fKV3imhQLD4K5ysZsDkO2YvsBUp_O8uOwvdbrO_mLKymz4gNTRYhP0eu2Li9";
```

## Sample Call Curl ##

```shell
$ curl 192.168.201.71/read/asset/L2q4vybpl30txR1zP4SxZGM5d5Y7wEdi_fIl3o9BSHOeEUoPe_q6985MRuDRz83mj
```

## Sample Response ##

*Successful response*

#### Asset ####

```json
{
  "public_url": "//192.168.201.71/read/asset/L2q4vybpl30txR1zP4SxZGM5d5Y7wEdi_fIl3o9BSHOeEUoPe_q6985MRuDRz83mj",
  "type": "image",
  "file_name": "L2q4vybpl30txR1zP4SxZGM5d5Y7wEdi_fIl3o9BSHOeEUoPe_q6985MRuDRz83mj",
  "uploaded_name": "IMG_2592.JPG",
  "is_used": 0,
  "created_at": "2017-05-26T21:17:47-0400",
  "images": [
    {
      "public_url": "//192.168.201.71/read/image/PuL5_T_Kdfzb61DnAE__OU4xOzv06LlI_NYb4f8nQrf_581S3_JKIP88BOxTcmhB8",
      "file_name": "PuL5_T_Kdfzb61DnAE__OU4xOzv06LlI_NYb4f8nQrf_581S3_JKIP88BOxTcmhB8",
      "file_size": "432899",
      "width": "750",
      "height": "1000",
      "created_at": "2017-05-26 21:17:47"
    },
    {
      "public_url": "//192.168.201.71/read/image/_qrAR_tzxMIXWF9w30o6DuGVwRc13lOV_Y9FZp3_MJD1hlaQO_abhXfTXyayQN90L",
      "file_name": "_qrAR_tzxMIXWF9w30o6DuGVwRc13lOV_Y9FZp3_MJD1hlaQO_abhXfTXyayQN90L",
      "file_size": "10851",
      "width": "90",
      "height": "90",
      "created_at": "2017-05-26 21:17:47"
    }
  ]
}
```

*Error Responses*

```json
{
  "errors": {
    "general": [
      "Please send the asset file_name"
    ]
  }
}
```

#### Asset ####

```json
{
  "errors": {
    "general": [
      "Asset not found."
    ]
  }
}
```

#### Image ####

```json
{
  "errors": {
    "general": [
      "Image not found."
    ]
  }
}
```

#### Document ####

```json
{
  "errors": {
    "general": [
      "Document not found."
    ]
  }
}
```