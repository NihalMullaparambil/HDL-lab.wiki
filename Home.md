## System Architecture

1. Sign In Page

This page facilitates user authentication through registered email ID and password. Upon successful authentication, the backend uses API endpoint [```https://api.folivoraenergy.com/api/customers/login```](https://api.folivoraenergy.com/api/customers/login) is utilized, returning a dataframe containing basic user information and associated projects. Additionally, the `clearProjectTimeOutData()` function is executed to remove any timed-out data from the cache.

2. Project Selection Page

A drop-down menu on this page lists available projects for the user. Upon selection, the user is directed to the corresponding project type's landing page.

3. Home Page

Each project category, denoted by `[projectCategoryName]`, features its own dedicated home page. At present, the home page design is only available for the `pvTestProject` category.

4. Battery energy system 

