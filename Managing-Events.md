## Structure

There exist *current* events and *archive* events:
* **Current** events - events that are happening this year / that are not archived. The Events page will show its date and a bit of info (no separate page).
   * These are distinguished by a `current` key in the front matter of the event.
* **Archive** events - past events. They have a separate page with videos and a photo gallery. Intended for e.g. all past Arts in Bloom events. 
   * These are distinguished by a *lack of* a `current` key in the front matter of the event.

## Maintenance

Should the events be filtered by this month, this week, etc. , the site will need to be regenerated and redeployed every time an event is upcoming. 
Most simply, a cron job making a POST request to netlify every week will suffice. 
