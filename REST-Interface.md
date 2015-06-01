## REST interface

The list below shows the main endpoints which are currently available, and their GET/POST parameters: 

  - POST
    - process_activity_fastlane
      - env: the "environment", i.e., the alias for the client in barbante/config/mongodb.yml file;
      - user_id: the unique identifier of the user;
      - product_id: the unique identifier of the product;
      - activity\_type: the type of the activity, which should be one of the types configured in barbante/config/barbante_&lt;client_name&gt;.yml file;
      - activity\_date: the date/time of the activity, in ISO format

    - process_activity_slowlane
      - env: the "environment", i.e., the alias for the client in barbante/config/mongodb.yml file;
      - user_id: the unique identifier of the user;
      - product_id: the unique identifier of the product;
      - activity\_type: the type of the activity, which should be one of the types configured in barbante/config/barbante_&lt;client_name&gt;.yml file;
      - activity_date: the date/time of the activity, in ISO format
      
    - process_product
      - env: the "environment", i.e., the alias for the client in barbante/config/mongodb.yml file;
      - product: a JSON document with all relevant product attributes, as configured in barbante/config/barbante\_&lt;client_name&gt;.yml file;

   - process_impression
      - env: the "environment", i.e., the alias for the client in barbante/config/mongodb.yml file;
      - user_id: the unique identifier of the user;
      - product_id: the unique identifier of the product;
      - impression_date: the date/time of the activity, in ISO format

    - delete_product
      - env: the "environment", i.e., the alias for the client in barbante/config/mongodb.yml file;
      - product_id: the unique identifier of the product

  - GET
    - recommend/&lt;env&gt;/&lt;user\_id&gt;/&lt;count\_recommendations&gt;/&lt;algorithm&gt;/&lt;context\_filter&gt;
      - env: the "environment", i.e., the alias for the client in barbante/config/mongodb.yml file;
      - user_id: the unique identifier of the intended target user;
      - count_recommendations: the desired number of recommendations;
      - algorithm: the identification of the algorithm (UBCF, PBCF, CB, POP, HRChunks, HRRandom, HRVoting);
      - context\_filter: an optional JSON document with product attributes to be matched (the supported product attributes are those marked "context\_filter: true" in the PRODUCT\_MODELS section in barbante/config/barbante\_&lt;client_name&gt;.yml file)
