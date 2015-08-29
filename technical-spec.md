#Oenyim technical specification.

## Get image size
Should get the width and height of the given image.

#### getSize(parameters: image)

1. Let `image` be a gm instance containing the original image.
2. Call `image.size`.
3. Let `size` be the size of the image `{width, height}`
4. Return `size`.

## Image Has Portrait Ratio
Should tell if the given image sizes are of a portraig aspect ratio. (Tall and narrow).

#### isPortrait(parameters: {width, height})

1. Let params be an object with parameters `width`, `height`.
1. **If** `width` < `height`.
1. - Return true
1. **Else** 
1. - Return false
1. **EndIf** 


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

1. Let `params` object be an argument with width and height properties.
1. Let `original_image` be a `gm` instance that loads the image located at source.
1. Let `destiny_width` and `destiny_height` represent the end size of the resulting image.
1. Initialize `destiny_width` to `params.width`.
1. Initialize `destiny_height` to `params.height`.
1. Let `destiny_ratio` be the ratio of the resulting image given by `width / height`.
1. Call `getSize(arguments: original_image)`.
1. Let `original_width` and `original_height` be the size of the source image obtained from calling `getSize`.
1. Let `original_ratio` be the ratio of the source image defined as `original_width/original_height`.
1. Let `crop_x` be the horizontal cropping position.
1. Initialize `crop_x` to zero.
1. Let `crop_y` be the vertical cropping position.
1. Initialize `crop_y` to zero.
1. **If** `original_ratio` equals `destiny_ratio`.
1.  - Call `original_image.resize(arguments: destiny_width, destiny_height)`.
1.  - Return modified `original_image`.
1. **EndIf**. 
1. **If** `original_ratio` is bigger than `destiny_ratio`.
1. - `crop_y` remains fixed at 0.
1. - Let `crop_height` be the height to apply in the crop.
1. - Let `crop_width` be the width to aplly in the crop. 
1. - Initialize `crop_height` to `original_height`.
1. - Initialize `crop_width` to `destinyheight * r2`.
1. - Set `crop_x` `(original_width - crop_width) / 2`.
1. **ElseIf** `destiny_ratio` is bigger than `original_ratio`.
1. - `crop_x` remains fixed at 0.
1. - Set `crop_width` to `original_width`.
1. - Set `crop_height` to `original_width / destiny_ratio`.
1. - Set `crop_y` to `(original_height - crop_height) / 2`.
1. - Call `original_image.crop(arguments: crop_width, crop_height, crop_x, crop_y)`.
1. - Call `original_image.resize(arguments: width, height)`.
1. - Return modified `original_image`.
1. **EndIf**


## Resize by contain method.
Should scale up or down an image remaining within the boundaries of the desired size and keeping its aspect ratio.

#### resizeByContain(parameters: params{width, height})

1. Let `params` object be an argument with width and height properties.
1. Let `original_image` be a `gm` instance that loads the image located at source.
1. Let `destiny_width` and `destiny_height` represent the end size of the resulting image.
1. Let `image_fits` be a flag that indicates if the source image already fits in the desired area.
1. Call `getSize(arguments: original_image)`.
1. Let `original_width` and `original_height` be the size of the source image obtained from calling `getSize`.
1. Let `original_ratio` be the ratio of the source image.
1. Initialize `image_fits` to `original_width === destiny_width AND original_height === destiny_height`
1. **If** `image_fits` equals true.
1. - Return untouched `original_image`.
1. **ElseIf** Call `isPortrait(arguments: {width: original_width, height: original_height})` equals true.
1. - Set `original_ratio` to `original_height / original_width`.
1. - Set `desired_width` to `desired_height / original_ratio`.
1. - Call `original_image.resize(arguments: desized_height, desired_height)`.
1. - Return modified `original_image`. 
1. **Else**.
1. - Set `original_ratio` to `original_width / original_height`.
1. - Set `desired_height` to `original_width / original_ratio`.
1. - Call `original_image.resize(arguments: desired_width, desired_height)`.
1. - Return modified `original_image`
1. **EndIf**

## Compress to quality.
Should enqueue a call to `doCompress` with the passed parameters.

#### compress(parameters: quality)

1. Let `quality` a Number from 0 to 100.
1. Let `queue` be a queue of funcitons to execute.
1. Let `instance` be the refence to this `oenyim` object.
1. Push a call to `doCompress(arguments: quality)`.
1. Return `instance`.

## Do Compress
Should compress the image to the relative quality provided as argument.

#### doCompress(parameters: quality)

1. Let `quality` a Number from 0 to 100.
1. Let `original_image` be a `gm` instance that loads the image located at source.
1. Let `mime` be the mime type of the `original_image`.
1. Call `original_image.format()`.
1. Set `mime` to the result of calling `original_image.format()`.
1. **If** `mime` is not `'png'` or `'jpeg'`.
1. --  return `CompressionError`.
1. **Else**
1. --  Call `original_image.quality(arguments: quality)`
1. **EndIf** 
