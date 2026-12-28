# Running a tech event? Send it once.

[SeattleCal](https://seattlecal.com) lists the tech events in Seattle worth leaving the house for: talks, demos, hack nights and workshops, all in person. We read more than 60 local calendars. If yours isn't one of them, that's our bug.

**[Send us a link](https://github.com/abe238/seattlecal-events/issues/new?template=event.yml)**. One field. You don't have to be the host.

## What happens next

1. **You get a thank-you**, usually within a minute.
2. **We do the homework.** At the next refresh, 4 AM or 4 PM Pacific, a script opens the page, finds the calendar behind it and looks at what that host has done so far. It understands Luma, Meetup, public Google calendars and calendar files on a group's own website.
3. **A new host that fits becomes a pull request.** It says what we found, and a human decides. Once it's merged we read that calendar twice a day, so nobody has to send us the next one. If we already follow the host, this step is skipped.
4. **You get an answer here, either way.** A yes comes with a page you can share. A no comes with the reason.

There's no AI in this path and nothing reads your issue looking for instructions. The script takes one link out of it and ignores the rest, so a prompt injection here is just a very lonely comment.

## What gets on the list

- **In person**, in or near Seattle. Next year is fine: we keep the link and add it when it's within 30 days.
- **For people who build things.** Hack nights, talks with substance, demos, workshops, paper readings, robots. A small Rust night beats a big open bar.
- **A public page we can read.** Luma, Meetup or your own website. If your site has a calendar feed, we follow that, and you're done for good.

## If you run a group

- Your event gets its own page on SeattleCal, made for sharing, with a calendar button and no sign-up wall.
- After the night, people can say how it was in one tap. Good nights get picked more often.
- Four people and a borrowed conference room is a fine start. Most good groups began that way. Send it.

## What's in here

`hosts/` has one small file for each calendar that was added this way, and `once/` has single events. `answers.json` is how the script says yes or no. The replies themselves are fixed sentences in [answer.yml](.github/workflows/answer.yml).
