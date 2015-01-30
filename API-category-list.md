# I. The easy way

```ruby
require 'getyourguide'

# required 
partner_id        = 'XXXXXXXXXX'
options           = {
	:q => 'category_list'
}

# optional (default is set to EN)
language          = 'fr'

api 	          = GetYourGuide::ApiClient.new(partner_id, language)
parsed_categories = api.call_and_parse(options)
```

`GetYourGuide::ApiClient.call_and_parse(options)` returns an Array of [`GetYourGuide::Models::Category` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelscategory).

# II. API Call and Parse separately

### 1. Make a GetYourGuide API call

```ruby
require 'getyourguide'

# required 
partner_id = 'XXXXXXXXXX'
options    = {
	:q => 'category_list'
}

# optional (default is set to EN)
language   = 'fr'

api 	   = GetYourGuide::ApiClient.new(partner_id, language)
api_xml    = api.call(options)
```

`GetYourGuide::GetYourGuideApi.call(options)` returns a [`Nokogiri::XML::Document`](http://www.nokogiri.org/) object.

### 2. Parse GetYourGuide API categories

```ruby
# ...
# api_xml         = api.call(options)

category_parser   = GetYourGuide::Parsers::Categories.new(api_xml)
parsed_categories = category_parser.process
```

`GetYourGuide::Parsers::Categories.process()` returns an Array of [`GetYourGuide::Models::Category` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelscategory).