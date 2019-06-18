# user-service:
## registration:
### User
{<br>
name:string<br>
password:string<br>
email_Id:string<br>
contactNumber:string<br>
uid:string<br>
address:string<br>
}


### Category:
{<br>
categoryId:int
categoryName:string
space:Space<br>
}

### Address:
{
buildingNumber:string
area:string
city:string
state:string
country:string
pincode:int
}


### Amenities:
{
}

### Space:
{
spaceId:int
spaceName:string
spaceLocation:string
status:boolean
amenities:Amenities
address:Address
totalPrice:double
}

### Profile:
{
user: User
category: Category
}



## # user-authentication
User:
{
email_id:string
password: string
role: string
}


## # workspace-service
Category:
{
categoryId:int
categoryName:string
space:Space
}

Space:
{
spaceId:int
spaceName:string
spaceLocation:string
status:boolean
amenities:Amenities
address:Address
}

## Amenities:


## Address:
{
buildingNumber:string
area:string
city:string
state:string
country:string
pincode:int
}

## Location:
{
locationId:int
locationName:string
space:Space
}


## # recommendation-service
Category:
{
categoryId:int
categoryName:string
space:Space
}

## Space:
{
spaceId:int
spaceName:string
spaceLocation:string
status:boolean
amenities:Amenities
address:Address
}

Amenities:
{
}


Address:
{
buildingNumber:string
area:string
city:string
state:string
country:string
pincode:int
}

Location:
{
locationId:int
locationName:string
space:Space
}


# booking-service
{
BookSpace:
booking_Id:int
space:Space
}

Space:
{
spaceId:int
spaceName:string
spaceLocation:string
status:boolean
amenities:Amenities
address:Address
}

Amenities:
{
}

Address:
{
buildingNumber:string
area:string
city:string
state:string
country:string
pincode:int
}



