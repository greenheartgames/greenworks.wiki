The Greenworks API can be accessed by creating an instance of the related node module.

Example:
`var greenworks = require('./greenworks-osx');`

`if (greenworks.initAPI()) {`
    `console.log('Steam API initalised');`
`}`
`else {`
    `console.log('Error initalising Steam API');`
`}`

Once acquired, you can work on the greenworks object by using the methods and properties described in the subsequent pages.
