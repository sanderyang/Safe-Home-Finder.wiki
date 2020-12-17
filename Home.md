# Safe Home Finder
_Team ID: 10_

_Team Members: [Zach Kitchen](https://github.com/zjktzy), [Jongkook (Kyle) Son](https://github.com/Sonjongkook), and [Sandy Yang](https://github.com/sanderyang)_

# Navigation

[View OCEL.AI Site](http://ocel.ai/safe-home-finder/)

[View Working Application Images](https://github.com/sanderyang/Safe-Home-Finder/wiki/Application-Screenshots)

[What is Safe home Finder?](https://github.com/sanderyang/Safe-Home-Finder/wiki#what-is-safe-home-finder)

[Story Details](https://github.com/sanderyang/Safe-Home-Finder/wiki#story-details)

[Data Details](https://github.com/sanderyang/Safe-Home-Finder/wiki#data-details)

[View References](https://github.com/sanderyang/Safe-Home-Finder/wiki/References)

# Application Details
## WHAT IS SAFE HOME FINDER?
The Safe Home Finder site provides a service for those who are looking to find a place to call home in the Kansas City Metro area.
Our site will provide users with:

* Sign up account for quick access to saved houses.
* Details on selected houses for sale/rent.
* Crime Statistics of the neighborhood in the selected area.
* School information and ratings in the selected area.
* Similar houses for sale in the selected area.



## STORY DETAILS
### What is the main story?
“I’m a 28 year-old male graduate student studying Computer Science at UMKC. My family and I moved from South Korea to the United States and are searching for a place to call home. We don’t know the Kansas City area very well, but we do know that we want a quiet and safe neighborhood. We want our new home to be within a reasonable price with excellent ratings of organizations/businesses. My daughter’s education and social activities must be of the best type of quality.”

Our objective is to provide users with a wealth of information that would be able to assist them in determining or refining if a certain area/community is appropriate for their new purchase. 

### Who are the characters/people in this story?
The characters/people affected by this story are young adults, middle-aged adults, seniors, and families looking to purchase a forever home. The application will be able to assist characters with children to find a safe neighborhood and quality education. It also assists characters in finding a quiet and peaceful neighborhood.

### What happens?
Our idea will contain crime statistics and school ratings from a variety of sources to form a simple, organized, and attractive resourceful site. This information will be provided alongside the listed home for sale/rent, so that users can make a timely informed decision rather than searching through multiple sources.

### When?
This type of information becomes valuable during the research process of looking for a house. However, it can occur at any stage of the process.

### Why?
There are many factors that users are looking for when buying/renting a new home. Without the proper sources of information, users can make a costly and regrettable decision on their new home. It is important to us that our users are able to find a safe place to live, within an affordable price range, and have access to schools with an exceptional educational atmosphere.

### How?
Given a set of input data, users can filter through the list of available homes for sale/rent. Users can then be able to display additional information specific to the home selected. This set of data will include up-to-date data within the area regarding the crime rate, school ratings, and similar houses for sale/rent.

## Data Details
### What is the data set about?
We will be using four different sources to obtain data for our application. Realtor: This data will contain real estate information such as location (address, city, state), pricing data (sale price, changes in prices within a certain amount of days), and similar houses for sale/rent within a certain proximity. Great Schools: This data will contain school profile information such as location (address, city, state), direct links to school websites, reviews from parents, type of school (pre-k, elementary, high school), and academic information (student-to-teacher ratio, average rating of school). Socrata: This data will contain detailed location information on crime within the KC metro area. Google Maps: This service will provide a visual representation (in the form of a map) of the target location.

### Who is in the data?
Realtor provides information on houses that are currently on the U.S. market. This data can be useful for the main character’s choice of residence. The main character can compare sale prices, review images, and get detailed description information on a house. Great Schools provides data about all the schools in the U.S. This data can be useful for the main character's child in choosing a better opportunity in his/her education. The main character can compare school ratings, types, and location. Socrata’s dataset contains statistical information about crimes that people have committed in the U.S. This data can be useful for the main character’s safety and peace of mind. Safety is the first factor to consider when choosing a house for a family, and this data will provide some insight on whether the area is safe or not. Google Maps service will provide a visual map of real estate on the current market.

### When?
The data collected for Realtor, Great Schools, Socrata, and Google Map are usually collected on a current schedule. However, the time ranges for the data varies. Realtor, Great Schools, and Google Maps data are usually updated with current data. Whereas, Socrata’s data is dependent on its sources. Some of Socrata’s data can be current and/or historical. In terms of generalization made across time, most of the data that we require for this application will need to be in real time.

### Why?
Many of these data sets were collected for statistical reasons, applications, and sources of information. Realtor is an application that displays available real estate/properties for rent or purchase. They collect their data from several sources to provide services to their users. Great Schools is an application that provides statistical information on schools. They collect their data to share and conduct research on schools so that users (parents) will be able to use that information. Socrata is an application designed to assist developers for certain types of available data. 

### Where?
Realtor only provides real estate information in the U.S. and U.S. territories. This national data contains geological information such as street address, zip code, city, state, latitude, and longitude. Great Schools provides statistical information and educational reports across the U.S. This national data contains specific school locations, addresses, and also returns nearby schools (if key parameters are given). Socrata provides crime data throughout the U.S. This data can be searched and returned in either regional or local sets. However, the returned data does not contain detailed geographical information. 

### How?
The process of our application will follow this workflow: 
The user will input a KC metro area or address into the UI.
Our application will complete the Realtor API request using the user input as the parameter and return the data.
The data will be displayed to the user through a geological visualization of Google maps.
The user can click on a specific house for more details.
Our application will complete another Realtor API request, along with Socrata and Great Schools, and return data. **
Users can review the data to make a decision.
Users can also save that house to their favorites list for accessing later.
 
**Users will be able to see all the houses for sale/rent, the count of crime rates, the nearest schools, and similar houses.