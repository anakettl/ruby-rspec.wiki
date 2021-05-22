Use [better specs](https://www.betterspecs.org/) to learn about best pratices to improve your coding skills. 
This set of best practices was developed by the community to test applications on rails.

## The Test Structure With RSpec

### describe

Use Describe to describe your classes or methods to be tested. 

#### The Class
```
class Calculator
end
```

#### The Test
```
describe Calculator do
end
```

### context

Use context to group your tests and stay organized. Use `#` to instance methods and `.` to class methods.

#### The instance method

```
def sum(x, y)
  x + y
end
```

#### The Test

```
context '#sum' do
end
```

### it 
Use it to take this test. Each test should make only one assertion.

#### The Method



#### The Test
```
it 'with positive numbers' do
  sum = subject.sum(9, 10)
  expect(sum).to eq(19)
end

it 'with negative numbers' do
  sum = subject.sum(-9, -10)
  expect(sum).to eq(-19)
end
```


### xit
Use xit to skip pending tests

```
xit 'with negative numbers' do
  sum = subject.sum(-9, -10)
  expect(sum).to eq(-19)
end
```

