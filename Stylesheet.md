This is the stylesheet of Enem Amigo.

In this document you will see the recomendation of code writing about these topics:
* [Coding style](#coding-style)
* [Comments](#comments)
* [Naming](#naming)
* [Collections](#collections)
* [Strings](#strings)
* [Hashes](#hashes)
* [Keyword arguments and variables](#keyword-arguments-and-variables)

## Coding style
* Use two space indent
* Unused whitespaces cannot be left in any line
* Lines will have less than 80 characters
* Files will be ended with a blank line

         class ExampleClass
           ...
         end
         # blank line  

* There should be spaces around operators, semicolons, colons, `=`, `{`, `?` and `}`

         variable = element_one - element_two
         variable_one, variable_two = number_one, number_two
         { |iterator| do_something }
         some_variable.include? (some_other_variable)


* There should be no spaces after `!`, `(`, `)`, `[`, `]`

         !boolean_variable
         def method(argument_one, argument_two)
         [a, b, c].each

* Method arguments should always be written inside `(` and `(`

         def another_method(argument_one, argument_two)

* There should be a blank line between two methods

         def first_method(argument_one)
           ...
         end
         
         def second_method(argument_one, argument_two)
           ...
         end

* There should be no spaces between the method name and the arguments parentheses

         # bad
         def some_method (argument_collection)
         
         # good
         def some_method(argument_collection)

* In methods, `return` will be used

         def some_method
           return "some text"
         end

* The operator `||=` will be used to initialize variables

         username ||= "Joaozinho"

* If there is a method with no arguments, the method should not have parentheses

         def method_with_no_arguments

* `For` loop should not be used, unless there is a good reason to do so
* `Then` will not be used in `if` or `unless`
* Ternary operators will not be used
* Use `&&` and `||` instead of `and` and `or`. Also, use `!` instead of `not`
* `Unless` conditional will not be used
* Parentheses will not be used in `if` or `else` conditionals, unless the situation demands the use of `&&` or `||`. In that case, parentheses will be used

         # parentheses not used
         if i == 1
         
         # parentheses used
         if(i == 1 && j == 2)

* In single-line blocks, `{ ... }` will be used instead of `do ... end`

         # multiple-line block
         variable.each do |person|
           puts person.name
           puts person.age
         end
         
         # single-line block
         variable.each { |person| puts person.name }

## Comments

## Naming

## Collections

## Strings

## Hashes

## Keyword arguments and Variables