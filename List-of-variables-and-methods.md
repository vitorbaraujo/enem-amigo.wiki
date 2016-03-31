This page contains the variables and methods of the project

[1. Models](#1-models)
* [1.1. Comment](#11-comment)
* [1.2. Candidate](#12-candidate)
* [1.3. Topic](#13-topic)


[2. Controllers](#2-controllers)

* [2.1. Comment](#21-comment)
* [2.2. Topic](#22-topic)

[3. Helpers](#3-helpers)

[4. Observations](#4-observations)

## 1. Models
### 1.1. Comment

* __Methods__

| Name | Arguments | Return type | Description |
| ---- | :-------: | ---- | ----------- |
| count_comment_rates | `**` | Integer | Count user ratings of comments |

* __Variables__

| Name | Line | Type | Receives | Default Value |
| ---- | ---- | ---- | -------- | ------------- |
| user_ratings | 2 | Text | User ratings of comments | |
| content | 3 | Text | Content of comments | |

### 1.2. Candidate

* __Variables__

| Name | Line | Type | Receives | Default Value |
| ---- | ---- | ---- | -------- | ------------- |
| general_average | 2 | Decimal | General average of candidate | |

### 1.3. Topic

* __Variables__

| Name | Line | Type | Receives | Default Value |
| ---- | ---- | ---- | -------- | ------------- |
| name | 2 | Strings | Name of topic | |
| question_id |  | Integer | ID of topic’s question | |
| description | 3 | Text | Description of topic | |


## 2. Controllers
### 2.1. Comment

* __Methods__

| Name | Arguments | Return type | Description |
| ---- | :-------: | ---- | ----------- |
| new | `**` | Comment | Initialize comment |
| create | `**` | Comment | Create comment, ensure id of current user and relate post, topic and comment created |
| edit | `**` | Comment | Find comment that user wants to edit |
| update | `**` | Comment | Update attributes of comment that user wants to edit, in case of sucess gives a message otherwise returns to edit of comment and post |
| rate_comment | `**` | Comment | Rate comment, in case of sucess save comment otherwise reload page |
| destroy | `**` | String | Destroy comment and gives a message |
| show | `**` | Comment | Find and show comment |
| comment_params | `**` | Hash | Require params of comment |

* __Variables__

| Name | Line | Type | Receives | Default Value |
| ---- | ---- | ---- | -------- | ------------- |
| comment | 38 | Comment | A comment | |

### 2.2. Topic

* __Methods__

| Name | Arguments | Return type | Description |
| ---- | :-------: | ---- | ----------- |
| new | `**` | Topic | Initialize topic |
| create | `**` | Topic | Create topic, in case of sucess gives a mesage |
| show | `**` | Topic | Show topic |
| index | `**` | Topics | List of all topics |
| topic_params | `**` | Hash | Require params of topic |

* __Variables__

| Name | Line | Type | Receives | Default Value |
| ---- | ---- | ---- | -------- | ------------- |
| topic | 10 | Topic | A topic | |
| topics | 27 |Topic | All topics | |


## 3. Helpers
* nothing to do

## 4. Observations

* `**` implies that the method takes no argument