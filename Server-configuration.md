## Get popular documents
**Route**:/api/documents/popular                                                              

will return 8 most popular documents

ExampleRoute: http://localhost:3000/api/documents/popular                                                
                                                                                                                                                                                         Method: GET                                                               

Response: [                                                      
 
{                                                                                                
      "id": 1,
      "filterId": 2,                                                              
      "popular": 1,                                                              
      "headline": "Topics happend",                                                              
      "text": "Hello ipsum dolor sit news, consectet vel tortor aliquam eleifend. Sed non velit rhoncus quam volutpat gravida tincidunt nec lis neque commodo."                                                               
},                                                              
]                                                              
## Get filters                                                              
will return necessary group of filters                                                              

**Route**:/api/filters?group=advertisment                                                                
**Route**:/api/filters?group=science                                                              
Method: GET                                                        

Response:                                                           
  {                                                           
    "group": "science",                                                           
    "values": [                                                           
      {                                                                              
        "id": 4,                                                           
        "name": "World"                                                           
      },                                                           
      {                                                           
        "id": 5,                                                           
        "name": "Tech"                                                           
      },                                                                            
      {                                                                              
        "id": 6,                                                                             
        "name": "Finance"                                                                       
      }]}                                                                                             
]                                                                                    

## Get search results                                                           
will return you search data (query is keys independent -> NEWS news News)

**Route**:/api/documents?search=Jou                                                                      
**Route**:/api/documents?search=news&filterId=3                                                          
Method: GET                                                                                 

Response: [                                                               
{                                                                                       
    "id": 5,                                                                                  
    "filterId": 3,                                                                                  
    "popular": 2,                                                                                  
    "headline": "Journals happend",                                                                                  
    "text": "Lorem Hello ipsum dolor sit News, consect icies ipsum vel tortor aliquam eleifend. Sed non velit rhoncus quam volunisi. Duis maximus libero dictum mi vulputate, in iaculis neque commodo."                  
  },                                                                                  
 ]                                                                                  
                                                       