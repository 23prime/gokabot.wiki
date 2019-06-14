Welcome to the Gokabot wiki!

## How to add new function

1. Create new file `/app/src/hoge.rb`.
2. Implement class `Fuga` in `hoge.rb`.
3. Implement instance method `answer(*msg_data)` in class `Fuga`.
4. Add `require_relative './src/hoge.rb'` to `/app/src.rb`.
5. Add `Fuga.new` to `$OBJS` in `src.rb`.

### Coding rules

We define our coding rules in `.rubocop.yml`.  
So, please install [RuboCop](https://rubocop.readthedocs.io/), and check your code by it.
