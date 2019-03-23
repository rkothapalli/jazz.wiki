#### Access Control

* Access control determines what users can or can't do in a service. 
* Users can be added or removed from specific roles in a given category via Access Control tab

#### Management Access is used to manage the service
* Users with _**Admin**_ can administer the service, modify access controls to other users, approve production deployments.
* Users with _**Read**_ can view the service. Adding user to other categories will automatically give read access to the service

#### Code Access is used to control the permissions of the code repository of the service
* Users with _**Read**_ access in this category will get read-only permission to the code repository
* Users with _**Write**_ access in this category will get read-write permissions to the code repository

#### Deploy Access is used to control the deployment access of the service
* Users with _**Read**_ access in this category will get read access to deployment logs for this service in Jazz UI
* Users with _**Write**_ access in this category can trigger deployments and access logs for this service in Jazz UI


