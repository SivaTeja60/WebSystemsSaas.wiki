# SAAS-Google-Cloud-Vision-API

URL: [https://saas-app-007.uc.r.appspot.com)

## App Running

[[images/1.PNG]]

[[images/2.PNG]]

## Explanation

### Creating Cloud Set-Up

Create a new project in the Google cloud console.

Add Project Name and click 'Create'

[[images/3.png]]

Open project

[[images/4]]

From Navigation menu Go to

    App Engine => Dashboard => Create Application

[[images/5]]

Select language as Java

[[images/6]]

Go To API Services => Library

[[images/7]]

Search for Cloud Vision API and open it

[[images/8]]

Click on Enable

[[images/9]]

Now go to IAM & Admin from the navigation panel

[[images/10]]

In that go to Service Accounts

[[images/11]]

Create service account by providing the name and details

[[images/12]]

Go to APIs & Services => Credentials => Create credentials

[[images/13]]

[[images/14]

### Eclipse Setup & Project Explanation

Create New project

[[images/15]]

Create as Maven Project.

[[images/16]]

Java version 11 is used along with Maven in this project. After the app is created and checked locally,
the project is deployed to google cloud.

[[images/17]]

### Final State :- This application runs properly and is able to detect images
