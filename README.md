**Project Overview**



This project analyzes hotel reviews to help Hotel Management Inc. understand which qualities of a hotel stay contribute to greater customer satisfaction and higher ratings. The dataset includes detailed information about each stay (e.g., hotel location, time and length of stay) along with positive and negative review text.



**Objective**



Model and interpret the target variable Reviewer\_Score, which encodes sentiment as 1 for positive and 0 for negative reviews.



**Workflow**



The crux of the workflow within this notebook will progress from EDA, through preprocessing, and conclude with modelling.



**Data Dictionary for Data file**



-Additional\_Number\_of\_Scoring: There are also some guests who just made a scoring on the service rather than a review.



-Average\_Score: Average Score of the hotel, calculated based on the latest comment in the last year.



-Negative\_Review: Negative Review the reviewer gave to the hotel. If the reviewer does not give the negative review, then it should be 'No Negative'



-Review\_Total\_Negative\_Word\_Counts: Total number of words in the negative review.



-Total\_Number\_of\_Reviews: Total number of valid reviews the hotel has.



-Positive\_Review: Positive Review the reviewer gave to the hotel. If the reviewer does not give the negative review, then it should be 'No Positive'



-Review\_Total\_Positive\_Word\_Counts: Total number of words in the positive review.



-Total\_Number\_of\_Reviews\_Reviewer\_Has\_Given: Number of Reviews the reviewers has given in the past.



-Reviewer\_Score: Score the reviewer has given to the hotel, based on his/her experience



-Hotel\_Address: Address of hotel.



-Review\_Date: Date when reviewer posted the corresponding review.



-Days\_since\_review: Duration between the review date and scrape date.



-Latitude: Latitude of the hotel



-Longitude: longtitude of the hotel



-Day/Month/Year Columns: Date of Review



-Reviewer\_Nationality\_: Nationality of Reviewer



-Hotel Address\_: Country of hotel address



-Leisure\_Trip: Boolean for identifying if hotel stay reviewed was for leisure or not



-Nights\_Stayed: number of nights stayed for the hotel stay reviewed

