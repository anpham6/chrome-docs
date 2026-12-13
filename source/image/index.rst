=====
Image
=====

- https://jimp-dev.github.io/jimp
- **npm** i *@pi-r/jimp*

.. note:: *Jimp* is used as the reference implementation for an **Image** module.

Example configuration
=====================

.. code-block::
  :caption: squared.json
  :emphasize-lines: 4-7

  {
    "image": {
      "handler": "@pi-r/jimp",
      "extensions": [ // v0.13.1
        "pi-r-jimp-node-webpmux", // npm i pi-r-jimp-node-webpmux
        "pi-r-jimp-avif-unknown"  // Read as AVIF -> Output as BMP
      ],
      "webp": "webp-custom", // IImage handler for "image/webp" (npm i webp-custom)
      "avif": "avif-custom", // IImage handler for "image/avif" (npm i avif-custom)
      "settings": {
        "jimp": {
          "rotate_clockwise": false,
          "cache_expires": "1w",
          "gifwrap_quantize": "none",
          "options": {
            "decode": {
              "image/jpeg": { // @jimp/js-jpeg{DecodeJpegOptions}
                "colorTransform": true,
                "formatAsRGBA": true
              }
            },
            "encode": {
              "image/jpeg": { // @jimp/js-jpeg{JPEGOptions}
                "quality": 75
              }
            }
          },
          "worker": { // Settings will override process.env
            "min": 2, // PIR_JIMP_WORKER_MIN
            "max": 8, // PIR_JIMP_WORKER_MAX
            "expires": "1m" // PIR_JIMP_WORKER_TIMEOUT
          }
        },
        "webp": {
          "path": "/path/to/libwebp" // Optional
        }
      }
    }
  }

.. tip:: *Jimp* rotation is counter-clockwise. Use **{-45}** to achieve a *45-degree* clockwise rotation.

Image conversion can be achieved using the ``commands`` array property in a :ref:`FileAsset <references-squared-base-file>` object.

::

  {
    "selector": "p > img",
    "saveTo": "/static/generated", // Does not replace original image
    "commands": [
      "png(800x600){45}", // width: 800px; height: 600px; rotate: 45deg;
      "jpeg(50,50)!sepia" // left: 50px; top: 50px; method: sepia;
    ]
  }

Supported formats
=================

.. rst-class:: center-data

====== === ===
Format 0.x 1.x
====== === ===
png    r/w r/w
jpeg   r/w r/w
bmp    r/w r/w
gif    r   r/w
tiff   r   r/w
====== === ===

WebP
----

.. rst-class:: center-data

========== = = ======================= ========== =======
Library    R W         NPM                CJS       ESM
========== = = ======================= ========== =======
dwebp      x   dwebp-bin [#webp]_       1.0.0      2.0.0
cwebp        x cwebp-bin [#webp]_       6.0.0      8.0.0
gif2webp     x gif2webp-bin             3.0.0      5.0.0
webpmux    x x pi-r-jimp-node-webpmux   0.1.0      0.1.0
========== = = ======================= ========== =======

There can be transparency issues for *WebP* animated transformations due to the *WebP* compression algorithm. **node-webpmux** is used to extract the raw data from the *WebP* image and to reconstruct the frames.

.. note:: **libwebp** [#webp]_ is supported locally for *WebP* transforms through ``settings.webp.path``.

Command syntax
==============

Placing an ":lower:`@`" symbol after the **format** :alt:`(e.g. png@)` will replace the original file inside the project. Using the ":lower:`%`" symbol will choose the smaller of the two files.

All segments are optional except **format**. Outer groupings and inner brackets are required.

- :target:`format`

.. rst-class:: compressed

* \| *choose one* \|
    * **@**
    * **%**
* ~size(:lower:`n`)(:lower:`w|x`) :alt:`(chrome only)`
* ( minSize(:lower:`n,0`) , maxSize(:lower:`n,*`)? )
* ( width(:lower:`n|auto`) x height(:lower:`n|auto`) [:lower:`bilinear|bicubic|hermite|bezier|nearest|none`]? ^(:lower:`cover|contain|scale`)?[:lower:`left|center|right|top|middle|bottom`]? #background-color? )
* ( left(:lower:`+|-n`) , top(:lower:`+|-n`) | cropWidth(:lower:`n`) x cropHeight(:lower:`n`) )
* { ...rotate(:lower:`n|-n`) #background-color? }
* \| *choose one* \|
    * opacity(:lower:`0.0-1.0`)
    * jpeg_quality(:lower:`0-100`)
    * webp_quality(:lower:`0-100?[photo|picture|drawing|icon|text]?[0-100]?`) [#]_
* !method [#]_
* !method(:lower:`1, "string_arg2", [1, 2], true, { "a": 1, "b": "\\}" }, ...args?`) [#]_

Example commands
================

Methods use simple bracket matching and does not fully check inside quoted strings. Unescaped ":lower:`\\\\`" with unpaired (":lower:`{}`" or ":lower:`[]`") will fail to parse.

.. code-block:: none

  webp(50000)(800x600[bezier]^contain[right|bottom]#FFFFFF)(-50,50|200x200){45,-45,215,315#FFFFFF}|0.5||100[photo][75]|!sepia

  webp!opacity(0.5)
  webp!op(0.5)

  webp~800w(800x600)
  webp~2x(1024x768)

.. tip:: The ":lower:`~`" is used to target the ``<img srcset>`` attribute.

Method aliases [#]_
===================

.. list-table::
  :width: 600px
  :widths: 25 8 25 8 25 8

  * - affine
    - **af**
    - autocrop
    - **au**
    - background
    - **bg**
  * - bilateral
    - **bi**
    - blit
    - **bt**
    - blur
    - **bl**
  * - border
    - **bo**
    - boxShadow
    - **bs**
    - brightness
    - **br**
  * - circle
    - **ci**
    - close
    - **cs**
    - color
    - **co**
  * - composite [#]_
    - **cp**
    - contain [#]_
    - **ct**
    - contrast
    - **cn**
  * - convolute
    - **cl**
    - convolution
    - **cu**
    - cover
    - **cv**
  * - crop
    - **cr**
    - dilate
    - **di**
    - displace
    - **dp**
  * - dither
    - **dt**
    - erode
    - **er**
    - exposure
    - **ex**
  * - fade
    - **fa**
    - fisheye
    - **fe**
    - flip
    - **fl**
  * - gaussian
    - **ga**
    - gradientMap
    - **gm**
    - grain
    - **gn**
  * - greyscale
    - **gr**
    - invert
    - **in**
    - mask
    - **ma**
  * - median
    - **me**
    - normalize
    - **no**
    - opacity
    - **op**
  * - opaque
    - **oq**
    - open
    - **op**
    - pixelate
    - **px**
  * - posterize
    - **po**
    - print
    - **pr**
    - quantize
    - **qu**    
  * - resize
    - **re**
    - rotate
    - **ro**
    - roundCorners
    - **rc**
  * - scale
    - **sc**
    - scaleToFit
    - **sf**
    - sepia
    - **se**
  * - sharpen
    - **sh**
    - skew
    - **sk**
    - threshold
    - **th**
  * - vibrance
    - **vi**
    -
    -
    -
    -

data-chrome-commands
====================

.. code-block:: html
  :caption: img | video | audio | source | track | object | embed | iframe

  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/12005/harbour1.jpg"
       data-chrome-file="saveAs:images/harbour.webp"
       data-chrome-options="inline"> <!-- data:image/webp;base64 -->

You can use image commands with **saveTo** (directory) on any element where the image is the primary display output.

.. code-block:: html
  :caption: img | object | embed | iframe

  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/12005/harbour1.jpg"
       data-chrome-file="saveTo:../images/harbour"
       data-chrome-commands="png(10000,75000)(800x600[bezier]^contain[right|bottom])::webp|0.5|">

.. code-block:: html
  :caption: Workers (timeout 10s)

  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/12005/harbour1.jpg"
       data-chrome-file="saveAs:images/harbour.png"
       data-chrome-commands="png@!sepia{45}"
       data-chrome-options='{ "worker": 10000 }'>

.. tip:: Multiple transformations use ":lower:`::`" as the separator.

Transformations are given a *UUID* filename except when ":lower:`@`" or ":lower:`%`" are used. Leaving **data-chrome-file** empty will save the transformations to the current image directory.

@pi-r/jimp
==========

.. versionadded:: 0.14.0

  - *NPM* package **jimp** was upgraded to **2.3.0**.
  - *Jimp* plugin methods with shortname aliases:

    .. hlist::
      :columns: 4

      - affine
      - bilateral
      - border
      - boxShadow
      - close
      - dilate
      - erode
      - exposure
      - gradientMap
      - grain
      - median
      - open
      - roundCorners
      - sharpen
      - skew
      - vibrance

.. versionadded:: 0.13.1

  - Initial release for animated WebP extension ``pi-r-jimp-node-webpmux``.

.. versionadded:: 0.11.0

  - *NPM* package **jimp** was upgraded to **1.6.0**.
  - *ImageModule* settings **jimp.options** for MIME-based decode and encode optimizations was implemented.
  - Workers for native *Jimp* commands was implemented. [#]_
  - *ImageModule* settings **jimp.worker** for available threads was implemented.
  - *NPM* binaries for **WebP** :alt:`(ESM)` are supported.  
  - *Jimp* plugin method **print** supports built-in fonts as :alt:`string` using these names:

    .. hlist::
      :columns: 3

      - SANS_8_BLACK
      - SANS_10_BLACK
      - SANS_12_BLACK
      - SANS_14_BLACK
      - SANS_16_BLACK
      - SANS_32_BLACK
      - SANS_64_BLACK
      - SANS_128_BLACK
      - SANS_8_WHITE
      - SANS_16_WHITE
      - SANS_32_WHITE
      - SANS_64_WHITE
      - SANS_128_WHITE

.. versionadded:: 0.10.0

  - *Jimp* rotate strategy mode **nearest** | **none** were implemented.

.. versionchanged:: 0.9.4

  - *NPM* binaries for **WebP** :alt:`(ESM)` are supported.

.. versionadded:: 0.8.1

  - *ImageModule* settings property **jimp.gifwrap_quantize** was implemented using these method types:

    .. hlist::
      :columns: 4

      - :target:`sorokin`
      - wu
      - dekker
      - none

.. [#webp] https://developers.google.com/speed/webp/download
.. [#] cwebp options: -q -preset -near_lossless
.. [#] Method with no arguments. (e.g. sepia)
.. [#] No expressions or native objects.
.. [#] https://jimp-dev.github.io/jimp/api/jimp/classes/jimp
.. [#] srcOver | dstOver | multiply | add | screen | overlay | darken | lighten | hardLight | difference | exclusion
.. [#] left - 1 | center - 2 | right - 4 | top - 8 | middle - 16 | bottom - 32
.. [#] Limitations: 1 rotation only + Native read/write