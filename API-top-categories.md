# I. The easy way

```ruby
require 'getyourguide'

# required 
partner_id            = 'XXXXXXXXXX'
options               = {
	:q => 'top_categories',
	:destination_id => 33
}

# optional (default is set to EN)
language              = 'fr'

api 	              = GetYourGuide::ApiClient.new(partner_id, language)
parsed_top_categories = api.call_and_parse(options)
```

`GetYourGuide::Parsers::TopCategories.process()` returns an Array of [`GetYourGuide::Models::TopCategory` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelstopcategory).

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
	:q => 'top_categories',
	:destination_id => 33
}

# optional (default is set to EN)
language   = 'fr'

api 	   = GetYourGuide::ApiClient.new(partner_id, language)
api_xml    = api.call(options)
```

`GetYourGuide::GetYourGuideApi.call(options)` returns a [`Nokogiri::XML::Document`](http://www.nokogiri.org/) object.

### 2. Parse GetYourGuide API top categories

```ruby
# ...
# api_xml             = api.call(options)

top_category_parser   = GetYourGuide::Parsers::TopCategories.new(api_xml)
parsed_top_categories = top_category_parser.process
```

`GetYourGuide::Parsers::TopCategories.process()` returns an Array of [`GetYourGuide::Models::TopCategory` objects](https://github.com/rdlh/getyourguide/wiki/Gem-models#getyourguidemodelstopcategory).