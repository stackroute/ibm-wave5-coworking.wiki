#Data Model of Co-Working:

# user-service:
## 1. User Registration:
 
           User:
             {
               name:string
               emailId:string
               contactNumber:string/int
               password:string
               address:string
               uid:int
               
                     Space:
                       {
                         spaceId:int
                         spaceName:string
                         spaceImageUrl:string
                         price:BigDecimal
                       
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
                                    }
                   }

### User-Profile

             Profile:
                 {
                  user: User
                  space: Space
                  }


# 2. User-authentication-service(login-service)

                User:
                 {
                  uid:int
                  name:string
                  role: string
                  password: string
                   }


# 3. Workspace-service
                
                Space:
                   {
                   spaceId:int
                   spaceName:string
                   spaceImageUrl:string
                   total_price:BigDecimal
                  
                       category:
                        {
                         categoryId:int
                         categoryName:string
                         price: BigDecimal                                                 
                        }
                    
                       location:
                        {
                         latitude:double
                         longitude:double          
                         } 

                      amenities:
                        {  
                          Wifi: boolean
                          house_Keeping : boolean
                          powerBackup:boolean
                          security:boolean (CCTV/Access Cards)
                         }
                     
                       address:
                        {
                          buildingNumber: string
                          area:string
                          city:string
                          state:string
                          country:string
                          pincode: 560095                   
                         }

                     }

# 4. Recommendation-service
   
         Space:
          {
            spaceId:int
            spaceName:string
            spaceImageUrl:stringt
            total_price:BigDecimal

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
            
 
             }

# 5. Booking-service:
            
            BookSpace:
               {
                    booking_Id:int
                    start_date:date
                    end_date:date
                    price:BigDecimal
                   
                       Space:
                         {
                          spaceId:int
                          spaceName:string
                          spaceImageUrl:string
                          total_price:BigDecimal

                              Category: 
                                 {
                                   categoryId:int
                                   categoryName:string
                                   price:BigDecimal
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
                                      country:string pincode:int
                                     }
 
                  }  


               