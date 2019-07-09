# GeoJSON

[GeoJSON](https://geojson.org/) is a way of formatting data to vizualize geographic data. We use GeoJSON with the [Google Maps API data layer](https://developers.google.com/maps/documentation/javascript/datalayer) to create the various maps on our site.

Location profiles for local churches, Mt. Chestnut Nazarene Center, Eastern Nazarene College, and other district-related points of interest are stored inside [`/src/data/`](https://github.com/pghnaz/pghnaz.org/tree/master/src/data) in GeoJSON format.

You can test GeoJSON using http://geojson.io/.

## Local Churches

GeoJSON data for every local church is stored in its own file in [`/src/data/churches/`](https://github.com/pghnaz/pghnaz.org/tree/master/src/data/churches/).

### `"type": "Feature"`

The GeoJSON `Feature Object` allows us to associate `properties` with the `geometry` Point object.

### `properties` `{Object}`

The `properties` member is a JSON object we use to store additional information about a given local church’s `Feature Object`.

If one of the properties below does not apply to a local church, then do not include it in that local church’s GeoJSON data file. There should be no explicit values of `""`, `null`, or `undefined` in local church GeoJSON files.

For consistency, keep the properties in the following order.

#### `properties.name` `{String}`

The official name of the local church.

#### `properties.gmcID` `{String}`

The local church’s ID number assigned by the Global Ministry Center and recorded in the District Journal. All ID numbers for local churches of the Pittsburgh District begin with `050-` followed by four digits `####`. 

#### `properties.yearOrganized` `{Number}`

The year the local church was organized according to the District Journal.

#### `properties.pastor` `{String}`

The name of the assigned pastor as recorded in the District Journal.

_Do not include titles such as “Rev.”, “Pastor”, “Deacon”, “Mr.”, “Mrs.”, “Ms.” or the like._

#### `properties.address` `{Object}`

The physical location for a local church’s primary building or other gathering space.

_If a local church has a separate mailing address, then include the `properties.mailingAddress` as described below._

##### `properties.address.street` `{String}`

The street address, formatted according to the [_Chicago Manual of Style_](https://www.chicagomanualofstyle.org/16/ch10/ch10_sec034.html).

* Abbreviate compass points 
* Omit punctuation
* Abbreviate suffixes for street names: Street (St); Avenue (Ave); Boulevard (Blvd); Court (Ct); Drive (Dr); Lane (Ln); Highway (Hwy); Route (Rt); and so forth 

##### `properties.address.city` `{String}`

The name of the city for the physical address where the local church meets.

##### `properties.address.zip` `{String}`

The postal code for the physical address where the church meets.

#### `properties.mailingAddress` `{Object}`

Where the US Postal Service delivers mail for the local church, if not the same as the physical `properties.address` object.

##### `properties.mailingAddress.street` `{String}`

The address line for the local church’s separate mailing address, formatted the same as `properties.address.street`.

If mail is delivered to a post office box, then use the phrase _PO Box_ without punctuation. Do not include periods, the hash symbol (#), or the numero sign (№) for the box number.

##### `properties.mailingAddress.city` `{String}`

The name of the city for the local church’s separate mailing address.

##### `properties.mailingAddress.zip` `{String}`

The postal code for the local church’s separate mailing address.

#### `properties.phone` `{String}`

The publicly available telephone number for the local church.

Format phone numbers with parentheses surrounding the three-digit area code; followed by a space; and with a dash separating the three-digit prefix and four-digit line number: `(###) ###-####`.

#### `properties.website` `{String}`

The root URL for the local church website, including either `https://` or `http://`.

_Only include `www.` if that is how the URL appears in the browser address bar when visiting the site._

_For URLs that do not end in a file extension like `.html` or `.php`, end them with a trailing slash (for example, `http://nazarene.org/`)._

#### `properties.social` `{Object}` 

A collection of social media profiles for the local church.

#### `properties.social.facebook` `{String}`

The URL for the local church’s official Facebook page.

_Local church’s who have been using Facebook groups only should create a Facebook page and connect the existing group or group to that page (cf. [“What’s the difference between a profile, Page and group?” in Facebook Help Center](https://www.facebook.com/help/337881706729661))_

_Local church‘s whose Facebook page links via an ID number should update the page settings to display the page’s username instead (cf. [“How do I change the username for my Page?” in Facebook Help Center](https://www.facebook.com/help/203523569682738))._

#### `properties.social.instagram` `{String}`

The URL for the local church’s official Instagram profile.

#### `properties.social.twitter` `{String}`

The URL for the local church’s official Twitter profile.

#### `properties.social.youtube` `{String}`

The URL for the local church’s official YouTube channel.

### `geometry` `{Object}`

The `geometry` member defines the type and coordinates for the Feature Object.

#### `geometry.type` `{String}`

Set to `"Point"`, to display a pin on the map.

#### `geometry.coordinates` `{Array}`

The longitude (`{Number}`) and latitude (`{Number}`) matching the local church’s `properties.address`. Round to the nearest hundered-thousandth (five decimal places).

You can generate these coordinates from the address by using http://geojson.io/.

### An example GeoJSON object using all provided `properties`.

```json
{
	"type": "Feature",
	"properties": {
		"name": "Local Church Name",
		"gmcID": "050-####",
		"yearOrganized": 2019,
		"pastor": "First and Last Name",
		"address": {
			"street": "### W Street Ave",
			"city": "City",
			"state": "PA",
			"zip": "1####"
		},
                "mailingAddress": {
			"street": "PO Box ###",
			"city": "City",
			"state": "PA",
			"zip": "1####"
                },
		"phone": "(###) ###-####",
		"website": "https://pghnaz.org/",
		"social": {
			"facebook": "https://www.facebook.com/FACEBOOK_ID/",
                        "instagram": "https://instagram.com/INSTAGRAM_ID/",
                        "twitter": "https://twitter.com/TWITTER_HANDLE/",
			"youtube": "https://www.youtube.com/channel/YOUTUBE_ID/"
		}
	},
	"geometry": {
		"type": "Point",
		"coordinates": [
			-80.12345,
			40.12345
		]
	}
}
```