# I. The easy way

```ruby
require 'getyourguide'

# required 
partner_id           = 'XXXXXXXXXX'
options              = {
	:q => 'image_format_list'
}

# optional (default is set to EN)
language             = 'fr'

api 	             = GetYourGuide::ApiClient.new(partner_id, language)
parsed_image_formats = api.call_and_parse(options)
```

`GetYourGuide::Parsers::Products.process()` returns an Array of [`GetYourGuide::Models::ImageFormat` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelsimageformat).

# II. API Call and Parse separately

### 1. Make a GetYourGuide API call

```ruby
require 'getyourguide'

# required 
partner_id = 'XXXXXXXXXX'
options    = {
	:q => 'image_format_list'
}

# optional (default is set to EN)
language   = 'fr'

api 	   = GetYourGuide::ApiClient.new(partner_id, language)
api_xml    = api.call(options)
```

`GetYourGuide::GetYourGuideApi.call(options)` returns a [`Nokogiri::XML::Document`](http://www.nokogiri.org/) object.

### 2. Parse GetYourGuide API image formats

```ruby
# ...
# api_xml            = api.call(options)

image_format_parser  = GetYourGuide::Parsers::ImageFormats.new(api_xml)
parsed_image_formats = image_format_parser.process
```

`GetYourGuide::Parsers::ImageFormats.process()` returns an Array of [`GetYourGuide::Models::ImageFormat` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelsimageformat).