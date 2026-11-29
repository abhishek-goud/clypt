## Overview

Clypt is a secure file storage service that provides temporary file hosting with encryption. CLI tool enables user to upload and download files from the server.

### Clypt CLI features
- Multiple files upload support and retrieves unique access codes in a single command
- ZIP archive generation for downloads



### Clypt backend features
- Files are stored in encrypted form having expiry date and decrypted when client sent request with code 
- Supports multithreading to upload files concurrently
- Scheduled jobs to clean up file data from server and database


### System Flow
1. **Upload**: Files → Encryption → Storage → Unique Code Generation
2. **Download**: Code Validation → File Retrieval → Decryption → ZIP Creation
3. **Cleanup**: Scheduled job removes expired files at every interval


## Installation

Install Clypt globally using npm:

```bash
npm install -g clypt
```

## Usage

### Upload Files

Upload one or more files and receive a unique access code:

```bash
clypt upload <file1> <file2> <file3> ...
```

### Download Files

Download files using the unique access code:

```bash
clypt download <code>
```


### Example
![alt text](example.png)

## Run the backend with Docker Compose

1. Copy `.env.example` to `.env`.
2. Create the secret files at the paths configured in `.env`:
   - `secrets/postgres_password`
   - `secrets/cloudinary_cloud_name`
   - `secrets/cloudinary_api_key`
   - `secrets/cloudinary_api_secret`
3. Put the corresponding single-line values in each file without a trailing newline.
   Ensure the container processes can read them and restrict access to the secrets
   directory on the host.
4. Start the services with `docker compose up --build -d`.

The backend is available on port 8080 by default. PostgreSQL is only reachable on
the internal Compose network. Database data and uploaded files are stored in named
volumes. Use `docker compose logs -f` to view logs and `docker compose down` to stop
the services without deleting persistent data.






