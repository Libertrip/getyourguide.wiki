# I. The easy way

```ruby
require 'getyourguide'

# required 
partner_id        = 'XXXXXXXXXX'
options           = {
	:q => 'product_list',
	:where => 'Rome'
}

# optional (default is set to EN)
language          = 'fr'

api 	          = GetYourGuide::ApiClient.new(partner_id, language)
parsed_activities = api.call_and_parse(options)
```

`GetYourGuide::Parsers::Products.process()` returns an Array of [`GetYourGuide::Models::Activity` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelsactivity).

> Attention!
> 
> `:q` **must** be included in:
>   - `product_list`
>   - `destination_list`
>   - `image_format_list`
>   - `category_list`
>   - `top_categories`

# II. API Call and Parse separately

### 1. Make a GetYourGuide API call

```ruby
require 'getyourguide'

# required 
partner_id = 'XXXXXXXXXX'
options    = {
	:q => 'product_list',
	:where => 'Rome'
}

# optional (default is set to EN)
language   = 'fr'

api 	   = GetYourGuide::ApiClient.new(partner_id, language)
api_xml    = api.call(options)
```

`GetYourGuide::GetYourGuideApi.call(options)` returns a [`Nokogiri::XML::Document`](http://www.nokogiri.org/) object.

### 2. Parse GetYourGuide API products

```ruby
# ...
# api_xml         = api.call(options)

product_parser    = GetYourGuide::Parsers::Products.new(api_xml)
parsed_activities = product_parser.process
```

`GetYourGuide::Parsers::Products.process()` returns an Array of [`GetYourGuide::Models::Activity` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelsactivity).