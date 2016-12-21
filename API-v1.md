#### Volunteer sign up
```
ENDPOINT
POST /api/v1/volunteers/signup

REQUEST
	first_name: string
	last_name: string
	email: string
	password: string
	mobile_number: string
	landline_number: string #not mandatory
	gender: string (M, F or O)
	dob: string (yyyy-MM-dd)
	wwccn: string # this is mandatory only if the volunteer age >= 18 years old
	sub_newsletter: bool

RESPONSE
	success: bool
	error?: string
```
#### Volunteer get profile
```
ENDPOINT
POST /api/v1/volunteers/profile

RESPONSE
	success: bool
	volunteer?:
		first_name: string
	        last_name: string
	        email: string
	        password: string
	        mobile_number: string
	        landline_number: string
	        gender: string (M, F or O)
	        dob: string
	        wwccn: string
	        sub_newsletter: bool

	error?: string
```

#### Volunteer update profile
```
ENDPOINT
POST /api/v1/volunteers/update

REQUEST
	email: string
	mobile_number: string
        landline_number: string
	wwccn: string
	sub_newsletter: bool

RESPONSE
	success: bool
	error?: string
```

#### Volunteer join event
```
ENDPOINT
POST /api/v1/events/:id/join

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