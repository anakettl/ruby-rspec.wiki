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
Use xit to skip pending tests.

```
xit 'with negative numbers' do
  sum = subject.sum(-9, -10)
  expect(sum).to eq(-19)
end
```

### subject

Use subject when you have multiple tests to the same subject. If you are using the class tested in describe. The subject will be the class itself. This is an implicit subject

#### The Class
```
class Calculator
  def sum(x, y)
    x + y
  end
end
```

#### The Test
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

You can also specify the subject and renamed. This is an explicit subject

```
subject(:hero) { Hero.first }
it "carries a sword" do
  expect(hero.equipment).to include "sword"
end
```