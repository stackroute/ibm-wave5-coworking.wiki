#Data Model of Co-Working:

# user-service:
## 1. User Registration:
 
           User:
             {
               name:string
               email_Id:string
               contactNumber:string
               password:string
               address:string
               aadhar_no:string
               
                     Space:
                       {
                         spaceId:int
                         spaceName:string
                         spaceImageUrl:string
                         total_price:BigDecimal
                       
                             Location:
                               {
                                 latitude:double
                                 longitude:double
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
          
                                 Amenities:
                                  {
                                     wifi: boolean
                                     house_Keeping : boolean
                                     powerBackup:boolean
                                     security:boolean (CCTV/Access Cards)
                                   }

                                 Category:
                                   {
                                    categoryId:int
                                    categoryName:string
                                    price:BigDecimal
                                    }
                   }

### User-Profile

             Profile:
                 {
                  user: User
                  space: Space
                  }


# 2. User-authentication-service

                User:
                 {
                  id:int
                  name:string
                  role: string
                  password: string
                   }


               