The way our branding works is that branding applied to the organisation cascades down to the services. However, services can apply their own branding should they need to.

For any of the [24 ministerial departments](https://www.gov.uk/government/organisations#ministerial_departments) that may exist on our platform, we update their email and letter branding.

## Formats

### Email branding
File format: PNG, height 108px, cropped to artwork bounds

### Letter branding
File format: SVG, cropped to artwork bounds and with all fonts outlined and width and height attributes removed

## Sourcing branding

- https://www.brand.gov.uk/ (account required)
- https://www.defencebrandportal.mod.uk/ (account required)
- alternative internet sources 

## Generating branding

- Use Adobe Illustrator (if you can obtain license from DSIT) or [Inkscape](https://inkscape.org/) to generate SVGs and PNGs
- Optimise PNGS with [Tinify](https://tinypng.com/) and SVGs with [SVGO](https://jakearchibald.github.io/svgomg/)

## Storing branding
Current branding assets exist in the shared drive under "Government Brand Identities".

## Updating branding

Once happy with generated assets, use "Letter branding" and "Email branding" sections of platform admin to search and update brandings.

For email branding there probably 2 to update:
- Department name
- [GOV.UK](http://gov.uk/) and department name

For both, you can leave the radio buttons set as they are. If there is a colour change, update the HEX value as well.

### Government identity creator
In admin we have a [tool for creating a government identify](https://www.notifications.service.gov.uk/email-branding/create-government-identity/logo). It uses colours from [app/models/branding.py](https://github.com/alphagov/notifications-admin/blob/main/app/models/branding.py#L254) and assets from [assets/images/branding/insignia](https://github.com/alphagov/notifications-admin/tree/main/app/assets/images/branding/insignia)


If any of these change (like in a MOG), they need to be update as well.
