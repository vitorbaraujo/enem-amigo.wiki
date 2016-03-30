Summary:

* [1. Comment](#1-comment)

## 1. Comment
### Model

* Methods

| Name        | Arguments         | Return Type  | Description |
|:-------------:|:-------------:|:-------------:|:-------------:|
|count_comment_rates|  |Integer| Count user ratings of comments.|

* Variables

| Name        | Line         | Type  | Receives |
|:-------------:|:-------------:|:-------------:|:-------------:|
|user_ratings|2|Array|User ratings of comments.|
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