# Always Output with `documentation` Formatter

I almost always want RSpec to output the test results like this:

![RSpec output with documentation formatter](images/image-1.png)

rather than the default:

![RSpec output with progress formatter](images/image-2.png)

Getting what I want usually requires that I pass the `--format` (or `-f`) option to my RSpec call, with the argument `documentation` (or `d`). Like this:

```bash
rspec --format documentation spec/some_spec.rb
```

or

```bash
rspec --f d spec/some_spec.rb
```

or

```bash
rspec --fd spec/some_spec.rb
```

As convenient as this seems, I tend to just type

```bash
rspec spec/some_spec.rb
```

and forget about the flags entirely, which leaves me a bit annoyed when I look at the output and find...dots.

### The shortcut

Thankfully, I can just take advantage of RSpec's default behaviour and add this flag to my `.rspec` file:

```ruby
--format documentation
```

See, RSpec always reads a project's `.rspec` file — usually created by the `rspec --init` command — by default for command line configurations. That basically ensures that the `--format documentation` option will always be passed (or "turned on") by default. Now I can run the plain command and get the documentation-y output I usually prefer.

```bash
rspec spec/some_spec.rb
```

Of course, there are times, perhaps when there's so many examples, that getting the `--format documentation` output would be...uneasy on the eyes. In those cases, it's super easy to just run

```bash
rspec -fp spec/some_spec.rb
```

and see the concise dots.

(`-fp` — or `-f p` — is short for `--format progress`)

### Sources

- `rspec --help`

- https://www.theodinproject.com/lessons/ruby-introduction-to-rspec#assignment (2.4)
