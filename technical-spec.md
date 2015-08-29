#Oenyim technical specification.

## Get image size
Should get the width and height of the given image.

#### getSize(parameters: image)

1. Let `image` be a gm instance containing the original image.
2. Call `image.size`.
3. Let `size` be the size of the image `{width, height}`
4. Return `size`.

## Resize
Should enqueue a call to `doResize` with the passed parameters.

#### resize(parameters: params{width, height, method});

1. Let params be an object with parameters `width`, `height` and `method`.
1. Let `queue` be a queue of funcitons to execute.
1. Let `instance` be the refence to this `oenyim` object.
1. Push a call to `doResize(arguments: params)`.
1. Return `instance`.

## Do Resize.
Should scale up or down an image to the proportions provided and using the method provided.

#### doResize(parameters: params{width, height, method})

1. Let params be an object with parameters `width`, `height` and `method`.
1. Let `width` be the desired width for the image.
1. Let `height` be the desired height for the image.
1. Let `method` be the method name to use for the resize. 
1. Let `ret` be the value to return.
1. **If** `method` equals `'cover'`.
1. - Call `resizeByCover(arguments: {width, height})`.
1. - Set `ret` to the result of calling `resizeByCover`
1. **Else**
1. - Call `resizeByContain(arguments: {width, height})`.
1. - Set `ret` to the result of calling `resizeByContain`.
1. **EndIf** 

## Resize by cover method.
Should scale up or down an image until it completly covers a given area, the resulting image must not be distorted, therefore a resize and crop algorithm is needed.


#### resizeByCover(parameters: params{width, height})

1. Let `params` object be an argument with width, height and method.
1. Let `original_image` be a `gm` instance that loads the image located at source.
1. Let `destiny_width` and `destiny_height` represent the end size of the resulting image.
1. Initialize `destiny_width` to `params.width`.
1. Initialize `destiny_height` to `params.height`.
1. Let `destiny_ratio` be the ratio of the resulting image given by `width / height`.
1. Call `getSize(arguments: original_image)`.
1. Let `original_size` be an object with width and height of the source image.
1. Let `original_ratio` be the ratio of the source image defined as `original_size.width/original_size.height`.
1. Let `crop_x` be the horizontal cropping position.
1. Initialize `crop_x` to zero.
1. Let `crop_y` be the vertical cropping position.
1. Initialize `crop_y` to zero.
1. **If** `original_ratio` equals `destiny_ratio`.
1.  - Call `original_image.resize(arguments: destiny_width, destiny_height)`.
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