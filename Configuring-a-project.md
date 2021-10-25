This is a work-in-progress documentation of the different options available in config_sample.json.
***
# Home page configuration, "frontpageConfig"
This option is not in production yet.

`"frontpageConfig": {`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"imageOrientationIsPortrait": false,`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"imageOnRightIfPortrait": false,`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"siteTitleOnTopOfImageInMobileModeIfPortrait": false,`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"imageUrl": "assets/images/frontpage-image-landscape.jpg",`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"portraitImageUrlInMobileMode": "assets/images/frontpage-image-square.jpg",`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"portraitImageAltText": "Alt text for image",`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"showSimpleSearch": false,`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"showEditionList": false,`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"showFooter": false`\
`},`
## "imageOrientationIsPortrait" – boolean
If set to true, the home page consists of two columns when the viewport size > 900px. One column contains the home page image and the other the rest of the page content. This is useful if the image layout is portrait. If the viewport size < 900 px the page content reflows to one column with the image on top.

If set to false, the default home page layout is used where a landscape image fills the page width.

![Frontpage image in landscape mode](https://raw.githubusercontent.com/slsfi/digital_edition_documentation/main/assets/frontpage-landscape-image.png)

_False: Landscape image on frontpage._

![Frontpage image in portrait mode](https://raw.githubusercontent.com/slsfi/digital_edition_documentation/main/assets/frontpage-portrait-image.png)

_True: Portrait image on frontpage._

## "imageOnRightIfPortrait" – boolean
Applies only if "imageOrientationIsPortrait" is set to true. If set to true, the portrait image is on the right side of the text content. If set to false, it's on the left side.

## "siteTitleOnTopOfImageInMobileModeIfPortrait" – boolean
Applies only if "imageOrientationIsPortrait" is set to true. If set to true, when viewport size < 900 px the title and subtitle of the site is shown on top of the home page image. If false, the title and subtitle is shown below the image at the top of the text content of the home page.

![Title on top of image in portrait mode on small screen](https://raw.githubusercontent.com/slsfi/digital_edition_documentation/main/assets/frontpage-portrait-image-mobile-title-ontop.png)

## "imageUrl" – string
Path or url to an image file which is used as the home page image. If "imageOrientationIsPortrait" is set to true, this should be an image with portrait layout. If false, the image should have a landscape layout.

## "portraitImageUrlInMobileMode" – string
Applies only if "imageOrientationIsPortrait" is set to true. Path or url to an image file which is used as the home page image if the viewport size < 900 px. A square crop of the default image defined in "imageUrl" is recommended. If an empty string, the default image is used.

![Frontpage image in mobile mode with portrait image](https://raw.githubusercontent.com/slsfi/digital_edition_documentation/main/assets/frontpage-portrait-image-mobile.png)

_True: Square image in portrait mode on a small screen._

## "portraitImageAltText" – string
Applies only if "imageOrientationIsPortrait" is set to true. Alt-text for the image.

## "showSimpleSearch" – boolean
Shows or hides the search box.

## "showEditionList" – boolean
Shows or hides the list of editions.

## "showFooter" – boolean
Shows or hides the footer.

***
