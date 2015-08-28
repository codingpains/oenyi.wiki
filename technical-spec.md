#Oenyim technical specification.


## Resize by cover method.
Should scale up or down an image until it completly covers a given area, the resulting image must not be distorted, therefore a resize and crop algorithm is needed.


#### resize(parameters: {width, height, method})

1. Let `params` object be an argument with width, height and method.
1. Let `method` be equal to 'cover'
1. Let `original_image` be a `gm` instance that loads the image located at source.
1. Let `width` and `height` represent the end size of the resulting image.
1. Let `destiny_ratio` be the ratio of the resulting image given by `width / height`.
1. Call `getSize(arguments: original_image)`.
1. Let `original_size` be an object with width and height of the source image.
1. Let `original_ratio` be the ratio of the source image defined as `original_size.width/originalsize.height`.
1. Let `crop_x` be the horizontal cropping position.
1. Initialize `crop_x` to zero.
1. Let `crop_y` be the vertical cropping position.
1. Initialize `crop_y` to zero.
1. **If** `original_ratio` equals `destiny_ratio`.
1.  - Call `original_image.resize(arguments: width, height)`.
1.  - Return `original_image`.
1. **EndIf**. 
1. **If** `original_ratio` is bigger than `destiny_ratio`.
1. - `crop_y` remains fixed at 0.
1. - Let `crop_height` be the height to apply in the crop.
1. - Let `crop_width` be the width to aplly in the crop. 
1. - Initialize `crop_height` to `original_size.height`.
1. - Initialize `crop_width` to `destinyheight * r2`.
1. - Set `crop_x` `(originalsize.width - crop_width) / 2`.
1. **ElseIf** `destiny_ratio` is bigger than `original_ratio`.
1. - `crop_x` remains fixed at 0.
1. - Set `crop_width` to `originalsize.width`.
1. - Set `crop_height` to `originalsize.width / destiny_ratio`.
1. - Set `crop_y` to `(origina_lsize.height - crop_height) / 2`.
1. - Call `original_image.crop(arguments: crop_width, crop_height, crop_x, crop_y)`.
1. - Call `original_image.resize(arguments: width, height)`.
1. - Return `original_image`.
1. **EndIf**



