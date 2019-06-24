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
spaceImageUrl:string<br>
location:Location<br>
category:Category<br>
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
house_Keeping : boolean<br>
powerBackup:boolean<br>
security:boolean  (CCTV/Access Cards)<br>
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
spaceImageUrl:string<br>
category:Category<br>
location:Location
amenities:Amenities<br>
address:Address<br>
total_price:BigDecimal<br>
}

## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
price: BigDecimal
}

## Location:
{<br>
latitude:double<br>
longitude:double<br>
}


## Amenities:
{<br>
Wifi: boolean<br>
house_Keeping : boolean<br>
powerBackup:boolean<br>
security:boolean  (CCTV/Access Cards)<br>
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
spaceImageUrl:string<br>
category:Category<br>
location:Location<br>
amenities:Amenities<br>
address:Address<br>
total_price:BigDecimal<br>
}

## Category:
{<br>
categoryId:int<br>
categoryName:string<br>
space:Space<br>
price:BigDecimal<br>
}

## Location:
{
latitude:double
longitude:double
}


## Amenities:
{<br>
Wifi: boolean<br>
house_Keeping : boolean<br>
powerBackup:boolean<br>
security:boolean  (CCTV/Access Cards)<br>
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
spaceImageUrl:string<br>
category:Category<br>
location:Location<br>
amenities:Amenities<br>
address:Address<br>
total_price:BigDecimal<br>
}

Category:
{<br>
categoryId:int<br>
categoryName:string<br>
price:BigDecimal<br>
}

Location:
{

latitude:double
longitude:double
}

## Amenities:
{<br>
Wifi: boolean<br>
house_Keeping : boolean<br>
powerBackup:boolean<br>
security:boolean  (CCTV/Access Cards)<br>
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



