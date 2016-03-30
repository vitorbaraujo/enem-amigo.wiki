This is the stylesheet of Enem Amigo.

In this document you will see the recomendation of code writing about these topics:
* [1. Coding style](#1-coding-style)
* [2. Comments](#2-comments)
* [3. Naming](#3-naming)
* [4. Collections](#4-collections)
* [5. Strings](#5-strings)
* [6. Hashes](#6-hashes)
* [7. Keyword arguments and variables](#7-keyword-arguments-and-variables)

## 1. Coding style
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

* Method arguments should always be written inside `(` and `)`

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

## 2. Comments
* Every comment should start with `#` and a space

         # this is a comment

* Comments with more than one line should start with `#` and a space in each line

         # comment in multiple lines
         # another line

* Each method should have a block of commented lines above it's definition: Name of the method (written in common english language), explanation of the method (no more than one line), parameters taken (list of parameters for expected entry), return of the method (and expected type of return)

         # name: method_example
         # explanation: this method returns an empty string
         # parameters:
         # - name: string
         # - age: integer
         # return: returns empty string
         def method_example(name, age)
             ...
         end

## 3. Naming
* Variable and methods should be written in 'snake case'

         example_variable

* Classes names should be written in 'camel case'

         class ExampleClass

* Constants should be written with 'screaming snake case'

         CONSTANT_A = 10

* Singleton methods should be written as self.method, not class_name.method

         # wrong
         class A
           def example_method
             A.some_attribute = 10
           end
         end
         # correct
         class A
           def example_method
             self.some_attribute = 10
           end
         end

* Class variables (variables that start with `@@`) should be avoided
* Public, protected and private methods should be idented with two spaces after their definition

         class A
           private
             def example_method
               ...
             end
         end

## 4. Collections
* Literal array syntax should be written leaving one space after opening bracket and before closing bracket, like:

         battle.player_1_answers = ['.', '.', '.', '.', '.', '.', '.', '.', '.', '.']

* Hash declarations should be written leaving one space after opening curly bracket and before closing curly bracket, and using symbols, instead of strings, like:

         hash_example = { text1: 1, text2: 2, text3: 3 }

## 5. Strings
* Interpolation will be used instead of concatenation

         flash[:danger] = "Não há questões cadastradas do ano de #{params[:year_exam]}."

* Double-quote will be used to define strings

         flash[:danger] = "Você deve responder uma prova antes para obter seu resultado."

## 6. Hashes
* Use JSON style for Hash literals, like:
   
          hash_example = {
            name: "Example",
            biography: "A cool example in a hash",
            number: 12345
          }

## 7. Keyword arguments and Variables
* In arguments, good names will be used

           For example, an argument "true" is not helpful. Instead, it will be used "argument: true".

* Variable names will be fully written and separated by `_`

           this_is_a_variable = that_receives_something