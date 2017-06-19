The parsing library is a Python library which provides functions to parse raw logs into log entries (as Python `dict`s) and to convert those log entries to HTML.

The Parsing Library exposes a single class: `LogParser`. This class has two public static functions:

**`parse (raw_log_data)`**
- **Arguments:**
    - `raw_log_data (string)`: the raw log data from the Mobile API.
    - `os_type (string)`: the os type from which the logs came ("iOS" or "Android")

**`Associate User`**
- **Message Type:** associateUser
- **Payload Type**: JSON
- **Purpose**: when a user logs in to the web interface, this message will be sent to the Web App Backend to tell the backend which logs to send to the Web Interface.
- **Fields**:
    - `apiKey (string)`: the API Key from the user defined User Management Interface.
Example:
{
    "messageType": "associateUser",
    "apiKey": "cb572446-21f2-44d0-8983-4cf30300b574"
}
