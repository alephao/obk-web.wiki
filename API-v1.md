#### User sign up
```
ENDPOINT
POST /api/v1/users/signup

REQUEST
	first_name: string
	last_name: string
	email: string
	password: string
	contact_number: string
	gender: string (M, F or O)
	dob: string (yyyy-MM-dd)
	wwccn: string	
	receive_newsletter: bool

RESPONSE
	success: bool
	error?: string
```
#### User get profile
```
ENDPOINT
POST /api/v1/users/profile

RESPONSE
	success: bool
	user?:
		first_name: string
		last_name: string
		email: string
		contact_number: string
		gender: string (M, F or O)
		dob: string (yyyy-MM-dd)
		wwccn: string	
		receive_newsletter: bool
	error?: string
```

#### User update profile
```
ENDPOINT
POST /api/v1/users/update

REQUEST
	email: string
	contact_number: string
	wwccn: string
	receive_newsletter: bool

RESPONSE
	success: bool
	error?: string
```

#### User join event
```
ENDPOINT
POST /api/v1/users/join_event

REQUEST
	event_id: string

RESPONSE
	success: bool
	error?: string
```

#### Event new
```
ENDPOINT
POST /api/v1/events/new

REQUEST
	title: string
	description: string
	start_date: string (yyyy-MM-dd HH:mm)
	end_date: string (yyyy-MM-dd HH:mm)

RESPONSE
	success: bool
	error?: string
```

#### Event list
```
ENDPOINT
POST /api/v1/events/

REQUEST
	title: string
	description: string
	start_date: string (yyyy-MM-dd HH:mm)
	end_date: string (yyyy-MM-dd HH:mm)

RESPONSE
	success: bool
	error?: string
```