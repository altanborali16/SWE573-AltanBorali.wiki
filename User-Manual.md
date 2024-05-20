# Login & Register

First page is the login page as shown below.

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/482de49e-7d19-4034-a1a3-0c6a5d230437)

If user does not have an account user should press "Register" button and it will directs user to the register page as shown below.

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/dc8e0a1d-6bd8-4a50-b06d-72b7dcf1da4e)

User should fill the fields, if any field is empty user will get an error message. 

If username is already taken user also gets an error message.

If everything is fine user will directed to the login page.

On login page user should enter username and password credentials.

If they are correct user will directed to the home page if not user receive an error message.

# Home Page

In home page user meets with navbar:

* LOGO : On click user directed to the home page
* My Communities : On click user directed to the communities where user is the owner
* Communities : On click user directed to the all communities
* User : Is a dropdown
* * Logout : On click logs out and directed to the login page
* * User Profile : On click user directed to the user profile

On home page:
If user has no communities and any subscribed communities that means there is no posts that user can view.
If user has community or subscribed any community, but if those communities does not have any posts that means there is no post user can view.

For those cases this is the home page :

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/6a8f23c6-a7ad-42b3-b3bc-0f510f67b78d)

If owned or subscribed community has any post this the home page feed : 

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/d8e48df6-c000-4ed6-80c1-f567d94a67e9)

Later on it will be described how user can create, subscribe community and create post.

# User Profile

User can edit Email, First Name and Last Name in this page. Username change is not possible.

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/cfee4dba-0762-4b26-ae14-7fd9534f6d8c)

# My Communities

This page is to view communities which are created by user.

User can create new community by clicking "Create New Community" button.

User can view community page by clicking "Open Community" button.
 
![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/7601871c-d916-4de8-942d-b50b3c3d16b9)

## Create New Community

After click on "Create New Community" a pop up appears as shown below.

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/4c571215-9e44-4dda-8f3e-2148338e403a)

User should fill Name and Description fields.

Is private has a field on database but it is not effecting anything.

When community is created a default template is created.

# Community Page

## Subscriber

If user is subscriber
* Can create post with created templates
* Can view posts

Subscriber view shown below : 

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/17a29262-0da9-455d-b9ba-2b0247284613)


## Owner

If user is owner
* Can create template
* Can create post with created templates
* Can view posts

Owner view shown below : 
 
![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/58a1912e-bbab-4422-9ab6-3cac5af792b0)

### Create Template

On community page if user is the admin, after clicking "Create Template" button a modal will appears shown below.

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/a06b5c33-516b-43eb-b666-bab88c6ac63c)

User should enter a template name

User can create new field name and field type. After entering field name and field name and pressing "Add Field" button that selection will be added. After that field name and field type sections becomes empty again. User can add as much as wanted. After clicking "Create Template" button new template will be added.  

### Create Post

On community page under Community Templates section every template has a "Create Post" button. By clicking user can create a post with selected template.

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/3a99faf6-7094-4625-8670-75a2308498ba)


# Communities Page

On communities page user can view all communities.

If user subscribed to a community user can visit community page or unsubscribe from community.

If user owner of the community visit community by manage.

If user is not subscribed to the community user can subscribe to the community.

Also in this page there is a search bar which helps user to search on communities. 

**On local run after subscribe or unsubscribe event page refreshes but in container run please refresh page**

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/8d27bf15-137c-40a4-8946-09269fc18b69)

Example of search : 

![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/ffe170fb-e651-4e82-88a2-5cfb12f4cd0e)







