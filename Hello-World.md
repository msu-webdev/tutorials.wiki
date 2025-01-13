# Introduction
In this tutorial we're going to create a basic webpage in HTML and publish it to the Internet using a typical workflow you'd find in a professional setting.

![](https://github.com/msu-webdev/docs/blob/main/images/vs-code.png)

## Prerequisites
1. [Github](https://github.com) account
2. [Netlify](https://netlify.com) account
3. A local installation of [Visual Studio Code](https://code.visualstudio.com)

# Github and Codespaces
Source code management (SCM) software makes it easier to work on code as a team and version/deploy your software in an organized way. SCM tools like Git keep track of individual changes to files and manage the merging of code when multiple developers are working on the same file. Managing code changes with Git can serve as an automated backup for your websites and help keep your side projects organized (you can even use Git for non-code projects like books, documentation, and "digital gardening").

GitHub is a web application built on top of Git that offers a graphical interface for viewing your repositories and projects, along with social features that make collaborating with open source projects easier (and more fun). Most of the everyday features you'll use in Git (clone, push, pull, etc) are available via GitHub. You can use the GitHub interface to create new repositories, create and modify files, commit code, and actively develop your project using Codespaces.

## Create a new Github repository
1. Log in to your [Github](https://github.com) account.
2. In the left sidebar of your Dashboard, click the **New** button to create a new repository in your account.

![](https://github.com/msu-webdev/docs/blob/main/images/new-button.png)

3. Give your repository a name and description.
4. Make sure your repository is set to **public** and you initialize the repo with a README file.
5. Click "Create Repository" to finalize the process.

<img alt="new repo" src="https://github.com/msu-webdev/docs/blob/main/images/new-repo.png" width="600" />

6. If everything worked, you should be taken to the landing page for your new repository.

<img alt="new repo" src="https://github.com/msu-webdev/docs/blob/main/images/hello-repo.png" />

## Create a new Codespaces instance

Now that we have a new Git repo set up, we can use the Codespaces feature to automatically create a cloud development environment for our project. Because this is a simple static website, no additional Codespaces configuration is required.

1. From the newly created repository page, click the **Code** dropdown button.

![](https://github.com/msu-webdev/docs/blob/main/images/code-button.png)

2. In the dropdown, you'll see two tabs: "Local" and "Codespaces." Click the "Codespaces" tab and then click the green "Create Codespaces on master" button." _Note: depending on when you created your Github account and your current settings, your default branch could be main or master. The button language will change based on what you have set for your default branch._

<img alt="new repo" src="https://github.com/msu-webdev/docs/blob/main/images/new-codespaces-github.png" width="600" />

3. This action should open a new tab that will launch a browser instance of Codespaces (it will look exactly like VS Code).

<img alt="new repo" src="https://github.com/msu-webdev/docs/blob/main/images/new-codespaces.png" width="600" />

## Add, Edit, Commit, and Push
Now that we have our repository and Codespaces instance created, it's time to add our first HTML file to our project. We'll also let Git know about this new file, so it can begin tracking the changes. _In this section we're going to use Codespaces right in the browser, but later you'll learn how to use your local VS Code environment to connect to a Codespaces instance._
1. Right click in the file browser within Codespaces and select "New File."
2. Name the new file `index.html`.
3. Copy the following HTML code into the main Codespaces window and save your file:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello, World!</title>
</head>
<body>
    <h1>Hello, World!</h1>
</body>
</html>
```
4. Now that we have our basic HTML ready to go, it's time to commit and push our code to Github. This will create a new "snapshot" of our project and sync the Codespaces instance with Github. In the left sidebar of Codespaces, find and click the "Source Control" icon (it should have a blue "1" to indicate there has been one change to the project.
5. Click the + icon next to the index.html line under the "Changes" dropdown within the Source Control tab. This will add or "stage" your changes for commit.
6. Every commit must contain a message that describes the changes made to the project. Add a small message to the messages field, and then click the green "Commit" button.
## Text Editors

Most web development projects are _written_. Unlike WYSIWYG editors like Wix, Webflow, and Wordpress—where you are manipulating objects within an interface—projects on X49 are almost always completed by writing markup and code in a text editor. Now, you could use any piece of software that can save a plaintext file to create a website—TextEdit and Emacs may be two you're familiar with. You want to avoid software that doesn't save in plaintext format—Word, Pages, and Notes are typically not the best choice for software development.

### Visual Studio Code (VS Code)
![](https://github.com/msu-webdev/docs/blob/main/images/vs-code.png)
VS Code is the text editor of choice for this book because of it's cross-platofrm compatability (it works the same on Mac, Windows, and Linux), large community development support, and a wide array of online resources should you get stuck. It can also run in the cloud as part of a large IDE (Integrated Development Environment) like GitHub Codespaces (covered below). VS Code will give you features like code and markup completion (when you start to type an HTML tag or JavaScript function, the editor will auto-complete your text), Git integration, and a built-in terminal for running commands (advanced).

### Codespaces
![](https://github.com/msu-webdev/docs/blob/main/images/codespaces.png)
GitHub Codespaces is an IDE built on top of VS Code that runs 100% in the cloud. Not only do you get access to the same VS Code software that you'd install on your local machine, but you also have an attached server that's capable of running Node.js and other open software common to web development. Codespaces allows you to configure your development environment and create code without installing anything on, or modifying your personal computer.

## Source Code Management
Source code management (SCM) software makes it easier to work on code as a team and version/deploy your software in an organied way. SCM tools like Git (discussed below) keep track of changes to your code and manage the merging of code when multiple developers are working on the same file. Without SCM, large-team software development would be very difficult or impossible, but SCM is also useful for small teams and solo developers. Managing code chagnes can serve as an automated backup for your websites and help keep your side projects organized (you can even use Git for non-code projects like books, documentation, and "digital gardening").

### Git
Git is the most widely-used SCM in web development. You are very likely to encounter Git being used on most projects you'll work on professionally. It's important to understand the basics or integrating Git into your workflow and using the basic features in your day-to-day work.

### GitHub
![](https://github.com/msu-webdev/docs/blob/main/images/github.png)
GitHub is a web application built on top of Git that offers a graphical interface for viewing your repositories and projects, along with social features that make collaborating with open source projects easier (and more fun). Most of the everyday features you'll use in Git (clone, push, pull, etc) are available via GitHub. You can use the GitHub interface to create new repositories, create and modify files, commit code, and actively develop your project using Codespaces.

## Netlify
![](https://github.com/msu-webdev/docs/blob/main/images/netlify.png)
At its basic level, Netlify is a web hosting platform. What makes it interesting and especially useful for this book is its ability to continuously deploy code you push to GitHub. To start, we'll only be using the static site deployment feature (basically, easy hosting for HTML files)—but as you progress past this book and into professional environments, you'll find Netlify a powerful tool for more robust JavaScript and Single Page Application deployment. We'll dig more into Netlify's features in future lessons. **Tip: use the "Sign up with GitHub" feature to use GitHub to log in to Netlify—this will also link the account to make deployments easier in the future.**

## Figma
Figma is an alternative to Photoshop and Sketch, although its primary purpose is for interactive layouts and designs that will eventually make their way to code (HTML and CSS). Figma has very robust collaborative tools that allow multiple users to interact on the same design, and export features designed for web and front end designers. We'll be using Figma in this book to cover basic design and UX principles, and to create final designs for projects.