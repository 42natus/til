# Understand the Scope of Variables in Hooks

I've been learning **a lot** about testing and TDD recently and I've been doing so via RSpec.

In learning about `before` and `after` hooks though, I took something for granted that I didn't realise until I got to [this tutorialspoint article](https://www.tutorialspoint.com/rspec/rspec_hooks.htm) on RSpec hooks.

### tutorialspoint's example

In the `SimpleClass` example of theirs, they did this in the setup hook:

```ruby
before(:each) do 
  @simple_class = SimpleClass.new 
end
```

I saw that and wondered, "Well, why not a plain old local variable?" Since `before(:each)` hooks run *before* each example, local variables should be available to each example group, no?

So I ran a quick test: I copied and reorganised tutorialspoint's code in a directory on my computer, ran it to make sure it all worked, converted all appearances of the instance variables to local variables (`@simple_class` --> `simple_class`) in both the hooks and `it` groups, and then I ran the tests again.

This returned the `NameError` errors that elucidated that I'd slightly misunderstood hooks...due to an exagerration — in my mind — of their abilities.

### How `before(:each)` hooks actually scope variables

They actually just run code similar to how other methods run code in Ruby. What I mean is, you wouldn't expect a *local* variable defined in a method (within the description of a class, to be precise) to be available outside the scope of that method, would you? No.

To have that kinda behaviour, you'd use an *instance* variable. Duh!

This works, by the way, because the instance variables are attached to a special class object created by RSpec in the scope of `describe` blocks behind-the-scenes.

### My mistake

I'd unconsciously (and incorrectly) assumed that since `before(:each)` hooks run before each example in a `context` or `describe` block, they somehow share scope in some special way with the examples they set up. Turns out they work as you'd typically expect and so to have a variable be shared across examples, you'd have to use instance variables...or risk having code that isn't DRY.

---

### Sources

- https://www.tutorialspoint.com/rspec/rspec_hooks.htm

- https://rspec.info/features/3-13/rspec-core/hooks/before-and-after-hooks/
