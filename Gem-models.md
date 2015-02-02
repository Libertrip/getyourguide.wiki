# GetYourGuide gem models

#### `GetYourGuide::Models::Activity`
	- `provider_id` as an `Integer`
	- `title` as a `String`
	- `abstract` as a `String`
	- `categories` as an `Array[GetYourGuide::Models::Category]`
	- `destinations` as an `Array[GetYourGuide::Models::Location]`
	- `starting_point` as a `Hash{:lat, :lng}`
	- `indivative_price` as a `Float`
	- `rating` as a `Float`
	- `pictures` as an `Array[GetYourGuide::Models::Image]`


***


#### `GetYourGuide::Models::Category`
	- `provider_id` as an `Integer`
	- `name` as a `String`

#### `GetYourGuide::Models::TopCategory`
	- `provider_id` as an `Integer`
	- `name` as a `String`
	- `link` as a `String`
	- `picture` as a `String`
	- `rating` as a `String`

#### `GetYourGuide::Models::Location`
	- `provider_id` as an `Integer`
	- `name` as a `String`
	- `country` as a `String`
	- `start_location` as a `Boolean`

#### `GetYourGuide::Models::Destination`
	- `provider_id` as an `Integer`
	- `name` as a `String`
	- `country` as a `String`
	- `destination_type` as a `String`
	- `unlocode` as a `String` (it may be `nil`)
	- `iata` as a `String` (it may be `nil`)

#### `GetYourGuide::Models::ImageFormat`
	- `provider_id` as an `Integer`
	- `width` as a `Integer`
	- `height` as a `Integer`
	- `comment` as a `String`

#### `GetYourGuide::Models::Image`
	- `ssl` as an `Boolean`
	- `url` as a `String`