---
description: >-
  Here is a sample of a web server written in Python to receive new message
  events.
---

# Python Web Server Example

Most of the code below is boilerplate. The important pieces to change are:

* **Line 11**: Set your server password. Don't share or publish the file once it contains your password.
* **Lines 69-108**: Choose which events are handled, and what happens for each one.

{% hint style="warning" %}
As written, this example replies "Hello World!" to **every** message you receive, including in group chats. Change `handle_new_message` before leaving it running.
{% endhint %}

{% code lineNumbers="true" %}
```python
import json
import uuid

from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.error import URLError
from urllib.parse import urlencode
from urllib.request import Request, urlopen

# Your BlueBubbles local address + port
server_addr = 'http://localhost:1234'
server_password = 'your-server-password'

# Create a class to handle a POST request on port 8000
class PostHandler(BaseHTTPRequestHandler):

    def return_bad_request(self, error="Bad Request"):
        """
        A function to return a 400 error.

        Args:
            error (str): The error message to return
        """

        self.send_response(400)
        self.end_headers()
        self.wfile.write(error.encode('utf-8'))

    def return_ok(self, message="OK"):
        """
        A function to return a 200 response.

        Args:
            message (str): The message to return
        """

        self.send_response(200)
        self.end_headers()
        self.wfile.write(message.encode('utf-8'))

    def do_POST(self):
        """
        A POST request handler. This is called when a POST request is received.
        This function does some validation around "valid" requests relative to
        what the BlueBubbles server will emit via Webhooks.
        """

        print("Received POST request")

        # Ignore any request that isn't JSON
        if self.headers["Content-Type"] != "application/json":
            return self.return_bad_request()

        # Read the data
        content_length = int(self.headers["Content-Length"])
        post_data = self.rfile.read(content_length)

        try:
            # Convert the data to a JSON object and pass it to the handler
            data = json.loads(post_data)
            if not isinstance(data, dict):
                raise ValueError("Expected a JSON object")

            self.handle_json(data)
        except ValueError as ex:
            return self.return_bad_request(str(ex) or "Invalid JSON received")

        self.return_ok()

    def handle_json(self, data):
        """
        Handles a generic JSON object. This function will check the type of the
        event and handle it accordingly.

        Args:
            data (dict): The JSON data
        """

        print("Received JSON data: ", data)

        if data.get('type') == 'new-message':
            self.handle_new_message(data)
        else:
            print("Unhandled event type: ", data.get('type'))

    def handle_new_message(self, data):
        """
        Handles a new-message event.
        This is a general handler that will respond to any new message with "Hello World!"

        Args:
            data (dict): The JSON data
        """

        if not isinstance(data.get('data'), dict):
            return

        # Ignore messages that I sent
        if data.get('data').get('isFromMe'):
            return

        # Extract the chat guid and message text
        chats = data.get('data').get('chats', [])
        if not chats:
            raise ValueError('No chats found in data')

        chat_guid = chats[0].get('guid')
        print("Detected incoming message... Dispatching response...")
        self.send_text(chat_guid, "Hello World!")

    def send_text(self, chat_guid, text, method='apple-script'):
        """
        Sends a text message to a chat via the BlueBubbles server.

        Args:
            chat_guid (str): The chat guid to send the message to
            text (str): The text to send
            method (str): The method to use to send the message. Defaults to "apple-script".
                Use "private-api" if you have the Private API set up.
        """
        url = '{}/api/v1/message/text?{}'.format(
            server_addr,
            urlencode({'password': server_password})
        )
        body = {
            'chatGuid': chat_guid,
            'tempGuid': str(uuid.uuid4()),
            'message': text,
            'method': method
        }

        request = Request(
            url,
            data=json.dumps(body).encode('utf-8'),
            headers={'Content-Type': 'application/json'},
            method='POST'
        )

        try:
            with urlopen(request) as response:
                print("Message sent: ", response.status)
        except URLError as ex:
            print("Failed to send message: ", ex)


# Create a server on port 8000 that only accepts connections from this Mac
server = HTTPServer(("127.0.0.1", 8000), PostHandler)
print("Server started on port 8000")
server.serve_forever()
```
{% endcode %}

## Running the Example

The example only needs Python 3, with no extra packages. If `python3` isn't available on your Mac, install Apple's Command Line Tools by running `xcode-select --install`.

Save the code as `webhook_server.py` on the Mac running the BlueBubbles Server, then run:

```bash
python3 webhook_server.py
```

Then [create a webhook](README.md#creating-a-webhook) for `http://127.0.0.1:8000` that is subscribed to **New Messages**. Press Control + C to stop the example.
