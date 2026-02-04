# AI Campus Admin Agent

To run this project, you need the following:  

1. An .env file in the root directory (AI Campus Admin Agent)
2. An LLM API (We can use Gemini for example)
3. A MongoDB Atlas database

Both Gemini API access and MongoDB Atlas have free tiers.

## .env file creation

Create a `.env` file in the **root directory** of the project and add the following variables:

- `gemini-2.5-flash`
- `gemini`
- `db_password`
- `db_url`

Set their values as empty strings initially. For example:

<code>db_url=""</code>

## Gemini API Setup

To obtain a Gemini API key, visit:

🔗 [https://aistudio.google.com/app/api-keys](https://aistudio.google.com/app/api-keys)

Create an API key and copy the key.  In the .env file set the value of gemini to that key i.e. 

<code>gemini="YOUR GEMINI KEY" </code>

## MongoDB Atlas Setup

1. Visit MongoDB Atlas:  🔗 [https://account.mongodb.com](https://account.mongodb.com)
    
2. Create a MongoDB account and set up a **cluster**.
    
3. You may see an alert asking you to add your IP address — allow it so your application can connect.
    
4. After the cluster is created:
	- Create a MongoDB **database**, then create a **collection** inside it and insert **documents** (student records).   
    - Insert some sample student records.
	The student records are provided in the file:
	
	`code_for_adding_records/student_data.json`
	
	Each student record should be in JSON format, for example:
	
	`{   "studentId": "8721",   "name": "Michael Kim",   "age": 25,   "email": "jacksonhannah@miles.com",   "department": "Computer Science",   "gpa": 3.27,   "graduationYear": 2027,   "enrollmentYear": 2023,   "currentSemester": 5,   "lastActive": "2025-04-02T14:30:00Z" }`

5. Create a database user and set a password
    
    - Go to **Database Access** in MongoDB Atlas.
        
    - Add a new database user.
        
    - Set a **username and password**.
        
    - Grant the user appropriate access (for example: _Read and write to any database_).
	This password will be used as `db_password` in the `.env` file.
    
6. Obtain the database connection URL (`db_url`)**
    
    - Go to **Database → Connect**.
        
    - Choose **Drivers** as the connection method.
        
    - Copy the provided MongoDB connection string.
        
    - Replace the placeholder values (such as username and database name) as needed.
        
	The final connection string should be stored in the `db_url` variable inside the `.env` file. 

7.  This is how your `.env` should look like:

	```env 
	gemini-2.5-flash="gemini-2.5-flash"
	gemini="your_actual_gemini_api_key"
	db_password="your_mongodb_password"
	db_url="mongodb+srv://<db_username>@:<db_password>@@cluster_address/clustername"

	```

## Running the code

1. Make sure you have python and uv installed, to install uv use this: https://docs.astral.sh/uv/getting-started/installation/
2. Just clone this repository and then run `uv sync` this will automatically create and activate a virtual environment for this project and install the required packages to run it.
3. Then to run project open up terminal and first `cd` (change directory) to backend by `cd backend` and the run: `uvicorn main:app --reload`
4. To see all available endpoints use `http://127.0.0.1:8000/docs`



