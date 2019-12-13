## Game schema.
### `Root`
|Attribute|Type|Mandatory|Comment|
|---------|----|---------|-------|
|`teams`|`Team[]`|✔️|Array holding teams.|
|`rounds`|`Round[]`|✔️|Array holding rounds.|

### `Team`
|Attribute|Type|Mandatory|Comment|
|---------|----|---------|-------|
|`name`|`string`|✔️|Name of the team. Displayed also to the players.|

### `Round`
|Attribute|Type|Mandatory|Comment|
|---------|----|---------|-------|
|`categories`|`Category[]`|✔️|All the categories in given round.|

### `Category`
|Attribute|Type|Mandatory|Comment|
|---------|----|---------|-------|
|`name`|`string`|✔️|Name of the given category. Displayed also to the players.|
|`questions`|`Question[]`|✔️|All the questions in given category.|

### `Question`
|Attribute|Type|Mandatory|Comment|
|---------|----|---------|-------|
|`amount`|`integer`|❌|Amount of the question. Mostly filled, but not mandatory, as in the final round the price of the question is not set.|
|`question`|`string`|✔️|The hint of the question, that is displayed to the players.|
|`answer`|`string`|✔️|Answer to the question. Displayed only to the host.|
|`pictureUri`|`string`|❌|Title of the file of the picture file shown as the hint to the question.|
|`soundUri`|`string`|❌|Title of the file of the sound file played as the hint to the question.|
|`silver`|`true`\|`false`|❌|If true, the question is daily double.|