# user-service:
User Registration:
### **User**
{<br>
name:string<br>
password:string<br>
email_Id:string<br>
contactNumber:string<br>
aadhar_no:string<br>
address:Address<br>
}

## Address:
{<br>
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string<br>
pincode:int<br>
}

## Amenities:
{<br>
Wifi: boolean<br>
air_Conditioner: boolean<br>
house_Keeping : boolean<br>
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
{<br>
spaceId:int<br>
spaceName:string<br>
location:Location
category:Category
amenities:Amenities<br>
address:Address<br>
price:BigDecimal<br>
}

## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
}

## Profile:
{<br>
user: User<br>
category: Category<br>
}



# User-authentication
## User:
{<br>
email_id:string<br>
password: string<br>
role: string<br>
}


# Workspace-service
## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
location:Location
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
price:BigDecimal<br>
}

## Amenities:
{<br>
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


## Address:
{<br>
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string<br>
pincode:int<br>
}

## Location:
{
latitude:double
longitude:double
}



# Recommendation-service
## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
location:Location
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
price:BigDecimal<br>
}

## Amenities:
{<br>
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


## Address:
{<br>
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string<br>
pincode:int<br>
}

## Location:
{
latitude:double
longitude:double
}



# Booking-service

## BookSpace:
{<br>
booking_Id:int<br>
space:Space<br>
start_date:date<br>
end_date:date<br>
price:double<br>
}

## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
spaceLocation:string<br>
status:boolean<br>
amenities:Amenities<br>
address:Address<br>
}

Category:
{<br>
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Amenities:
{<br>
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

Location:

{
latitude:double
longitude:double
}


## Address:
{<br>
buildingNumber:string<br>
area:string<br>
city:string<br>
state:string<br>
country:string
pincode:int<br>
}

# Location:
{
latitude:double
longitude:double
}



