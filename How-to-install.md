**Niepce** is a starter kit built for [11ty](https://github.com/11ty/eleventy) which uses **NodeJS**.

## Setup requirements:

- NodeJS >= 20
- NPM

## How to get Niepce
There are 3 ways to get your hands on this starter kit:
- Use it as a template
- Fork it
- Download it

### Use a template
This repository has been set up as a Github template. It means that you can basically, with one click, copy and paste all of it in a new Github repository of your own.

To do so, click on the `Use this template` button on the top right of Niepce's [repository page](https://github.com/GoOz/niepce) and then click on the `Create a new repository`.

<img width="660" height="402" alt="template@2x" src="https://github.com/user-attachments/assets/57588551-1c43-4781-84ce-6d6620d7941b" />

It will be unlinked with Niepce's repository

### Fork
If you prefer to keep the link between Niepce's codebase and your own repository, because you want to do pull requests later or make the future updates a little bit easier, you probably want to fork the project.

To do so, just click on the `fork` button.

<img width="642" height="164" alt="fork@2x" src="https://github.com/user-attachments/assets/a4006524-992d-4139-8584-78f84057e994" />

### Download
If you don't want anything to do with Github, you can download the whole code by clicking on the `Code` button and then `Download ZIP`.

<img width="858" height="732" alt="download@2x" src="https://github.com/user-attachments/assets/90777004-751c-4809-87da-b28b6a538a22" />

## Install it locally on your computer
If you forked it or used it as a template, you'll need to [clone it](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) first.

Then open the terminal app of your choice, navigate to the directory where you put the codebase and run the command…
 
```shell
npm install
```

It will install all the needed dependencies to run and build your portfolio.   
Now let's start a server to see how it looks like…

```shell
npm run start
```

This command will build the portfolio and run a local web server to test the website.

Once the server tells you…

```shell
[11ty] Watching…
[11ty] Server at http://localhost:8080/
```

It means you can open the http://localhost:8080/ URL in your browser.

> [!NOTE] 
> The first time you run the command it will take some time, this is normal. There's a few post examples with pictures already and the build needs to process those.

If everything looks fine then you have now a running instance! Congrats! 🎉 

Now it's time to make it your own.