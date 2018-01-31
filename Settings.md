The output of the [asset creation](https://github.com/sos-mls/AssetAPI/wiki/API-Create) depends on the current settings in the `src/protected/config/params.php` file. The default settings are stored in the `asset_library` key in the `params.php` file. Any changes to the `asset_library` key should be done with regards to the [Action_Image](https://github.com/sos-mls/AssetLibrary/wiki/Usage) classes usage.

```php
<?php
'asset_library' => [
    'valid_types' => [
        IMAGETYPE_GIF,
        IMAGETYPE_JPEG,
        IMAGETYPE_PNG,
    ],
    'actions' => [
        [
            Action_Image::NAME_KEY              => "original",
            Action_Image::WIDTH_KEY             => 1000,
            Action_Image::HEIGHT_KEY            => 1000,
            Action_Image::KEEP_ASPECT_RATIO_KEY => true,
            Action_Image::PADDING_KEY           => false,
        ],
        [
            Action_Image::NAME_KEY   => "thumbnail",
            Action_Image::WIDTH_KEY  => 90,
            Action_Image::HEIGHT_KEY => 90
        ]
    ]
]
```