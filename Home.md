# Curriculum Generator!

This repository helps content creators build curriculum for Vets Who Code. 

## Getting Started

Pull down this repository and run: (`yarn` could be interchanged with `npm`)

```shell
yarn
yarn dev
```

Starts a server at `http://localhost:3000`

## User Stories

### Create new Content
These steps will help you create a new piece of content.

Go to `localhost:3000/md`
This list is a representation of all the files saved on the system.
![image](https://user-images.githubusercontent.com/24581531/192886797-2b5de662-fda2-426c-8d3c-68566addb026.png)

Check the list to make sure your content isn't there. 

If it's not select `Base/Content.md`
![image](https://user-images.githubusercontent.com/24581531/192887548-71b128b5-bffc-4023-9904-f6b99a7baf39.png)

In the Markdown Editor add your piece of content as a part of a subject. 
```
- <subject>
  - <content title>
```
Then click `Write File` which updates the `Content.md` on the file system.

To create the new content file click the `Save to Files and folders button`

![image](https://user-images.githubusercontent.com/24581531/192888233-c95c5dd4-e5b2-4fb2-a401-13a12b7837f7.png)

Refresh the file list (refresh the browser) and it should have the new piece of content.

### Update Content

Go to `https://localhost:3000/md`

Choose any file in the md file list and edit it using the Markdown builder. Clicking Write File will save that file.

![image](https://user-images.githubusercontent.com/24581531/193107112-2a3893f1-10cb-4152-af61-a57bd49dc896.png)

### Update Syllabus

Go to `https://localhost:3000/syllabus`

Choose a curriculum (for this tutorial we'll be using the `web-curriculum`

If you're adding a new piece of content to a week that already exists. Click the pencil in the `unallocated` column and choose the week you want to add it to.

### Generate Curriculum for the Vets Who Code Web Curriculum

Go to the VWC [web-curriculum](https://github.com/Vets-Who-Code/web-curriculum).

// TODO: Need to add screenshots here. For some reason Github isn't accepting them.

Create a new branch
Note: The shortcut I use is to click the pencil in Github for the base README and add a space, it will automatically create a new branch.

Create a Pull Request from that branch. 

In the Pull Request description type `@generate`. This is the keyword that the Github action is listening for to generate a new curriculum. Wait for the action to complete and you should find a new comment in your PR conversation that shows a commit with the updated generated curriculum.
 
