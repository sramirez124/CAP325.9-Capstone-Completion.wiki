# 11/18 

## Basic Project set up complete

While everything is done now, I for some reason had a hard time making the folders themselves. I created everything perfectly the first time but forgot to have git ignore the node_modules folder on my backend, ended up sending 7k+ items on my first commit. Long story short I had to deleted everything and start over. Thankfully it all worked. I was able to connect the server from MongoDB with Mongoose, which was the end of this [task](https://herculestask.atlassian.net/jira/software/projects/SCRUM/boards/1?selectedIssue=SCRUM-5) off the Sprint for the backend. 

I also finished the schema for the Users sign up and the schema for the Task. All of this is the real easy part, next I will be seeing if I can test out the GET and POST routes I have set up see if task can be added to the API and allow users to see their task. I also finished a wireframe mock up for the main page that people will be seeing. Its a basic start but I think its a good solid foundation for where the site/app will end up.

## Wireframe
![Wireframe](https://github.com/user-attachments/assets/76dd3a46-715b-401c-9703-d22a58946632)

# 11/19

## Server up and running

Server is not up and running! It is also fully connected to mongoDB with mongoose so as of now the app is working on the backend! It is always exciting to see information you gave show up on a database. Now work can begin on the frontend now that I know I can send data to a database and have it stored. Future challenges for me will be making sure task set by each user will stay with them, but it will be a welcomed challenge.

`app.listen(PORT, () => {
    console.log(`Server is running on ${PORT}`)
})`
