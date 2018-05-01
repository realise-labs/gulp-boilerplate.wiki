# Sass Mixins

## Breakpoint mixins

The breakpoint mixins from bootstrap 4 have been included in the boiler plate for use in your Scss.  They can be found in the src/styles/common/moxins/_breakpoints.scss file.  These mixins hook into the varaibles set in the src/styles/common/_grid.scss file and with therefore match your bootstrap grid options. 

breakpoint options are sm, md, lg, xl

### To make the css apply to the given breakpoint and wider.

`@include media-breakpoint-up(sm){`
  `//your css here`
`}`

###  To makes the css apply to the given breakpoint and narrower.

`@include media-breakpoint-down(sm){`
  `//your css here`
`}`

### To make the css apply between the min and max breakpoints

`@include media-breakpoint-between(sm, lg){`
  `//your css here`
`}`

### To make the css apply only to the given breakpoint, not viewports any wider or narrower.

`@include media-breakpoint-only(sm){`
  `//your css here`
`}`