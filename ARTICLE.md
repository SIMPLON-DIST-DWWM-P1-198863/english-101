# From Front to Back: What I Learned Building My First Full-Stack App with React

_Posted by Tom, junior web developer_

Six months ago, I only knew HTML and CSS. Today, I have built my first full-stack application. In this post, I want to share what I learned, and give some advice to other beginners.

## What does "full-stack" mean?

A full-stack developer works on both sides of an application: the front end (everything the user can see) and the back end (the server, the database and the logic behind it). You don't need to be an expert in everything, but you must understand how the two parts communicate.

## Why I chose React

For the front end, I used React, a JavaScript library created by Facebook. At first, writing HTML inside JavaScript felt strange. But I quickly learned to love components: small, reusable pieces of interface. I built a "Card" component once and reused it on every page, which saved a lot of time.

## The back end: Node.js and Express

For the server, I chose Node.js with Express, since it also uses JavaScript. I built a REST API: the React app sends requests, and the server answers with JSON data, stored in a PostgreSQL database.

The hardest part was authentication. I had to learn about password hashing and JSON Web Tokens, and spent two whole days on it. When it finally worked, I was really proud.

## My advice for beginners

- **Start small.** A simple to-do list app is a great first project.
- **Plan before you code.** Draw your pages and list the data you need.
- **Use Git from day one.** Commit often, with clear messages.
- **Read error messages.** They usually tell you exactly what is wrong.
- **Ask for help.** Other developers are generally happy to help.

## What's next?

I now want to learn testing, since my app has none yet, and try TypeScript. Becoming a full-stack developer takes time, but it is an exciting journey. Don't give up: every bug you fix makes you a better developer!
