# SharePoint Single POST Downloader

This project allows downloading SharePoint files via a two-server setup using a **single POST request**.  
The first server provides a form interface; the second server retrieves the download link using Microsoft Graph API.

## Project Structure

- `frontend_server.py` → Frontend server: accepts SharePoint link via form and sends POST request to backend
- `backend_server.py` → Backend server: processes link, fetches access token, retrieves download URL
- `templates/index.html` → HTML form for first server

## Features

- Microsoft Graph API integration
- Single POST link submission
- Backend handles authentication and download URL retrieval
- Simple HTML form interface

## Requirements

- Python 3.8+
- fastapi
- uvicorn
- requests
- beautifulsoup4
- jinja2

Install dependencies:

```bash
pip install -r requirements.txt
```
## Configuration

Before running the backend (backend_server.py), configure your Microsoft / SharePoint credentials:


* CLIENT_ID – Azure application client ID
* CLIENT_SECRET – Azure application client secret
* TENANT_ID – Azure tenant ID
* USERNAME – Microsoft account username
* PASSWORD – Microsoft account password

Replace these values inside the scripts.
Warning: Do not upload credentials to GitHub. Use environment variables if possible.

Example:

```
client_id = "your_client_id"
client_secret = "your_client_secret"
tenant_id = "your_tenant_id"
username = "your_username"
password = "your_password"
```

## Usage

### 1. Run the Backend Server

Run the OAuth authorization server:

```
python backend_server.py
```

Listens on http://0.0.0.0:8000/download by default.

### 2. Run the Frontend Server


```
python frontend_server.py
```


* Open your browser: http://127.0.0.1:5000/
* Enter the SharePoint link
* Press the submit button → the download URL will be returned from the backend



## Notes

* Backend must have valid Microsoft Graph API credentials.
* Only URLs are returned; files are not stored on the frontend server.
* Proper Azure AD permissions are required: Files.Read.All, Sites.Read.All.


## Security Warning

Never publish real credentials in a public repository.

Always remove or replace sensitive information before uploading to GitHub.
