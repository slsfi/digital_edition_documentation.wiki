This is a work-in-progress documentation of the different options available in config_sample.json.
***
# Home page configuration, "frontpageConfig"
`"frontpageConfig": {`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"imageOrientationIsPortrait": false,`
    `"imageOnRightIfPortrait": false,`
    `"siteTitleOnTopOfImageInMobileModeIfPortrait": false,`
    `"imageUrl": "assets/images/frontpage-image-landscape.jpg",`
    `"portraitImageUrlInMobileMode": "assets/images/frontpage-image-square.jpg",`
    `"portraitImageAltText": "",`
    `"showSimpleSearch": false,`
    `"showEditionList": false,`
    `"showFooter": false`
`},`
## "imageOrientationIsPortrait" – boolean
If set to true, the home page consists of two columns when the viewport size > 900px. One column contains the home page image and the other the rest of the page content. This is useful if the image layout is portrait. If the viewport size < 900 px the page content reflows to one column with the image on top.
If set to false, the default home page layout is used where a landscape image fills the page width.

## "imageOnRightIfPortrait" – boolean
Applies only if "imageOrientationIsPortrait" is set to true. If set to true, the portrait image is on the right side of the text content. If set to false, it's on the left side.
***
