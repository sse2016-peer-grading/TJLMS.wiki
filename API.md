#### POST `/user/login`

request
```json
{
	"username": string,
	"password": string
}
```


#### POST `/assignment/<string:assignment_id>/<string:problem_id>`

```json
{
	"answers":[
		{
			"question_id": string,
			"text": string
			}
	]
}
```

#### POST `/manage/user/create`

```json
{
	"username": string,
	"password": string,
	"role": "student"|"ta"|"admin"
}
```

#### POST `/manage/create/assignment`

```json
{
	"name": string,
	"begin_at": "2017-01-01T01:34:46",
	"end_at": "2017-01-02T01:34:46",
	"visible": bool
}
```

#### POST `/manage/create/problem/<string:assignment_id>`

```json
{
	"order": int,
	"ptext": string,
	"qtexts": [string]
}
```

#### POST `/assignment/<string:assignment_id>/<string:problem_id>`

```json
{
	"answers":[
		{
			"question_id": string,
			"text": string
			}
	]
}
```