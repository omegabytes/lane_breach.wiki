# Short Term Goals

This service contains several components that should rely on each other to provide a more informative solution than each service would individually. Below are the short-term goals of each service.

- **iOS application**
    - provide a simple, fast, and intuitive interface for bike lane users to quickly and safely report bike lane blockers.
    - add one or more additional parameters to the report, like vehicle type
    - Ensure the UI is designed for users who are potentially in motion
        -  large colorful buttons, minimal context-switches, bare-minimum input fields
- **Twitter bot**
    - add tweets for district-level weekly reports
    - add deltas to data points. For example, "D6 reports decreased 10% from last week"
    - add link to project website in account description
    - *stretch-goal*: add maps or other visual aids to some tweets
- **Website**
    - create basic splash page with several compelling images and a mission statement/call to action
    - embed static map displaying information from our database
    - embed Twitter bot feed
    - embed dynamic statistics from our database
    - define the problem, the opportunity, and our solution
    - *stretch-goal*: simple interactive tool (map or table) that enables users to get bikelane centric information. 
- **Database/API**
    - create and maintain table for SFOpenData SF311 'blocking_bike_lane' reports
    - create and maintain table for SFOpenData Bikelane Network 
    - create and maintain table for California Highway Patrol's collision report
        - filter to contain only incidents involving bikes, pedestrians
    - create an API that enables other services to query and update 