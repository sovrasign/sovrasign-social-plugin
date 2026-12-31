---
name: plan-my-backlog
description: Put dates on the LinkedIn posts waiting in the member's Sovrasign Social Backlog, many at once. Use when they ask to plan, organize, spread out or reschedule their posts, put a series on one day of the week ("all my management tips on Fridays"), fill the coming weeks, push everything back, or find gaps and posts too close together.
---

# Plan my Backlog

The result: the posts have dates that make sense together, and the member knows which ones still need their approval.

1. Call `list_drafts` with `brief: true`, and read every page. Each post shows its opening, topic, state and time. Call `list_scheduled` for the next free posting times.
2. See what they asked for:
   - **A clear request**, such as "put my management tips on Fridays": pick the posts that match and go to step 4. Ask only if you can't tell which posts they mean.
   - **An open request**, such as "plan my Backlog": go to step 3.
3. Propose a plan first, as a table with the date, the post's opening and its topic. Then wait for their yes. A good plan:
   - uses their regular posting times, one post a day
   - puts posts tied to a date or an event first, before they go stale
   - keeps a numbered series in order
   - doesn't put the same topic on two days in a row
   - leaves approved posts where they are
4. Set the dates with `plan_posts`. Move an approved post only if they agree: it then needs their approval again.
5. Say in a few lines what changed, what was left alone and why, and which weeks are still empty. Offer `show_calendar` if they want to see it.
6. Remind them that dated posts are still Pending, and give the link to their Backlog to approve them.

Dates are set once. If they want a rule for posts written later, say this only moves today's posts, and that they can ask again after their next review.

If two posts say nearly the same thing, point them out. Archive one only if they say so.

If `plan_posts` isn't among the tools, the connector's tool list is out of date: ask them to refresh it on the Sovrasign Social connector's page in Claude's settings, then start a new chat.
