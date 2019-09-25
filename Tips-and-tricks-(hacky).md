Godmin is modular enough to allow this kind of thing 

## Limit records via a "Per Page" filter

### Step 1: create a reusable "component"

```ruby
# app/services/filters/per_page.rb
module Filters
  module PerPage

    extend ActiveSupport::Concern

    included do
      filter :per_page
    end

    def filter_per_page(rel, val)
      @per_page = Integer(val) rescue nil
      rel
    end

    def per_page
      @per_page || 25
    end
  end
end
```

### Step 2: include into yourservice class as required

```ruby
# app/services/article_service.rb
class ArticleService
  include Godmin::Resources::ResourceService

  filter :title
  filter :author_name
  include ::Filters::PerPage # That filter will appear at the end as you expect

end
```

---

## Auto-assign filter values

Caveat: the url will no longer reflect the filters' state.

```ruby
# app/services/article_service.rb
def resources(params)
  params[:filter] ||= ActionController::Parameters.new # when no active filters yet
  params[:filter][:author_name] || params[:filter][:author_name] = 'John Doe'

  super(params)
end
```