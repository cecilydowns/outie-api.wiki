#### User
	Id
	Name
	Email
	(has many photos)

#### Photos (belong to user)
	Id
	Url
	UsedId
	Timestamp

#### Feed_Item
	id
	rating_id
	photo_id

#### Rating (Many to Many)
	Weather hour
	Date
	userId

#### Weather Hour
	- hour
	- temp
	- humidity

#### Weather Day
	- day
	- high
	- low
	- humidity
