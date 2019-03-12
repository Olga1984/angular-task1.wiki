# Routes structure
## Get popular documents
**Route**:/api/documents/popular                                       
**ExampleRoute**: http://localhost:3000/api/documents/popular                 
**Method**: GET  
**Response**: [
  {                                                       
    "id": 6,                                                        
    "popular": 10,                                                       
    "category": "News",
    "headline": "Journals happend",                                                       
    "text": "Lorem icommodo."                                                       
  }                                                         
]                                                       
  
## Get search results
**Route**: /api/search?category={changedParam}&_page={canged}&_limit={changed}
**ExampleRoute**:  http://localhost:3000/api/search?category=Taxes&_page=1&_limit=8                         
or Taxes, Topics, Journals  
**Method**: GET  
**Response**: [
  {                                                       
    "id": 21,                                                                                
    "popular": 2,                                                                                              
    "category": "Taxes",                                                       
    "headline": "Taxes happend",                                                       
    "text": "Lorem ipsum neque commodo."                                                       
  }                                                       
]                                                       