Ik heb een UML Diagram gemaakt voor de opdrachtgever Hand-Footprint. De sitemap toont aan dat er drie pagina's komen (kan veranderen):

De homepagina zal gewoon een introductie zijn.
De overzicht pagina zal de score en andere dingen van het bedrijf laten zien.
De enquete zal de enquete pagina zijn en die laad de sdg's in waarop je kan klikken en dus opslaan.

![image](https://github.com/yassirog/server-side-rendering-uml-diagram/assets/144006281/5ad66189-07a1-4700-b8db-0bfbeee02d0d)

                                        ┌────────────────────────────────────────────────┐
                                        │                                                │
                                        │                                                │
                                        │                 Homepagina                     │
                                        │                                                │
                                        │            ROUTE: /                            │
                                        │            GET: SDG's en andere elementen      │
                                        │                 laten zien                     │
                                        │                                                │
                                        │                                                │
                                        │                                                │
                                        │                                                │
                                        │                                                │
                                        │                                                │
                                        │                                                │
                                        │                                                │
                                        └────────────────────────┬───────────────────────┘
                                                                 │                        
                                                                 │                        
                                                                 │                        
                                                                 │                        
                                                                 │                        
                                                                 │                        
                                                                 │                        
                                                                 │                        
                                                                 │                        
                               ┌─────────────────────────────────┘                        
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
     ┌─────────────────────────┴─────────────────────────┐                                
     │                                                   │                                
     │                                                   │                                
     │                   Overzichtpagina                 │                                
     │                                                   │                                
     │               ROUTE: /overzicht                   │                                
     │               GET: Alle gegevens inladen          │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     │                                                   │                                
     └─────────────────────────┬─────────────────────────┘                                
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
                               │                                                          
    ┌──────────────────────────┴──────────────────────────┐                               
    │                                                     │                               
    │                                                     │                               
    │                     Enquete                         │                               
    │                                                     │                               
    │                 ROUTE: /enquete                     │                               
    │                 GET: Alle sdg's inladen en andere   │                               
    │                      gegevens.                      │                               
    │                                                     │                               
    │                                                     │                               
    │                                                     │                               
    │                                                     │                               
    │                                                     │                               
    │                                                     │                               
    └─────────────────────────────────────────────────────┘   

![image](https://github.com/yassirog/server-side-rendering-uml-diagram/assets/144006281/29b9b308-3641-422b-b5da-ac47b3dc128c)