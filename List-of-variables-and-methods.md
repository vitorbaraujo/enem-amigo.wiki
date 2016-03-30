Summary:

* [1. Comment](#1-comment)
* [2. Candidate](#2-candidate)
* [3. Topic](#3-topic)

## 1. Comment
### Model

* Methods

| Name        | Arguments         | Return Type  | Description |
|:-------------:|:-------------:|:-------------:|:-------------:|
|count_comment_rates|  |Integer| Count user ratings of comments.|

* Variables

| Name        | Line         | Type  | Receives |
|:-------------:|:-------------:|:-------------:|:-------------:|
|user_ratings|2|Text|User ratings of comments.|
|content|3|Text|Content of comments.|

### Controller

* Methods

| Name        | Arguments         | Return Type  | Description |
|:-------------:|:-------------:|:-------------:|:-------------:|
|new|  |Comment|Initialize comment.|
|create |  |Comment |Create comment, ensure id of current user and relate post, topic and comment created.|
|edit|  |Comment|Find comment that user wants to edit.|
|update|  |Comment|Update attributes of comment that user wants to edit, in case of sucess gives a message otherwise returns to edit of comment and post.|
|rate_comment|  |Comment  |Rate comment, in case of sucess save comment otherwise reload page. |
|destroy|  |String  |Destroy comment and gives a message. |
|show|  |Comment    |Find and show comment.   |
|comment_params|    | Hash   | Require params of comment. |

* Variables

| Name        | Line         | Type  | Receives |
|:-------------:|:-------------:|:-------------:|:-------------:|
|comment|38|Comment|A comment.|

## 2. Candidate
### Model

* Variables

| Name        | Line         | Type  | Receives |
|:-------------:|:-------------:|:-------------:|:-------------:|
|general_average|2|Decimal|General average of candidate.|

## 3. Topic
### Model

* Variables

| Name        | Line         | Type  | Receives |
|:-------------:|:-------------:|:-------------:|:-------------:|
|name|2|Strings|Name of topic.|
|question_id||Integer|ID of topic’s question.|
|description|3|Text|Description of topic.|

### Controller

* Methods

| Name        | Arguments         | Return Type  | Description |
|:-------------:|:-------------:|:-------------:|:-------------:|
|new|  |Topic  |Initialize topic|
|create|  |Topic |Create topic, in case of sucess gives a mesage. |
|show|  |Topic  | Show topic. |
|index|  |Topics  | List of all topics |
|topic_params|  |Hash |Require params of topic |

* Variables

| Name        | Line         | Type  | Receives |
|:-------------:|:-------------:|:-------------:|:-------------:|
|topic|10 | Topic | A topic.|
|topics|27 |Topic | All topics.|
