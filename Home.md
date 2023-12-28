This is the explanation of apis:
_____________________________________________________________
.post('/login', (req, res)
:This API is used for the login process. It checks the database(users table and people table) to find a user based on the provided email address. If the user is found, it compares the provided password with the securely stored password using bcrypt hashing. If the passwords match, it generates an authentication token using JWT (JSON Web Tokens) for session security. The API then responds with a success message and user data along with the generated token.
_____________________________________________________________
.post('/signupforSRO', async (req, res)
:This API endpoint handles user sign-up for researchers, scientists, and organizations. It expects parameters such as name, last_name, email, password, and person_type in the request body. The password is hashed using bcrypt with a salt factor of 10 for security.
The user information is then inserted into the "People" table in the database. If there's an error during the sign-up process, it logs the error and responds with a 500 status code along with an error message. If the sign-up is successful, it responds with a JSON object containing a success message.
______________________________________________________________
.post('/api/sensor-data', (req, res)
:This API endpoint handles the submission of sensor data(from IOT sensor). It expects parameters such as sensor_id, data_type, value, location, and user_id in the request body. The function first checks if all required fields are present, and if any are missing, it responds with a 400 status code and an error message.
If all required fields are present, it generates a timestamp and  insert the sensor data into the "environmental_data" table in the database.
______________________________________________________________
.post('/api/send-notification', (req, res)  (we used FCM)
:Provides a POST endpoint (/api/send-notification) to send push notifications to all users
function (checkEnvironmentalData)used  to query environmental data from the database and check against alert thresholds.
and Sends push notifications for environmental data exceeding defined thresholds.
Push Notification Function:to sends push notifications to all users by querying user data from the database and using FCM.
_______________________________________________________________
.post('/api/check-environmental-data', (req, res) 
function (sendPushNotificationToInterestedUsers) is used to  push notifications to users with matching interests. 
It takes a message and a data type as parameters.It queries the database for users with the specified interest (dataType) 
The checkEnvironmentalData function used to check only to users with matching interests for each environmental data type that exceeds the defined thresholds.
so app.post('/api/check-environmental-data', (req, res) used to check and sendnotification
_______________________________________________________________
.post('/signup', async (req, res) => 

The purpose of this server (/signup) is to allow users to register. It anticipates receiving a POST request with the user's location, phone number, email address, password, and interests.   a SQL query is run to add the user's data to the database's "users" table. The server replies with a 201 status code and a success message if the registration is successful. It reacts with the proper status codes and error messages in the event that there are problems with the registration procedure. The objective is to offer a safe and useful endpoint where users may register and sign up for the system.
_______________________________________________________________
.get('/profile/:userId', (req, res) =>

The purpose of this server endpoint (/profile/:userId) is to access a user's profile data based on their user ID.  To retrieve the user's profile information from the "users" table in the database, the server runs a SQL query. Providing an where users can browse their profiles using their user IDs is the aim.

_______________________________________________________________
.put('/profile/:userId', (req, res) =>

This server (/profile/:userId) is intended for updating a user's profile. It expects a PUT request with the user ID specified in the URL parameters (:userId) and updated data in the request body (req.body). The server then executes an SQL UPDATE query to modify the user's information in the database based on the provided user ID. If the update is successful, it responds with a success message; otherwise, it logs and handles errors, returning a 500 status code along with an error message.
_______________________________________________________________
.get('/connectsame/:userId', (req, res) =>

This server is used to find other users who share similar interests with a specified user. It uses the provided user ID in the request URL (:userId) to first retrieve the interests of the target user from the database. After obtaining the user's interests, it then executes SQL queries to find other users in the database who have the same interests. If these users are found, the server responds with a 200 status code and a list containing information about these similar users. If the specified user is not found, it returns a 404 status code. In case of any errors during these processes, it responds with a 500 status code along with an error message. The goal is to facilitate connections between users who have common interests.

_______________________________________________________________
.post('/submit-data', (req, res) =>

This server (/submit-data) is used to submit environmental data to a database. It expects a POST request containing the data type, value, location, and user ID. It verifies the presence of all required fields, generates a unique identifier using UUID, and then executes an SQL query to insert environmental data into the database table. If the operation is successful, it responds with a 201 status code and a success message. Otherwise, it responds with a 500 status code and an error message. The goal is to provide an interface for submitting environmental data for storage and future use.

_______________________________________________________________
.post('/submit-DATAFILE', (req, res) => 

This server (/submit-DATAFILE) is used to submit environmental data from a text file to a database. It expects a POST request with the file path, reads the content of the file, and attempts to parse it as JSON data. Upon successful parsing, the data is used to execute an SQL query to insert environmental data into the database. If the operation succeeds, the server responds with a 201 status code, a success message, and additional information about the inserted data. In case of any errors during these processes, it responds with a 500 status code along with an error message. The goal is to provide an interface for submitting environmental data from a file to the database system.

_______________________________________________________________
.get('/view-data', (req, res) => 

This server (/view-data) is used to retrieve all environmental data stored in the database. Send a GET request  to receive a list of all available environmental data. If the data retrieval is successful, the server responds with a 200 status code and returns the data in JSON format. In case of any errors during the retrieval process, the server responds with a 500 status code along with an error message. The goal is to provide an interface for viewing all environmental data stored in the system.
_______________________________________________________________
.post('/submit-environmental-report', (req, res) =>

Environmental reports are sent to the system using this server (/submit-environmental-report). It anticipates receiving a POST request including the location, problem type, description, and user ID. After that, a SQL query is run to add the report's details to the database's environmental reports table. The server replies with a 201 status code and a success message if the operation is successful. If not, an error message and a 500 status code are displayed. The interface is intended to be used for environmental report submission for environmental management needs

_______________________________________________________________
.get('/view-reports', (req, res) =>

All of the environmental reports that are kept in the database may be retrieved using this server (/view-reports). A list of all the environmental reports that are accessible will be returned by the server in response to a GET request . The server delivers the reports in JSON format and issues a 200 status code in the event that the data retrieval is successful. If there are any problems with the retrieval process, the server replies with an error message and a 500 status code. Offering an interface for perusing every environmental report kept in the system is the aim
_______________________________________________________________
.post('/add-resource', (req, res) =>

To add instructional resources to the system, utilize this server  (/add-resource). The resource's title, description, link, and type must be included in a POST request. After making sure that all necessary fields are present, the server runs a SQL query to add the resource information to the database's table of educational resources. The server replies with a success message and a 201 status code if the operation is successful. It responds with a 500 status code and an error message if there are any problems with the adding process. Creating an interface to add instructional materials to the system is the aim.
_______________________________________________________________
.get('/get-resources', (req, res) =>

All of the instructional resources kept in the database may be retrieved using this service endpoint (/get-resources). The server provides a list of all the educational materials that are available in response to a GET request sent to this endpoint. The server delivers the resources in JSON format and issues a 200 status code in the event that the data retrieval is successful. If there are any problems with the retrieval process, the server replies with an error message and a 500 status code. Creating an interface to examine all of the system's instructional resources is the aim.

_______________________________________________________________
.get('/data-by-filter', (req, res) => 

The purpose of this server (/data-by-filter) is to retrieve environmental data using predefined filters. This is done by define a specific location according to which environmental data is retrieved, or data is retrieved if you choose a specific data type or both, the server creates an SQL query to retrieve data from the Environmental_data table. If the data retrieval is successful, the server returns the filtered data in JSON format with status code 200. The server responds with status code 500 and an error message if there are any problems with the retrieval process. The goal is to provide an interface from which environmental data can be retrieved using user-defined filters.

_______________________________________________________________
.get('/external-data/:user_id', async (req, res) =>

This server (/external-data/:user_id) is designed to fetch external weather data for the user based on their location. It retrieves the user's location from the database, and then uses that location to make a request to the OpenWeatherMap API using the fetchWeatherData function. The fetched weather data is then returned to the user.
 First, the user's location is obtained from the database using his user ID.
The obtained location is then used to fetch weather data from the OpenWeatherMap API. Then, through the external site(OpenWeatherMap API), the weather data that was fetched is returned to the user.
If successful, the server responds with status code 200 and external weather data in JSON format. If errors occur during the process, it responds with status codes and appropriate error messages. The goal is to provide an endpoint for users to access outdoor weather data based on their stored location information.

_______________________________________________________________
.get('/search', verifyToken, (req, res) => This API takes the user's token to ensure that he is logged in and then performs a search for other users who have the same interests and the same location and displays their names and emails.

_______________________________________________________________
.post('/send-message', verifyToken, (req, res) => This API sends a message to another user, taking the name of the user  we want to send it, as well as the text of the message. It verifies through the token whether the sending person is logged in or not. If he is not, he cannot send the message.

_______________________________________________________________
.get('/received-messages', verifyToken, (req, res) => When you use this API, if you are logged in, through it you will see the messages you have received and also their senders

_______________________________________________________________
.get('/score', verifyToken, (req, res) => Through this API, you can see your score, and the score here represents the percentage of your interaction with this system, from adding data, etc.

_______________________________________________________________
.get('/most-Score-user', (req, res) => Through this IP address, even if you do not have an account on the site, you can see who got the highest scores and the total score they obtained.