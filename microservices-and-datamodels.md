                   # user-service:
                    User Registration:
                      ### **User**
                             {
                              name:string<br>
                              email_Id:string<br>
                              contactNumber:string<br>
                              password:string<br>
                              address:string<br>
                              aadhar_no:string<br>
                               }

                     ## Space:
                          {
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
                              Wifi: boolean<br>
                              house_Keeping : boolean<br>
                              powerBackup:boolean<br>
                              security:boolean  (CCTV/Access Cards)<br>
                              }


                      ## Category:
                              {
                               categoryId:int
                               categoryName:string
                               price: BigDecimal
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


               