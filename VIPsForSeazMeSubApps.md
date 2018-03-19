### STORY TITLE: 
Create VIPs for Seazme Sub Apps

### SCHEDULE STATE: 
In Progress

### PLAN EST: 
8

### OWNER: 
Newman, Mike

### PARENT: 
L2*****

### PROJECT: 
DT-*******

### DESCRIPTION: 
#### Story tag line: 
As an engineer, I want to use secure VIPs for SeazMe search. 

#### Context: 
Currently Seazme ES is running directly on ete01-prod.es.paypal.com:443, using nginX and PP self signed cert. nginX is handling the SSL for http access and also performing the authentication (BasicAuth).

In order to move into a standard ETE deployment, we should use secure VIPs, and allow the HTTP SSL offloading to be performed by the ESTOOLs LB. This will also allow us to implement load-balancing in which ever configuration we see fit (active-active, active-standby, etc).

#### Acceptance Criteria: 
1. The SSL handling for http access is moved to ESTools LB successfully 
2. We dont have SeazMe ES running on ete01-prod.es.paypal.com:443 anymore 


### ITERATION: 
Sprint 128 Apr-3-2018

### STORY TYPE: 
New feature
