This page contains the variables and methods of the project

[1. Models](#1-models)
* [1.1. Comment](#11-comment)
* [1.2. Candidate](#12-candidate)
* [1.3. Topic](#13-topic)
* [1.4. Battle](#14-battle)
* [1.5. Post](#15-post)
* [1.6. Text](#16-text) 
* [1.7. Question](#17-question)
* [1.8. Alternative](#18-alternative)
* [1.9. Exam](#19-exam)
* [1.10. Notification](#110-notification)
* [1.11. Medal](#111-medal)
* [1.12. User](#112-user)

[2. Controllers](#2-controllers)

* [2.1. Comment](#21-comment)
* [2.2. Topic](#22-topic)
* [2.3. Battle](#23-battle)
* [2.4. Post](#24-post)
* [2.5. Question](#25-question)
* [2.6. Exams](#26-exams)
* [2.7. Notification](#27-notification)
* [2.8. Medal](#28-medal)
* [2.9. User](#29-user)
* [2.10. Session](#210-session)

[3. Helpers](#3-helpers)

* [3.1. Application](#31-application)
* [3.2. Battles](#32-battles)
* [3.3. Exams](#33-exams)
* [3.4. Medals](#34-medals)
* [3.5. Notifications](#35-notifications)
* [3.6. Posts](#36-posts)
* [3.7. Questions](#37-questions)
* [3.8. Sessions](#38-sessions)
* [3.9. Users](#39-users)

[4. Observations](#4-observations)

## 1. Models
### 1.1. Comment

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| user_ratings | 2 | Array | User ratings of comments | nil | n/a | 0...number of users |
| content | 3 | Text | Content of comments | nil | n/a | 1 |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ----------- | ----------- | ------------ | ------ |
| count_comment_rates | `**` | Integer | Count user ratings of comments | *** | 0...number of users |

### 1.2. Candidate

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ | 
| general_average | 2 | Decimal | General average of candidate | nil | percentage | 0...100% |

### 1.3. Topic

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| name | 2 | Strings | Name of topic | nil | n/a | none |
| question_id | - | Integer | ID of topic’s question | nil | n/a | 1...number of questions |
| description | 3 | Text | Description of topic | nil | n/a | none |

### 1.4. Battle

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| questions | 15 | Relation of objects | 10 random questions if category is not set. Otherwise, receives 10 questions from that category | empty | question | always 10 |
| category | 15 | String | Category of the battle | nil | category | always 1 |
| player_1_start | 19 | Boolean | Confirmation that player 1 started the battle | false | n/a | true-false |
| player_2_start | 19 | Boolean | Confirmation that player 2 started the battle | false | n/a | true-false |
| processed | -- | Boolean | True if battle if processed. Otherwise, receives false | false | n/a | true-false |
| player_1_answers | -- | Array of characters | Letters of answered questions by player 1 | empty | letter | 0...10 |
| player_2_answers | -- | Array of characters | Letters of answered questions by player 2 | empty | letter | 0...10 |
| player_1_time | -- | Time | Time of the battle after player 1 finishes it | nil | seconds | 0...600 |
| player_2_time | -- | Time | Time of the battle after player 2 finishes it | nil | seconds | 0...600 |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ----------- | ----------- | ------------ | ------ |
| generate_questions | `**` | Relation of questions | Creates set of questions for a single battle | question | 0...10 |
| all_played? | `**` | Boolean | Checks if both players have played the battle | n/a | true-false |

### 1.5. Post

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| user_ratings | 6 | Array | IDs of people who rated the post | empty | user | 0...number of users |
| content | 7 | String | Content of the topic | nil | n/a | 1 |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |  |  |
| count_post_rates | `**` | Integer | Counts how many people have rated the post | users | 0...number of users |


### 1.6. Text

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| paragraphs | 3 | Array of strings | Paragraphs of a text | empty | paragraphs | none |
| title | -- | String | Title of the question | nil | title | always 1 |
| reference | -- | String | Reference of the question | nil | reference | none |


### 1.7. Question

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| year | 6 | Int | Year of the question | 0 |  |  |
| area | 7 | String | Field of the question | "" |  |  |
| number | 8 | Int | Question number | 0 | number |  |
| enunciation | 9 | String | Explanation of the question | "" | enunciation | always 1 |
| alternatives | 10 | String | Alternatives of a question | nil | alternative | always 5 |
| right_answer | 11 | Char | The right alternative as a letter| '' | letter | 0...1 |

* __Methods__

| Name | Arguments | Return type | Description | Default Value | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ | ----- |
| hit_rate | `**`| Number | The percentage of people who accepted the questions | nil | percentage | 0...100% |
| next_question | `**` | Question | Summons the next question | nil | n/a | always 1 |
| users_hit_rate | `**` | Number | Percentage of aces from people of ENEMAMIGO | 0 | users_hit_rate | 0...100% |
| total_hit_rate | `**` | Number | Percentage of ENEMAMIGO and of open data | 0 | total_hit_rate | 0...100% |
| data | `**` | Hash | Graph info | nil | n/a | n/a |
| method_missing | `**` | Number| Machine learning | nil | n/a | n/a |
| alternatives_count_valid? | `**` | Boolean | Counts the number of options | true | n/a | true-false |
| check_alternatives_number | `**` | Number | Check alternative numbers | nil | n/a | n/a |

### 1.8. Alternative

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| question | 3 | Object | Question attached to the alternative | nil | question | 1 |
| letter | 4 | Char | The right alternative’s letter | '' | letter | 1 |
| description | 6 | String | The alternative’s description | nil | description | 1 |

### 1.9. Exam

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| question | 3 | Array of Char | Question from the exam | nil | question | 1 |
| letter | 4 | Array of Char | The right answers of the exam | '' | letter | 1 |
| description | 5 | Array of Char | The user’s answer | "" | description | 1 |

### 1.10. Notification

* __Variables__

| Name | Line | Type | Receives | Default Value |  Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| message | 5 | String | A message to user | nil | n/a | n/a |
| visualized | -- | Boolean | A boolean to check if a notification is read | nil | n/a | n/a |
| link | -- | String | Notification’s link | nil | n/a | n/a |
| sender | -- | String | Sender of the notification | nil | n/a | n/a |

### 1.11. Medal

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|  ------------ | ------ |
| achieved_instructions | 5 | Array | Instructions | empty | n/a | n/a |
| message_instructions | 6 | Array | Instructions | empty | n/a | n/a |
| name | 8 | String | A medal’s name | nil | n/a | n/a |
| description | 9 | Text | A medal’s description | nil | n/a | n/a |
| image | 10 | String | A medal’s image | nil | n/a | n/a |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| instructions_work | `**` | Boolean | Checks if returns valid class | n/a | n/a |
| instructions_return_valid_class| Boolean, String | Add a String error if argument’s classes are incorrect | Checks if achieved_return and message_return are correct classes | n/a | n/a |
| achieved? | Object | Boolean | Evaluates (ruby) achieved instructions | n/a | n/a |
| message | Object | String | Evaluates (ruby) messages from user | n/a | n/a |


### 1.12. User

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|  ------------ | ------ |
| accepted_questions | 10 | Array | Right questions | empty | question | 0...number of questions |
| tried_questions | 11 | Array | Tried questions | empty | question | 0...number of questions |
| answered_exams | 12 | Array | All answered exams | empty | exam | 0...number of exams |
| exam_performance | 13 | Array | Performance in exams | empty | percentage | 0...100% |
| profile_image | 14 | String | A link to the image | nil | n/a | n/a |
| name | 24 | String | User's name | nil | n/a | n/a |
| nickname | 25 | String | User's nickname | nil | n/a | n/a |
| email | 26 | String | User's e-mail | nil | n/a | n/a |
| password | 29 | String | Password | nil | n/a | n/a |
| i | 37,48 | Integer | -- | nil | iterator | 0...3 |
| q | 82 | Question | A question | nil | iterator | 0...number of questions |
| result | 89 | Float | Questions right divided by all questions | nil | percentage | 0...1 |
| performance | 94 | Float | Percentage of average performance | nil | percentage | 0...100% |
| points | -- | Integer | Points from answering in the system | 0 | 0 | 0...(number of questions*5) |
| level | -- | Integer | Level gained by having points | 0 | level | 0...100 |
| role_admin | -- | Boolean | Checks if user is administrator | False | n/a | n/a |
| battle_points | -- | Integer | Points from winning battles | 0 | points | 0...10 |
| wins | -- | Integer | How many battles the user has won | 0 | wins | 0...100 |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| User.digest | String | String Password | Digest a String into a safe password |
| count_questions_by_area | String | Integer | Returns the number of right questions per area |
| find_position_in_rank | `**` | Integer | Find user’s position in ranking |
| total_accepted_questions | `**` | Integer | Returns the number of questions the user has answered correctly |
| data | `**` | Array | All questions by area |
| sum_exam_perfomance | `**` | Integer  | Calculate user’s perfomance in exams |
| progress | `**` | Float | Percentage of how many questions user has answered |
| battles | `**` | Array | Sort all user’s battles |
| average_perfomance | String | Float | Calculates average perfomance of user by how many questions he answered right divided by how many he tried and failed |
| classification | String | String | Classifies user as begginer, intermediate or advanced |  

## 2. Controllers
### 2.1. Comment

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| @comment | 7 | Object | A comment object | nil |
| comment | 38 | Object | A comment | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| new | `**` | Comment | Initialize comment |
| create | `**` | Comment | Create comment, ensure id of current user and relate post, topic and comment created |
| edit | `**` | Comment | Find comment that user wants to edit |
| update | `**` | Comment | Update attributes of comment that user wants to edit, in case of sucess gives a message otherwise returns to edit of comment and post |
| rate_comment | `**` | Comment | Rate comment, in case of sucess save comment otherwise reload page |
| destroy | `**` | String | Destroy comment and gives a message |
| show | `**` | Comment | Find and show comment |
| comment_params | `**` | Hash | Require params of comment |

### 2.2. Topic

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| @topic | 10 | Object | A topic object | nil |
| @topics | 27 |Objects | All topics objects | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| new | `**` | Topic | Initialize topic |
| create | `**` | Topic | Create topic, in case of sucess gives a mesage |
| show | `**` | Topic | Show topic |
| index | `**` | Topics | List of all topics |
| topic_params | `**` | Hash | Require params of topic |

### 2.3. Battle

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| @battle | 11 | Object | Battle object | nil |
| @question | 34 | Object | Question object | nil |
| @pending_battles | 38 | Array | Pending user battles | nil |
| @waiting_battles | 39 | Array | Waiting user battles | nil |
| @finished_battles | 40 | Array | Finished user battles | nil |
| @battles | 41 | Array | Battles of a specific user | nil |
| @users | 61 | Relation of objects | List of users ordered by wins and battle points | Empty |
| battle | 65 | Object | A battle object | nil |
| question_position | 67 | Integer | Position of question in array of questions | nil |
| question | 69 | Array | Certain question | nil |
| @answer_letter | 70 | Char | Letter answered by player in a question | nil |
| @correct_answer | 75 | Boolean | True if players answered correctly. Otherwise, false | nil |
| player_answers | 97 | Array | Depending on who is playing, receives answers for player 1 or 2 | nil |
| @answers | 98 | Array | Hash of player answers and battle right answers | nil |
| player_comparison | 99 | Array | For each question, true if the player answered it right. Otherwise, false | Empty |
| @player_points | 102 | Integer | Number of right answered questions | 0 |
| current_player_answers | 116 | Array | Answers of player 1 | nil |
| adversary_answers | 117 | Array | Answers of player 2 | nil |
| @current_player_stats | 118 | Array | Points and time of player 2 | nil |
| @adversary_stats | 119 | Array | Points and time of player 2 | nil |
| random_user | 133 | Object | Hash of people | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| new | `**` | Battle | Instantiate new Battle |
| create | `**` | String | Create battle and respective questions |
| show | `**` | Question | Show first question of the battle battle |
| index | `**` | Relation of battles | Shows list of questions in the battle |
| destroy | `**` | Boolean | Destroy a specific question |
| ranking | `**` | Relation of users | List users ordered by wins and battle points |
| answer | `**` | String or Question¹ | Search question and check if user answered it correctly |
| finish | `**` | Number | Assigns answer of the battle to the player |
| result | `**` | Array of answers | Process battle and show result |
| generate_random_user | `**` | User | Generate random user for battle |

__¹ if/else statement__

### 2.4. Post

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| @post | 7 | Object | A new post | nil |
| @posts | 27 | Relation of objects | All posts created | nil |
| user | 45 | Object | A user | nil |
| post | 50 | Object | A single post | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| new | `**` | Post | Instantiates new post |
| create | `**` | String | Creates new post |
| show | `**` | Post | Shows single post |
| index | `**` | Relation of Posts | Show all posts |
| edit | `**` | Post | Edit post |
| update | `**` | String | Update post |
| user_name | user_id: integer | User | Get user who created the post |
| rate_post | `**` | Post | Rates a post |
| destroy | `**` | Boolean | Destroys a post |
| post_params | `**` | Hash | Requires parameters for Post |

### 2.5. Question

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| year | 9 | Int | Year of the question |  |
| number | 9 | Int | Number of the question |  |
| id | 13 | Int | Question ID |  |
| sucess | 33 | String | Success message |  |
| alternative | 39 | Array | Alternative |  |
| points | 58 | Array | Scored points |  |
| area | 68 | Relation of objects | Questions’ field|  |
| questions_file| 97 | File | Question archive |  |
| question | 129 | String | Question |  |
| enunciation | 129 | String | Question text |  |
| reference | 129 | String | Question reference |  |
| image | 129 | File | Question image |  |
| right_answer | 129 | Char | ight alternative for the question|  |
| letter | 129 | Char | Letter for the question alternative |  |
| description | 129 | String | Description of the question |  |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| index | `**` | Question | Displays the list of all questions |
| New | `**` | Question | Displays a new question|
| create | `**` | Question | Creates a new question |
| destroy | `**` | Question |Deletes a question |
| edit | `**` | Question | Question edition made by an admin |
| update | `**` | Question | Enables the update of a question |
| show | `**` | Question | Displays a question |
| answer | `**` | Question | Displays the page of the question answer |
| category | `**` | Question | Lists the questions’ categories |
| nature | `**` | Question | Lists nature-related question|
| humans | `**` | Question | Lists human-related questions |
| languages | `**` | Question | Lists language-related questions |
| math | `**` | Question | Lists math-related questions |
| recommened | `**` | Question | Lists the recommended questions |
| upload_questions | `**` | Question | Enables the upload of questions |
| upload_candidates_data | `**` | Question |Enables the upload of candidate date|
| next_question | `**` | Question | Summons the next question |
| question_params | `**` | Question | Enables certain parameters to save questions |

### 2.6. Exams

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| questions | 14 | String | Receives a question array |  |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| select_exam | `**` | Selects an exam | Redirects to a page for the selection of an exam |
| exams_statistics | `**` | Shows an exam’s statistics | Redirects to a page containing an exam’s statistics|
| answer_exam | `**` | Shows exam’s answer | Redirects to a page to answer an exam |
| exam_result | `**` | Exam result | Redirects to a page with the result of an exam |
| cancel_exam | `**` | Nullifies an exam | Redirects to a page for exam nullification |

### 2.7. Notification

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| notifications | 4 | Object | A user’s notifications and unread notifications | -- |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| Index | `**` | Relation of Notifications | Returns a user’s notifications |
| Read | `**` | Updates attributes | Updates unread notifications after user reads them |

### 2.8. Medal

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|  ------------ | ------ |
| missing_medals | 7 | Object | Medals a user doesn’t have | -- |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| index | `**` | Relation of Medals | Returns all medals a user does not have |

### 2.9. User

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|  ------------ | ------ |
| home_page | 7 | Boolean | True | -- |
| user | 8 | Object | A user | -- |
| users | 53 | Object | All system users | -- |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| new | `**` | User | Creates a User |
| edit | `**` | User | Find a user |
| destroy | `**` | String | Destroy user and gives a message |
| show | `**` | User | Find a user and show it |
| create | `**` | User | Creates a new user with specified params |
| update | `**` | User | Changes info about user and returns User changed |
| index | `**` | Users | A list of all Users in the system |
| ranking | `**` | Users | A list of all users by ranking |
| delete_profile_image | `**` | String | Deletes a profile image and gives message |
| user_params | `**` | Hash | Gives a info hash about a user | 

### 2.10. Session

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| user | 7 | Object | Receives a User | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| new | `**` | `**` | Set home_page as true. |
| create | `**` |  String | Verify informations of user to log in. |
| destroy| `**` | log_out or login_path | Log out. |

## 3. Helpers

### 3.1. Application

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
|page_title|4|String|A space.| ``  |
|base_title|5|String  |A tittle.  |'Enem Amigo'|

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
|full_title | page_title |String | Gives the page title.|

### 3.2. Battles

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| current_user | 22 | User | Current user | nil |
| battle | 26 | Battle | A Battle to process result | nil |
| player_1 | 29 | User | User corresponding to player 1 | nil |
| player_2 | 30 | User | User corresponding to player 2 | nil |
| player_1_comparison | 78 | Array | Array of answers check of player 1 | nil |
| player_2_comparison | 79 | Array | Array of answers check of player 1 | nil |
| @player_1_points | 83 | Integer | Points of player 1 | nil |
| @player_2_points | 84 | Integer | Points of player 2 | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| player_started? | battle: object | Boolean | Checks if player has started the battle |
| start_battle | battle: object | Battle | Starts battle |
| is_player_1? | battle: object | Boolean | Checks if player 1 is playing |
| process_result | `**` | Battle | Process result of a battle |
| verify_participation | `**` | String | Checks if the player already participated the battle |
| verify_all_played | `**` | String | Checks if the battle has been finished |
| verify_current_user_played | `**` | String | Checks who participated the battle |
| count_questions | `**` | Integer | Counts number of right answers of players 1 and 2 |
| process_time | battle: object | Battle | Process time of a battle |
| question_number | battle: object | Integer | Finds number of a question |

### 3.3. Exams

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| question | 5 | Question | A single question | nil |
| @math_questions | 16 | Question | Array of questions | nil |
| @humans_questions | 17 | Question | Array of questions | nil |
| @language_questions | 18 | Question | Array of questions | nil |
| @nature_questions | 19 | Question | Array of questions | nil |
| auxiliar_exam | 21 | Exam | Array of questions | nil |
| @exam | 30 | Exam | Single exam | nil |
| single_question | 35 | Question | Single exam | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| fill_user_answers | exam: object | Exam | Check user answers in an exam |
| push_questions_auxiliar | questions: relation of objects | Relation of questions | Take questions for an exam |
| push_questions | auxiliar_exam: object | Exam | Insert questions in an exam and returns it |

### 3.4. Medals

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| missing_medals | 6 | Array | Medals of user | nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| check_medals | `**` | Array | Check medals of user |
| achieved | medal: object | Boolean | Checks if user has achieved a medal |
| message | medal: object | String | Return instruction for a single medal |

### 3.5. Notifications

* __Variables__

| Name        | Line         | Type  | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| message | 4 | String | A message for a user | -- |
| notification | 6 | Object | A created notification | -- |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| new_battle_notification | Battle | Sends notification | Sends a notification to a player challenged to battle |
| battle_answer_notification | Battle, String | Notification | Sends a notification to player who challenged to check if the challenged accepted or not |
| first_notification | ** | Updates user’s notification | Gives welcome notification to user |  


### 3.6. Posts

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| @post | 4 | Post | A new post | Nil |


* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| new_post | `**` | post | Creates a new post |

### 3.7. Questions

* __Variables__

| Name        | Line         | Type  | Receives | Default Value | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| questions | 7 | Parser | Receives questions from JSON | -- |
| q | 9 | Object | Questions from Parser | -- |
| t | 27 | Object | Topics created for questions | -- |
| student_responses | 34 | String | Student’s responses for ENEM | -- |
| enem_feedback | 35 | String | Enem’s feedback for responses | -- |
| test_booklet_types | 36 | String |  | -- |
| test_booklet_types_array | 37 | Array | test_booklet_types scanned | -- | 
| language_choice | 38 | Integer | Language choice for ENEM | -- |
| student_hits | 40 | Integer | Student’s right answers | 0 |

* __Methods__

| Name        | Arguments         | Return Type  | Description | Measure Unit | Limits |
|:-------------:|:-------------:|:-------------:|:-------------:| ------------ | ------ |
| read_questions | Json_questions | Questions created | Creates questions based on JSON document that receives ENEM’s real questions, alternatives and answers |
| read_candidates_data | candidates_data: text, test_year:integer | Creates average information for system | This method is responsible for showing up basic information about real candidates, questions and answers |  

### 3.8. Sessions

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| session[:user_id] | 4 | Int | Current user’s ID | Nil |
| @current_user | 8 | Nil | Nil | Nil |
| user | 29 | User | User | Nil |

* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| log_in| user: Object| Session | Logs the user in the page |
| current_user | `**` | User | Returns the current user |
| logged_in? | `**` | Boolean | Verifies if the user is logged in |
| log_out | `**` | Nil | Logs the user out the page |
| authenticate_user | `**` | Page | User validation|
| uthenticate_admin | `**` | Page| Admin validation |
| verify_user_permission | `**` | Page | Verifies the user’s permission |
| check_alternatives_number | `**` | Page | Redirects the user to the last page visited |

### 3.9. Users

* __Variables__

| Name | Line | Type | Receives | Default Value | Measure Unit | Limits |
| ---- | ---- | ---- | -------- | ------------- | ------------ | ------ |
| ranking | 4 | Users | Current user’s ranking | Nil |
| @top10 | 5 | Users | Top 10 users | Nil |
| @user_level | 10 | Int | User’s level | Nil |


* __Methods__

| Name | Arguments | Return type | Description | Measure Unit | Limits |
| ---- | :-------: | ---- | ----------- | ------------ | ------ |
| top10| user: Object| Session | Displays the 10 users in the ranking |
| find_level | user_points: int | Int | Returns the current user’s level |
| update_user_leve | `**` | Int | Updates the user level |

## 4. Observations

* `**` implies that the method takes no argument
* `***` in measure unit implies that the variable is incremented once at a time
* Form helper don`t have variables and methods.