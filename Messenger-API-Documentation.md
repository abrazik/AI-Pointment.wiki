# Messenger API Documentation

## Endpoint URL
<pre><code>Send a POST request to => http://localhost:4000/api/v1/dialog-flow</code></pre>

## POST request body syntax
<pre><code>postBody = {
    sessionid: /*EXPRESS SESSION ID*/,
    queries: /*USER MESSAGE TEXT*/,
    contexts: /*CONTEXT FROM PREVIOUS GOOGLE REPLIES*/
}</code></pre>

## Fetch POST request syntax
<pre><code>
const postBody = {
    sessionid: /*EXPRESS SESSION ID*/,
    queries: /*USER MESSAGE TEXT*/,
    contexts: /*CONTEXT FROM PREVIOUS GOOGLE REPLIES*/
};

const url = 'http://localhost:4000/api/v1/dialog-flow';

fetch(url, {
    method: 'POST',
    body: postBody
})
.then(data => data.json())
.then(data => {
    /* ADD RESPONSE TEXT TO MESSAGE BOX AND SAVE CONTEXT IF CONTEXT EXISTS */
})
</code></pre>