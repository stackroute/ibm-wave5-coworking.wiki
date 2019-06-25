# User-service                      
### User Registration:
                           User:
                             {
                              name:string
                              email_Id:string
                              contactNumber:string
                              password:string
                              address:string
                              aadhar_no:string
                               }

                          Space:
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


                          ## Address:
                               {
                                 buildingNumber:string
                                 area:string
                                 city:string
                                 state:string
                                 country:string
                                 pincode:int
                                 }

                          ## Amenities:
                             {
                              Wifi: boolean
                              house_Keeping : boolean
                              powerBackup:boolean
                              security:boolean  (CCTV/Access Cards)
                              }


                      ## Category:
                              {
                               categoryId:int
                               categoryName:string
                               price: BigDecimal
                               }

### User-Profile:

             Profile:
                 {
                  user: User
                  space : Space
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
                   totalprice:BigDecimal
                  
                       category:
                        {
                         categoryId:int
                         categoryName:string
                         price:BigDecimal                                             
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
            totalprice:BigDecimal

                     Category:
                      {
                       categoryId:int
                       categoryName:string
                       price:BigDecimal
                       space: Space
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
                          totalprice:BigDecimal
                              Category: 
                                 {
                                   categoryId:int
                                   categoryName:string
                                   price:BigDecimal
                                 },
                                   Address:
                                    {
                                      buildingNumber:string
                                      area:string
                                      city:string
                                      state:string
                                      country:string pincode:int
                                     },
                                 Location: 
                                   {
                                    latitude:double
                                    longitude:double
                                   },             
                                  Amenities:
                                    {
                                     Wifi: boolean
                                     house_Keeping : boolean
                                     powerBackup:boolean
                                     security:boolean (CCTV/Access Cards)
                                    }

 
                  }  


               