# Login page

### 학생, 관리자 가입 이메일 여부 조회

`GET /api/email` 

**query parameter**

```markdown
status=user or admin
```

**response body**

```markdown
{
	id : Long 
	isUser : Boolean
}

```

- 관리자가 **이메일은 있으나** isActive가 없으면 id를 -1로 리턴
- 학생 및 관리자 이메일 정보가 없으면 id를 -1로 리턴

# Register page

### 학생 회원가입

`POST /api/user/signup` 

**request body**

```markdown
{
	name : String,
	studentNumber : String,
	email : String,
	phone : String 
}
```

**response body**

```markdown
{
	userId : Long
}
```

- 수강 가능 리스트에 유저 정보가 있으면 DB에 저장 후 해당 User id 리턴
- 유저 정보가 없으면 id -1로 리턴

### 관리자 회원가입

`POST /api/admin/signup` 

**request body**

```markdown
{
	name : String,
	email : String,
	department : String 
}
```

**response body**

```markdown
{
	adminId : Long
}
```

- isActive false 상태로 Admin 저장
- 저장이 제대로 되지 않았을 경우 -1 리턴

# SelfCheck page

### 유저정보, 과목정보, 개설학기 가져오기

`GET /api/user/info` 

**request body**

```markdown
{
	userId : Long 
}
```

**response body**

```markdown
{
	userId : Long,
	name : String,
	majorName : String,
	semester : String,
	email : String,
	phone : String,
	result : int,
	lectures : String[],
	lectureSemesters : String[],
	takenStatus : String  
}

```

- Self Check 페이지를 구성하는 데이터들을 가지고 오는 API
- 에러발생시 Error500

### 유저정보 저장하기

`POST /api/user/save` 

**request body**

```markdown
{
	userId : Long,
	takenStatus : String  
	takenSemester : String
}
```

**response body** 

```markdown
{
	userId : Long,
	result : Integer, 
}

```

- 미이수 0, 이수 1, 병수 2
- takenSemester 예시 : 2022-1학기,2022-1학기,2021-1학기,2021-2학기
- result- 가능/불가능인지를

# My page

`GET /api/user/info`  호출 

# Admin page

### ReferenceUser 엑셀 Import

`POST /admin/user/upload` 

**request body**

```markdown
{
	file : Multifile
}
```

**response body** 

```markdown
{}
```

### Lecture 엑셀 Import

`POST /admin/lecture/upload` 

**request body**

```markdown
{
	file : Multifile
}
```

**response body** 

```markdown
{}
```

### Major 엑셀 Import

`POST /admin/user/major` 

**request body**

```markdown
{
	file : Multifile
}
```

**response body** 

```markdown
{}
```

### Admin 페이지 Lecture 추가

`GET /admin/lectures`

**response body** 

```markdown
{
	lectureName : String,
	lecturePosition : int
}
```

### Admin 필터링한 User데이터 불러오기

`POST /admin/users`

**request body**

```markdown
{
	lectures : int[],
	semesters : String[],
	takePossible : int,
	searchWord : String
}
```

**response body** 

```markdown
{
	studentNumber : String,
	name : String,
	semester : String,
	majorName : String,
	result : int,
	takeStatus : String 
}
```

### 관리자 목록조회

`GET /admin/list`

**query parameter**

```markdown
active=true or false 
```

**response body** 

```markdown
{
	name : String,
	adminEmail : String,
	department : String
}
```

- isActive가 false인 Admin 데이터들을 불러온다.  → 관리자 승인을 위함
- isActive가 false인 Admin 데이터들을 불러온다.  → 관리자 목록 조회를 위함

### 관리자 승인

`POST /admin/accept`

**request body**

```markdown
{
	adminId : int
}
```

**response body** 

```markdown
{
	{
	name : String,
	adminEmail : String,
	department : String
	}[]
}
```

- 관리자를 승인해주면, 해당관리자는 리스트에서 없어지고 새로운 관리자 리스트가 나와야하므로 관리자리스트를 반환해준다.

### 엑셀 export 기능

`GET /admin/export`

**response body** 

```markdown
file
```

- 현재 관리자페이지에서 필터된 데이터들을 엑셀 파일로 보내준다.