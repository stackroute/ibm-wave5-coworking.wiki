#Data Model of Co-Working:

# user-service:
## User Registration:

1. User:
    {
      name:string
      email_Id:string
      contactNumber:string
      password:string
      address:string
      aadhar_no:string
     }

2. Space:
    {
      spaceId:int
      spaceName:string
      spaceImageUrl:string
      location:Location
      category:Category
      amenities:Amenities
      address:Address
      total_price:BigDecimal
     }

3. Address:
     {
       buildingNumber:string
       area:string
       city:string
       state:string
       country:string
       pincode:int
      }

4.Amenities:
   {
     Wifi: boolean
     house_Keeping : boolean
     powerBackup:boolean
     security:boolean (CCTV/Access Cards)
    }

5.Category:
    {
      categoryId:int
      categoryName:string
      price:BigDecimal
    }

6.Profile:
     {
       user: User
       space: Space
     }

7.User-authentication-service

     User:
       {
         id:int
         name:string
         role: string
         password: string
        }

8.Workspace-service
     Space:
       {
        spaceId:int
        spaceName:string
        spaceImageUrl:string
        category:Category
        location:Location amenities:Amenities
        address:Address
        total_price:BigDecimal
       }

     Category:
       {
        categoryId:int
        categoryName:string
        price: BigDecimal
        }

      Location:
      {
        latitude:double
        longitude:double
      }

      Amenities:
       {
       Wifi: boolean
       house_Keeping : boolean
       powerBackup:boolean
       security:boolean (CCTV/Access Cards)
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

9.Recommendation-service
         Space:
          {
            spaceId:int
            spaceName:string
            spaceImageUrl:string
            category:Category
            location:Location
            amenities:Amenities
            address:Address
            total_price:BigDecimal
            }

          Category:
           {
             categoryId:int
             categoryName:string
             space:Space
             price:BigDecimal
            }

           Location:
            {
              latitude:double<br>
              longitude:double
             }

            Amenities:
             {
               Wifi: boolean
               house_Keeping : boolean
               powerBackup:boolean
               security:boolean (CCTV/Access Cards)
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

10.Booking-service
             BookSpace:
             {
               booking_Id:int
               space:Space
               category:Category
               start_date:date
               end_date:date
               price:BigDecimal
              }

            Space:
             {
               spaceId:int
               spaceName:string
               spaceImageUrl:string
               category:Category
               location:Location
               amenities:Amenities
               address:Address
               total_price:BigDecimal
              }
            
             Category: 
              {
                categoryId:int
                categoryName:string
                price:BigDecimal
               }

             Location: 
              {
               latitude:double<br>
               longitude:double
              }

             Amenities:
             {
              Wifi: boolean
              house_Keeping : boolean
              powerBackup:boolean
              security:boolean (CCTV/Access Cards)
              }

            Address:
              {
               buildingNumber:string
               area:string
               city:string
               state:string
               country:string pincode:int
               }

