# 2022-09-19

The basic functions are... there. But I still have to figure out how to format them.

So by the end of 09-19, I just want a nice, simple homepage that has a few things:

**A homepage for a [new user](https://github.com/tinsandsolution/OnlyTracks/blob/main/mockups/homepagemockup.png)**

This involves

- [ ] Generating a cover photo for the main
- [ ] Doing a logo for the main 
- [ ] Creating seed data for about 12 songs, with proper
     * Title
     * Preview Image
     * Artist
     * mp3 file links (can just use discord or something)
- [ ] Displaying those preview songs on the main page
- [ ] Having a login thing popup
- [ ] Having the signup thing popup
- [ ] Having a demo user within the signup
- [ ] Having a library thing popup
- [ ] Having a continuous play thing (preloaded with "Only Want To Be With You")


**A homepage for a logged-in user**

- [ ] Replacing login/signup with logout/homepage/upload

I'm pretty sure that it's probably a good idea to do some basic CSS for the homepage, as it'll inform how i'll design the rest of the app.

To stay on track, I need to get the basic functions down for Create, Read, Update, Delete for my first feature for Songs.

I already have a create page laying around. Just need to add in some validations.

Here's the order:

1. Create a catalog page for all songs
2. Create a catalog page for the user's songs
3. Create a regular page for reading the song
4. If the user owns the song, then the user can edit or delete
5. Create a delete popup with a confirm and also redirects you to the user/catalog page
6. Create a edit popup with a confirm and also redirects you to the song page
7. But you also have to add validations. And those are a bummer

Questions to ask the TA: Do I need firstname and lastname or....

# 2022-09-20

I really need to learn to recognize when I spend too long on one feature.

Anyway, so here's what I want to do today.

1. Finish the CRUD for the first feature (pretty easy)
2. Finish the landing page with the CSS
3. Add seed data
4. Implement the player

# 2022-09-21

Hm, I need to add more seed data and clear out the garbage seed data for music.

I should probably add like, 5-6 artists with appropriate seed data for them.

Almost done with the CRUD. Just need to troubleshoot the Create, and add validations so it can redirect instead of leaving it blank.

Also do the read, which likely has a modal.

And have a delete button on that read thing. So Song Read-Delete Modal.

When I have the CRD for comments down, then I should probably figure out how to get the dropdowns to work. Or, I can just create a logout button.

Do I need a get songs of the current user?

# 2022-09-22

I'm mostly on-track. I finished the CSS for pretty much everything except the read songs part.

The issue with testing out the comments and artists and stuff is that i need to generate a bunch more seed data.

## Seed data
- Seed data for 3-4 users
- Seed data for 5 comments, 2 on a song and three on another song. each one is a specific user and the last one is a duplicate user on the same song

To have a full library, I need more 3 more rows of songs, with 8 songs each. For simplicity's sake, I can just split them among different users to allocate them correctly.

This means that I need a few more genres. Classical is easy, but the other two: Fiddle and Blues should do it. I'll get them from http://www.openmusicarchive.org/.

With all of the seed data for music, I need to generate a bunch of imagedata from dreamstudio.

## Comments 

Anyway, once I have the seed data I need to work on

- [ ] Read Comments

- [ ] Create Comment

- [ ] Delete Comment

... And once I test them out, I'm going to work on the CSS for them.

- [ ] CSS for read
 
- [ ] CSS for create

- [ ] CSS for delete


I also have to do the CSS for the song page overall.

- [ ] CSS for song page

After that, I should be fine? I'll test out everything, one last time then talk to Sherry for approval.