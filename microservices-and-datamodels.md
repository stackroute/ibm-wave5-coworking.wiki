# user-service:
## registration:
**User**
{<br>
name:string<br>
password:string<br>
email_Id:string<br>
contactNumber:string<br>
uid:string<br>
address:string<br>
}


## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Address:
{
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string<br>
pincode:int<br>
}

## Amenities:
{
wiFi: boolean<br>
AC: boolean<br>
houseKeeping : boolean<br>
cafeteria : boolean<br>
teaAndCoffee: boolean<br>
parking:boolean<br>
eventArea:boolean<br>
powerBackup:boolean<br>
supportAndMaintenance:boolean<br>
securedNetwork:boolean<br>
repographicFacility:boolean  (Copy, Scan & Print)<br>
ipPhones:boolean<br>
security:boolean  (CCTV/Access Cards)<br>
wellnessRoom:boolean<br>
}

## Space:
{
spaceId:int<br>
spaceName:string<br>
spaceLocation:string<br>
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
totalPrice:double<br>
}

## Profile:
{
user: User<br>
category: Category<br>
}



# User-authentication
## User:
{
email_id:string<br>
password: string<br>
role: string<br>
}


# Workspace-service
## Category:
{
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Space:
{
spaceId:int<br>
spaceName:string<br>
spaceLocation:string<br>
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
}

## Amenities:


## Address:
{
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string<br>
pincode:int<br>
}

## Location:
{
locationId:int<br>
locationName:string<br>
space:Space<br>
}


# Recommendation-service
## Category:
{
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Space:
{
spaceId:int<br>
spaceName:string<br>
spaceLocation:string<br>
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
}

## Amenities:
{
}


## Address:
{
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string<br>
pincode:int<br>
}

## Location:
{
locationId:int<br>
locationName:string<br>
space:Space<br>
}


# Booking-service

## BookSpace:
{
booking_Id:int<br>
space:Space<br>
}

## Space:
{
spaceId:int<br>
spaceName:string<br>
spaceLocation:string<br>
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
}

## Amenities:
{
}

## Address:
{
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string
pincode:int<br>
}



