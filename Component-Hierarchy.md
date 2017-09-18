### Functional Component Hierarchy
* Root
  - NavBar
  - Main Page

### NavBar
* NavBar
  - Search Component
    - ```search:```
  - Site Navigation Component
  - Session Navigation Component
    - state: ```session:```

### Products Index Page
* HeroBanner

* Post List Index (index of product lists)
  - Post List (index of products grouped by date)
    - Post Item (individual product)

* Topics Index (aka tags - Bonus)
  - Topic Item

### Product Detail View
* Product Detail
  - Product Header
  - Product Links
  - Product Media Index
    - Product Media Item
  - Additional Product Info (Bonus)
  - Product Review Index (Bonus)
    - Product Review Item
  - Product Discussion
    - Discussion Header
    - Discussion Errors
    - Discussion Comments Index
      - Discussion Comment Detail Item
        - Top Level Comment  (Same as Response Comment Item)
        - Response Comment Index
          - Response Comment Item (Same as Top Level Comment)
  - Product Footer

### User Profile Page

* User Profile Header

* User Contributions Component
  - Filter Index
  - Contribution Index
    - Contribution Item (polymorphic: can be liked product, made product, topic, made collection, or followed collection)
  - Recent Questions Index
  - Recent Recommendations Index
  - Recent Comments Index