**1.**  **Start by cloning** the Bobi-backend repository to your local machine: cd Bobi-backend  
    `git clone <REPO_URL`  
    `cd bobi-backend]`

**2. Install Docker**  
*Verify Docker installation: docker --version
`sudo apt install -y docker-ce docker-ce-cli containerd.io`
*   Verify Docker installation: `docker build -t Bobi-backend`  
    `Docker --version`
![![Dockor container .png](https://dev.azure.com/bobihealth/9d196bdc-e33c-4197-bed0-dd48cb22da36/_apis/wiki/wikis/dbb005b7-27c1-4ed8-b51d-7eda91a7da98/pages/42/comments/attachments/47d23c87-b308-4a3f-894f-fe190da44b04)](docker)

**3. Build and Deploy Using Docker**  
Ensure Docker is running, then execute the following steps:
Build the Docker image:
![![image.png](/.attachments/image-2caa4c5b-a5b0-4bda-a988-29dd2764479a.png)](docker container)
`docker build -t bobi-backend`  
Start the container using Docker Compose (if docker-compose.yml is available):
`docker-compose` up -d`  
Or, if using a single Docker container:
`docker run -d -p 8000:8000 --name bobi-backend-container bobi-backend`
![Dockor container .png](https://dev.azure.com/bobihealth/9d196bdc-e33c-4197-bed0-dd48cb22da36/_apis/wiki/wikis/dbb005b7-27c1-4ed8-b51d-

![![image.png](/.attachments/image-1eaf8d92-072e-46ea-9829-3bfa7b294506.png)](docker image)
**4. Access the Services**  
Here’s what services will be accessible after deployment:
Alternative API schema (if configured):  
Accessible at [http://localhost:8000/redoc](https://dev.azure.com/bobihealth/bobi.ai/_wiki/wikis/bobi.ai.wiki/42/Backend)  
And now, go to [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc).
You will see the alternative automatic documentation (provided by [ReDoc](https://github.com/Rebilly/ReDoc)
(https://dev.azure.com/bobihealth/bobi.ai/_wiki/wikis/bobi.ai.wiki/42/Backend)
![image.png](/.attachments/image-84f235c7-2a7c-4745-a3bd-9994e080d07d.png)
Swagger Documentation (if configured):  
Accessible at [http://localhost:8000/docs](https://dev.azure.com/bobihealth/bobi.ai/_wiki/wikis/bobi.ai.wiki/42/Backend)
Alternative API schema (if configured):  
Accessible at [http://localhost:8000/redoc]
### Interactive API docs[¶](https://fastapi.tiangolo.com/#interactive-api-docs "Permanent link")

Now go to [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).
You will see the automatic interactive API documentation (provided by [Swagger UI](https://github.com/swagger-api/swagger-ui)
![Swagger UI](https://fastapi.tiangolo.com/img/index/index-01-swagger-ui-simple.png)

### Alternative API docs[¶](https://fastapi.tiangolo.com/#alternative-api-docs "Permanent link")

### Interactive API docs upgrade[¶](https://fastapi.tiangolo.com/#interactive-api-docs-upgrade "Permanent link")

Now go to [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).
*   The interactive API documentation will be automatically updated, including the new body:
![Swagger UI](https://fastapi.tiangolo.com/img/index/index-03-swagger-02.png)
*   Click on the button "Try it out", it allows you to fill the parameters and directly interact with the API:
![Swagger UI interaction](https://fastapi.tiangolo.com/img/index/index-04-swagger-03.png)
*   Then click on the "Execute" button, the user interface will communicate with your API, send the parameters, get the results and show them on the screen:
![Swagger UI interaction](https://fastapi.tiangolo.com/img/index/index-05-swagger-04.png)
### Alternative API docs upgrade[¶](https://fastapi.tiangolo.com/#alternative-api-docs-upgrade "Permanent link")

And now, go to [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc).
*   The alternative documentation will also reflect the new query parameter and body:
![ReDoc](https://fastapi.tiangolo.com/img/index/index-06-redoc-02.png)
see how your editor will auto-complete the attributes and know their types:
![editor support](https://fastapi.tiangolo.com/img/vscode-completion.png)


**5. Database (PostgreSQL):**  
Postgres is deployed at 5432 port and username and password can be found in in .env file
Accessible at:
Pgadmin UI: It is admin panel for accessing local deplpoyed postgres at http://127.0.0.1:5500.  
UserName and Password is present in .env file in variable PGADMIN_DEFAULT_EMAIL and PGADMIN_DEFAULT_PASSWORD
logging in register the server in the pgadmin
![pgadmin.png](https://dev.azure.com/bobihealth/9d196bdc-e33c-4197-bed0-dd48cb22da36/_apis/wiki/wikis/dbb005b7-27c1-4ed8-b51d-7eda91a7da98/pages/42/comments/attachments/d3ebb0b7-1f16-400b-a559-15e7cb3ff993)

**6. Stopping and Restarting the Container**  
Stop the container:  
*   Open a terminal in VS Code.
*   Run:
`docker-compose down`  
`docker stop bobi-backend-container`  
Restart the container:
*   Open a terminal in VS Code.
*   Run:
`docker-compose up -d`  
`docker start bobi-backend-container`  

**7. Cleanup (if necessary)**  
. Cleanup (if necessary)To remove the container and image completely:
To completely remove the container and image:
### **Viewing Logs**

*   In VS Code terminal, run:
    
    `docker logs <container_name_or_id>`
    
*   Or use the **Docker Extension**:
    *   Right-click on the container in the Docker Explorer and select **View Logs**.
`docker rm -f bobi-backend-container`  
`docker rmi bobi-backend`  

**8. Logs and Debugging** 
### **View Logs via Docker CLI**

1.  **Open a terminal** (in VS Code or your system terminal).
2.  Run the command:
    
    `docker logs bobi-backend-container`
    
    *   This will display the container's logs.
**View Real-Time Logs**

For real-time updates, use the `-f` flag:

`docker logs -f bobi-backend-container`

*   This will continuously stream logs from the container.
*   Press `Ctrl+C` to stop streaming.
![image.png](/.attachments/image-e955083b-e9e7-4064-952b-972530f069ac.png)

1.  **Open the Docker Extension**:
    *   In the left-hand sidebar of VS Code, click on the Docker whale icon.
2.  **Locate Your Container**:
    *   Find **`bobi-backend-container`** under the **Containers** section.
3.  **Right-Click on the Container**:
    *   Select **View Logs** from the menu. 
To view logs for debugging:  
`docker logs bobi-backend-container`