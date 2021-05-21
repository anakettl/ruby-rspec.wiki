# RSpec

## About

Is a metagem to group the other gems:

* [rspec-core](https://github.com/rspec/rspec-core)
* [rspec-expectations](https://github.com/rspec/rspec-expectations)
* [rspec-mocks](https://github.com/rspec/rspec-mocks)
* [rspec-rails](https://github.com/rspec/rspec-rails)

Use rspec to do Behavior Driven Development(BDD) for Ruby

## Documentation links

The RSpec documentation you can see in this [link](https://rspec.info/) and the RSpec repository you can see in this [link](https://github.com/rspec/rspec)

## Example

RSpec has a simple and intuitive syntax which makes the process of writing tests faster and more readable.


Below is an example of how to test the sum method in the Calculator class.

### The Class

```
class Calculator
  def sum(x, y)
    x + y
  end
end
```
### The Test

```
describe Calculator do
  context '#sum' do
    it 'with positive numbers' do
      sum = subject.sum(9, 10)
      expect(sum).to eq(19)
    end
  end
end
```

### The output with the --format documentation flag

```
Calculator
  #sum
    with positive numbers

Finished in 0.00277 seconds (files took 0.18094 seconds to load)
1 example, 0 failures
```
