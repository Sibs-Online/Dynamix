Secure File Delivery API
This project is a Minimal API built on ASP.NET Core 8.0 designed to handle secure file uploads and deliver files via time-limited, token-based download links.
The application is containerized using Docker for consistency across development and deployment environments.

Prerequisites
To build and run this project, you need:
•	Docker Desktop (or Docker Engine) installed and running.
•	All the project files must be located in the same root directory.

1. Project Files
Ensure the following files are present in your project root directory:
The following files are essential for the project. Note that bin, obj, DeliveryApi.sln, and the Properties folder are excluded from the Docker build process using the .dockerignore file.

Filename	                    Purpose	Docker Build Status

DeliveryApi.csproj	          Defines the .NET 8.0 target framework and dependencies (Swagger).	Copied
Program.cs	                  The application logic, endpoints, and data store setup (contains redirect fix).	Copied
Dockerfile	                  Multi-stage build instructions for creating the container image.	N/A
appsettings.json	            Base configuration file (e.g., logging levels).	Copied
appsettings.Development.json	Configuration overrides used when ASPNETCORE_ENVIRONMENT=Development.	Copied
.dockerignore	                Excludes temporary folders, speeding up the build.	N/A
DeliveryApi.sln	              Visual Studio Solution file (Ignored)	Excluded
Properties/	                  IDE-specific files (Ignored)	Excluded
bin/	                        Compiled binary output (Ignored)	Excluded
obj/	                        Intermediate build objects (Ignored)	Excluded

3. Docker Setup, Build, and Running the Container
Build the Docker Image
The commands below execute the multi-stage build defined in the Dockerfile.
Feel free to change the port number if you want to.

Option 1: Run commands below, while in the same project directory using CMD 
        	docker build -t deliveryapi .
	        docker run -d -p 5001:8080 deliveryapi
Browse URL: http://localhost:5001/swagger/index.html

Option 2: Run command below, while in the same project directory using CMD 
    	  docker build -t deliveryapi . 
After running the above command navigate to Docker desktop and locate the image named deliveryapi and run it. Once the container is running in docker desktop, click the URL and it will open this URL: http://localhost:5001/swagger/index.html

4. Testing the API

Step 4.1: Access Swagger UI
The goal of this project is a two-step process: Upload the statement to get a token, and then Download the statement using that token.
Here is the step-by-step guide to test the API using the Swagger UI:

Step 1: Upload a Statement (POST)
We need to call the /api/statements/upload endpoint to create a file and get a secure token.
1.	Find the Endpoint: Click on the green POST /api/statements/upload section in the Swagger UI to expand it.
2.	Click "Try it out": This makes the request parameters editable.
3.	Enter accountId: This is the customer identifier. Enter a sample ID like (2001) in the text box.
4.	Upload a File: Click the "Choose File" button next to the file parameter.
•	Crucial Tip: The API requires a file ending in .pdf. Since you might not have a test PDF handy, you can use the Test Financial Statement.pdf included in the project files. The API will accept it.

5.	Click "Execute": The API will run.

Expected Outcome:
Scroll down to the Server response section.
•	Code: 200 (Success)
•	Response Body: You will get a JSON object that looks like this (the IDs will be different):
JSON
{
  "message": "Statement uploaded successfully.",
  "statementId": "1234567-...",
  "downloadToken": "a9b8c7d6-...",
  "expiresUtc": "2025-10-21T18:30:00Z",
  "downloadLink": "/api/statements/download/a9b8c7d6-..." 
}
Copy the downloadToken value (e.g., a9b8c7d6-...). You need this for Step 2!

Step 2: Download the Statement (GET)
Now we use the secure token to retrieve the file.
1.	Find the Endpoint: Click on the bottom blue GET /api/statements/download/{tokenId} section to expand it.
2.	Click "Try it out": This makes the parameter editable.
3.	Enter tokenId: Paste the downloadToken you copied from the response in Step 1 into the tokenId text box.
4.	Click "Execute": The API will run the secure download logic.

Expected Outcome (Success):
Scroll down to the Server response section.
•	Code: 200 (Success)
•	Response Body: The body will show binary content (the PDF file data) and your browser may prompt you to download the file.

Step 3: Test Security (Optional)
You can confirm the security rules work by deliberately causing errors:
Test Case	         Token to Use	                                                     Expectation	               Outcome
Invalid Token	     *Any random string (e.g., 1234)	                                 *Token Not Found	           404 Not Found
Expired Token	     *Use the valid token, but wait 16 minutes after upload.	         *Token Expired	             401 Unauthorized
Missing Token	     *Leave the tokenId box empty.	                                   *Token Required	           400 Bad Request

