### Functional Component Hierarchy
* Root
  - NavBar
  - Main Page

### NavBar
* NavBar
  - Search Component - state: ```search:```
  - Site Navigation Component
  - Session Navigation Component - state: ```session:```

### Products Index Page
* HeroBanner

* Post List Index - ***Container*** (index of product lists) -state: ```posts: ```
  - Post List (index of products grouped by date)
    - Post Item (individual product) 

* Topics Index - ***Container*** (aka tags - Bonus) -state: ```topics: ```
  - Topic Item

### Product Detail View 
* Product Detail - state: ```post: ```
  - Product Header
  - Product Links
  - Product Media Index - ***Container***
    - Product Media Item
  - Additional Product Info (Bonus)
  - Product Review Index (Bonus)
    - Product Review Item
  - Product Discussion - ***Container***
    - Discussion Header
    - Discussion Errors
    - Discussion Comments Index - ***Container***
      - Discussion Comment Detail Item
        - Top Level Comment  (Same as Response Comment Item)
        - Response Comment Index
          - Response Comment Item (Same as Top Level Comment)
  - Product Footer

### User Profile Page

* User Profile Header -state ```user: ```

* User Contributions Component -state: ```user: ```
  - Filter Index - ***Container***
  - Contribution Index - ***Container***
    - Contribution Item (polymorphic: can be liked product, made product, topic, made collection, or followed collection) -state: ```user: posts:, user: collections, etc```
  - Recent Questions Index
  - Recent Recommendations Index
  - Recent Comments Index