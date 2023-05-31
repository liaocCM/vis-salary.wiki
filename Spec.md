Tech Stack:
* Backend - Golang (GIN)
* Frontend - Typescript (React)
  * Vite / SWR
* DB - Postgres
* Cache - Redis / Memcached
* MQ - activeMQ/rabbitMQ/kafka - To be check
* Deployment - Docker compose
  * GUI - Portainer / Docker Desktop
  * WSL 2 (for windows)
* AWS
  * RDS
  * EC2
* Monitoring - To be check
* Data source fetching- To be check 

Feature:
* Base CRUD
* Fetch salary data from Google Excel
  * export from webpage or Data Scraping
  * Run script as a cron job
* Analyze API - Data visualization
* Two types of pagination API for frontend to implement `infinite scrolling`
  * classical pagination
  * offset pagination
* User Subscription - consider adding a notification service

Considering :
* `Service/DB load balancing`
* `Service/DB High availability (HA)`
* `DB Read/Write Splitting`