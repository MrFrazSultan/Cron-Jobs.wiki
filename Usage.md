To Modify Cron Job Timing You Have To Run This Command. You Have To Modify Some Settings.

First Replace Your Website, Cron Link Here.

wget --quiet -O /dev/null `https://site.com/cron`

As I Want To Run My Cron Job Every 15 Sec, I Set Sleep Timing To 15. You Can Change It According To Your Taste.

sleep `15`

Alternatively For cPanel Here is The Best Method:

`* * * * * ( sleep 15; wget --quiet -O /dev/null https://site.com/cron )`

Replace Your Site & Sleep Time And Add This Into Your Cron Job Tab In cPanel.