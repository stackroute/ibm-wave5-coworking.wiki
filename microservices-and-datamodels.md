# user-service:
User Registration:
### **User**
{<br>
name:string<br>
email_Id:string<br>
contactNumber:string<br>
password:string<br>
address:string<br>
aadhar_no:string<br>
}

## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
location:Location
category:Category
amenities:Amenities<br>
address:Address<br>
total_price:BigDecimal<br>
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


## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
price:BigDecimal<br>
}

## Profile:
{<br>
user:User<br>
space:Space<br>
}

# User-authentication-service
## User:
{<br>
id:int<br>
name:string<br>
role: string<br>
password: string<br>
}


# Workspace-service
## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
category:Category<br>
location:Location
amenities:Amenities<br>
address:Address<br>
price:BigDecimal<br>
}

## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
}

## Location:
{
latitude:double
longitude:double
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


# Recommendation-service

## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
category:Category<br>
location:Location<br>
amenities:Amenities<br>
address:Address<br>
price:BigDecimal<br>
}

## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
space:Space<br>
}

## Location:
{
latitude:double
longitude:double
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


# Booking-service

## BookSpace:
{<br>
booking_Id:int<br>
space:Space<br>
category:Category<br>
start_date:date<br>
end_date:date<br>
price:BigDecimal<br>
}

## Space:
{<br>
spaceId:int<br>
spaceName:string<br>
category:Category<br>
location:Location<br>
amenities:Amenities<br>
address:Address<br>
}

Category:
{<br>
categoryId:int<br>
categoryName:string<br>
}

Location:
{
latitude:double
longitude:double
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
country:string
pincode:int<br>
}



