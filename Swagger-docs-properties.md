	# 몇 버전의 신텍스를 사용할지 설정해 줍니다.
	swagger: "2.0"
	info:
	  version: "0.0.1"
	  title: tistory test

	# swagger가 실행되고 있는  host를 설정해 줍니다.
	host: localhost:4000

	# url에서 사용할 basePath를 설정해 줍니다.
	basePath: /api/v1.0

	schemes:
	  # 프로토콜을 설정해 주는 곳인데, Production으로 사용시 http를 제거하는 것을 권장합니다.
	  - http
	  - https

	# 서버로 보낼 데이터의 Content-type을 설정해 줍니다.
	consumes:
	  - application/json

	# 클라이언트에게 전송할 데이터의 타입을 설정해 줍니다.
	produces:
	  - application/json	
	
	paths:
	  /user/{user_name}:
		post:
		  tags:
		  - "tag-for-user"
		  summary: "api-summary"
		  description: "swagger-example"
		  consumes:
		  - "application/x-www-form-urlencoded"

	- parameters에 대한 내용을 명세한 부분 입니다. 
	- 이 부분에서 작성하는 순서는 큰 의미가 없는것 같습니다.
	- in: path, header, body, query 저는 보통 네가지 형태를 주로 사용합니다.
	- name : 변수명이라고 생각하시면 됩니다. 위의 네가지 방식을 통해서 넘어오는 변수의 이름입니다.
	- type : 데이터 타입을 명시해 줍니다. string, boolean, integer, number, array ... 등 여러가지 데이터 타입이 있습니다.
      
      scheme $ref: 밑의 부분의 model 작성을 통해 참조하여 사용 가능합니다.

      parameters:
      - name: "user_name"
        in: "path"
        description: "spec for user_name"
        required: true
        type: "string"

      - name: "queryString-exam"
        in: "query"
        description: "offset for pagination"
        required: false
        type: "integer"

      - name: "header-exam"
        in: "header"
        required: true
        type: "string"

     - in: "body"
        name: "user"
        required: false
        schema:
          $ref: "#/definitions/user"

	# 요청이 들어왔을때 응답에 대한 명세를 표현합니다.
	# 각 응답 코드별 응답 메시지와 포멧을 설정해 줄 수 잇습니다.
		  responses:
			200:
			  description: "status code 200"
			  schema:
				$ref: "#/definitions/user"
			401:
			  description: "Authentication Error"
			  schema:
				$ref: "#/definitions/SuccessResponse"
			500:
			  description: "status code 500"
			  schema:
				$ref: "#/definitions/ErrorResponse" 


	# Response와 Request에 사용할 Modle을 정의해주는 부분 입니다.
	# Example 데이터도 삽입이 가능하며 Swagger-Inspecter를 통한 테스트 데이터로 사용됩니다.
	definitions:
	  user:
		type: "object"
		required:
		- "username"
		properties:
		  id:
			type: "integer"
			description: "The user ID."
		  username:
			type: "string"
			description: "The user name."
		example:
		  id: 0
		  username: "username"

	SuccessResponse:
		  properties:
			code:
			  type: integer
			status:
			  type: string
			message:
			  type: string

	 ErrorResponse:
		properties:
		  code:
			type: integer
		  status:
			type: string
		  message:
			type: string