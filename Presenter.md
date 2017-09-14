A `presenter` is exposed as local variable in the context of each `index.html.erb` for that component. 

It's not strictly a presenter, whatever that means. 
It can be used as a decorator, as view model, as a helper, or as all of that.

```ruby
module ShoppingCart::ItemsList:Item
  class Presenter < ViewElements::Presenter
    properties :item

    # This method looks like decorator using items
    def name
      item.name.upcase
    end
    
    # This look like a helper method
    def subtitle(text)
      text.to_s.titleize.strip.chomp
    end
  end
end
```

## Let

`let` is just sugar syntax for creating lazy methods

```ruby
module ShoppingCart::ItemsList:Item
  class Presenter < ViewElements::Presenter
    properties :items
    let(:variants) { items.variants }

    # This is the same as `let`
    def variants
      @variants ||= item.varians
    end
  end
end
```