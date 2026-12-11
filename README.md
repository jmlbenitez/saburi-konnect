# Saburi-Konnect

A sponsorship portal prototype built in one weekend at Opportunity Hack 2015 in San Jose, California.

Opportunity Hack pairs volunteer developers with non-profit organisations. Our team worked on a portal where a charity could record the details of the underprivileged students it sponsors, so that sponsors and partner organisations could be matched with them.

This repository is an archive. It is kept as a record of the hackathon and is not maintained.

## What we built

- A form for adding a student, with family background, household income, school scores, college and course, and the fees to be covered
- Data models for students, sponsors, and partner organisations
- A small single-page front end with a home page and the "add a student" form
- The start of sponsor login using Passport

It is an early prototype. The student form saves records, while login and the organisations list were still in progress when the weekend ended.

## Built with

Node.js, Express, MongoDB with Mongoose, and AngularJS.

## Run it

You need Node.js and a local MongoDB server.

```bash
npm install
```

```bash
node server.js
```

The app runs at `http://localhost:8000`. The dependencies date from 2015, so current versions of Node.js may need changes before it starts.

## Team

Built by a team of volunteers at Opportunity Hack 2015 San Jose. This is a fork of the team repository, and the commit history shows each person's contributions.
