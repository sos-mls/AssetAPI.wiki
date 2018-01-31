The create end of the AssetAPI creates assets from the asset given and the actions given. The actions correspond to the [AssetLibrary actions](https://github.com/sos-mls/AssetLibrary/wiki/Usage).

## Sample Call Javascript ##

```javascript
// Get the Asset from the UI
var image = document.getElementById("my-asset-input");
var file = image.files[0];

var formData = new FormData();
formData.append('file', file, file.name);
formData.append('actions', {
  0: {
    'name'    => "original",
    'width'   => 1000,
    'height'  => 1000,
    'keep'    => true,
    'padding' => false,
  },
  1: {
    'name'   => "thumbnail",
    'width'  => 150,
    'height' => 150
  }
});

// Setup the HttpRequest
var xhr = new XMLHttpRequest();
xhr.open('POST', '192.168.201.71/create', true);

// Set a callback
xhr.onload = function () {
  if (xhr.status === 200) {
    var response      = JSON.parse(xhr.response);
    var public_url    = response.public_url;
    var type          = response.type;
    var file_name     = response.file_name;
    var uploaded_name = response.uploaded_name;
    var is_used       = response.is_used;
    var created_at    = response.created_at;
    var images        = response.images;
  }
};

xhr.send(formData);
```

## Sample Call Curl ##

```shell
$ curl -i -X POST -H "Content-Type: multipart/form-data" -F "file=@/path/to/image.png" 192.168.201.71/create
```

## Sample Response ##

*Successful response*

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

*Error Response*

```json
{
  "errors": {
    "general": [
      "Not a proper http method type, please send a FILE"
    ]
  }
}
```