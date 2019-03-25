## Overview

Service owners can share access with other users who are collaborating in team, application or product setup. Access control determines what users can or cannot do in a service based on the role. Users can be added or removed from specific roles in a given category using Access Control feature.

* [Access Categories](#access-categories)
* [Manage Access](#manage-access)

## Access Categories
#### Management Access is used to manage the service
* Users with _**Admin**_ access can administer the service and modify access controls for other users
* Users with _**Read**_ access can view the service from Jazz UI. Adding user to other categories will automatically give read access to the service

#### Code Access is used to control the permissions of the code repository of the service
* Users with _**Read**_ access in this category will get read-only permission to the code repository
* Users with _**Write**_ access in this category will get read-write permissions to the code repository

#### Deploy Access is used to control the deployment access of the service
* Users with _**Read**_ access in this category will get read access to deployment details for this service in Jazz UI
* Users with _**Write**_ access in this category can trigger deployments and access deployment details for this service in Jazz UI

## Manage Access
From the service catalog page, click on the service which will take you to the service overview page. You can find Access Control tab which will be used to manage access control as shown below. Only users with admin access to the service can manage the access


![Jazz UI - Access Control](https://github.com/tmobile/jazz/misc/wiki/images/JazzUI_AccessControl.JPG)



Click on the edit button to add/remove users from each of the categories. Note that adding user to code or deploy categories will automatically give manage read access to the service 

![Jazz UI - Edit Access Control](https://github.com/tmobile/jazz/misc/wiki/images/JazzUI_EditAccessControl.JPG)

