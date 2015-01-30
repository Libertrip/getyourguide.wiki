# I. The easy way

```ruby
require 'getyourguide'

# required 
partner_id          = '51456F7C9B'
options             = {
	:q => 'destination_list'
}

# optional (default is set to EN)
language            = 'fr'

api 	            = GetYourGuide::ApiClient.new(partner_id, language)
parsed_destinations = api.call_and_parse(options)
```

`GetYourGuide::Parsers::Products.process()` returns an Array of [`GetYourGuide::Models::Destination`](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelsdestination) objects.

# II. API Call and Parse singly

### 1. Make a GetYourGuide API call

```ruby
require 'getyourguide'

# required 
partner_id = '51456F7C9B'
options    = {
	:q => 'destination_list'
}

# optional (default is set to EN)
language   = 'fr'

api 	   = GetYourGuide::ApiClient.new(partner_id, language)
api_xml    = api.call(options)
```

`GetYourGuide::GetYourGuideApi.call(options)` returns a [`Nokogiri::XML::Document`](http://www.nokogiri.org/) object.

### 2. Parse GetYourGuide API produts

```ruby
# ...
# api_xml               = api.call(options)

destination_parser      = GetYourGuide::Parsers::Destinations.new(api_xml)
parsed_destinations 	= product_parser.process
```

`GetYourGuide::Parsers::Destinations.process()` returns an Array of [`GetYourGuide::Models::Destination`](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelsdestination) objects.