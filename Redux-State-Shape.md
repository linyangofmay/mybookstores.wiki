##  OnlyBooks Redux State Shape Store -{
       session:{ firstName, lastName, email, username, password }
         
       allBookstores:{
   
         bookstores:{

                  [{name, email, phone, address, city, state, country, lat, lng, description, previewImg}]
             },
    
         bookstore:{ spotData,  Images:[{imagesData}], Owner:{OwnerData} }

       }

       BookstoreReviews:{
          Reviews:{reviewData,  User:{userData}, Images:[imagesData]}
       }
## } 