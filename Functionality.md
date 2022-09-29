# Curriculum Generator

This project is a generator that helps to manage building curriculum for Vets Who Code (VWC). It's a work in progress so please be gracious with the UI and feature set. 

## Background

My motivation for building this project was that I found myself at my last job doing a bunch of planning and design with very little coding. I wanted to just code. So if you read through it, you'll find a lot of dead code and poorly designed/architected systems. I set aside about a month before my next job (and got about 2 months). I streamed a whole bunch of the development [on Twitch](https://www.twitch.tv/axecopfire). I built a consistent audience and got to Twitch Affiliate, which was pretty exciting. However, I found myself on a pretty grueling streaming schedule trying to do 6hr+ streams. I was definitely burning myself out so I really slowed down on the project the second month.

The reason this project was called graph curriculum was that the original plan for the project was to create a graph of all the pieces of content for the curriculum. I got it to basically work. However, when starting to update the data I found the editing the curriculum content was cumbersome. Instead I built out automations so that it was easier to write the curriculum. Then I wanted to upload the curriculum to the VWC so I could ensure it was formatted properly. I had to build a few automations (validations, sanitizations, and transforms) to make that process simpler. I believe the project is at a point where the UI is usable/helpful, and it outputs the right format. 

## What's next

The next phase of this project is to do the data entry and make sure all the content is properly filled in.

## Roadmap

This project was pretty hacked together and wasn't very thought out. I put together some [rudimentary designs](https://www.figma.com/file/WRnLjVldjQcseb5DacdYZe/Untitled) for a complete redesign of the data layer. There are a few things that excite me about that like having a reliable/systematic data layer. This project has kind of hit the scale that it's going to be. Using a data base as opposed to the file system would simplify data transfers. Off the top of my head I can think of 3 different data representations for how to do subject/content data lists. 

## Features
- Create content with auto populated boilerplate.
- Update/save content all in one place
- Validate content is not empty
- Docker deployable
- Syllabus updates have a form with validations/standard formatting
- Can see more easily the distribution of lessons throughout the course
- Generator saves content files/folders to web-curriculum repo
- Generator builds links to Syllabus to the files where there is content

## Pages

### `/md`
`https://locahost:3000/md`

This page is where the "content database" lives. On this page you add and update content.

If you want to add a piece of content find the root `Content.md` file and add a new piece of content following the pattern setout in that file.

To update content select a file from the file list. Once clicked the content inside that file should auto populate into the textarea markdown builder. You can edit that text there and save it using the `write File` button.

### `/syllabus`
`https://localhost:3000/syllabus`

This page sets up the Syllabus. Allocate content to different weeks throughout the course. Manage the phases and which weeks are apart of which phases. Also update the base README files for the weeks and phases.
