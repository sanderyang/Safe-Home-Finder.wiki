# Safe Home Finder
_Team Members: Zach Kitchen, Jongkook (Kyle) Son, Sandy Yang_

## STORY
### What is the main story?
“I’m a 28 year-old male graduate student studying Computer Science at UMKC. My family and I moved from South Korea to the United States and are searching for a place to call home. We don’t know the Kansas City area very well, but we do know that we want a quiet and safe neighborhood. We want our new home to be within a reasonable price with excellent ratings of organizations/businesses. My daughter’s education and social activities must be of the best type of quality.”

Our objective is to provide users with a wealth of information that would be able to assist them in determining or refining if a certain area/community is appropriate for their new purchase. 

### Who are the characters/people in this story?
The characters/people affected by this story are young adults, middle-aged adults, seniors, and families looking to purchase a forever home. The application will be able to assist characters with children to find a safe neighborhood and quality education. It also assists characters in finding a quiet and peaceful neighborhood.

### What happens?
Our idea will contain crime, safety, and ratings from a variety of sources to form a simple, organized, and attractive resourceful site. This information will be provided alongside the listed home for sale so that homebuyers can make a timely informed decision rather than searching through multiple sources.

### When?
This type of information becomes valuable during the research process of buying a house. However, it can occur at any stage of the home-buying process.

### Why?
There are many factors that homebuyers are looking for when buying a new home. Without the proper sources of information, homebuyers can make a costly and regrettable decision on the purchase of their new home. It is important to us that our users are able to find a safe place to live, are surrounded by businesses with stellar ratings, and have access to schools with an exceptional educational atmosphere.

### How?
Given a set of input data, users can filter through the list of available homes for sale. Users can then be able to display additional information specific to the home selected. This set of data will include up-to-date data within the area regarding the crime rate, business ratings, and so much more.

## Data Details
### What is the data set about?
We will be using four different sources to obtain data for our application.

Zillow: This data will contain real estate information such as location (address, city, state), pricing data (sale price, changes in prices within a certain amount of days), and similar houses for sale within a certain proximity.

Great Schools: This data will contain school profile information such as location (address, city, state), direct links to school websites, reviews from parents, type of school (pre-k, elementary, high school), and academic information (student-to-teacher ratio, average rating of school).

Socrata: This data will contain crime and public safety statistics of certain areas such as aggravated assault numbers, car incident numbers, robbery, arson, and burglary.

Github Resource for Google Maps: This data set will provide a visual representation (in the form of a map) of the target location.

### Who is in the data?
Zillow provides information on houses that are currently on the U.S. market. This data can be useful for the main character’s choice of residence. The main character can compare sale prices, read associated reviews, and get some important information about the neighborhood environment.

Great Schools provides data about all the schools in the U.S. This data can be useful for the main character's child in choosing a better opportunity in his/her education. The main character can compare school ratings, reviews, and location.

Socrata’s dataset contains statistical information about crimes that people have committed in the U.S. This data can be useful for the main character’s safety and peace of mind. Safety is the first factor to consider when choosing a house for a family, and this data will provide some insight on whether the area is safe or not.

Github’s Google Maps data set will provide a visual map of real estate, businesses, and schools.


### When?
The data collected for Zillow, Great Schools, Socrata, and Github’s Google Map are usually collected on a current schedule. However, the time ranges for the data varies. Zillow, Great Schools, and Github’s Google Maps data are usually updated with current data. Whereas, Socrata’s data is dependent on its sources. Some of Socrata’s data can be current and/or historical. 

In terms of generalization made across time, most of the data that we require for this application will need to be in real time. However, Socrata’s data on crime statistics will need a wider time range (5+ years) to be able to provide a more realistic approximation of the neighborhood safety.

### Why?
Many of these data sets were collected for statistical reasons, applications, and sources of information. 

Zillow is an application that displays available real estate/properties for rent or purchase. They collect their data from several sources to provide services to their users.

Great Schools is an application that provides statistical information on schools. They collect their data to share and conduct research on schools so that users (parents) will be able to use that information.

Socrata is an application designed to assist developers for certain types of available data. 

### Where?
Zillow only provides real estate information in the U.S. and U.S. territories. This national data contains geological information such as street address, zip code, city, state, latitude, and longitude.

Great Schools provides statistical information and educational reports across the U.S. This national data contains specific school locations, addresses, and also returns nearby schools (if key parameters are given).

Socrata provides crime data throughout the U.S. This data can be searched and returned in either regional or local sets. However, the returned data does not contain detailed geographical information. 


### How?
The process of our application will follow this workflow: 
The user will input an area or address into the UI.
Our application will complete the API request using the user input as the parameter and return the data.
The data will be displayed to the user through a geological visualization of Google maps.
A final score will be generated in that area to determine if that area is safe.
 
Users will be able to see all the houses for sale in that area, the crime rate, the schools, and our final score. This data will make it easier to determine where the user wants to purchase a home in that target area.

## References
https://github.com/sanderyang/Safe-Home-Finder/wiki/References