# 11/20 

## The Easy Day

With the back end working (for now), it was time to start working on the front end. This app is being made with the MERN stack so React would be the main focus of the front end. The first day was pretty simple as most of it was done during the first sprint. I wanted to get my components set up and connected with BrowerRouter to make sure you could navigate firstly between the pages. 

`<BrowserRouter>
        <Routes>
          <Route path ="/Home/:id" element = {<Home />} />
          <Route path ="/signup" element = {<Signup />} />
          <Route path ="/login" element = {<Login />} />
        </Routes>
      </BrowserRouter>`

# 11/22

## Work Complete (sorta)

### The Kinda Good

Today is when most of the front end was completed, and for the most part it went as smooth as it could go. I ran into some trouble making sure the back end connected fully with the front end, but for my first time actually doing it I will say I was impressed with how smoothly it did go. Of course there are bugs I still need to fix and that are still "bugging" me. Below is the code that haunts my dreams (literally)

// Create a Task
`app.post('/tasks', async (req, res) => {`
    `try{`
        `const {title, description, priority, dueDate, id} = req.body`
        `Task.create({`
            `title: title,`
            `description: description,`
            `priority: priority,`
            `dueDate: dueDate,`
            `userId: id`
        `})`
        `// NOT WORKING`
        `// const user = await User.findById(id)`
        `// user.tasks.push(req.body)`
        `// await user.save()`
        `res.status(201).json(task)        `
    `} catch (error) {`
        `res.send(error).status(400)`
    `}`
`})`

### The Bad

I feel so close to the answer and its unfortunately a very important part of the code. Essentially I can make the task no problems, they will be created and added to the server to be stored. For some reason, and its at the tip of my fingers, I can't get it to connect the task to the person who logged in. So as of now the task can be created but cannot be connected to the person who made them, which is kind of the point of the app. Speaking of connecting it the person, trying to get the id for a new user and having it stored somewhere took up most of my time today outside of the aforementioned problem.

### The Problem Solved

This is one of those programming moments where you aren't sure how the code works but you don't want to mess with it. I have a vague understanding of what made it work but I still can't explain fully. I was using something called a `useParam()` to store the id of the person who just logged in and attaching it to the component `/Home:id` and somehow this was able to be passed so that you could pull up the person task(s) the minute they logged in. As said the task aren't attaching to the persons account but I can confirm the id set to the right person which means im close to fixing the issue.