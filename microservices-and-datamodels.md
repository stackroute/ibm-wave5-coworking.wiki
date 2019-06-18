# user-service:
registration:
User
name:string
password:string
email_Id:string
contactNumber:string
uid:string
address:string


Category:
categoryId:int
categoryName:string
space:Space


Address:
buildingNumber:string
area:string
city:string
state:string
country:string
pincode:int


Amenities:


Space:
spaceId:int
spaceName:string
spaceLocation:string
status:boolean
amenities:Amenities
address:Address


profile:
user:User
category:Category



# user-authentication
User:
email_id:string
password:string
role:string

