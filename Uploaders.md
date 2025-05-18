**Uploaders** are the core of how Custom Uploader works. Each uploader represents a configured destination for your files — whether it's a remote API, an FTP server, or a local network share.

This page walks you through:
* What an uploader is
* How to create one
* How to select an active uploader

<img src="https://github.com/user-attachments/assets/eb22e0f7-6ae4-463d-bdc9-dc0471b9203f" alt="Main Screen" width="300" />

# What Is an Uploader?
An **uploader** defines the configuration for sending your files somewhere. It contains:
* Destination URL or server info (e.g., API URL, FTP address)
* Headers, tokens, or authentication details
* Request method (e.g., POST, GET, PUT)
* Output parsing rules (for formatting link returns)

>[!NOTE]
>You can create multiple uploaders and switch between them easily depending on your workflow.

# Creating an uploader
Currently, **Custom Uploader** supports two types of uploaders:
|Type|Description|
|----|-----------|
|HTTP|Upload to web services or APIs using a POST/PUT request. Great for image/file hosts.|
|FTP |Upload to remote servers using FTP (standard or FTPS).|


To create an new uploader:
1. Open the app and go to the Uploaders screen.
2. Tap ➕ Add Uploader.
3. Choose either HTTP or FTP.

# HTTP Uploader: Simple vs Advanced View
When creating an **HTTP** uploader, you can switch between:
## Simple View
This mode is designed for ease of use. It includes only the most essential fields:
* **Upload URL** – Where the file should be sent (e.g., https://example.com/upload)
* **Form Field Name** – The key expected by the server for the file used to identify the file in the request body (e.g., file)
* **Use File Encoding** – Toggle to send file as encoded content
> [!TIP]
> Ideal for public APIs or services with minimal configuration requirements.

## Advanced View
Advanced View unlocks full control for power users, including:
* **Upload URL**
* **Form Data Name**
* **Use File Encoding**
* **Headers** - Add custom HTTP headers such as authentication tokens, content types, or any required key-value pairs.
<br></br>
**Example**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```
* **Parameters** -  Query string parameters added to the URL.
<br></br>
**Example:**
```
https://example.com/upload?token=mytoken&user=me
```
* **Arguments** – Key-value pairs sent in the request body alongside the file.
<br></br>
```
user_id = 42
album = "Vacation"
```
* **Parse URL (optional)** – Lets you extract the uploaded file's URL from the response using JSONPath, XMLPath, or Regex.
<br></br>
**Example (JSONPath):**
```json
{
  "data": {
    "link": "https://example.com/file.png"
  }
}
```
```
$json:data.link$
```
>[!TIP]
>If you don’t provide a custom parsing rule, Custom Uploader will attempt to extract a URL automatically from the server response using a built-in regex.
* **Parse Error Message (optional)** – Extracts a readable error message from a failed response, using the same techniques.