# dialogFlow Controller Logic

## Type of interactions with user
1. Small talk - _Interactions that do not require data from database to be written or read_
2. Find available appointments - _User inquires about available appointment times_ - **READ FROM DATABASE**
3. Schedule an available appointment - _User affirms their intent to book a specific appointment_ - **WRITE TO DATABASE**

### 1. Small talk interaction flow
1. User enters message into text box on UI
2. User clicks submit button
3. User message from text box is sent to server via POST request, wait for POST request response
4. POST request is received on server
5. Intent is read from response
6. POST request response message, and response context, is formatted into JSON
7. POST request is forwarded to user
8. POST request is received by user
9. Chat response is added to BOT side of message conversation

### 2. Find available appointments interaction flow
1. User enters message into text box on UI
2. User clicks submit button
3. User message from text box is sent to server via POST request, wait for POST request response
4. POST request is received on server
5. Intent code is read from response
6. Available appointments are read from database
7. Available appointments, response message, and response context are formatted into JSON
8. JSON sent to user from server
9. POST request is received by user
10. Chat response is added to BOT side of message conversation

### 3. Schedule an available appointment
1. User enters message into text box on UI
2. User clicks submit button
3. User message from text box is sent to server via POST request, wait for POST request response
4. POST request is received on server
5. Intent code is read from response
6. Date and time variables are read from response
6. Appointment is written to database
7. Appointment time and date, response message, and response context are formatted into JSON
8. JSON sent to user from server
9. POST request is received by user
10. Chat response is added to BOT side of message conversation
***
## POST request response JSON format
<pre><code>const postReq = {
    response: /*MESSAGE FROM GOOGLE CHATBOT AI*/,
    context: /*MESSAGE CONTEXT FROM GOOGLE CHATBOT AI*/
}</code></pre>



