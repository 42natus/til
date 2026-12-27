# Use `change` Matcher on an Instance Variable

According to RSpec's docs, the matcher can be used in either of two forms:

```ruby
expect { do_something }.to change(object, :attribute)
```

or

```ruby
expect { do_something }.to change { object.attribute }
```

Well, while working on a project recently, I wanted to use this matcher to specify code that changes an instance variable in a class I created. I didn't want to create an `attr_reader` for it and so I was stumped on how I could get around the `(object, :attribute)`/`{ object.attribute }` thing that the `change` matcher required. 

After a minor think, I recalled that I could get the instance variable using `instance_variable_get`, then I could just pass the retrieved instance variable to the `change` matcher in a block.

Here's an example from the aformentioned project:

```ruby
RSpec.describe Grid do
  describe '#reset' do
    subject(:reset_game) { described_class.new }

    # some specs and hooks and whatnot

    it 'undoes previous moves' do
      no_moves_made = {row: nil, col: nil}
      game_last_move = reset_game.instance_variable_get(:@last_move)

      expect { reset_game.reset }.to change { game_last_move }.to(no_moves_made) # <-- neat, no?
    end
  end
end
```

It works just fine.

### Curly braces, not Parentheses!

*(Catch the title? Did you get it? Like "Oxfords, not Brogues!"? From the Kingsman movie? Mehhh! 😂)*

You can't use the parentheses in this case — they're really not interchangeable. Trying to do that will raise an error containing a message like this:

```ruby
ArgumentError:
  `change` requires either an object and message (`change(obj, :msg)`) or a block (`change { }`). You passed an object but no message.
```

### Sources

- https://relishapp.com/rspec/rspec-expectations/docs/built-in-matchers/change-matcher
