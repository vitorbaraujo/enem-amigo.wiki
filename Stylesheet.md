This is the stylesheet of Enem Amigo.

In this document you will see the recomendation of code writing about these topics:
* [1. Coding style](#1-coding-style)
* [2. Comments](#2-comments)
* [3. Naming](#3-naming)
* [4. Collections](#4-collections)
* [5. Strings](#5-strings)
* [6. Hashes](#6-hashes)
* [7. Keyword arguments and variables](#7-keyword-arguments-and-variables)
* [8. References](#8-references)

## 1. Coding style
* Use two space indent
* Unused whitespaces cannot be left in any line
* Lines will have less than 80 characters
* Files will be ended with a blank line

         class Text < ActiveRecord::Base
           belongs_to :question
           serialize :paragraphs, Array
         end
         # blank line  

* There should be spaces around operators, semicolons, colons, `=`, `{`, `?` and `}`

         @missing_medals = @medals - current_user.medals
         @answers.map { |x, y| x.right_answer == y }
         if !current_user.accepted_questions.include? (q.id)
         before_action :verify_user_permission, only: [:destroy, :edit]


* There should be no spaces after `!`, `(`, `)`, `[`, `]`

         !current_user.nil?
         def battle_answer_notification(battle, answer)
         [a, b, c].each

* Method arguments should always be written inside `(` and `)`

         def battle_answer_notification(battle, answer)

* There should be a blank line between two methods

         def new_battle_notification(battle)
           ...
         end
         
         def first_notification
           ...
         end

* There should be no spaces between the method name and the arguments parentheses

         # bad
         def achieved (medal)
         
         # good
         def achieved(medal)

* In methods, `return` will be used

         # will not be used
         def logged_in?
           !current_user.nil?
         end

         # will be used
         def logged_in?
           return !current_user.nil?
         end

* The operator `||=` will be used to initialize variables

         @current_user ||= User.find_by(id: session[:user_id])

* If there is a method with no arguments, the method should not have parentheses

         def log_out

* `For` loop should not be used, unless there is a good reason to do so
* `Then` will not be used in `if` or `unless`
* Ternary operators will not be used
* Use `&&` and `||` instead of `and` and `or`. Also, use `!` instead of `not`
* `Unless` conditional will not be used
* Every `if` conditional should have an `else` statement. If the `else` statement does not do anything, there must be a comment telling that there is nothing to do in that `else` statement

         if i == 1
           check_permission = true
         else
           # nothing to do
         end

* Parentheses will not be used in `if` or `else` conditionals, unless the situation demands the use of `&&` or `||`. In that case, parentheses will be used

         # parentheses not used
         if @battle.save
         
         # parentheses used
         if(user && user.authenticate(params[:session][:password]))

* In single-line blocks, `{ ... }` will be used instead of `do ... end`

         # multiple-line block
         @notifications.each do |notification|
           notification.update_attribute(:visualized, true)
         end
         
         # single-line block
         @answers.map { |x, y| x.right_answer == y }

## 2. Comments
* Every comment should start with `#` and a space

         # this is a comment

* Comments with more than one line should start with `#` and a space in each line

         # comment in multiple lines
         # another line

* Each method should have a block of commented lines above it's definition: Name of the method (written in common english language), explanation of the method (no more than one line), parameters taken (list of parameters for expected entry), return of the method (and expected type of return)

         # name: cancel_exam
         # explanation: this method destroys an exam
         # parameters:
         # -none
         # return: redirection to homepage
         # def cancel_exam
         #   exam = Exam.find(params[:exam_id])
         #   exam.destroy
         #   redirect_to root_path
         # end


## 3. Naming
* Variable and methods should be written in 'snake case'

         auxiliar_exam = push_questions_auxiliar(questions)

* Classes names should be written in 'camel case'

         class ExamsController

* Constants should be written with 'screaming snake case'

         ALTERNATIVES_COUNT = 5

* Singleton methods should be written as self.method, not class_name.method

         # wrong
         class Battle < ActiveRecord::Base
             def all_played?
                Battle.player_1_start and Battle.player_2_start
             end         
         end
         # correct
         class Battle < ActiveRecord::Base
           def all_played?
             self.player_1_start && self.player_2_start
           end
         end

* Class variables (variables that start with `@@`) should be avoided
* Public, protected and private methods should be idented with two spaces after their definition
        
    private

      def comment_params
        params.require(:comment).permit(:content)
      end


## 4. Collections
* Literal array syntax should be written leaving one space after opening bracket and before closing bracket, like:

         battle.player_1_answers = [ '.', '.', '.', '.', '.', '.', '.', '.', '.', '.' ]

* Hash declarations should be written leaving one space after opening curly bracket and before closing curly bracket, and using symbols, instead of strings, like:

         post :create, user: { nickname: 'newuser', name: 'New User', email: 'newuser@email.com', password: '12345678', password_confirmation: '12345678' }

## 5. Strings
* Interpolation will be used instead of concatenation

         flash[:danger] = "Não há questões cadastradas do ano de #{params[:year_exam]}."

* Double-quote will be used to define strings

         flash[:danger] = "Você deve responder uma prova antes para obter seu resultado."

## 6. Hashes
* Use JSON style for Hash literals, like:
   
           
         def method_missing method_name, *args
           method_name = method_name.to_s
           if method_name.slice! /_questions/
           cmp_hash = { "beginner" => lambda { |hit_rate| hit_rate >= 75.0 },
                        "intermediate" => lambda { |hit_rate| hit_rate >= 30.0 && hit_rate < 75.0 },
                        "advanced" => lambda { |hit_rate| hit_rate < 30.0 }
                      }
         end
        
## 7. Keyword arguments and Variables
* In arguments, good names will be used

         For example, an argument "true" is not helpful. Instead, it will be used "argument: true".

* Variable names will be fully written and separated by `_`

         file_content = uploaded_file.read

## 8. References

* __https://github.com/styleguide/ruby__
* __https://github.com/marceloabk/tecProgRunner/wiki/Style-Sheet__